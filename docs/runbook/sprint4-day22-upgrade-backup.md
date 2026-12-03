# Day 22：更新服務映像，演練資料庫還原

上游已經替 OpenStack 2025.1 發布修補，映像名稱後面的 `2025.1-ubuntu-noble` 卻一個字都沒變。你的主機上，Nova、Neutron、MariaDB 這些容器還跑著先前下載的映像。要讓它們用上修補，得讓 Kolla 依新映像重新建立容器。

動手之前，先想一個比較不舒服的問題：如果更新途中資料庫出了事，或有人誤刪了一個 project，你能不能把控制平面資料庫拿回來？這個資料庫記著每個 project、使用者、VM、網路。Day 18 的 Trove 能替使用者開代管資料庫，但那些資料庫跑在這朵雲的 VM 裡；這朵雲自己的 MariaDB，是它能開出 VM 的前提，只能在雲外面照顧。

這一章做兩件事：先完成 2025.1 系列內的映像更新，用 image ID 確認容器真的換了；再用 Kolla 內建的 Mariabackup 建備份、實際還原一次，用備份前後各建立的一個 project 判斷資料庫回到了哪個時間點。Day 21 收集的指標與 log，可以協助比較更新前後的狀態。讀完後，你能判斷一次更新是不是只做了一半，也能說出一份資料庫備份救得回什麼、救不回什麼。

## 開始之前

除了步驟 1 的 `az` 指令在你自己的電腦上執行（跟 Day 0 開關 VM 的地方相同），這一章的指令都在跑 Kolla 的那台單機 VM 上執行，SSH 登入後：

- `kolla-ansible` 指令要先 `source ~/kolla-venv/bin/activate`，並在放著 `all-in-one` 的家目錄執行，因為下面的 `-i all-in-one` 用的是相對路徑。
- `openstack` 指令用管理員身分，先 `source /etc/kolla/admin-openrc.sh`（Day 1 產生的檔案）。
- `docker` 指令前面都帶 `sudo`。

更新與還原都會重新啟動服務，API 會有一段時間無法使用。開始前先跟用這朵雲的人約好維護時段，並停下會改動資源的自動化工作。

## 先決定更新範圍

OpenStack 每半年出一個系列，例如 2025.1、2025.2。在同一個系列裡套用上游修補，叫**系列內更新**；從 2025.1 換到 2025.2，叫**跨系列升級**。依 [Operating Kolla](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html) 的說法，系列內通常更新 kolla-ansible 工具、拉取映像，再跑一次 `kolla-ansible deploy` 就夠了；跨系列升級改用 `kolla-ansible upgrade`，會處理資料庫遷移等工作，要照目標版本的升級文件走。兩種都要先讀 release notes，同一個系列裡也可能有需要注意的設定變化。這一章只做系列內更新。

系列內更新的關鍵是分清楚兩種識別方式。**image tag** 是映像名稱冒號後面的標籤，例如 `2025.1-ubuntu-noble`，上游重建映像後，同一個 tag 會指向新的內容。**image ID** 是本機每份映像的雜湊值，內容不同，ID 就不同。所以要知道容器跑的是哪一版，要看 image ID，看 tag 看不出來。

更新分兩段指令：`kolla-ansible pull` 只把新映像下載到本機，`kolla-ansible deploy` 才依映像與設定的差異，重新建立需要更新的容器。下圖用本章 MariaDB 的兩個 image ID，畫出三個時間點本機有哪些映像、容器用的是哪一份：

![pull 之前 mariadb 容器用 03fdc2d535fd；pull 之後本機多了 d3fbe3d26d58，容器仍用舊的；deploy 之後容器改用 d3fbe3d26d58](../assets/diagrams/os-s4d22-pull-deploy.svg)

照著圖由左到右看，中間那一格是最容易誤判的狀態：新映像已經在本機，執行中的容器卻還是舊的。分成兩段的好處是下載可以先做，花多少時間都不影響服務；真正會中斷 API 的只有 `deploy` 那一段，維護時段只需要涵蓋它。

## 步驟 1：保存設定與可還原的狀態

