# Day 31：用 Masakari 恢復失敗的 VM

半夜 comp1 突然連不上，上面幾台 VM 也沒有回應。同事的第一個反應是「在別台 compute 把它們開起來」。動手之前，有兩個問題要先回答：comp1 真的停了嗎？還是只是網路斷了、VM 其實還在跑？VM 的磁碟放在哪裡，換一台主機開機後，原本的資料還在不在？

Day 24 的 live migration 幫不上這個忙，它要求來源主機正常運作，才能把執行中的 VM 搬走。主機已經失聯時，要靠另一套流程。本章回到 Day 23–24 的多節點環境，用 **Masakari** 練兩種故障的恢復：VM 行程異常結束，以及整台 compute 停止。讀完之後，看到一台 compute 失聯時，你能判斷該原機重啟還是移到別台重建，送出恢復通知前要先確認哪兩件事，以及 VM 回到 ACTIVE 之後還要自己檢查什麼。

## 兩種故障，兩種恢復方式

Masakari 是 OpenStack 的 VM 高可用服務。它接收「某台 VM 或某台主機出事了」的通知，再呼叫 Nova 執行恢復動作。沒有它的時候，這些事要操作者一台一台手動處理。Masakari 的 API 負責收通知，engine 負責安排後續動作；偵測故障的 monitor 是另外的元件，部署在 compute 上。

