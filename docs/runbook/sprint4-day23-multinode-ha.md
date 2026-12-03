# Day 23：多節點 API 入口與資料庫故障演練

ctrl2 這台 controller 要停機換核心，使用者這段時間還是會建 VM、拿 token。Day 1 到 Day 22 的雲只有一台主機，它一停，整朵雲就跟著停；現在多放了一台 controller，使用者能不能不受影響？答案要拆成兩半來看：API 請求能不能自動改送到還活著的那台，以及資料庫在只剩一台時還肯不肯寫入。這一章用一套兩台 controller、兩台 compute 的 lab，把這兩半分開檢查。讀完後，你看得懂停掉一台 controller 時的探測紀錄、API 讀寫結果與資料庫狀態，也能分辨「計畫性停機時接手成功」和「突然斷線也撐得住」是兩件不同的事。

## 開始之前

這章練的是看懂多節點設定與故障演練的結果。四台 Azure VM、Internal Load Balancer、NSG（Azure 的網路防火牆規則）與 NAT Gateway（讓沒有公網 IP 的 VM 對外連線的閘道）的建立流程不在章內，前兩節以設定走讀的方式說明每項設定的用途；要自己重做，Azure 端請照 [Azure Load Balancer 文件](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-floating-ip)準備，Kolla 端照 [Kolla-Ansible 多節點部署](https://docs.openstack.org/kolla-ansible/2025.1/user/multinode.html)。

## 四台主機怎麼分工

單機時，Kolla inventory 的每個群組都指向同一台主機。多節點就是把群組拆到不同主機上：control 與 network 群組放在兩台 controller，compute 群組放在另外兩台。下圖由左到右是一個 API 請求走過的位置：

![客戶端的請求先到 Azure ILB 的 VIP 10.100.0.250，再送到 ctrl1 或 ctrl2 上的 HAProxy 與 API，VM 則跑在 comp1、comp2 的 nova-compute](../assets/diagrams/os-s4d23-topology.svg)

從圖上可以看到兩件事。第一，客戶端只認得一個位址 `10.100.0.250`，這種多台主機共用的服務位址叫 **VIP**（virtual IP）。請求到了 controller 後，由 **HAProxy** 依各服務後端的健康狀態轉給 Keystone、Nova 這些 API。單機時 VIP 就是本機 IP，HAProxy 也關著；現在兩台 controller 各跑一份 API，這兩樣才派上用場。

第二，ctrl1 和 ctrl2 各有一份 MariaDB。API 有兩份不難處理，誰收到請求誰回答就好；資料庫有兩份，就得決定寫入以誰為準。這個問題留到部署那一節，會在 log 裡直接看到。

## 設定走讀：在 Azure 上讓 VIP 收得到流量

Day 12 預告過，一般機房會用 keepalived 讓幾台主機互相選出一台掛上 VIP，再用 VRRP 與 GARP 廣播通知網段上的其他機器。Azure 虛擬網路由平台決定封包送到哪張網卡，也不轉送這類廣播，所以只在 guest 裡把 VIP 掛到網卡上，流量不會過來。

這個 lab 改用 Azure Internal Load Balancer（ILB，內部負載平衡器）提供固定的 VIP。下圖是 comp1 打 VIP 時，請求實際經過的路徑：

![comp1 對 10.100.0.250:5000 發出請求，先到 Azure ILB；ILB 以 HA ports 與 Floating IP 把請求送到 ctrl1 或 ctrl2，兩台都把 VIP 設在 loopback 上，再由 HAProxy 轉給 Keystone 等 API；兩台之間的 MariaDB 以 Galera 同步複寫](../assets/diagrams/os-s4d23-vip-path.svg)

照著圖由左往右看，ILB 上有三項設定，controller 上有一項：

- **HA ports**：一條負載平衡規則就涵蓋所有 TCP／UDP 連接埠，不必替 Keystone 的 5000、Nova 的 8774 這些 API 連接埠各建一條規則。詳見 [Azure HA ports 說明](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview)。
- **Floating IP**：ILB 轉送封包時不改寫目的位址，送到 controller 的封包目的地仍是 `10.100.0.250`。這是 Azure LB 規則的選項，和 Neutron 配給 VM 的 floating IP 沒有關係。
- **健康探測**：ILB 定期連 controller 的 TCP 1984，連不上的後端就不再收到新流量。controller 的防火牆與 NSG 要放行探測和服務流量。
- **loopback 上的 VIP**：封包目的地是 VIP，controller 得把 VIP 當成本機位址才會收下。loopback 是作業系統內建的虛擬網路介面，兩台 controller 都把 `10.100.0.250/32` 設在上面，guest 還要允許從實體網卡收進目的地在 loopback 的封包，並在本機防火牆放行服務連接埠。這項設定要在重開機後仍存在。詳見 [Azure Floating IP 的 guest 設定](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-floating-ip)。

圖底下那句之後驗證時會用到：controller 本機已有 VIP 的 loopback 位址，從它打 VIP 可能直接走本機、不經過 ILB。這是依 loopback 設定做的推論，所以驗證入口時改從 compute 發請求，避開這個不確定。

另外兩項前提：ILB 選路取代了 keepalived，所以 `globals.yml` 會關掉它；subnet 掛了 NAT Gateway，因為掛在 Internal LB 後端的 VM 需要明確的出站設計（見[疑難排解](#mine-1)）。

Kolla 會替 HAProxy 打開 `ip_nonlocal_bind`，讓它能綁定不屬於本機網卡的 VIP。這只解決 HAProxy 綁定的問題，ILB 規則與 guest 接收封包的設定仍要自己做好。

## 設定走讀：主機、inventory 與 globals.yml

以下名稱與 IP 是這套 lab 的例子。重做時要一致替換到 `/etc/hosts`、inventory、VIP 與後面的查詢指令：

| 主機 | 管理 IP | 角色 |
|---|---|---|
| oslab-ctrl1 | 10.100.0.11 | control、network、部署機 |
| oslab-ctrl2 | 10.100.0.12 | control、network |
| oslab-comp1 | 10.100.0.21 | compute |
| oslab-comp2 | 10.100.0.22 | compute |

每台主機開始部署前，要先完成下面兩項。第 1 項底下的四行是要加進每台 `/etc/hosts` 的內容；第 2 項沒有指令，照 Day 1 的做法建好 `dummy0` 當 Neutron 的外部介面：

```text
# 1. /etc/hosts——kolla 要求主機名稱互相解析
10.100.0.11 oslab-ctrl1
10.100.0.12 oslab-ctrl2
10.100.0.21 oslab-comp1
10.100.0.22 oslab-comp2
# 2. dummy0 網卡(Azure 單網卡的標準解,同 Day 1)
```

完成後，從部署機 ctrl1 確認對其他三台的 SSH、sudo、主機名稱解析都正常，各節點也能對外下載套件與映像。

inventory 以[官方 multinode 範本](https://raw.githubusercontent.com/openstack/kolla-ansible/unmaintained/2025.1/ansible/inventory/multinode)為底，把最上面幾個群組換成這四台主機：

!!! note "只保留關鍵片段"
    下面只列主機分配，省略了 `storage`、`deployment` 與 Glance 繼承關係的處理，不能直接當完整 inventory；這三項的改法見區塊下方。

```ini
[control]
oslab-ctrl1
oslab-ctrl2

[network]
oslab-ctrl1
oslab-ctrl2

[compute]
oslab-comp1
oslab-comp2

[monitoring]
oslab-ctrl1

[glance]
oslab-ctrl1
```

範本原有的主機要換掉，不是在後面追加。片段沒有列出的三個群組，改法如下：

!!! note "依官方文件整理，未實跑"
    依據：[Kolla-Ansible 多節點部署](https://docs.openstack.org/kolla-ansible/2025.1/user/multinode.html)與[官方 multinode 範本](https://raw.githubusercontent.com/openstack/kolla-ansible/unmaintained/2025.1/ansible/inventory/multinode)。

- `storage`：刪掉範本裡的 `storage01` 主機行，保留空的 `[storage]` 群組，其他群組對 `storage` 的 children 引用也保留。
- `deployment`：保留 `localhost` 與 `ansible_connection=local`。
- `glance`：移除 `[glance:children]` 底下的 `control`，再用 `[glance]` 指定 ctrl1；不移除的話會繼承兩台 controller。

其餘服務群組與 children 關係維持範本設定。Glance 只放在 ctrl1，是因為它用本機 file 後端存映像檔，兩台各跑一份 Glance API 也不會互相同步映像檔。代價是 Glance 在這套 lab 裡仍是單點，章末「想一想」會再回到這件事。

`globals.yml` 和單機版差在下面四行。VIP 從本機 IP 換成 ILB 的 frontend 位址，keepalived 關掉：

```yaml
kolla_internal_vip_address: "10.100.0.250"   # 單機時 = 本機 IP;現在是真 VIP
enable_keepalived: "no"                      # Azure ILB 接手(見上節)
network_interface: "eth0"
neutron_external_interface: "dummy0"
```

HAProxy 要保持啟用，不要沿用單機的 `enable_haproxy: "no"`。接著在部署機上照 Day 1 的順序，對這份 inventory 執行 `kolla-genpwd`、`bootstrap-servers`、`prechecks` 與 `deploy`，部署機的 Kolla 工具與依賴沿用 Day 1 的同一系列。

## 部署途中：兩台資料庫失聯會怎樣

兩台 controller 上的 MariaDB 用 **Galera** 組成叢集。Galera 是同步複寫：一筆寫入在提交時就複製到其他成員，所以兩份資料庫的內容保持一致。這套 lab 部署到一半，資料庫 log 出現了下面三行：

```text
WSREP: connection to peer … timed out, no messages seen in PT3S
WSREP: New COMPONENT: primary = no, memb_num = 1
WSREP: Received NON-PRIMARY.
```

由上往下讀：第一行是 3 秒內沒收到另一台的訊息，連線逾時；第二行說這台現在自成一組，成員數 `memb_num = 1`，而且 `primary = no`；第三行說它進入 `NON-PRIMARY`。

這就是 Day 14 講過的 quorum。Ceph MON 要過半數在線才能做決定，Galera 也一樣：還能互通、而且握有過半數的那群成員叫 **Primary component**，只有它能繼續讀寫。兩台等權重的成員突然斷線時，每一邊都只剩原本的一半，沒有一邊過半，所以兩邊都停下來。這是刻意的設計：如果兩邊各自繼續寫入，網路恢復時兩份資料就對不起來了。換成三台，斷掉一台後剩下的兩台仍是 2/3，通常仍能取得多數、維持 Primary（前提是這兩台彼此互通）。

若資料庫遷移（migration）因這類斷線被中斷，先查 Galera 狀態、migration 停在哪個版本、有沒有資料備份。刪掉 Nova 資料庫再重跑 deploy 只適用於確定可以丟棄的全新部署，既有的雲照資料庫恢復程序處理。整個 MariaDB 叢集都停下來時，Kolla 的 [Operating Kolla](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html) 文件列有 `kolla-ansible mariadb-recovery -i INVENTORY`，用來恢復完全停止的叢集。

這套 lab 修復後重跑 deploy，從 deploy 結尾的 PLAY RECAP 整理出的結果是 `PLAY RECAP: oslab-ctrl1 ok=354 … failed=0(其餘三台皆 failed=0)`。和 Day 1 一樣，看的是每台的 `failed=0`。

## 從 compute 驗證入口

前面提過，controller 本機有 VIP 的 loopback 位址，從它打 VIP 可能直接走本機。要確認 ILB 真的在轉送，請求得從沒有把 VIP 設在 loopback 的 compute 節點發出。SSH 到 comp1 執行。接下來三個區塊，指令後面的註解記的就是輸出：

```bash
# 在 comp1 上
curl -s -o /dev/null -w "keystone via VIP: HTTP %{http_code} (%{time_total}s)\n" \
  http://10.100.0.250:5000/
# keystone via VIP: HTTP 300 (0.003805s)   ← 300 是 keystone 的版本清單,正常回應
```

Keystone 根路徑回 HTTP 300，內容是它支援的 API 版本清單，表示請求經過 ILB、HAProxy，到了其中一台的 Keystone。它只驗證到 Keystone 的入口，Nova 和資料庫寫入要另外看。

接下來的 OpenStack 指令需要 admin 權限，先在你執行 OpenStack CLI 的機器上載入這朵多節點雲的管理員 openrc。它和單機那份不同，VIP 與密碼都換了；Kolla 產生 openrc 的方式見 Day 1。先看 Nova 各服務註冊在哪些主機：

```bash
openstack compute service list -f value -c Binary -c Host -c State | sort
# nova-compute   oslab-comp1  up
# nova-compute   oslab-comp2  up
# nova-conductor oslab-ctrl1  up
# nova-conductor oslab-ctrl2  up
# nova-scheduler oslab-ctrl1  up
# nova-scheduler oslab-ctrl2  up
```

三欄依序是服務、主機、狀態。可以看到 `nova-conductor` 與 `nova-scheduler` 在兩台 controller 上各有一份，`nova-compute` 則在兩台 compute 上。`up` 是服務心跳正常，還不等於 VM 排得進去，要真的開一台才知道。

建 VM 前，這朵雲裡要先有 `cirros` 映像、`m1.tiny` flavor 和 `day23-net` 網路。這是獨立的新環境，單機上的同名資源不會出現在這裡，照 Day 2 的流程重新建立。下面用 `--availability-zone nova:oslab-comp2` 指定 VM 落在 comp2，再查它實際所在的主機：

```bash
openstack server create ha-canary --flavor m1.tiny --image cirros \
  --network day23-net --availability-zone nova:oslab-comp2 --wait
openstack server show ha-canary -f value -c OS-EXT-SRV-ATTR:host   # oslab-comp2
```

回傳的 host 是 `oslab-comp2`，代表指定落點的要求有被排程器照做，`ha-canary` 也會在停機演練時用來確認既有 VM 不受影響。

## 停掉 ctrl2：入口與資料庫各看什麼

演練同時看兩件事：入口有沒有中斷，以及資料庫還能不能寫。先在 comp1 開一個終端，每秒打一次 VIP，把時間和回應碼寫進 log：

```bash
# comp1 上的秒級探測
while true; do
  echo "$(date -u +%H:%M:%S) $(curl -s -o /dev/null -m 2 -w %{http_code} http://10.100.0.250:5000/ || echo FAIL)"
  sleep 1
done > /tmp/vip-probe.log
# 然後:az vm deallocate -n oslab-ctrl2
```

`-m 2` 讓每次請求最多等 2 秒；curl 連不上時，`|| echo FAIL` 會在那一行補上 `FAIL`。迴圈會一直佔著這個終端，最後一行註解的 `az vm deallocate` 要另開一個終端，在你操作 Azure CLI 的機器上執行，從 Azure 管理端正常停止 ctrl2。照打時要補上 ctrl2 所在的資源群組 `--resource-group`，訂閱也要切到正確的那個。迴圈一直執行到觀察完成，再按 Ctrl+C 結束，`/tmp/vip-probe.log` 留著，最後統計中斷時間會用到。

測試期間，用同一份 admin openrc 分別檢查拿 token、讀資料與寫資料：

!!! note "只保留關鍵片段"
    `openstack flavor create …` 省略了 flavor 名稱與規格參數，不能直接執行，完整寫法見 [openstack flavor create](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/flavor.html)；緊接著的 Galera 狀態也只節錄兩個變數。

```bash
openstack token issue        # 通——Keystone 由 ctrl1 接手
openstack server list        # 通——ha-canary 照常 ACTIVE
openstack flavor create …    # 通——資料庫「寫入」也正常
```

三行查的東西不一樣。`token issue` 確認 Keystone 由 ctrl1 接手；`server list` 是讀取，`ha-canary` 照常是 ACTIVE；`flavor create` 會在資料庫新增一筆紀錄，它成功才表示資料庫還接受寫入。只看 API 根路徑回 300，三件事一件都確認不了。

該次 Galera 狀態節錄如下：

```text
wsrep_cluster_size    1
wsrep_cluster_status  Primary   ← 一台也能是 Primary?
```

`wsrep_cluster_size` 是目前這一組有幾個成員，`wsrep_cluster_status` 是這一組是不是 Primary component。叢集只剩一台，卻仍是 Primary，跟部署途中那次 `NON-PRIMARY` 剛好相反。

要自己查這兩個值，可以進 mariadb 容器查詢 `wsrep_` 開頭的狀態變數。連線方式同 Day 19：在有 `/etc/kolla/passwords.yml`、又跑著 mariadb 容器的 controller 上執行，root 密碼在 `database_password` 欄位，查到的是那一台自己的狀態：

!!! note "依官方文件整理，未實跑"
    SQL 來源：[MariaDB Galera 監控](https://mariadb.com/docs/galera-cluster/high-availability/monitoring-mariadb-galera-cluster)；進容器的方式同 [Day 19 第五站](sprint4-day19-api-request-lifecycle.md)。

```bash
PW=$(sudo grep '^database_password' /etc/kolla/passwords.yml | awk '{print $2}')
sudo docker exec mariadb mysql -uroot -p"$PW" -e "SHOW GLOBAL STATUS LIKE 'wsrep_%';"
```

輸出很長，先找 `wsrep_cluster_size`、`wsrep_cluster_status` 和 `wsrep_local_state_comment` 三行。依 MariaDB 文件，`wsrep_cluster_status` 健康時是 `Primary`；`wsrep_local_state_comment` 為 `Synced` 表示這台是同步完成、正常運作的成員。

為什麼一台也能是 Primary？差別在離開的方式。下圖左右兩邊都從兩個成員開始：

![兩節點 Galera：左邊正常離場，協調移除成員後剩 1/1，可能維持 Primary；右邊突然分割，各側只剩原成員的 1/2，無法取得多數](../assets/diagrams/os-s4d23-quorum.svg)

這次觀察到的是 `wsrep_cluster_size 1` 加上 `Primary`。依 Galera 的成員機制推論，左邊可以解釋這個結果：正常離場時，離開的成員可以先和叢集協調移除，成員集合從兩台變成一台，留下的那台以 1/1 過半，可能因此維持 Primary。右邊是部署途中那次：對方突然沒有回應，成員集合沒有更新，留下的那台只握有原本兩票中的一票，沒有過半，停下來。

所以這次演練說明的是：計畫性停機時，入口與資料庫都有人接手。網路突然分割時，兩台的配置會像右邊那樣停止寫入；要撐過這種故障，Galera 需要三個以上的投票成員，而且不要放在會因同一次故障一起停掉的位置。

最後看入口中斷了多久。從 `/tmp/vip-probe.log` 整理出的統計是「128 次探測,6 次失敗——07:54:45 到 07:54:50」。log 每行是一次探測的時間與回應碼，curl 連不上時 `|| echo FAIL` 會在該行補上 `FAIL`。這個長度取決於 ILB 的探測間隔與失敗門檻、curl 的 2 秒逾時，以及既有連線怎麼處理；換成會自動重試的客戶端，使用者感受到的中斷可能更短或更長，要拿自己的客戶端量。

重新啟動 ctrl2 後，仍要確認 Galera 成員重新同步、各服務健康，再結束維護。可以用上面的查詢對照 MariaDB 文件判讀：`wsrep_cluster_size` 是目前這組的成員數，文件說它應該等於你預期的叢集節點數；`wsrep_local_state_comment` 為 `Synced` 表示該成員已同步、正常運作。兩台各查一次，才知道回來的 ctrl2 是否也同步了。

## 疑難排解

### 內部 LB 後端無法下載套件或映像 {#mine-1}

掛在 Internal LB 後端、又沒有公網 IP 的 VM，不會自動得到對外連線。先確認 subnet 有 NAT Gateway 或其他明確的出站設計，再看路由與 NSG，最後才查 DNS。VM 有私網 IP，不表示它連得到外面。

### 多台節點在拉取映像時出現 DNS 逾時 {#mine-2}

先找最早失敗的節點，記下它解析不到的網域，再比較其他節點解析同一個網域的結果。接著確認失敗節點連得到設定的上游 DNS；連不到就先查路由與防火牆。

上游連得到的話，再看 `/etc/resolv.conf` 指向哪裡。如果它指向 systemd-resolved 的 stub（一個在本機 `127.0.0.53` 代收 DNS 查詢、再轉給上游的服務），查詢會先經過這一段。確認問題出在 stub 這一段後，才把 `/etc/resolv.conf` 改指到 systemd-resolved 維護的上游清單，讓程式直接查上游 DNS：

```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

依 [systemd-resolved 文件](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)，`/run/systemd/resolve/resolv.conf` 列出的是實際的上游 DNS 伺服器，程式照它查詢時會繞過 systemd-resolved；官方建議的仍是指向 stub 的做法，所以只在確認 stub 是問題所在時才這樣改。

### Galera 失聯後進入 NON-PRIMARY {#mine-3}

兩節點等權重的配置突然失去一側時，留下的那台拿不到過半數，log 會出現 `Received NON-PRIMARY.`。先恢復兩台之間的通訊；整個叢集都停下時，可以參考前面提到的 `mariadb-recovery`。如果有 migration 被中斷，處理方式見前面「部署途中」那一節：既有資料庫不要直接刪。正式架構要規劃足夠的投票成員，並把它們分散到不會一起故障的位置。

## 想一想

1. 在 ctrl1 上 `curl http://10.100.0.250:5000/` 回 300，為什麼仍無法確認 Azure ILB 有在轉送流量？
2. 正常停止 ctrl2 後還能建立 flavor，為什麼同一套兩節點配置，遇到兩台之間網路斷線時會停止寫入？
3. Glance 只在 ctrl1 用 file 後端。如果停機維護的是 ctrl1，兩份 Nova API 能補上這個缺口嗎？

## 小結

第二台 controller 帶來的是兩個不同的問題。入口靠 ILB 的健康探測與每台 controller 上的 HAProxy，從 comp1 的探測可以看到它多久接手；資料庫靠 Galera 的過半數規則，從 `wsrep_cluster_status` 可以看到它還能不能寫。這套 lab 在正常停止 ctrl2 時兩邊都接手了，部署途中的斷線則讓兩節點的 Galera 停下來。判斷一套配置能撐過什麼故障，要分開看入口、資料庫和像 Glance 這樣仍只有一份的服務，再對照故障是計畫性的還是突然的。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [Kolla-Ansible 2025.1 多節點部署](https://docs.openstack.org/kolla-ansible/2025.1/user/multinode.html)：確認 inventory 與角色配置。
- [Kolla-Ansible HAProxy 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/high-availability/haproxy-guide.html)：查看 HAProxy 與 keepalived 設定。
- [Azure Load Balancer Floating IP](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-floating-ip)：對照 guest loopback 與平台轉送需求。
- [Galera quorum 與加權投票](https://mariadb.com/docs/galera-cluster/galera-architecture/quorum-control-with-weighted-votes/)：理解 Primary component 的多數判斷。
- [MariaDB Galera 監控](https://mariadb.com/docs/galera-cluster/high-availability/monitoring-mariadb-galera-cluster)：各個 `wsrep_` 狀態變數的意義與健康值。

## 下一步

兩台 controller 解決的是停機時有沒有人接手；容量不夠時又該怎麼辦？[Day 24](sprint4-day24-scale-out.md) 沿用這份多節點環境，加入新的 compute，並把 VM 遷移到容量足夠的主機上。
