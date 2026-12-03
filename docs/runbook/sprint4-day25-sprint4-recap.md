# Day 25：Sprint 4 總結——儲存服務、請求追查、更新還原與多節點維護

[Day 12](sprint3-day12-sprint4-preview.md) 假設你把單機的雲交給同事試用一週，回來的問題是這三個：備份檔要放哪裡？這台主機掛了，整朵雲是不是就停了？VM 開滿了，要怎麼加機器？Sprint 4 的十二天就是在回答它們。這一章不動手，回頭看這三個問題現在怎麼回答，再把各章的檢查方法放回實際會接到的要求裡。讀完之後，接到「資料庫實例建立失敗」或「這台主機下週要維修」這類要求時，你能判斷先開哪一章、先查哪一處。

## 回頭看開課時的三個問題

下圖把 Day 13–24 依 Day 12 的四個階段排成四列，左側標出每一列在哪個環境操作：

![四列階段由上往下：服務擴充（Day 13 Skyline 到 Day 18 Trove）、內部原理（Day 19 server create 的路徑、Day 20 OVN 封包規則）、維運實務（Day 21 紀錄與指標、Day 22 映像更新與資料庫還原）、水平擴展（Day 23 VIP 與 Galera、Day 24 加入 compute 與遷移 VM）。左側灰框標出前三列在單機環境 Day 13–22，虛線以下橘框標出最後一列在另外部署的多節點環境 Day 23–24](../assets/diagrams/os-s4d25-review.svg)

我們可以從圖上看到兩件事。第一，前三列都疊在同一台主機上，後面的章節會碰到前面留下的設定：Day 21 接上 Prometheus 之後，要重新產生 Skyline 的設定，Skyline 才拿得到監控 endpoint；Day 22 跑完整 prechecks，擋下的是 Day 4 留下的 Octavia 設定。第二，最後一列換成另外部署的多台主機，單機環境並沒有整個搬過去；前面裝的 Ceph、Manila、Trove 在多節點環境要不要有，依各章前提另外準備。

**備份檔要放哪裡？** 開課時這題的答案像是「找一個物件儲存」。[Day 15](sprint4-day15-object-storage-rgw.md) 確實給了答案：RGW 讓程式用 OpenStack 帳號透過 Swift API 上傳、下載，不用掛載到某一台 VM。但走完 [Day 14](sprint4-day14-ceph-bootstrap.md) 之後，這題多了一層：檔案放進去之後有幾份。單機 lab 的 Ceph 只有一顆碟，副本數從預設的 3 改成 1，這顆碟壞了資料就沒有別的副本；正式環境要讓三份副本分散在不同主機上，停掉一台主機時另外兩份還在。[Day 22](sprint4-day22-upgrade-backup.md) 的 MariaDB 備份也是同一件事：備份檔放在原主機的 Docker volume 裡，主機壞掉時跟著拿不到。所以「放哪裡」要連同「壞掉一台主機時還剩幾份」一起回答。

**主機掛了，整朵雲是不是就停了？** 開課時的想法是「多放一台 controller」。[Day 23](sprint4-day23-multinode-ha.md) 真的放了兩台，從 Azure 管理端正常停止 ctrl2 時，comp1 上持續探測 VIP 的 128 次請求裡只失敗 6 次；測試期間 `token issue`、`server list` 與建立 flavor 也都成功。同一章也說明了另一面：兩台 Galera 成員突然互相失聯時，任一側都只有一半的票，會進入 `NON-PRIMARY` 並停止寫入；三個等權重成員失去一個時，剩下兩個通常仍能取得多數。Glance 用本機 file 後端只放在 ctrl1，ctrl1 故障時多一份 Nova API 也補不上。這一題的答案取決於主機是怎麼掛的，以及每個服務的資料放在哪裡。

**VM 開滿了，要怎麼加機器？** 開課時的想法是「加一台 compute，容量就變多」。[Day 24](sprint4-day24-scale-out.md) 加入的 comp3 只有 2 VCPU，原本兩台各 8 VCPU；Placement 的總量變大了，但一台 VM 要放得進某一台主機的 CPU、記憶體與磁碟，分散在不同主機的剩餘資源沒辦法合起來給它用。Magnum 多開 Kubernetes worker 時，用的也是這些 Nova 已經管理的容量，不會替底層多出實體主機。所以加機器之後，要問的是「哪一台放得下這台 VM」，不只是總量多了多少。

## 真的要動手時，從哪裡開始

假設同事回報：新開的 Trove 資料庫兩分鐘後變成 `ERROR`。這個案例會用到四章，順序由你手上已有的線索決定。

