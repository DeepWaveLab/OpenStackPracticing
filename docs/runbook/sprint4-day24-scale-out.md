# Day 24：加入 compute，遷移 VM 並準備主機維護

oslab-comp2 下週要換硬體，上面還跑著 Day 23 建立的 `ha-canary`。關機前，這台主機上的 VM 得先搬到別處，所以先要回答兩件事：其他主機放得下嗎？放不下的話，加一台新主機要做哪些事，才算真的能接工作？

這章沿用 Day 23 的多節點 lab（ctrl1、ctrl2、comp1、comp2），加入第三台 compute `oslab-comp3`，再把 VM 從 comp2 搬走，讓 comp2 可以停機。讀完後，你會知道新主機要過哪幾項檢查才能接 VM、怎麼算一台 VM 放不放得進某台主機，以及停機前怎麼確認主機已經清空。

整章的路線如下，由左到右是操作順序：

![四個方塊由左到右：準備新 compute、部署與確認 Nova 與 Placement、遷移 VM、舊主機先 disable 再清空](../assets/diagrams/os-s4d24-lifecycle.svg)

照著方塊看，前兩格是加入容量，後兩格是搬走工作。要注意第二格和第三格之間：新主機註冊成功後，既有 VM 不會自己重新平均分配，搬移一定要另外下指令。

開始之前先分清楚身分：`kolla-ansible` 在部署機 oslab-ctrl1 上執行；`openstack` 指令都用 Day 23 那份多節點雲的管理員 openrc，因為查主機、停用服務、指定遷移目的地都需要 admin 權限。步驟 5 需要 comp2 上還有第二台 VM，本章叫它 `drain-canary`。章內沒有它的建立指令，可以照 Day 23 建立 `ha-canary` 的那段指令只換名稱，或換成你 comp2 上已有的 VM。

## 先看每台主機有多少資源

要搬 VM，第一個問題是「每台主機有多少資源」。這些數字記在 **Placement** 服務裡：Nova 排程時，就是向它查哪台主機還放得下。每台 compute 在 Placement 裡是一個 **resource provider**（提供資源的單位），它有多少 VCPU、記憶體、磁碟，記在這台主機的 **inventory** 裡。

<a id="mine-2"></a>

`openstack resource provider` 這一系列指令不在預設的 openstackclient 裡，要在安裝 openstackclient 的同一個 Python 環境裡另裝外掛 `osc-placement`（用 venv 的話先 activate 那個 venv）。裝好後先單獨跑一次查詢，確認真的列得出 compute 主機：

```bash
pip install osc-placement   # resource provider 系列指令需要這個外掛
openstack resource provider list -f value -c name
```

確認列得出主機名稱，再進入下面的迴圈。順序有理由：迴圈把第一行的輸出逐行當成主機往下查，前一步若只有錯誤訊息或空輸出，後面印出的數字就沒有意義。

```bash
openstack resource provider list -f value -c uuid -c name | while read u n; do
  T=$(openstack resource provider inventory list "$u" -f value | awk '/VCPU/{print $3}')
  echo "$n: $T vCPU"
done
# oslab-comp1: 8 vCPU
# oslab-comp2: 8 vCPU        ← 叢集總量 16 vCPU
```