先把整個 `/etc/kolla` 目錄與家目錄的 `all-in-one` 複製一份到這台 VM 以外的地方。`/etc/kolla` 裡有 `globals.yml`、各服務密碼的 `passwords.yml`，以及 Day 4 產生的 Octavia 憑證；這些檔案都不在後面的 MariaDB 備份裡，更新出問題時要靠它們回到原本的設定。

同時記下目前的服務狀態，步驟 4 要拿來比。

如果你用的是本課的單機 Azure lab，還可以替整台 VM 的磁碟建立快照。這一章的資料庫備份要到步驟 5 才建立，所以在 `deploy` 之前，能讓整台機器倒回更新前的只有這組快照。做法是先停止 VM，讓所有磁碟都停止寫入，再分別對 OS、資料與 Ceph 三顆磁碟建立快照。VM 還在執行時對多顆磁碟各拍一張，拍下的是不同時刻的內容，資料庫與 Ceph 不一定能從中正常啟動。

停止 VM 用 `az vm deallocate`，跟 Day 0 設定的自動關機做的是同一件事；`<資源群組>` 與 VM 名稱 `openstack-lab` 沿用 Day 0 的值：

!!! note "依官方文件整理，未實跑"
    來源：[Azure CLI `az vm deallocate`](https://learn.microsoft.com/en-us/cli/azure/vm#az-vm-deallocate)

```bash
az vm deallocate -g <資源群組> -n openstack-lab
```

資源群組與磁碟名稱在 Azure 入口網站這台 VM 的「磁碟」頁可以找到。下面是 OS 磁碟的指令；資料與 Ceph 磁碟換掉 `--source` 的磁碟名，快照名稱也各取一個不同的名字，再各跑一次：

```bash
az snapshot create -g <資源群組> -n pre-day22-os-$(date +%Y%m%d) \
  --source <OS磁碟名> --incremental true
# VM 停止寫入後，對所有相關磁碟保留同一停機區間的快照
```

三顆磁碟的快照都完成之前，不要啟動 VM。全部完成後，用 Day 0 的 `az vm start` 開機，SSH 登入確認服務健康，才進入下一步。

磁碟快照用來整台倒回，還原的粒度很粗：倒回去，這段時間所有的變更都沒了。只想把控制平面資料庫拿回某個時間點，要靠步驟 5 的資料庫備份。

## 步驟 2：確認工具版本，下載新映像

先記下更新前的工具狀態：目前裝的 kolla-ansible 版本，以及這次要升到的上游 `stable/2025.1` 分支位置。第一行後面的註解是這台 lab 記下的版本號：

```bash
pip show kolla-ansible | grep Version    # 20.4.1.dev17
git ls-remote https://opendev.org/openstack/kolla-ansible refs/heads/stable/2025.1
```

`pip show` 回的是套件版本號，`git ls-remote` 回的是分支最新 commit 的雜湊，兩者格式不同，沒辦法互相比對出「要不要升」。這兩個值是留給事後查的紀錄：哪天想知道這次更新前用的是哪一版、升到了上游哪個位置，就看它們。要不要升工具，照官方的工具版本原則判斷就好：更新前，在同一個虛擬環境裡把 kolla-ansible 升到目標系列最新的版本，再更新它需要的 Ansible collection。

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 2025.1 Operating Kolla：Tools versioning 與 Upgrade procedure](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html#tools-versioning)

```bash
pip3 install --upgrade git+https://opendev.org/openstack/kolla-ansible@stable/2025.1
kolla-ansible install-deps
```

接著下載服務映像。這一步不會動到執行中的容器：

```bash
kolla-ansible pull -i all-in-one
```

```text
PLAY RECAP: ok=62  changed=28  failed=0
```

`failed=0` 表示下載工作都成功。`changed` 是 Ansible 回報有變更的工作數，跟「下載了幾個新映像」不是同一件事，不能拿來數映像。

要確認新映像真的到了、容器還沒換，拿 MariaDB 當例子比對兩個 ID：第一行列出本機 `mariadb-server` 映像的 ID，第二行查執行中的 `mariadb` 容器用的是哪一份映像。註解是這台 lab 記下的值。

`docker images` 顯示的 image ID 是 12 碼；`docker inspect` 回的是 `sha256:` 加上完整雜湊。要取出同樣的 12 碼，`cut` 的範圍是 `-c8-19`（第 8 到第 19 個字元）；下面第二行寫的 `-c8-20` 會多帶一碼，比對時看前 12 碼：

```bash
sudo docker images --format "{{.Repository}}:{{.Tag}} {{.ID}} {{.CreatedSince}}" | grep mariadb-server
# quay.io/openstack.kolla/mariadb-server:2025.1-ubuntu-noble d3fbe3d26d58 2 hours ago
sudo docker inspect mariadb --format "{{.Image}}" | cut -c8-20
# 03fdc2d535fd   ← 跑著的容器還在舊 image
```

對照兩行註解：第一行的映像是 `2 hours ago` 建立的，tag 仍是 `2025.1-ubuntu-noble`，ID 是 `d3fbe3d26d58`；執行中的容器卻是 `03fdc2d535fd`。這就是上一節圖中間那一格：新映像到了，容器還沒換。只做到 `pull`，更新只完成一半。

## 步驟 3：跑完整 prechecks，先處理 Octavia 相容性 {#3-prechecks-octavia}

前面幾章加新服務時，常用 `--tags` 只部署那個服務，prechecks 也只檢查那個 tag 的設定。其他服務的設定有問題，只要沒被檢查到就會一直留著。這次 `deploy` 不帶 `--tags`，所有服務都會重新套用，所以 prechecks 也要不帶 `--tags`，把所有已啟用的服務檢查一遍：

```bash
kolla-ansible prechecks -i all-in-one
```

如果你照 Day 4 用 Amphora，並在 `globals.yml` 設了 `octavia_network_type: "tenant"`，這裡會被擋下來。Day 4 [延伸說明](sprint3-day4-octavia.md#tenant-ovn-prechecks)列過這段訊息：tenant 型的 Amphora 管理網路只支援 openvswitch，不支援本課使用的 OVN。之前一直用 `--tags` 部署，所以這個組合沒有被檢查到。

這時要先決定還需不需要 Amphora，不要只為了讓檢查通過就改設定。本章選擇只保留 OVN provider：Day 4 示範過，它不另外開 amphora VM，負載平衡規則直接寫進 OVN。在 `/etc/kolla/globals.yml` 加上這兩行：

```yaml
octavia_provider_drivers: "ovn:OVN provider"
octavia_provider_agents: "ovn"
```

這兩個變數的寫法出自 [Kolla 2025.1 Octavia 文件的 OVN provider 一節](https://docs.openstack.org/kolla-ansible/2025.1/reference/networking/octavia.html#ovn-provider)，文件也指明寫在 `globals.yml`。

改完之後，Octavia 只剩 `ovn` 一種 provider，建立負載平衡器時不能再指定 `--provider amphora`。Day 8 的 CAPI 叢集、Day 16 的 LoadBalancer 都用過 `amphora`，做完這一章就不能原樣照做。

加這兩行之前，先找出還在用 Amphora 的 LB。`loadbalancer list` 可以用 `--provider` 只列出某一種 provider 的 LB；不再需要的，用 `--cascade` 連同 listener、pool、member 一起刪掉（Day 8 清理時用過）：

!!! note "依官方文件整理，未實跑"
    來源：[python-octaviaclient CLI 參考：loadbalancer list 與 loadbalancer delete](https://docs.openstack.org/python-octaviaclient/latest/cli/index.html)

```bash
openstack loadbalancer list --provider amphora
openstack loadbalancer delete --cascade <LB 名稱>
```

還有 Amphora LB 要繼續用，就不要走這條路：改照 [Kolla 2025.1 Octavia 文件](https://docs.openstack.org/kolla-ansible/2025.1/reference/networking/octavia.html)把管理網路換成控制節點連得到的形式，例如 VLAN provider network，本課沒有示範這條路線。

同一個檔案裡，也確認 Day 15 加的 `ceph_rgw_swift_compatibility: "false"` 還在。完整部署會重新套用 RGW 的 endpoint 設定，少了這行，Swift endpoint 會從 `/swift/v1` 變成和 RGW 不相符的 `/v1`。

設定改好後重跑同一條 prechecks。下面是通過時 `PLAY RECAP` 那一行：

```text
PLAY RECAP: ok=93  changed=0  failed=0
```

`failed=0` 才往下走。`changed=0` 也符合預期：prechecks 只檢查，不改任何東西。

## 步驟 4：套用新映像，檢查容器

確認維護時段已經開始，再執行 `deploy`。這一步會依新映像重新建立容器，API 會短暫中斷：

```bash
kolla-ansible deploy -i all-in-one
```

```text
PLAY RECAP: ok=628  changed=175  failed=0
```

部署完成後做三項檢查：有沒有容器處於 `unhealthy`、MariaDB 容器的 image ID 換了沒有、服務目錄的筆數有沒有變。第二行取 12 碼一樣用 `-c8-19`。每行後面的註解是這台 lab 記下的觀察：

```bash
sudo docker ps --format "{{.Names}} {{.Status}}" | grep -i unhealthy   # (空)
sudo docker inspect mariadb --format "{{.Image}}" | cut -c8-20         # d3fbe3d26d58 ← 換上新映像了
openstack service list | wc -l                                        # 服務數不變
```

`grep` 沒有輸出，表示沒有容器回報 `unhealthy`。MariaDB 容器現在是 `d3fbe3d26d58`，跟步驟 2 下載的新映像相同，這個容器換好了；其他容器要用同樣的方式逐一比對，才知道各自換了沒有。第三行的註解記下服務數不變，只說明登記的服務數量跟更新前一樣。

這三項只看得出容器起來了。接著實際用一次你在乎的功能，例如建立一台 VM、查一個 Swift 物件；Day 21 收集的指標與 log 也可以協助比較更新前後的狀態。

## 步驟 5：建立資料庫備份與時間點標記

**Mariabackup** 是 MariaDB 的實體備份工具，直接複製資料檔，資料庫不必停止服務。Kolla 把它包成 `kolla-ansible mariadb-backup`，備份檔存在主機上的 Docker volume `mariadb_backup`。

先看清楚這份備份帶走了什麼。下圖左邊是 MariaDB 備份的內容，右邊是它沒有涵蓋、要另外處理的東西：

![MariaDB 備份包含 project、使用者，以及 VM、網路、volume 的資料列；/etc/kolla 設定、VM 磁碟與 Ceph 物件不在備份裡，備份 volume 和資料庫在同一台主機](../assets/diagrams/os-s4d22-backup-scope.svg)

照著右邊三格看：設定檔靠步驟 1 自己保存；VM 磁碟與 Ceph 物件的實際內容不在資料庫裡，資料庫只記著「有這顆 volume」；備份 volume 跟資料庫放在同一台主機，主機壞了就一起不見，要防主機故障，得再把這個 volume 的內容複製到別的地方。

在 `/etc/kolla/globals.yml` 加入這行，啟用備份功能：

```yaml
enable_mariabackup: "yes"
```

`reconfigure` 讓 Kolla 替 MariaDB 建立備份需要的帳號與權限，接著跑一次全量備份。[Kolla 2025.1 的備份文件](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)寫的是底線的 `mariadb_backup`；本章下面用的是連字號的 `mariadb-backup`，照下面的寫法打即可：

```bash
kolla-ansible reconfigure -i all-in-one -t mariadb
kolla-ansible mariadb-backup -i all-in-one
```

確認備份檔存在：

```bash
sudo ls -lh /var/lib/docker/volumes/mariadb_backup/_data/full-*/
# mysqlbackup-13-07-2026-1783920508.qp.xbc.xbs.gz   4.1M
```

這台 lab 列出的是一個 `.qp.xbc.xbs.gz` 檔，大小 4.1M，之後還原用的就是這種檔案。

只確認檔案存在，還不知道它能不能還原、會還原到哪個時間點。所以接著在另一次備份的前後各建立一個 project，當作時間點標記：

```bash
openstack project create day22-before-backup   # 備份前建 → 還原後應該「在」
kolla-ansible mariadb-backup -i all-in-one
openstack project create day22-after-backup    # 備份後建 → 還原後應該「消失」
```

這時手上有兩份備份。下圖把步驟 5 依時間順序排開，標出還原時要選的那一份：

![時間軸上依序是第一份備份、建立 day22-before-backup、第二份備份、建立 day22-after-backup；還原第二份備份後，before 還在、after 不見](../assets/diagrams/os-s4d22-canary.svg)

從圖上可以看到，只有第二份備份落在兩個 project 之間。還原它之後，before 應該還在、after 應該不見；兩個都在，表示資料庫根本沒換掉；兩個都不見，表示還原到了第一份備份。選錯檔案，就判斷不出還原是否成功。

這套做法適合可以丟棄的 lab。還原會讓資料庫回到建立備份那一刻的內容，備份之後新建的 VM、volume 在資料庫裡沒有紀錄，實體卻還在主機和 Ceph 上。正式環境的雲隨時有人在改資源，不能照這個流程直接還原。

## 步驟 6：準備備份，再停機還原

還原分兩個動作。**prepare** 把備份期間資料庫持續寫入的交易紀錄套用進備份，讓這份實體備份成為一致、可以直接使用的資料檔。**copy-back** 再把這些檔案放回 MariaDB 的資料目錄。下圖畫出四個步驟，以及 MariaDB 停止服務的區間：

![先解包並 prepare，資料庫照常服務；停止 MariaDB 後清空資料目錄、copy-back 並 chown，最後啟動並查 project](../assets/diagrams/os-s4d22-restore.svg)

照著編號看：第 1 步在資料庫照常服務時就能做，失敗了也沒有損失；從第 2 步開始，依賴資料庫的 API 都無法使用，直到第 4 步 MariaDB 重新健康為止。第 3 步會刪掉現有資料，所以第 1 步一定要先成功。

### 第 1 步：解包與 prepare

下面的指令裡有兩個 `<日期>`，要換成兩個不同格式的字串：`full-<日期>` 整段換成備份所在的目錄名，`mysqlbackup-<日期>` 整段換成那個目錄裡的檔名。以步驟 5 那筆 `ls` 結果為例，檔名部分要填的是 `mysqlbackup-13-07-2026-1783920508`。

兩份備份可能在同一個 `full-` 目錄，也可能各在一個，以實際列出的為準。重跑一次步驟 5 的 `sudo ls -lh .../full-*/`：`ls` 一次列出多個目錄時，會在每組檔案上方印出該目錄的路徑，目錄名就從那一行取；同一個目錄裡有兩個檔，就依 `-l` 列出的修改時間，挑建立 `day22-before-backup` 之後產生的那一份。

這個臨時容器用跟 MariaDB 相同的映像，`--volumes-from mariadb` 讓它看得到 MariaDB 的資料目錄，`--volume mariadb_backup:/backup` 掛上備份 volume：

```bash
sudo docker run --rm --volumes-from mariadb --volume mariadb_backup:/backup \
  quay.io/openstack.kolla/mariadb-server:2025.1-ubuntu-noble bash -c '
  cd /backup && rm -rf restore && mkdir -p restore/full
  gunzip -k full-<日期>/mysqlbackup-<日期>.qp.xbc.xbs.gz
  mbstream -x -C restore/full/ < full-<日期>/mysqlbackup-<日期>.qp.xbc.xbs
  mariabackup --prepare --target-dir /backup/restore/full'
# [00] completed OK!
```

容器裡依序做三件事：`gunzip` 解壓縮，`mbstream` 把串流格式展開成資料檔，`mariabackup --prepare` 套用交易紀錄。最後一行看到 `completed OK!`，才進入第 2 步。

### 第 2 步：停止 MariaDB

從這裡開始，依賴資料庫的控制平面 API 都會失效：

```bash
kolla-ansible stop -i all-in-one -t mariadb --yes-i-really-really-mean-it
```

### 第 3 步：清空資料目錄，放回備份

這一步會刪除 MariaDB 目前的所有資料，只在已經選定備份、prepare 成功之後執行。臨時容器先清空 `/var/lib/mysql`，用 copy-back 放回備份，最後把檔案擁有者改成 `mysql`，讓 MariaDB 的 `mysql` 使用者能存取這些檔案。[官方還原步驟](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)沒有 `chown` 這一行；推測是臨時容器以 root 寫入檔案，擁有者會跟 MariaDB 執行的使用者不同，照下面的寫法保留這一行：

```bash
sudo docker run --rm --volumes-from mariadb --volume mariadb_backup:/backup \
  quay.io/openstack.kolla/mariadb-server:2025.1-ubuntu-noble bash -c '
  rm -rf /var/lib/mysql/* /var/lib/mysql/.[!.]*
  mariabackup --copy-back --target-dir /backup/restore/full
  chown -R mysql:mysql /var/lib/mysql'
```

### 第 4 步：啟動並檢查時間點

下面第一行啟動 MariaDB，等健康檢查通過再查 project。[官方還原步驟](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)在啟動後用 `docker logs mariadb` 檢查啟動情形。查詢用管理員 openrc：

```bash
sudo docker start mariadb
openstack project list | grep day22
# day22-before-backup   ← 在(正確)
#                       ← day22-after-backup 消失了(正確)
```

結果只剩 `day22-before-backup`，`day22-after-backup` 不見了，跟步驟 5 那張圖的預期一致，資料庫回到了第二份備份的時間點。

接著檢查各服務能不能正常建立與查詢資源。兩個標記 project 只能告訴你資料庫回到了哪個時間點；這段時間有沒有其他資源在資料庫和實體之間對不上，要逐一查看受影響的 VM 與 volume。

## 疑難排解

### 完整 prechecks 回報 tenant 型 Octavia 不支援 OVN {#mine-1}

訊息是 `Neutron plugin agent ovn is not supported when octavia_network_type is tenant, only openvswitch is supported currently`。這組設定之前能用，是因為只用 `--tags` 部署別的服務時，Octavia 的檢查沒有跑到；一跑完整 prechecks 就會出現。

處理方式見[步驟 3](#3-prechecks-octavia)：不再需要 Amphora 就只保留 OVN provider，還需要就改走官方文件的管理網路做法。

## 想一想

1. 你跑完 `pull`，`docker images` 裡出現了一份 2 小時前建立的映像，但執行中的容器 image ID 跟昨天一樣。更新還缺哪個步驟？做完後要比對哪兩個值？
2. 還原後 `day22-before-backup` 和 `day22-after-backup` 都還在。你會先懷疑哪一步做錯？要重新核對哪份備份的時間？
3. 備份之後，有人又建立了一顆 volume 並寫入資料。你還原了資料庫，這顆 volume 在資料庫裡和在 Ceph 上各會是什麼狀態？

## 小結

一次更新牽涉三個版本：kolla-ansible 工具、本機的映像、執行中容器實際用的映像。`pull` 只改變第二個，`deploy` 才改變第三個，所以判斷更新完成要比對容器的 image ID，不能看 tag。還原也要分清楚範圍：Mariabackup 帶回的是控制平面資料庫的紀錄，設定檔、VM 磁碟與 Ceph 物件要靠別的方式保存。在備份前後各建一個 project，還原後看哪一個留下，就能直接判斷資料庫回到了哪個時間點。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [Kolla-Ansible 2025.1 Operating Kolla](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html)：對照系列內更新、跨系列升級與工具版本原則。
- [Kolla-Ansible 2025.1 MariaDB 備份與還原](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)：增量備份，以及多節點 Galera 的還原做法。
- [Mariabackup 總覽](https://mariadb.com/kb/en/mariabackup-overview/)：prepare 在做什麼，為什麼實體備份可以不停機。
- [OpenStack 版本時間表](https://releases.openstack.org/)：規劃跨系列升級前，先確認各系列的維護狀態與可以直接跳級升級的 SLURP 版本。

## 下一步

這一章的更新與還原都在單機上做，MariaDB 停下來，整朵雲的 API 就跟著停。[Day 23](sprint4-day23-multinode-ha.md) 改用另外建置的多節點環境，看兩台 controller 共同提供 API 時，關掉其中一台會發生什麼事，以及資料庫叢集在什麼情況下還能繼續寫入。