第一種故障是 VM 的 qemu 行程異常結束，但主機還好好的。這時偵測的元件是 **instancemonitor**：它在 compute 上監看 libvirt 的事件，把事件當作通知送給 Masakari。要不要恢復由 Masakari engine 判斷：VM 類型的通知只有事件是 `LIFECYCLE`、內容是 `STOPPED_FAILED`（libvirt 表示異常停止）這類組合才會處理，其他的會被忽略（見[Masakari 2025.1 原始碼 `instance_events.py`](https://opendev.org/openstack/masakari/src/branch/unmaintained/2025.1/masakari/engine/instance_events.py)）。符合條件時，engine 請 Nova 在原主機上 stop、start 這台 VM。

第二種故障是整台 compute 停止。VM 不可能在原主機重啟，只能在其他主機重建，這個動作叫 **evacuate**（疏散）。跟 live migration 不同，evacuate 不搬記憶體狀態，而是依原本的 image 或 volume 在目的主機重新建立實例（見 [Nova evacuate 指南](https://docs.openstack.org/nova/2025.1/admin/evacuate.html)）。本章的主機故障由操作者確認後人工送出通知，沒有部署自動偵測主機故障的元件。

下圖把兩條路徑上下並排，從左到右是「故障 → 誰發通知 → Masakari 請 Nova 做什麼」：

![上排由 instancemonitor 通知 VM 行程失敗，原機重啟；下排先確認來源主機已停止，再由操作者人工通知，於其他主機疏散重建](../assets/diagrams/os-s5d31-recovery.svg)

兩排的差別在中間那一格。上排的通知由 instancemonitor 自動送出，主機還在，所以原地重啟就好。下排的通知由人送出，送出之前，操作者要先確認來源主機已經停止；Masakari 收到通知後，才請 Nova 在其他主機 evacuate。

## 疏散之前要確認的兩件事

### 來源主機真的停了

Nova 判斷 compute 是否存活，看的是 nova-compute 服務的心跳。心跳逾時，或服務被管理員強制標記為 down，Nova 都會顯示 `down`（見 [Nova 2025.1 原始碼 `servicegroup/api.py`](https://opendev.org/openstack/nova/src/branch/unmaintained/2025.1/nova/servicegroup/api.py)）。這兩種情況都沒有確認 qemu 行程已經停止。網路中斷時，VM 很可能還在原主機上執行，只是 Nova 聯絡不到它。

這時如果在別台主機重建同一台 VM，就會有兩份實例同時執行；如果兩邊用的是同一顆共享磁碟，兩邊會同時寫入。這是推論：兩台主機在不知道對方的情況下寫同一顆磁碟，檔案系統有損壞的風險。確認來源主機已停止、或強制把它隔離，讓它不能繼續執行或存取共享資料，這個動作叫 **fencing**。Nova 的 [evacuate 指南](https://docs.openstack.org/nova/2025.1/admin/evacuate.html)也要求先確認來源主機已經無法運作。

本章的 fencing 手段是 Azure 的 deallocate：實驗用的 compute 是 Azure VM，解除配置後它會釋放底層的主機資源，不再執行（見 [Azure VM 的狀態說明](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)）。等 Azure 回報解除配置完成，才送出主機故障通知。正式環境改成自動偵測時，也要另外設計並驗證 fencing；只把「監控發現主機失聯」直接接到 evacuate，擋不住網路中斷時的雙重執行。

### VM 的磁碟放在哪裡

evacuate 能保留哪些資料，取決於 VM 的根碟放在哪裡。根碟放在 compute 本機、又沒有共享儲存時，Nova 只能用原始 image 在目的主機重建一顆新的根碟，原主機上後來寫入的資料不會跟過去。根碟是 Cinder volume 的 VM，也就是從 volume 開機（**boot-from-volume**）的 VM，目的主機可以重新掛上同一顆 volume，前提是目的主機連得到存放它的儲存。

下圖比較兩種根碟在來源主機停止後，資料從哪裡來：

![本地根碟在來源主機失效後以原始 image 重建，新增資料不會自動保留；Cinder 根碟由目的主機重新掛載同一 volume](../assets/diagrams/os-s5d31-storage.svg)

上排的中間那格是原始 image，重建出來的是「剛建立時」的根碟；下排的中間那格是同一顆 Cinder volume，目的主機接手的是原本那顆磁碟。所以 Cinder 不是 evacuate 的必要條件，本地根碟的 VM 一樣能疏散，只是資料會回到 image 的狀態。本章加上 Cinder，是為了觀察同一顆 volume 在另一台 compute 重新掛載。這個 LVM 後端放在 ctrl1，本身仍是單點；compute 能疏散，不表示儲存也有高可用。

## 開始之前

你需要 Day 23–24 的多節點環境：兩台 controller、三台 compute，以及 `cirros`、`m1.tiny`、`day23-net` 這些測試資源。這套環境跟 Day 27–30 的單機環境是分開的。以下 `oslab-ctrl1`、`oslab-comp1` 等是 inventory 裡的主機名稱，換成自己環境的名稱。

本章的 `openstack` 指令都用 Day 23 那份多節點雲的管理員 openrc 執行。Masakari 的 segment、host 與 notification API 預設只開放給管理員（見 [Masakari 2025.1 policy](https://docs.openstack.org/masakari/2025.1/configuration/policy.html)）。`kolla-ansible` 指令在部署主機上執行，`pvcreate`、`kill` 這類主機指令則在指定的節點上以 `sudo` 執行，各步驟會寫明在哪一台。

這章練的是兩種恢復的設定與結果判讀。Cinder 的 loop device、`bfv-canary` 的建立與人工主機通知，本章附上依官方文件整理的寫法，標示為未實跑；照著做之前，請先在可以弄壞的實驗環境確認每一步的結果。

## 步驟 1：先確認控制面可用

多節點環境關機一段時間後再開機，第一件事是確認控制面恢復正常，不然後面的演練失敗，你分不出是 Masakari 的問題還是環境本身沒起來。先看 Galera，也就是 controller 之間同步的 MariaDB 叢集。

兩台 controller 都曾關機時，Galera 可能不知道哪一台的資料最新，叢集停在等待狀態。只有在確認叢集需要恢復時，才在部署主機執行 Kolla 的資料庫恢復；Kolla 2025.1 的子命令是帶連字號的 `mariadb-recovery`（見 [Kolla MariaDB 備份與恢復](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)）。叢集已經是 Primary、成員數正確時，不需要每次開機都執行：

```bash
source ~/kolla-venv/bin/activate
kolla-ansible mariadb-recovery -i ~/multinode
```

Ansible 結尾的統計如下，兩台 controller 都是 `failed=0`：

```text
PLAY RECAP:
oslab-ctrl1  : ok=27  changed=5   failed=0
oslab-ctrl2  : ok=31  changed=10  failed=0
```

恢復後，Galera 的兩個狀態值是：

```text
wsrep_cluster_size    2
wsrep_cluster_status  Primary
```

看這兩行：`wsrep_cluster_status` 是 `Primary`，表示這個節點所在的群組可以處理交易；`wsrep_cluster_size` 是 `2`，符合兩台 controller。狀態不是 `Primary`，或成員數比預期少，就先處理資料庫，不要開始故障演練。

上面這兩個值，可以用 MariaDB 用戶端查詢 Galera 的狀態變數取得，登入資料庫的方式依環境而定：

!!! note "依官方文件整理，未實跑"
    來源：[MariaDB Galera 監控說明](https://mariadb.com/docs/galera-cluster/high-availability/monitoring-mariadb-galera-cluster/)

```sql
SHOW GLOBAL STATUS LIKE 'wsrep_%';
```

資料庫正常之後，接著在各節點看容器狀態，找有沒有已退出或不健康的容器；有的話，用 `docker logs <容器名稱>` 看日誌。如果只有某一台 controller 上的多個服務都出現 `SQL connection failed`，另一台正常，問題多半不在這些服務本身，而在它們共用的資料庫入口 ProxySQL。比對監聽位址、連接埠與日誌再判斷原因，不要只因為連線失敗就去動資料庫檔案，處理方式見[疑難排解：單一 controller 的多個服務連不上資料庫](#mine-2)。

最後確認 Nova：各服務都有註冊、狀態是 `up`，三台 compute 都在清單上。檢查用 Day 23 的 `openstack compute service list`（見 [OpenStackClient `compute service`](https://docs.openstack.org/python-openstackclient/2025.1/cli/command-objects/compute-service.html)）。這個環境的 Nova 服務狀態是：`nova-scheduler oslab-ctrl1 up`、`nova-conductor oslab-ctrl1 up`，`nova-compute` 則是 `oslab-comp1 up / comp2 up / comp3 up`。三台 compute 都是 `up`，Nova 才有地方可以重建 VM。這是開始演練的基本條件；VM 上的應用能不能正常服務，要另外檢查。

## 步驟 2：在 controller 準備 Cinder 根碟的儲存

Day 23 的多節點環境沒有 Cinder。這一步在 ctrl1 上用一個大檔案模擬磁碟：把檔案接成 **loop device**（讓 Linux 把一般檔案當成區塊裝置使用），再在上面建立 LVM 的 volume group，給 Cinder 的 LVM 後端使用。這是實驗用的做法，不適合當正式的儲存設計。

Kolla 的 Cinder 指南提供了從找空閒 loop device 到建立 VG 的完整寫法。以下指令在 ctrl1 上以 root 權限執行；`pvcreate` 會初始化裝置，執行前確認 `$free_device` 是剛接上的那個檔案、上面沒有其他資料：

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 2025.1 Cinder 指南的 LVM 一節](https://docs.openstack.org/kolla-ansible/2025.1/reference/storage/cinder-guide.html)

```bash
free_device=$(losetup -f)
fallocate -l 20G /var/lib/cinder_data.img
losetup $free_device /var/lib/cinder_data.img
pvcreate $free_device
vgcreate cinder-volumes $free_device
```

照打就用上面這一套。Kolla 指南沒有處理重開機：這個環境另外用一個 systemd oneshot unit 在開機時把檔案接回 loop device，要長期使用的話，這部分得自己補。

下面是這個環境的版本，只拿來對照輸出，不用再打一次。它跟上面的差別是 60G 的檔案、放在 `/var/lib/cinder-lvm/`，接在 `/dev/loop7` 上：

!!! note "只保留關鍵片段"
    省略了目錄建立、`losetup` 接上裝置，以及開機接回用的 systemd unit，不能直接執行；完整寫法見上方的 Kolla Cinder 指南。`/dev/loop7` 是這個環境的裝置，自己的環境要換成實際接上的裝置。

```bash
sudo truncate -s 60G /var/lib/cinder-lvm/cinder-volumes.img
# systemd oneshot 開機把它接成 loop device(檔略)
sudo pvcreate /dev/loop7
sudo vgcreate cinder-volumes /dev/loop7
```

```text
Physical volume "/dev/loop7" successfully created.
Volume group "cinder-volumes" successfully created
```

兩行 `successfully created` 表示 PV 與名為 `cinder-volumes` 的 VG 都建好了，跟 Kolla 指南用的 VG 名稱相同。

接著在部署主機上修改設定：把 ctrl1 加進 inventory 的 `[storage]` 群組，再在 `globals.yml` 開啟 Cinder 與 Masakari。最後一行明確關閉 hostmonitor，因為本章的主機故障改由人工通知：

```yaml
enable_cinder: "yes"
enable_cinder_backend_lvm: "yes"
enable_masakari: "yes"
enable_masakari_instancemonitor: "yes"
enable_masakari_hostmonitor: "no"
```

## 步驟 3：部署服務與 VIP 前端

在部署主機用多節點 inventory 部署服務角色：

```bash
kolla-ansible deploy -i ~/multinode --tags common,cinder,iscsi,masakari
```

部署完成後，在各節點用 `docker ps` 看 Masakari 的容器。這個環境的分布是 ctrl1 上有 `masakari_engine, masakari_api`，comp1 上有 `masakari_instancemonitor`：API 與 engine 在 controller，instancemonitor 在 compute。要受保護的每一台 compute 都要有 `masakari_instancemonitor`，comp2、comp3 也要各確認一次。

多節點環境的 API 都走 HAProxy 的 VIP。只部署 `cinder` 角色時，Cinder 服務本身會起來，VIP 上卻還沒有它的入口。這時可能看到下面的連線錯誤，`10.100.0.250` 是這個環境的 VIP，`8776` 是 Cinder API 的連接埠：

```text
Failed to establish a new connection: [Errno 111] Connection refused
(host='10.100.0.250', port=8776)
```

所以要再部署一次 loadbalancer 角色，讓 HAProxy 加上新服務的前端：

```bash
kolla-ansible deploy -i ~/multinode --tags loadbalancer
```

前端補上之後，用 `openstack volume service list` 確認 Cinder 服務在線（見 [OpenStackClient `volume service`](https://docs.openstack.org/python-openstackclient/2025.1/cli/command-objects/volume-service.html)），再建一顆測試 volume 看狀態。這個環境的結果是 `cinder-volume oslab-ctrl1@lvm-1 up`，`volume 狀態: available`：`oslab-ctrl1@lvm-1` 是 ctrl1 上的 LVM 後端，測試 volume 是 `available`，表示 volume 建立成功。compute 能不能掛上它，要等下一步用 boot-from-volume 的 VM 才看得到。

## 步驟 4：登記恢復群組與測試 VM

Masakari 不會自己知道哪些 compute 要互相支援，要先建一個 **failover segment**：一組主機加上它們的恢復策略。本章用 `auto` 策略，疏散時不指定目的主機，由 Nova 排程器挑選。所以登記進 segment 不等於有地方可去，目的主機的容量、儲存與網路是否足夠，仍然由 Nova 的排程與資源決定。

建立 segment 需要 Masakari 的 CLI 外掛。在部署主機既有的 OpenStack CLI venv 安裝，版本固定為 2025.1 Epoxy 對應的 `8.6.0`，再確認套件版本與命令說明：

!!! note "依官方文件整理，未實跑"
    來源：[python-masakariclient 2025.1 安裝文件](https://docs.openstack.org/python-masakariclient/2025.1/install/index.html)、[2025.1 Epoxy 發行表](https://releases.openstack.org/epoxy/index.html#python-masakariclient)

```bash
source ~/kolla-venv/bin/activate
python -m pip install 'python-masakariclient==8.6.0'
python -m pip show python-masakariclient
openstack help segment create
openstack help segment host list
```

接著建立 `day31-seg`，把三台 compute 登記進去。`COMPUTE` 是服務類型，`SSH` 是主機的控制方式欄位：

```bash
openstack segment create day31-seg auto COMPUTE
for h in oslab-comp1 oslab-comp2 oslab-comp3; do
  openstack segment host create $h COMPUTE SSH day31-seg
done
openstack segment host list day31-seg
```

主機清單的這一欄是 **`on_maintenance`**，表示 Masakari 是否把這台主機視為維護中。三台都是 `False`，表示正常待命：

```text
oslab-comp1  False      ← on_maintenance,False = 正常待命
oslab-comp2  False
oslab-comp3  False
```

這個欄位只是 Masakari 自己的狀態，不會去隔離主機的電源，也不影響 Nova 排程器是否接受這台主機。主機恢復流程失敗時，它可能停在 `True`，處理方式見[疑難排解](#mine-6)。

### 準備兩台可以弄壞的測試 VM

演練需要兩台放在 comp1 上的 VM，根碟各放一種地方：本地根碟的 `ha-canary`，以及從 Cinder volume 開機的 `bfv-canary`。兩台都要先寫入一份自己認得出來的測試資料，例如在根碟上建一個帶時間的檔案，恢復後才有東西可以比對。

`ha-canary` 沿用 Day 23 建立的那台，不必重建。Day 23 把它建在 comp2，Day 24 用 live migration 搬到了 comp1。中間如果重建或遷移過，以查詢結果為準：

```bash
openstack server show ha-canary -f value -c OS-EXT-SRV-ATTR:host
```

回傳 `oslab-comp1` 才符合演練的安排；兩個實驗都假設 `ha-canary` 在 comp1 上。

`bfv-canary` 要新建。下面這個寫法用 `--boot-from-volume` 讓 Nova 先從 image 建一顆 1 GB 的 volume 當根碟，`--availability-zone nova:oslab-comp1` 跟 Day 23 指定落點的方式相同，需要管理員權限（Nova policy 的 `os_compute_api:servers:create:forced_host` 預設只給 admin，見 [Nova 2025.1 policy](https://docs.openstack.org/nova/2025.1/configuration/policy.html)）；`--property` 加上的標記在下一段說明：

!!! note "依官方文件整理，未實跑"
    來源：[OpenStackClient 2025.1 `server create`](https://docs.openstack.org/python-openstackclient/2025.1/cli/command-objects/server.html)；落點寫法見 [Day 23](sprint4-day23-multinode-ha.md)；`HA_Enabled` 見 [Masakari 2025.1 設定參考的 `ha_enabled_instance_metadata_key`](https://docs.openstack.org/masakari/2025.1/configuration/config.html)。

```bash
openstack server create bfv-canary --flavor m1.tiny --image cirros \
  --boot-from-volume 1 --network day23-net \
  --availability-zone nova:oslab-comp1 --property HA_Enabled=True --wait
openstack server show bfv-canary -f value -c OS-EXT-SRV-ATTR:host
```

建好之後，用 `openstack server show bfv-canary -c volumes_attached` 記下根碟的 volume ID，疏散後要拿來比對。

### 標記要保護的 VM

**`HA_Enabled=True`** 是加在 VM 上的 metadata，鍵名來自 Masakari 設定 `ha_enabled_instance_metadata_key` 的預設值 `HA_Enabled`。Masakari 處理 VM 行程故障時，`[instance_failure] process_all_instances` 預設是 False，只恢復帶有這個標記的 VM；主機故障則由 `[host_failure] evacuate_all_instances` 決定範圍，預設是 True，會疏散來源主機上所有的 VM，只是先處理有標記的那些（見 [Masakari 2025.1 設定參考](https://docs.openstack.org/masakari/2025.1/configuration/config.html)）。兩種故障各有自己的開關，調整其中一個不會影響另一個。

替行程實驗的 `ha-canary` 加上標記。第二行是註解，標出下一步要在 comp1 上做的破壞動作，`<qemu-pid>` 要換成這台 VM 的 qemu 行程 PID：

```bash
openstack server set --property HA_Enabled=True ha-canary
# 在 comp1 上:sudo kill -9 <qemu-pid>
```

VM 異常停止後如果沒有恢復，先查 comp1 上的 libvirt 事件與 instancemonitor 是否送出通知，再核對這個標記與 engine 的設定。

## 步驟 5：分開讀兩次恢復結果 {#step-5}

### VM 行程異常結束，主機還在

第一個實驗在 comp1 上終止 `ha-canary` 的 qemu 行程，模擬 VM 自己當掉、主機正常的情況。PID 要先用這台 VM 的 UUID 核對，確定是測試 VM 的行程；不要用猜的，也不要動到其他 VM。

下面是這次實驗的事件順序摘要，左邊是時間，箭頭後面是註解：

```text
06:50:11  kill qemu PID 20730
06:50:12  notification: {vir_domain_event: STOPPED_FAILED}   ← libvirt 通報
06:50:14  masakari engine → nova stop
06:50:18  masakari engine → nova start
06:50:30  vm=ACTIVE(下一次輪詢確認)
```

照時間往下看。行程被終止後一秒，instancemonitor 送出的通知裡帶著 `STOPPED_FAILED`，這是 libvirt 表示異常停止的事件，也是 engine 接受的 VM 事件之一；不在 engine 清單裡的事件，通知會被忽略、不做恢復（見[Masakari 2025.1 原始碼 `instance_events.py`](https://opendev.org/openstack/masakari/src/branch/unmaintained/2025.1/masakari/engine/instance_events.py)）。接著 Masakari engine 依序請 Nova stop、start，最後一行在下一次輪詢查到 VM 回到 ACTIVE。

這組時間戳只是一次實驗的紀錄，拿來估恢復時間並不可靠。ACTIVE 也只表示 Nova 認為 VM 在執行；要知道服務是否恢復，還要連進 VM 檢查測試資料與應用。

### 整台 compute 停止，人工通知後疏散

第二個實驗要讓整台 comp1 停止，而不只是停掉某個容器。把整個流程依序畫出來，左邊是做這一步的角色，右邊是事件摘要裡的時間：

![主機演練八個步驟：操作者解除配置並確認 comp1 停止，Nova 判定 down，操作者送出通知，Masakari 執行 lock 與 evacuate，兩台 VM 重建後在 comp2 ACTIVE，最後由操作者比對資料](../assets/diagrams/os-s5d31-host-drill.svg)

橘色的第四步是整個流程裡由人做決定的地方：前面兩步沒有確認 comp1 已經停止，就不送通知。第五步以後由 Masakari 與 Nova 接手，最後一步又回到操作者，因為 ACTIVE 之後的檢查沒有人會幫你做。

用 Azure CLI 解除配置 comp1。執行前確認 resource group 與 VM 名稱，這是會停止整台主機的動作：

```bash
az vm deallocate -g <多機RG> -n oslab-comp1     # 停止並解除配置實驗 compute
```

**先確認 Azure 已經完成解除配置，再看 Nova 怎麼判斷 comp1。** Azure 的電源狀態要到 Deallocated（顯示為 Stopped (Deallocated)），而不是還在過渡中的 Deallocating（見 [Azure VM 的狀態說明](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)）。接著用 `openstack compute service list` 看 comp1 的 nova-compute 是否已經變成 `down`；心跳逾時有寬限時間，從解除配置到 Nova 判定 down 會隔一段時間。

兩件事都確認之後，才送出主機故障通知。通知的類型是 `COMPUTE_HOST`，第三個參數是事件發生的時間，payload 的格式照 Masakari API 文件的主機停止範例，但 `host_status` 要填 `NORMAL`：文件範例用的 `UNKNOWN` 會被 engine 判為不安全而忽略，通知只會停在 `ignored`、不會疏散。`openstack notification show` 用來追蹤處理進度：

!!! note "依官方文件整理，未實跑"
    來源：[python-masakariclient 2025.1 命令說明](https://docs.openstack.org/python-masakariclient/2025.1/cli/masakari_commands.html)、[Masakari API：Create Notification](https://docs.openstack.org/api-ref/instance-ha/#create-notification)；`host_status` 的判斷見 [Masakari 2025.1 `manager.py`](https://opendev.org/openstack/masakari/src/branch/unmaintained/2025.1/masakari/engine/manager.py)

```bash
openstack notification create COMPUTE_HOST oslab-comp1 \
  "$(date -u +%Y-%m-%dT%H:%M:%S)" \
  '{"event": "STOPPED", "host_status": "NORMAL", "cluster_status": "OFFLINE"}'
openstack notification show <notification-uuid>
```

`<notification-uuid>` 是 `notification create` 回傳的通知 ID。

下面是這次主機演練的事件摘要，從 Nova 判定 comp1 失聯開始，`bfv` 是 `bfv-canary`，`ha` 是 `ha-canary`，斜線前是實例所在主機，斜線後是狀態：

```text
07:09:28  comp1: down                    ← nova 終於判定失聯
07:17:55  lock → evacuate
07:18:06  bfv=comp1/REBUILD  ha=comp1/REBUILD
07:18:31  notif=finished  bfv=comp2/ACTIVE  ha=comp2/ACTIVE
```

照時間往下看三個地方。第一行到第二行隔了約八分鐘。其中有一段是 engine 刻意等的：主機恢復的預設流程先停用來源主機的 nova-compute 服務，再等 `wait_period_after_service_update`（預設 180 秒）才往下做（見 [`host_failure.py`](https://opendev.org/openstack/masakari/src/branch/unmaintained/2025.1/masakari/engine/drivers/taskflow/host_failure.py) 與 [Masakari 2025.1 設定參考](https://docs.openstack.org/masakari/2025.1/configuration/config.html)）。自己演練時，用 `openstack notification show` 的建立時間，可以看出通知是什麼時候送出的。第二行的 `lock → evacuate` 是 Masakari 的主機恢復流程：先鎖住 VM，再請 Nova 疏散。第三行兩台 VM 還記在 comp1 上，狀態是 REBUILD，表示 Nova 正在重建。最後一行通知狀態變成 `finished`，兩台 VM 都在 comp2 上回到 ACTIVE。

兩台都回到 ACTIVE，保留下來的東西卻不同。`bfv-canary` 的 `volume_id` 保持相同、attachment 換成新的，表示 comp2 重新掛上了同一顆 volume。`ha-canary` 的根碟則從 image 重建，事前寫在它根碟上的測試資料不會跟著回來。

接下來的檢查要自己做：連進兩台 VM 比對事前寫入的測試資料，確認應用啟動、連線正常。comp1 之後重新開機加入時，也要確認它不會再把舊的實例啟動起來，避免同一台 VM 出現兩份。這些都檢查過，這次演練才能拿來當作正式恢復程序的參考。

還有一件事：Masakari 處理主機通知時，會先把那台主機標成 `on_maintenance=True`，engine 只會把它設成 True，要改回 False 得透過 API（見 [Masakari 2025.1 原始碼 `manager.py`](https://opendev.org/openstack/masakari/src/branch/unmaintained/2025.1/masakari/engine/manager.py)）。comp1 修好、重新加入之後，要再演練前，先用[疑難排解](#mine-6)那行把它改回 False，否則新的通知會被拒絕。

## 疑難排解

### 單一 controller 的多個服務連不上資料庫 {#mine-2}

症狀是某一台 controller 上好幾個服務都不健康，日誌一直出現 `SQL connection failed`，另一台 controller 卻正常。兩台連的是同一個 Galera 叢集，所以問題多半出在壞掉那台 controller 到資料庫之間的那一段，也就是它本機的 ProxySQL。先確認 Galera 狀態正常，再查這台的 ProxySQL 容器。這個環境看到的代理狀態是：

```text
proxysql: Exited (134)          ← 134 = SIGABRT,程式自己爆的
policy=no                        ← restart policy 是 no,崩了不會被拉起來
```

`Exited (134)` 表示 ProxySQL 自己中止了，重啟政策又是 `no`，所以不會被自動拉起來，依賴它的服務就一直連不上資料庫。

這個案例的 crash log 指向讀取 `proxysql_stats.db` 的錯誤，處理方式是把這個統計檔改名保留，再重啟容器。在這台 controller 上執行前，先確認容器已經停止、路徑正確，而且要移走的確實是統計資料：

```bash
sudo mv /var/lib/docker/volumes/proxysql/_data/proxysql_stats.db{,.corrupt}
sudo docker restart proxysql
```

這不是 SQL 連線失敗的通用修法。不要移走存放實際設定的資料庫；沒有同樣的 crash 訊息時，先查網路、使用者設定與代理的日誌。

### 重送主機通知回 already under maintenance {#mine-6}

Masakari 處理主機通知時會把那台主機設成 `on_maintenance=True`，恢復流程失敗後它也會停在這個狀態。這時再送一次同一台主機的通知，Masakari 會以「主機正在維護中」拒絕，API 回 409（見 [Masakari API：Create Notification](https://docs.openstack.org/api-ref/instance-ha/#create-notification)）。

清除標記之前，先查前一次通知的狀態、來源主機是否仍然停止，以及目的主機上是否已經建出實例，排除恢復流程還在執行、或會重複恢復的情況。確認之後，用下面這行清除標記再重送：

```bash
openstack segment host update day31-seg oslab-comp1 --on_maintenance False
```

這行只改 Masakari 的維護狀態，不會隔離任何主機，也不要拿來硬推一個失敗原因還沒查清楚的流程。

## 想一想

- Nova 顯示來源主機 down，但來源 VM 可能仍然連得到共享儲存。這時可以馬上送通知 evacuate 嗎？還缺哪一個前提？
- 本地根碟與 boot-from-volume 的 VM 都回到 ACTIVE，為什麼兩者保留的資料可能不同？volume ID 相同，又能說明到哪裡？
- 行程故障能自動重啟，是否表示整台主機故障也會被自動偵測？本章的主機通知是誰送出的？

## 小結

Masakari 把故障通知接到 Nova 的恢復動作：VM 行程異常結束、主機還在時，由 instancemonitor 通知，原機重啟；整台 compute 停止時，要在其他主機疏散重建。本章的主機演練先用 deallocate 確認來源停止，再由人送出通知。疏散後能保留多少資料，看根碟放在哪裡；能不能放心疏散，看來源主機有沒有隔離好。VM 回到 ACTIVE 之後，還要自己比對資料、檢查應用，並確認來源主機重新加入時不會再啟動舊實例。

## 延伸閱讀

想把人工主機通知換成自動偵測，可以研究 **hostmonitor**：它靠 Pacemaker／Corosync 叢集偵測主機故障，這套叢集軟體的安裝與整合不在本章範圍內。導入之後仍要另外設計並驗證 fencing。

- [Kolla-Ansible 2025.1 Masakari 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/compute/masakari-guide.html)：API、engine 與 monitor 的部署開關。
- [Masakari 2025.1 設定參考](https://docs.openstack.org/masakari/2025.1/configuration/config.html)：實例與主機故障各自的恢復範圍。
- [Nova 2025.1 evacuate 指南](https://docs.openstack.org/nova/2025.1/admin/evacuate.html)：來源主機停止、從 image 或 volume 重建，以及共享儲存的條件。
- [ProxySQL 文件](https://proxysql.com/documentation/)：代理設定與統計資料的管理。

## 下一步

[Day 32](sprint5-day32-full-tls.md) 回到單機環境，為 API 的 VIP 入口啟用 TLS，並檢查改址後的用戶端信任與寫死的舊位址。