迴圈對每台主機印出一個數字，註解裡的 16 是把兩台的數字相加、當成叢集總量。讀這個數字要留意一點：`awk` 取的是第三欄，而 `-f value` 不印欄名，第三欄是不是總量，要看你這版 osc-placement 的欄位順序（目前的順序見 [osc-placement 原始碼](https://opendev.org/openstack/osc-placement/src/branch/master/osc_placement/resources/inventory.py)），光看輸出分不出來。要讀總量，就直接指定欄位名稱：

!!! note "依官方文件整理，未實跑"
    來源：[osc-placement 指令參考](https://docs.openstack.org/osc-placement/latest/cli/index.html)

```bash
openstack resource provider inventory show "$u" VCPU -f value -c total
```

`$u` 換成某台主機的 resource provider UUID，也就是第一段 `resource provider list` 加上 `-c uuid` 會列出的值。

下圖把 Placement 替每台主機記的東西拆開，左邊是本章三台 compute（comp3 稍後加入），右邊放大其中一台：

![左側三個 resource provider 方塊代表 comp1、comp2、comp3；右側放大 comp3，分成 inventory（total、reserved、allocation_ratio、max_unit）與 allocation（每台 VM 一筆用量）兩格](../assets/diagrams/os-s4d24-placement.svg)

可以看到每台主機的紀錄分成兩邊：inventory 寫總量和使用限制，allocation 寫已經分給 VM 的量。要判斷「還放不放得下」，得把兩邊一起看，步驟 3 會用到。

## 步驟 1：準備新主機

新主機叫 `oslab-comp3`，管理位址 `10.100.0.23`，使用較小的 2 vCPU 規格。不同規格的主機放在同一朵雲裡很常見。不論規格大小，新主機都要符合 KVM、CPU 相容性、網路、磁碟與 Kolla 的支援條件。

<a id="mine-1"></a>

在 Azure 上多開一台 VM 之前，先查區域的總 vCPU 配額與 VM family 配額；已停止並釋放（deallocated）的 VM 仍然計入配額，要刪除 VM 才會釋放，細節見 [Azure vCPU quota](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas)。本章假設 comp3 這台 Azure VM 已經開好。

接著在 comp3 上做三項前置工作，內容和 Day 23 準備其他節點時相同：

!!! note "只保留關鍵片段"
    本節以下的區塊都是片段：`/etc/hosts` 與 `dummy0` 只列出項目，實際指令沒有保留，不能直接執行；完整寫法見 [Day 23 的節點前置](sprint4-day23-multinode-ha.md)。

```bash
# oslab-comp3(10.100.0.23)上:
# 1. /etc/hosts 全叢集互相解析(新節點一行也要加回舊節點)
# 2. dummy0 網卡
# 3. 確認 DNS stub 故障後才考慮改用上游
```

第一項要雙向做：comp3 要認得叢集裡每台主機，舊節點的 `/etc/hosts` 也要加上 comp3 這一行，之後遷移時主機之間才找得到彼此。第三項只在拉映像出現 DNS 逾時、而且查出是本機 DNS stub 的問題時才做，判斷方式見 [Day 23 的 DNS 逾時排錯](sprint4-day23-multinode-ha.md#mine-2)；DNS 正常就跳過。確認是 stub 的問題後，改讓 `/etc/resolv.conf` 直接指向上游設定：

```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

最後回到部署機，把 comp3 加進現有 multinode inventory 的 `[compute]` 群組，其他群組不動：

```ini
[compute]
oslab-comp1
oslab-comp2
oslab-comp3     # ← 新成員
```

## 步驟 2：只對新 compute 部署

在部署機 oslab-ctrl1 上，用同一份 Kolla 設定與 inventory，依序準備主機、拉取映像、部署 compute 服務。三行都帶 `--limit oslab-comp3`：

```bash
kolla-ansible bootstrap-servers -i multinode --limit oslab-comp3   # 裝 docker、建 kolla 使用者
kolla-ansible pull -i multinode --limit oslab-comp3                # 預拉映像
kolla-ansible deploy -i multinode --limit oslab-comp3              # 部署 compute 角色
```

`deploy` 結束時的摘要：

```text
oslab-comp3 : ok=104  changed=62  failed=0
```

先看 `failed=0`，它表示這台主機上沒有任務失敗；`changed=62` 是第一次部署時被改動的項目數，新主機本來就會很多。

`--limit` 讓這次只選中 inventory 裡的 comp3，這是 [Kolla 官方新增 compute 的做法](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html#adding-new-compute-nodes)。它決定的是這次選中哪些主機；有些角色仍會透過 delegation 在控制端做整合工作。新增 controller 的範圍要求不同，這三行只用在 compute。

部署完還有一關。Nova 用 **cell** 把 compute 主機分組，每個 cell 有自己的資料庫與訊息佇列；新主機要先被對應到某個 cell，排程器才會把 VM 放上去。沒有 Kolla 的部署要手動執行 `nova-manage cell_v2 discover_hosts` 完成這個對應（見 [Nova cells 文件](https://docs.openstack.org/nova/2025.1/admin/cells.html)），Kolla 的 nova-cell 角色會在 deploy 時處理。對應有沒有成功，要看結果：

```bash
openstack compute service list -f value -c Binary -c Host -c State | grep nova-compute
# nova-compute oslab-comp1 up
# nova-compute oslab-comp2 up
# nova-compute oslab-comp3 up     ← 已註冊、已上線

openstack resource provider list -f value -c name
# oslab-comp1 / oslab-comp2 / oslab-comp3
```

第一段看 comp3 的 nova-compute 是否為 `up`，表示服務已註冊、心跳正常；第二段看 Placement 是否多了 comp3 這個 resource provider。兩項都出現，才進入下一步。comp3 在 Placement 回報 2 VCPU。

要確認 comp3 真的能接工作，還要等一台 VM 實際搬上去、查得到落點，這是步驟 5 的事。

## 步驟 3：搬之前，先算目的地放不放得下

接下來要把 `ha-canary` 搬到 comp1，把 `drain-canary` 搬到只有 2 vCPU 的 comp3。動手前先回答：這台 VM 要多少資源？目的地主機還剩多少？

VM 要多少，看它的 flavor（規格範本，Day 23 建立 `ha-canary` 用的是 `m1.tiny`）。主機還剩多少，查它在 Placement 的 inventory 與目前用量。下面先用名稱取出 comp3 的 resource provider UUID 存進變數，再查這三樣：

!!! note "依官方文件整理，未實跑"
    來源：[osc-placement 指令參考](https://docs.openstack.org/osc-placement/latest/cli/index.html)、[openstackclient flavor 指令](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/flavor.html)

```bash
openstack flavor show m1.tiny
COMP3=$(openstack resource provider list --name oslab-comp3 -f value -c uuid)
openstack resource provider inventory list "$COMP3"
openstack resource provider usage show "$COMP3"
```

`$COMP3` 只存在目前的 shell，換一個終端要重新取值。

flavor 會列出 vCPU 數、記憶體與磁碟大小，這是 VM 這一側的需求。主機那一側，inventory 對 VCPU、MEMORY_MB、DISK_GB 各列一行，欄位定義見 [Placement API 參考](https://docs.openstack.org/api-ref/placement/)；usage 列出每種資源已經分出去多少。拿一組舉例的數字（不是這個 lab 查到的值）走一次判斷：

- 主機 VCPU 的 `total` 是 6。這是主機回報的總量。
- `reserved` 是 0。這一欄是主機留給自己、不分給 VM 的量。
- `allocation_ratio` 是 4.0。它是可配置量相對實際量的倍數，Nova 從 Antelope（27.0.0）起新主機的 VCPU 預設就是 4.0，見 [Nova 的 allocation ratio 說明](https://docs.openstack.org/nova/2025.1/admin/scheduling.html#allocation-ratios)。
- usage 顯示 VCPU 已用 23。

依上面的定義推算，這台主機的 VCPU 可配置 (6 − 0) × 4.0 = 24 顆，已用 23 顆，只剩 1 顆：要 1 顆 vCPU 的 VM 放得進去，要 2 顆的就放不下。另外還有 `max_unit`，它是單筆配置的上限：單台 VM 要的 VCPU 超過它，主機剩再多也放不進去。

記憶體和磁碟照同樣方式各算一次，三種都夠，這台主機才放得下這台 VM。某台主機 VCPU 夠、記憶體卻不夠，或本機磁碟放不下要搬來的磁碟內容，VM 一樣進不去；分散在不同主機上的零碎資源也不能合起來給一台 VM 用。算出來是可配置量，不是效能保證：VCPU 超賣越多，同一台主機上的 VM 越會互相搶 CPU。

## 步驟 4：熱遷移 ha-canary

先把 `ha-canary` 從 comp2 搬到 comp1。**live migration（熱遷移）** 是在 VM 持續執行時，把它的記憶體狀態搬到另一台主機。這個 lab 的 VM 磁碟放在 compute 本機，沒有共享儲存，所以要加 **block migration**，連磁碟內容一起搬；這會額外占用網路頻寬和目的地主機的磁碟。

除了步驟 3 的容量，來源與目的地還要在同一套支援的 cell 裡、CPU 與 hypervisor 相容、主機之間的遷移網路可達。這些前提怎麼設定與檢查，見 [Nova 熱遷移設定](https://docs.openstack.org/nova/2025.1/admin/configuring-migrations.html)。

下面四行依序是：查目前所在主機、指定 comp1 為目的地遷移並等待完成、再查一次主機、查狀態。每行後面的註解是該行的輸出。[Kolla 官方文件](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html#adding-new-compute-nodes)的遷移指令在指定 `--host` 時多帶 `--os-compute-api-version 2.30`；如果你的 CLI 回報指定主機需要較新的 API 版本，就加上這個參數。

```bash
openstack server show ha-canary -f value -c OS-EXT-SRV-ATTR:host   # oslab-comp2
openstack server migrate ha-canary --live-migration --block-migration \
  --host oslab-comp1 --wait
openstack server show ha-canary -f value -c OS-EXT-SRV-ATTR:host   # oslab-comp1
openstack server show ha-canary -f value -c status                  # ACTIVE
```

可以看到 host 從 `oslab-comp2` 變成 `oslab-comp1`，落點換了；最後的 `ACTIVE` 是查詢那一刻的狀態。熱遷移會先分批複製記憶體，VM 繼續執行時又會改動一些記憶體頁，這些頁要補傳，最後仍有一段短暫的切換。所以 `ACTIVE` 只回答「VM 還在跑」，回答不了「使用者有沒有感覺到中斷」。要量後者，得在遷移期間從另一台機器持續連 VM 上的服務，像 Day 23 探測 VIP 那樣記下每秒的結果。

## 步驟 5：讓主機停止接收新 VM，再清空

現在處理 comp2 本身。下圖把這一步和步驟 4 的搬移方向畫在一起：

![comp2 上原本有 ha-canary 與 drain-canary 兩台 VM；步驟 4 把 ha-canary 熱遷移到 comp1，步驟 5 先停用 comp2，再把 drain-canary 遷移到新加入的 comp3](../assets/diagrams/os-s4d24-migrations.svg)

照圖從左往右看：`ha-canary` 在步驟 4 已經搬到 comp1；`drain-canary` 要搬到 comp3，如果搬得上去，就是新主機第一次接下工作。comp2 在搬之前要先停用。

第一件事是 **disable nova-compute**：讓排程器不再把新的 VM 放到 comp2。停用不會搬走既有的 VM，只是讓你搬的時候，不會有新 VM 同時被排進來。

```bash
# 1. 停止接收新的排程
openstack compute service set --disable \
  --disable-reason "maintenance: hardware replacement" oslab-comp2 nova-compute
```

`--disable-reason` 的文字會記在這個 Nova 服務上，其他管理員查服務清單時能知道它為什麼被停用。

接著把 comp2 上的 VM 搬走。這個 lab 只剩 `drain-canary` 一台，用單台指令，並指定 `--host oslab-comp3`，讓它落在新主機上：

```bash
# 2. 逐一遷移該主機上的 VM
openstack server migrate drain-canary --live-migration --block-migration \
  --host oslab-comp3 --wait
```

要讓這一步搬得完，comp3 必須依步驟 3 的算法放得下 `drain-canary`。搬完後用步驟 4 的方式核對：`-c OS-EXT-SRV-ATTR:host` 要從 oslab-comp2 變成 oslab-comp3，`-c status` 要是 `ACTIVE`。遷移失敗就先處理這一台，不要停機。

正式環境的主機上常有不同專案的很多台 VM，一台一台打不實際。Kolla 移除 compute 的流程用迴圈處理：列出這台主機上所有專案的 VM，逐一熱遷移，不指定目的地，交給排程器挑。

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 2025.1 移除 compute 節點](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html#removing-existing-compute-nodes)

```bash
openstack server list --all-projects --host oslab-comp2 -f value -c ID | while read server; do
  openstack server migrate --live-migration $server
done
```

用在本章這種沒有共享儲存的 lab 時，遷移模式（例如要不要 `--block-migration`）依 [Nova 熱遷移操作文件](https://docs.openstack.org/nova/2025.1/admin/live-migration-usage.html)決定，並逐台確認每次遷移都完成。

搬完之後確認 comp2 已經空了。一般的 `server list` 只列出你目前所在專案的 VM；停機前的判斷要涵蓋所有專案，所以用上面迴圈第一行那種帶 `--all-projects` 的清單，結果是空的才停機。下面這行數的是你目前專案裡還留在 comp2 的 VM：

```bash
# 3. 確認清空
openstack server list --host oslab-comp2 -f value | wc -l    # 0
```

結果是 0，表示你的專案已經沒有 VM 留在 comp2。判斷清空看的是 VM 清單，不是 CPU 使用率：閒置的 VM 一樣占著主機。

硬體換完、主機健康檢查通過後，重新啟用 comp2，排程器才會再把 VM 放上來：

```bash
# 4. 維護完成且健康檢查通過後重新啟用
openstack compute service set --enable oslab-comp2 nova-compute
```

如果 comp2 不回來、要永久移除，就保持 disabled，改走 [Kolla 移除 compute 節點的流程](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html#removing-existing-compute-nodes)清理服務與 inventory。

## 平時要留多少空間

步驟 3 算的是一台 VM 放不放得下。把同一個問題放大到整個叢集，就是 **N+1**：承載工作負載需要 N 台主機，再多留一台主機份量的空間，讓任何一台要維護或故障時，它上面的 VM 都有地方去。

檢查方式是逐台假設它離線：這台主機上的每一台 VM，能不能在剩下且相容的主機裡，照步驟 3 的算法找到位置。這個 lab 的主機規格不一樣，comp3 是較小的 2 vCPU 規格，必須逐台算；光看叢集閒置 VCPU 的加總，看不出某一台 VM 放不放得下。

Sprint 3 的 Magnum 加 Kubernetes worker 時用的也是這些容量；遇到 `No valid host`，除了總量，也要檢查專案配額、主機分組與各台主機的 `max_unit`。

## 想一想

1. comp3 的 nova-compute 顯示 `up`，也出現在 Placement，為什麼還要等一台 VM 實際搬上去，才算確認它能接工作？
2. 在 admin 自己的專案裡查 `--host oslab-comp2` 得到 0，可以直接關掉 comp2 嗎？還要查什麼？
3. 叢集還有 8 個閒置 VCPU，但分散在三台主機上，每台各剩 2 到 3 顆。一台 4 vCPU 的 VM 要從待維護主機搬出來，放得下嗎？

## 小結

加入 compute 要依序確認：主機準備好、`--limit` 部署沒有失敗、nova-compute 已上線、Placement 出現新的 resource provider，最後讓一台 VM 實際搬上去。搬之前，用 flavor 對照目的地的 inventory 與用量，逐種資源算；維護主機則是先停用排程、再遷移、再用 `--all-projects` 確認清空。VM 狀態是 `ACTIVE` 也只表示它還在跑，應用有沒有中斷要另外量。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [Kolla-Ansible 2025.1 新增與移除主機](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html)：比較 compute 與 controller 的處理範圍，以及移除主機的完整流程。
- [Nova 2025.1 熱遷移設定](https://docs.openstack.org/nova/2025.1/admin/configuring-migrations.html)：確認 CPU、網路、儲存與安全前提。
- [Nova 2025.1 熱遷移操作](https://docs.openstack.org/nova/2025.1/admin/live-migration-usage.html)：查遷移模式與結果監看。
- [Placement 2025.1 文件](https://docs.openstack.org/placement/2025.1/)：理解 resource provider、inventory 與 allocation。
- [Azure vCPU quota](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas)：區分配額與平台容量。

## 下一步

Sprint 4 的動手部分到這裡結束。[Day 25](sprint4-day25-sprint4-recap.md) 回到這幾章的實際情境，整理遇到儲存、排錯與維護需求時，該回哪一章找方法。
