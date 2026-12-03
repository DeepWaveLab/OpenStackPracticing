# Day 32：替 API 入口啟用 TLS

同事要從自己的電腦操作這朵雲。你把 `admin-openrc.sh` 傳給他，他打開一看，`OS_AUTH_URL` 寫的是 `http://10.0.0.4:5000`。這表示他輸入的密碼、Keystone 發回來的 token，之後每一次 API 請求，都會以明文經過公司網路，能側錄這段網路的人都讀得到。Day 1 到現在都在同一台主機上操作，這件事不明顯；一旦有人從別處連進來，就得處理。

這一章替單機環境的 API 入口加上 TLS：用戶端連線時先驗證伺服器的憑證，再把內容加密。動手之後會發現，加密這件事本身只要兩個開關，真正要改的是「入口在哪裡」：API 的位址要換、佔用埠的服務要讓位、每個用戶端都要認得新的憑證。讀完這章，HTTPS 上線後某個用戶端連不上時，你能分辨問題出在入口位址、沒跟著改的手寫設定，還是用戶端不信任 CA，並知道回哪一步查。

## TLS 在哪裡結束

**TLS** 是 HTTPS 底下的加密協定，握手時伺服器出示憑證，用戶端驗證過才開始傳資料。Kolla 用兩個開關分別打開 internal 與 external 入口的 TLS：

```yaml
kolla_enable_tls_internal: "yes"
kolla_enable_tls_external: "yes"
```