**先看 `fault` 欄位。** 這是 [Day 18](sprint4-day18-trove-dbaas.md) 的第一步。訊息是 guest-agent 自己回報的 `failed to spawn`，代表 guest 連得回 RabbitMQ，問題在 guest 內部，例如拉 MySQL 容器時要用的 DNS。Trove 會自動刪掉建立失敗的 guest VM，開機訊息要在 VM 被刪之前抓，做法見 [Day 18 的疑難排解](sprint4-day18-trove-dbaas.md#mine-2)。

**沒收到 guest-agent 的回報，就查網路路徑。** 這時 RabbitMQ 那條路還不能排除。guest 連回主機會經過 router 的 SNAT，[Day 20](sprint4-day20-ovn-packet-trace.md) 正好拿 Trove guest 當例子：先在 OVN 的北向資料庫（NB）對上 guest 的 port、router 與 SNAT 規則，再用 `ovn-trace` 模擬封包。trace 走到 `output;`，表示 OVN 的邏輯規則放行，接著要查的是主機上的 OpenFlow、實體鏈路、MTU 與防火牆。

**懷疑 guest VM 根本沒開起來，就回到 Nova。** Trove 實例的名稱不是 Nova 的 server ID，先用管理員身分在所有專案的 server 清單裡找出這個實例對應的 guest VM。接著照 [Day 19](sprint4-day19-api-request-lifecycle.md) 的做法，用它的 server UUID 查 nova-api 與 nova-compute 的 log，看請求停在哪一段，再到主機上對照 libvirt domain 與 qemu 程序；nova-api 有紀錄、nova-compute 沒有時，才去看 RabbitMQ 佇列的訊息數是否一直累積。服務分散在多台主機時，[Day 21](sprint4-day21-observability.md) 的 OpenSearch 可以用同一個 UUID 一次搜出 Nova 與 Placement 的紀錄。

這幾章各回答一件事：fault 欄位說 guest-agent 有沒有回報，`ovn-trace` 說邏輯規則放不放行，server UUID 把 Nova log、qemu 程序與資料庫的一列串起來。先判斷問題落在資源、請求、封包還是主機，再挑對應的檢查。

如果要求是「comp2 下週要換硬體」，順序來自 [Day 24](sprint4-day24-scale-out.md) 的步驟 4：先 disable 這台的 nova-compute，讓新的排程不再送進來；再把上面的 VM 一台一台熱遷移，每台都確認 host 換了、狀態是 `ACTIVE`；最後用管理員身分執行 `openstack server list --all-projects --host oslab-comp2`，清單為空才停機。只查管理員自己的專案，會漏掉其他租戶的 VM。要停的若是 controller，就回到 Day 23 的區分：正常停機時成員可以先協調離開，突然斷線則要看剩下的節點能不能取得多數。

如果要求是「上游發布修補」，Day 22 的重點在分清楚三個版本：工具、本機映像與執行中容器。`kolla-ansible pull` 之後，MariaDB 的 tag 已指向新映像，執行中的容器還在用舊的；跑完 `deploy`，容器才換上新映像，這要比對 image ID 才看得出來。另一個取捨出現在 prechecks。Day 13–18 加服務時常用 `--tags` 只跑該服務，不動其他服務時很省事，但也只檢查那個服務；Day 22 對整個部署跑完整 prechecks，才發現 Day 4 的 Amphora 設定與 OVN 不相容，改用 OVN provider 之後，新建 `--provider amphora` 的負載平衡器就不能用了。所以套用新映像之前，先跑一次完整 prechecks，把這類舊設定先處理掉。資料庫還原則用備份前後各建一個 project 檢查時間點：`before` 還在、`after` 消失，才確定回到了選定的那一份備份。

## Sprint 4 沒有教的部分

下面依你可能遇到的需求排列，每項說明 Sprint 4 做到哪裡、接著讀哪份文件。

**要跨系列升級時。** Day 22 只做 2025.1 系列內的更新。跨系列要依目標版本的升級文件使用 `kolla-ansible upgrade`，包含資料庫遷移等工作。要規劃這條路，從 [Kolla-Ansible 2025.1 操作指南](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html)與 [OpenStack 版本時間表](https://releases.openstack.org/)開始，先確認目標系列的維護狀態。

**要承受 controller 突然失聯時。** Day 23 的 lab 只有兩台 controller，示範得了正常停機的接手，示範不了突然失聯後的繼續服務。要了解 Galera 的票數怎麼算、為什麼至少要三個成員，可以讀 [Galera 的 quorum 與加權投票](https://mariadb.com/docs/galera-cluster/galera-architecture/quorum-control-with-weighted-votes/)。實體機房常用的 keepalived 也沒有練到：Azure 虛擬網路的位址轉送由平台控制，不能只在 guest 裡加一個漂移 VIP，所以 Day 23 改由 Azure ILB 提供 VIP；keepalived 的角色與開關見 [Kolla-Ansible HAProxy 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/high-availability/haproxy-guide.html)。

**要讓資料撐過主機故障時。** Day 14 在一顆碟上立 Ceph，副本數 1，談不上副本復原；Cinder 也仍用 Day 3 的 LVM。副本怎麼分散到不同主機、主機故障後怎麼補回副本，見 [Ceph 架構](https://docs.ceph.com/en/tentacle/architecture/)，其中的 CRUSH 是 Ceph 計算資料放在哪顆 OSD 的演算法。

**要讓租戶自己開 Trove 時。** Day 18 讓 guest VM 只接在租戶網路上，經 router 連回主機的 RabbitMQ，租戶網路因此碰得到控制面。正式環境要另建管理網路並啟用訊息加密，做法見 [Trove 生產環境部署指南](https://docs.openstack.org/trove/2025.1/admin/run_trove_in_production.html)。

**要在出事前收到通知時。** Day 21 接好了 Prometheus 與 OpenSearch，dashboard 與告警規則要自己逐條確認，RabbitMQ 的指標 target 也還是 down。exporter、認證與抓取設定見 [Kolla-Ansible 2025.1 Prometheus 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/prometheus-guide.html)。

**要在另一個地點還原時。** Day 22 的 MariaDB 備份只含控制平面資料庫的紀錄，VM 磁碟、Ceph 物件與設定金鑰都不在裡面，備份檔也留在原主機。備份後新建的 volume，不會因為資料庫倒退就跟著消失。要把資料庫、設定與實際資源一起還原到另一個地點，得另外設計；多節點的 MariaDB 還原差異見 [Kolla-Ansible 2025.1 MariaDB 備份與還原](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html)。

**要用 S3 或 Kubernetes 共用目錄時。** Day 15 的 S3 存取與 Day 16 的 Kubernetes RWX 整合都放在選讀，只說明設定方式與結果判讀；要實際部署，從 Day 15 延伸閱讀的 Ceph Object Gateway 文件與 Day 16 延伸閱讀的 Manila CSI 文件開始。

## 想一想

1. `ovn-trace` 顯示 Trove guest 往主機 RabbitMQ 的封包走到 `output;`，guest-agent 卻仍沒有回報狀態。接下來你會查 OVN 之外的哪些地方？
2. 兩台 controller 的 lab 在正常停機時，128 次探測只失敗 6 次。主管想把這個數字寫進對使用者的可用性說明，你會補充哪些條件？
3. 要維修的 compute 上有一台 8 VCPU 的 VM，另外兩台 compute 各剩 4 VCPU，合計 8。這次維修能照 Day 24 的流程進行嗎？要先做什麼？

## 小結

Sprint 4 把開課時的三個問題各拆成兩層：備份放進 RGW 之後，還要看 Ceph 存了幾份；多一台 controller 之後，還要看停機方式與 Galera 的票數；多一台 compute 之後，還要看單台主機放不放得下。排錯也一樣，先把問題縮到資源、請求、封包或主機，再挑 fault 欄位、server UUID、`ovn-trace` 或 Placement 這類對應的檢查。Sprint 4 沒做到的部分，各自有官方文件可以接著讀。

## 延伸閱讀

- [Kolla-Ansible 2025.1 操作指南](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html)：系列內更新、跨系列升級與設定備份的官方流程。
- [Kolla-Ansible 2025.1 新增與移除主機](https://docs.openstack.org/kolla-ansible/2025.1/user/adding-and-removing-hosts.html)：對照 compute 與 controller 的新增、移除範圍，包含本課沒有做的移除流程。
- [Ceph 架構](https://docs.ceph.com/en/tentacle/architecture/)：副本、CRUSH 與故障域。
- [Galera quorum 與加權投票](https://mariadb.com/docs/galera-cluster/galera-architecture/quorum-control-with-weighted-votes/)：Primary component 的多數判斷。

## 下一步

[Day 26](sprint4-day26-sprint5-preview.md) 預告下一段：兩個部門開始共用這朵雲之後，資源算在哪個專案名下、每個部門能用多少、費用怎麼計算，以及異常時從哪份紀錄追查。