這兩個開關管的是 VIP 上的入口，見 [Kolla-Ansible TLS 指南的 VIP 設定](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#tls-configuration-for-internal-external-vip)。加密由 HAProxy 處理：用戶端用 HTTPS 連到 HAProxy，HAProxy 解密後，再把請求轉給後面的 Keystone、Nova 等服務。加密在中途某個元件解開，這種做法叫 **TLS 終結**（TLS termination）。HAProxy 和 VIP 在 Day 23 的多節點環境出現過（Day 31 也用那套環境）：VIP 是用戶端共用的服務位址，HAProxy 在 VIP 上收請求、轉給後端。

問題是單機環境沒有 HAProxy。Day 1 只有一台主機，不需要負載平衡，所以把它關了，VIP 直接填主機 IP，API 服務自己聽在 `10.0.0.4` 上。下圖把改動前後的入口畫在一起，上半是 Day 1 到 Day 31 的單機，下半是本章做完的樣子：

![上半：openstack CLI 用明文 HTTP 直接連到聽在 10.0.0.4 的 API 與 RGW。下半：CLI 用 HTTPS 連到 VIP 10.0.0.250 上的 HAProxy，HAProxy 解密後以 HTTP 轉給改聽 10.0.0.4 的 API 與 RGW](../assets/diagrams/os-s5d32-tls-boundary.svg)

從圖上可以看到兩件事。第一，下半多了一個獨立位址 `10.0.0.250`，HAProxy 要佔用它，後端服務得退回主機 IP，這是步驟 1、2 的工作。第二，加密只涵蓋 CLI 到 HAProxy 這一段；HAProxy 到後端仍是 HTTP。後端也要加密時改開 `kolla_enable_tls_backend`，預設是關的，見 [TLS 指南的 backend TLS 一節](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#back-end-tls-configuration)。本章不開它，所以主機內部的 API、RabbitMQ、資料庫連線都還是原樣。

## 開始之前

你需要 Day 1–22 的單機環境、Day 15 的 RGW 與 Day 27 的 Nova 額度設定。Day 23、Day 31 用的多節點環境是另一套機器，這一章不用它，位址也不要混用。文中 `10.0.0.4` 是實驗主機的 IP，`10.0.0.250` 是要新增的 VIP，換成你自己子網路裡沒被使用的位址。

這章練的是看懂改入口時每項設定的用途，以及部署後怎麼判讀結果。步驟 1 缺 Azure 指令的完整參數與保留 VIP 的 systemd unit，要照做得依步驟裡附的文件自己補齊；其餘設定與檢查都在文中。

除了步驟 1 的 Azure 指令要在登入 Azure CLI 的電腦上執行，其他指令都在實驗主機上執行：`kolla-ansible` 先進 Day 15 用的 venv（`source ~/kolla-venv/bin/activate`），`ceph` 指令透過 `sudo ./cephadm shell` 執行，`openstack` 指令用 admin 身分。

## 步驟 1：讓 VIP 與主機位址分開

單機環境目前的入口設定是這三行，VIP 直接等於主機 IP：

```yaml
enable_haproxy: "no"
enable_proxysql: "no"
kolla_internal_vip_address: "10.0.0.4"    # 主機 IP
```

要讓 HAProxy 和後端服務各用一個位址，先給主機第二個 IP。在 Azure 上這要做兩層：平台層替網卡登記一個 secondary private IP，否則 Azure 不會把送往這個位址的封包交給 VM；作業系統層再把位址加到網卡上。

!!! note "只保留關鍵片段"
    本節第一個區塊省略了 resource group、網卡名稱與 IP configuration 名稱（`...`），不能直接執行；完整參數見下一個區塊的官方寫法。

```bash
# Azure 層:給網卡加一個 secondary private IP
az network nic ip-config create ... --private-ip-address 10.0.0.250
```

`az network nic ip-config create` 的必要參數是 IP configuration 名稱、網卡名稱與 resource group，三個值都換成自己環境的名稱。這一步需要能修改這台 VM 網卡的 Azure 權限。

!!! note "依官方文件整理，未實跑"
    來源：[Azure CLI `az network nic ip-config create`](https://learn.microsoft.com/en-us/cli/azure/network/nic/ip-config?view=azure-cli-latest#az-network-nic-ip-config-create)

```bash
az network nic ip-config create --resource-group <資源群組> --nic-name <網卡名稱> --name <IP 設定名稱> --private-ip-address 10.0.0.250
```

接著回到實驗主機，用 sudo 把位址加到網卡上。`eth0` 要換成 Kolla 的 `api_interface`：

```bash
# OS 層:把 10.0.0.250 接上 eth0
sudo ip addr add 10.0.0.250/32 dev eth0
```

加上之後，網卡有一個**主要位址**和一個**次要位址**。主機名稱的解析結果、Ansible 收集到的主機位址（facts），都必須還是 `10.0.0.4`。預期的配置關係如下：

```text
inet 10.0.0.4/24   metric 100 ... eth0     ← 主
inet 10.0.0.250/32 ...          eth0       ← 次要
ansible fact address: 10.0.0.4             ← 對了
```

第一行 `10.0.0.4/24` 是主要位址，第二行 `/32` 的 VIP 是次要位址；第三行是 Ansible 認定的主機位址，仍是 `10.0.0.4`。

這層關係沒對上時，prechecks 會擋。Kolla 的 RabbitMQ prechecks 用 `getent` 解析主機名稱，結果必須是 `api_interface` 的位址，否則停在 `Hostname has to resolve uniquely to the IP address of api_interface`，見 [rabbitmq 的 precheck.yml](https://opendev.org/openstack/kolla-ansible/src/branch/unmaintained/2025.1/ansible/roles/rabbitmq/tasks/precheck.yml)。訊息沒提 VIP，看到它時先比對主機名稱解析、網卡位址與 Ansible facts。網卡位址可以用 `ip address show` 看，Ansible facts 用 `setup` 模組查（在 Kolla 的 venv 裡執行，`eth0` 同樣換成你的 `api_interface`）：

!!! note "依官方文件整理，未實跑"
    來源：[ip-address(8)](https://man7.org/linux/man-pages/man8/ip-address.8.html)、[Ansible setup 模組的範例](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/setup_module.html)

```bash
ip address show dev eth0
ansible -i ~/all-in-one all -m ansible.builtin.setup -a 'filter=ansible_eth0'
```

第一條列出網卡上的位址；第二條印出 Ansible 看到的這張網卡，`ipv4` 底下的 `address` 就是 Ansible 認定的位址。拿這兩條的結果對照上面的預期關係。

`ip addr add` 加的位址重開機就消失。本課的做法是寫一個開機後執行一次的 systemd service（`Type=oneshot`），重新執行上面那行。unit 的寫法見 [systemd.service 的 `Type=` 說明](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Type=)。改用 Netplan 寫進設定檔也可以，但寫完要重新檢查上面三行，確認主要位址沒有被換掉。

## 步驟 2：讓 RGW 讓出 VIP 上的 7480 埠

Day 15 用 cephadm 開的 RGW 聽在 7480 埠，而且聽的是主機上所有位址，VIP 加上去之後也包含 `10.0.0.250:7480`。HAProxy 要在 VIP 的同一個埠提供物件儲存入口，兩邊會搶。Kolla 的 loadbalancer prechecks 有一項「Checking free port for Ceph RadosGW HAProxy」，部署 HAProxy 前會確認 VIP 上的 RGW 埠沒有程式在聽；RGW 沒讓位，這一項就過不了，見 [loadbalancer 的 precheck.yml](https://opendev.org/openstack/kolla-ansible/src/branch/unmaintained/2025.1/ansible/roles/loadbalancer/tasks/precheck.yml)。

RGW 的監聽位址可以設在 daemon 層級，設定對象是 `client.rgw.<daemon>`，`<daemon>` 是那個 RGW daemon 的名稱。先列出 Day 15 建的 `kolla` 服務底下有哪些 daemon：

!!! note "依官方文件整理，未實跑"
    來源：[cephadm 文件的 Daemon Status](https://docs.ceph.com/en/latest/cephadm/services/#daemon-status)

```bash
sudo ./cephadm shell -- ceph orch ps --service_name rgw.kolla
```

從列出的 daemon 中找到這個 RGW daemon 的識別名稱，用它取代下面的 `<daemon>`，角括號不要保留。接著進 `sudo ./cephadm shell`，把監聽位址改成主機 IP，再重啟 RGW 服務：

```bash
ceph config set client.rgw.<daemon> rgw_frontends 'beast endpoint=10.0.0.4:7480'
ceph orch restart rgw.kolla
```

這是 daemon 層級的設定。daemon 名稱填錯，或者有其他層級的設定蓋過它時，RGW 照樣能重啟成功，綁定卻沒改，所以改完要確認實際監聽位址：用 Day 1 教過的 `ss -tlnp` 看 7480，聽的應該是 `10.0.0.4`，而不是所有位址。

RGW 讓位之後，HAProxy 要知道把物件儲存的請求轉給誰。Kolla 預設會替 RGW 建 HAProxy 入口（`enable_ceph_rgw_loadbalancer`），但後端要你用 `ceph_rgw_hosts` 列出來；沒列時 prechecks 會直接問你：`Ceph RadosGW load balancer configuration is enabled (enable_ceph_rgw_loadbalancer) but no HAProxy members are configured. Have you set ceph_rgw_hosts?`，見 [ceph-rgw 的 precheck.yml](https://opendev.org/openstack/kolla-ansible/src/branch/unmaintained/2025.1/ansible/roles/ceph-rgw/tasks/precheck.yml)。在 `/etc/kolla/globals.yml` 加上 RGW 所在的主機名稱、IP 與埠：

```yaml
ceph_rgw_hosts:
  - host: openstack-lab
    ip: 10.0.0.4
    port: 7480
```

`openstack-lab` 是本課的主機名稱，換成你自己的。

最後是寫進 Keystone 目錄的 RGW 位址。Day 15 在 globals 把 `ceph_rgw_internal_fqdn` 與 `ceph_rgw_external_fqdn` 寫成主機 IP，因為那時沒有 HAProxy。這兩個值決定 object-store 的 internal 與 public endpoint 用哪個主機位址（見 [Kolla-Ansible 外部 Ceph 指南的 Keystone 整合](https://docs.openstack.org/kolla-ansible/2025.1/reference/storage/external-ceph-guide.html#keystone-integration)），改 VIP 不會連帶改掉它們。沒改的話，endpoint 會繼續指向 `10.0.0.4`，用戶端就繞過 HAProxy、走明文。把 Day 15 那兩行換成 VIP：

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 外部 Ceph 指南的 Keystone 整合](https://docs.openstack.org/kolla-ansible/2025.1/reference/storage/external-ceph-guide.html#keystone-integration)

```yaml
ceph_rgw_internal_fqdn: "10.0.0.250"
ceph_rgw_external_fqdn: "10.0.0.250"
```

## 步驟 3：在 globals 打開 HAProxy 與 TLS

這一步的設定有一半跟 CA 有關，先講它是什麼。**CA**（certificate authority）是簽發憑證的一方。用戶端手上有 CA 的憑證，才能確認伺服器出示的憑證是它簽的。下一步會用 Kolla 自己產生一個 CA，這個 CA 沒有公開的信任鏈，作業系統與瀏覽器都不認得它，所以每個要連 HTTPS 入口的程式都得另外拿到它的憑證。

另一個要一起打開的是 ProxySQL，它是資料庫連線的代理。Day 1 關掉它，是因為 VIP 等於主機 IP 時，ProxySQL 和 MariaDB 都要聽 `10.0.0.4:3306`，MariaDB 會起不來。現在 VIP 是獨立位址，ProxySQL 聽 VIP、MariaDB 聽主機 IP，這個衝突就不存在了。它跟 TLS 沒有直接關係，只是隨著 VIP 分開一併回到 Kolla 的預設。

在 `/etc/kolla/globals.yml` 把 VIP 換成新位址，打開 HAProxy、ProxySQL 與兩個 TLS 開關：

```yaml
kolla_internal_vip_address: "10.0.0.250"     # 從主機 IP 改成 VIP
enable_haproxy: "yes"                         # 啟用 HAProxy
enable_proxysql: "yes"
kolla_enable_tls_internal: "yes"
kolla_enable_tls_external: "yes"
kolla_copy_ca_into_containers: "yes"          # 讓容器信任自簽 CA
```

這裡只設 internal VIP。Kolla 把這種 internal 與 external 共用同一個位址的做法稱為 combined，external VIP 沿用預設值，所有 API 請求都走同一個位址，見 [Kolla-Ansible 的 Endpoint Network Configuration](https://docs.openstack.org/kolla-ansible/2025.1/admin/advanced-configuration.html#endpoint-network-configuration)。所以兩個 TLS 開關打開的都是 `10.0.0.250` 上的入口，步驟 5 查到的 public 與 internal endpoint 也都是這個位址。

最後一行 `kolla_copy_ca_into_containers` 管的是服務容器：Kolla 會把 `/etc/kolla/certificates/ca` 裡的 CA 憑證複製進每個服務容器，在容器啟動時裝進系統的信任庫，見 [TLS 指南的說明](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#adding-ca-certificates-to-the-service-containers)。由此推論，服務之間經 VIP 互相呼叫時（例如 Nova 呼叫 Keystone），驗證憑證用的就是這份信任庫。

服務還要知道信任庫在哪裡。容器裡收集所有受信任 CA 憑證的那個檔案叫 **CA bundle**；Ubuntu 映像的位置是 `/etc/ssl/certs/ca-certificates.crt`，TLS 指南的快速入門要求在 globals 用 `openstack_cacert` 指給服務使用：

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible TLS 指南的 Quick Start](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#quick-start)

```yaml
openstack_cacert: "/etc/ssl/certs/ca-certificates.crt"
```

容器以外的用戶端，Kolla 不會替你處理。admin 的 openrc 要帶哪個 CA 檔，由另一個變數決定，預設沒有設定：

```yaml
kolla_admin_openrc_cacert: "{{ kolla_certificates_dir }}/ca/root.crt"
```

這個路徑要在每一台使用 openrc 的電腦上都存在，見 [TLS 指南的 openrc 設定](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#configuring-the-openstack-client-for-tls)。把 openrc 交給同事時，`root.crt` 也要一起給，放在同一個路徑或改 openrc 裡的路徑。這是公開的 CA 憑證，可以發出去；同一目錄下的 CA 私鑰不要複製出去，拿到私鑰的人能簽出這朵雲會信任的任何憑證。

## 步驟 4：產生憑證、更新手寫設定，再部署

Kolla 提供產生測試 CA 與服務憑證的指令。依 [TLS 指南的說明](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#generating-a-private-certificate-authority)，它根據 `globals.yml` 的內容產生憑證；由此推論，要等步驟 3 的 VIP 改好再執行，憑證才會對應新的入口。

```bash
kolla-ansible certificates -i ~/all-in-one
```

指令本身不會印出憑證內容。下面是其中一張服務憑證的欄位：

```text
subject=C = US, ST = NC, L = RTP, OU = kolla
issuer=CN = KollaTestCA
notBefore=Jul 16 08:05:09 2026 GMT
notAfter =Jul 16 08:05:09 2027 GMT
```

`issuer` 是簽發者，這裡是 Kolla 剛建的 `KollaTestCA`；`notBefore` 與 `notAfter` 是有效期間，一年後到期，到期前要重新簽發。上面的欄位沒有列出憑證涵蓋哪些位址。要確認 `10.0.0.250` 寫進了憑證，看 Subject Alternative Name 這個擴充欄位。external 入口的憑證預設是 `/etc/kolla/certificates/haproxy.pem`，internal 入口是同一目錄的 `haproxy-internal.pem`：

!!! note "依官方文件整理，未實跑"
    來源：[openssl-x509 的 `-ext` 範例](https://docs.openssl.org/3.0/man1/openssl-x509/)、[Kolla TLS 指南的憑證路徑](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html#tls-configuration-for-internal-external-vip)

```bash
sudo openssl x509 -in /etc/kolla/certificates/haproxy-internal.pem -noout -ext subjectAltName
```

列出的位址裡沒有 VIP 時，推測是憑證在改 VIP 之前就產生了，改好 globals 後重新產生再部署。

TLS 指南明說這組 CA 是簡易設定，不適合正式部署。正式環境改用公司管理的私有 CA 或公開 CA 簽的憑證，重點在於簽發、私鑰保護、到期更換與發送 CA 憑證都有人負責。

現在 CA 有了，下圖列出哪些地方要能驗證它簽的憑證：

![左邊是 KollaTestCA 的 ca/root.crt，箭頭指向右邊三處：openstack CLI 所在電腦的 openrc OS_CACERT；服務容器的信任庫，由 kolla_copy_ca_into_containers 處理；Nova 的 [oslo_limit]，是 Day 27 手寫的設定，auth_url 與 cafile 要自己改，這一格以橘色標出](../assets/diagrams/os-s5d32-ca-trust.svg)

前兩處在步驟 3 已經設好，Kolla 部署時會處理。橘色那一格不一樣：Day 27 在 `/etc/kolla/config/nova/nova-api.conf` 和 `nova-conductor.conf` 手寫了 `[oslo_limit]`，Nova 每次檢查額度都用裡面的 `auth_url` 連 Keystone。Kolla 改 VIP 時只會更新它自己產生的設定，不會動你手寫的覆寫檔，所以那裡還是 `http://10.0.0.4:5000`。在兩個覆寫檔裡把這段改成新的入口，並指定信任庫：

```ini
[oslo_limit]
auth_url = https://10.0.0.250:5000/v3
cafile = /etc/ssl/certs/ca-certificates.crt
```

`cafile` 是 Nova 容器裡的路徑，也就是步驟 3 由 `kolla_copy_ca_into_containers` 裝進 CA 的信任庫。忘了改這段時，Keystone 認證會正常，Nova 卻在建 VM 時回 500，錯誤見[疑難排解](#nova-oslo-limit)。

設定都備妥後，照 Day 22 的順序對單機 inventory 跑全量 `prechecks`、`deploy`，再跑 `post-deploy` 重新產生 openrc。這次動到入口位址，影響所有服務，不要只帶 `--tags` 部署部分服務。prechecks 有錯就先修正再往下。

每個階段跑完，Ansible 最後會印出每台主機的統計（PLAY RECAP）。本課這台 `localhost` 的三次統計是：prechecks `ok=142  failed=0`；全量 deploy `ok=872  changed=342  failed=0`；post-deploy（重產 openrc）`ok=10   changed=6    failed=0`。`ok` 與 `changed` 的數字跟服務數量有關，你的會不一樣；要看的是三次都是 `failed=0`，也就是沒有失敗的任務。這說明 Ansible 跑完了，用戶端能不能用新入口，要到下一步檢查。

## 步驟 5：用新入口驗證，再盤點其他用戶端 {#5}

先看 `post-deploy` 重新產生的 `/etc/kolla/admin-openrc.sh`，認證位址已經換成 VIP 上的 HTTPS：

```text
export OS_AUTH_URL='https://10.0.0.250:5000'
```

同一個檔案裡還要有 `OS_CACERT` 這一行，它來自步驟 3 的 `kolla_admin_openrc_cacert`：

```text
export OS_CACERT='/etc/kolla/certificates/ca/root.crt'
```

用 `source` 載入這個 openrc，以 admin 身分查 identity 的 endpoint：

```bash
openstack endpoint list --service identity
```

結果整理成介面與 URL 兩欄：

```text
  public   https://10.0.0.250:5000
  internal https://10.0.0.250:5000
```

這條指令能回來，表示 CLI 用 HTTPS 連上 Keystone、驗過憑證、拿到了 token。看結果的兩行：public 與 internal 都是 `https`，主機都是 VIP `10.0.0.250`。若指令報 `certificate verify failed`，是 CLI 沒拿到 CA，見[疑難排解](#mine-6)。

物件儲存的 endpoint 來自步驟 2 的兩個 FQDN 設定，要另外查。指令沿用 [Day 15 步驟 4](sprint4-day15-object-storage-rgw.md)：

```bash
source /etc/kolla/admin-openrc.sh
openstack endpoint list --service object-store -f value -c Interface -c URL
```

逐項核對 internal 與 public 兩行：協定是不是 `https`，主機是不是 VIP `10.0.0.250`，埠與路徑是不是仍為 `7480/swift/v1`。主機還是 `10.0.0.4` 的話，回步驟 2 檢查兩個 FQDN。

認證通過之後，再確認入口改址沒有弄壞既有功能。回歸檢查涵蓋五項，結果如下：

- **容器**：總數 91，不健康的沒有。
- **endpoint 協定**：檢查還有沒有非 HTTPS 的 endpoint，只剩 Prometheus 的後端位址，下面另外說明。
- **核心讀取操作**：server、volume、network、image、container 的 list 全部正常。
- **網頁介面**：Skyline 的 `https://…:9999` 回 200；Horizon 的 HTTP 位址回 301，轉到 HTTPS。
- **Swift 往返**：上傳再下載，`hello-rgw.txt` 原樣取回。

前四項都是讀取，物件儲存是一次檔案往返；建 VM、建 volume 這類寫入動作要用你自己的工作流程再跑一次。

Prometheus 是例外。endpoint 目錄裡登記的是它的後端位址，沒有經過 HAProxy。照這個位址連的用戶端會直接連到後端、走明文，就算 HAProxy 上另外有它的 HTTPS 入口也一樣。要讓它加密，用戶端得改連 HTTPS 入口，或者另外處理這筆 endpoint。

還有一類用戶端不在上面的檢查裡：[Day 8](sprint3-day8-e2e-workload-cluster.md) 建的 Magnum workload cluster。有三個元件會自己呼叫 OpenStack API：workload cluster 裡的 CCM 與負責掛 volume 的 Cinder CSI，以及管理叢集裡的 CAPO（CCM 與 CAPO 在 Day 8 介紹過）。它們的設定存在叢集裡，不會隨 Kolla 重新部署而更新。還在用那個 cluster 的話，要盤點這三個元件的設定，以及 Magnum 代 cluster 呼叫 OpenStack 時用的 trustee 認證，改成新的 HTTPS 位址並讓它們信任 `KollaTestCA`，改完再測一次建 LB 與 PVC。這一章沒有重測這部分，遷移做法要依各元件的文件規劃；Day 22 的 Octavia provider 變更也影響同一批 cluster。

## 疑難排解

### CLI 無法驗證憑證簽發者 {#mine-6}

openrc 已經指向 HTTPS，執行 `openstack` 指令卻得到：

```text
SSLError: certificate verify failed: unable to get local issuer certificate
```

`unable to get local issuer certificate` 是說 CLI 找不到簽發這張憑證的 CA。`KollaTestCA` 不在系統內建的信任清單裡，openrc 只有 `OS_AUTH_URL` 而沒有 `OS_CACERT` 時就會這樣。照步驟 3 設定 `kolla_admin_openrc_cacert`，重跑 `post-deploy` 後重新 `source` openrc。在別台電腦執行時，確認 `OS_CACERT` 指的檔案在那台電腦上也存在。關掉憑證驗證雖然能讓指令通過，但等於不檢查連到的是誰，TLS 就只剩加密。

### Keystone 正常，Nova 建 VM 卻回 500 {#nova-oslo-limit}

CLI 認證與 `endpoint list` 都正常，建 VM 時 Nova 卻回 500，nova-api 的 log 提到舊的主機位址：

```text
HttpException: 500 ... Unexpected API Error
nova-api log: The identity service for 10.0.0.4:None exists but does not
              have any supported versions.
```

log 裡的 `10.0.0.4` 是線索：Nova 還在用舊位址找 Keystone。這來自 Day 27 手寫的 `[oslo_limit]`，Kolla 部署時不會更新它。照步驟 4 把 nova-api 與 nova-conductor 兩個覆寫檔改成 `https://10.0.0.250:5000/v3` 並加上 `cafile`；覆寫檔要經過 Kolla 部署才會寫進容器的設定，所以順序和步驟 4 一樣，先改檔再部署。其他手寫的覆寫檔若寫死了舊位址，也會在用到時以類似方式失敗，改入口前可以先在 `/etc/kolla/config` 底下搜尋 `10.0.0.4`。

## 想一想

- CLI 的 token 查詢成功，Nova 建 VM 卻回 500，log 裡出現 `10.0.0.4`。你會先打開哪個檔案？為什麼 Kolla 重新部署沒有修好它？
- 用戶端到 VIP 是 HTTPS，HAProxy 到 API 是 HTTP。如果有人能在實驗主機上側錄網卡，他看得到哪一段的內容？要保護後一段，要研究哪個設定？
- 同事拿到你給的 openrc，在他的電腦上得到 `unable to get local issuer certificate`。伺服器上的憑證明明沒問題，他還缺什麼？你可以給他哪個檔案，不能給哪個檔案？

## 小結

在 Kolla 裡打開 TLS 只要兩個開關，但它們假設前面有 HAProxy 在 VIP 上終結 TLS。單機環境沒有這一層，所以這章先替主機加上獨立的 VIP、讓 RGW 退回主機 IP、告訴 HAProxy 後端在哪，才打開 HAProxy 與 TLS。之後要處理的是信任：`KollaTestCA` 簽的憑證，只有拿到這個 CA 的用戶端驗證得過。Kolla 會處理服務容器與 openrc 的設定，手寫的覆寫檔、外部 CLI 的電腦、早期建的 cluster 則要自己改。HTTPS 上線後有用戶端連不上時，先看它連的是哪個位址，再看它有沒有這個 CA。

## 延伸閱讀

- [Kolla-Ansible 2025.1 TLS 指南](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html)：VIP 與 backend TLS、CA 信任、測試憑證與改用自己的憑證。
- [Kolla-Ansible 2025.1 外部 Ceph 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/storage/external-ceph-guide.html)：RGW 的 Keystone endpoint 與 HAProxy 負載平衡設定。
- [OpenStack 安全指南：Secure communication](https://docs.openstack.org/security-guide/secure-communication.html)：TLS 終結的位置與不同通訊區段的保護方式。

## 下一步

Keystone 現在有了 HTTPS 入口，用戶端也知道怎麼信任 `KollaTestCA`。[Day 33](sprint5-day33-keycloak-federation.md) 把公司的帳號系統 Keycloak 接到 Keystone，讓員工不必在 Keystone 另建一組密碼。Keycloak 也要走 HTTPS，它的憑證同樣用今天這個 CA 來簽。
