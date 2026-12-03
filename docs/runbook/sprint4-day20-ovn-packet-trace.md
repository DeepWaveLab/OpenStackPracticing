# Day 20：從 OVN 規則追查 VM 的封包

[Day 18](sprint4-day18-trove-dbaas.md) 的 Trove guest 只接在 `day17-net` 上，沒有另外建管理網路，guest-agent 卻連得到主機上的 RabbitMQ。Day 18 的解釋是「租戶網路的 VM 經過 router 的 SNAT 到達主機」。換個情況：哪天 Trove 實例一直停在 `BUILD`，底下的 guest VM 明明是 ACTIVE，安全群組也放行了，guest-agent 就是連不回來。這時 `openstack` CLI 能給你的，只有 network、router、安全群組這些資源的設定；封包實際比對了哪條規則、在哪一步被丟掉或改寫，CLI 看不到。

這一層由 **OVN**（Open Virtual Network）負責。Neutron 收下你建立的 network、router 與安全群組之後，要有人把它們轉成每台主機上交換器真正執行的規則；這套 Kolla 部署把這件事交給 OVN。少了這一層，Neutron 裡的設定只是一筆筆資料，不會影響任何封包。

[Day 19](sprint4-day19-api-request-lifecycle.md) 用 server UUID 追完運算那一側，這一章換到網路那一側：沿用 Day 18 的 Trove guest，從 OVN 的資料庫讀出它所在的網路、router 與 NAT 規則，再用 `ovn-trace` 模擬它往外送的封包，看來源 IP 在哪一步被改寫。讀完之後，VM 連不出去時，你能判斷問題是在 OVN 的邏輯規則裡被丟掉，還是規則放行了、要往主機與外部網路查。

## 這一章的路線

先把 Neutron 的資源和 OVN 的物件對起來。Day 17 用 `openstack network create` 建的 `day17-net`，在 OVN 裡是一台 **logical switch**（邏輯交換器）；`openstack router create` 建的 `day17-r`，是一台 **logical router**（邏輯路由器），負責在不同網段之間轉送。兩者都不是實體設備，而是寫在資料庫裡的描述。

這些描述存在 OVN 的 **NB（Northbound）資料庫**，內容是「你想要的網路長什麼樣子」。`ovn-northd` 讀 NB，把它編譯成 **SB（Southbound）資料庫**裡的 **logical flow**：封包要逐級比對的條件，以及比對到之後的動作。

下圖由上往下是設定被轉換的順序，右側是查看每一層用的工具：

![Neutron 設定經 NB、northd、SB，再由各主機的 ovn-controller 轉成 OpenFlow](../assets/diagrams/os-s4d20-ovn-layers.svg)

照著圖由上往下看，這一章會走過三層：

- **NB**：步驟 1、2 用 `ovn-nbctl` 看拓樸與 NAT。
- **SB**（圖中橘框）：步驟 3 用 `ovn-sbctl lflow-list` 看 logical flow，步驟 4 用 `ovn-trace` 模擬封包。`ovn-trace` 是另一支讀取 SB 的程式，不是 `ovn-sbctl` 的子命令。
- **主機**：每台主機上的 `ovn-controller` 把 logical flow 翻成 Open vSwitch 執行的 OpenFlow 規則。步驟 5 用 `ovs-ofctl` 確認主機上已經有這些規則。

## 開始之前

以下指令都在執行 Kolla 容器的那台主機上操作。需要 Day 17 建的 `day17-net`、`day17-r`，以及 Day 18 的 Trove guest；已經刪掉的話，換成目前還在的一個網路、它的 router，以及接在上面的一台 VM。

OVN 的查詢工具都在 Kolla 既有的容器裡，不用另外安裝。先把兩個常用的前綴存成變數：

```bash
NB="sudo docker exec ovn_nb_db ovn-nbctl"
SB="sudo docker exec ovn_sb_db ovn-sbctl"
# ovn-trace 也在 ovn_sb_db 容器;ovs-ofctl 在 openvswitch_vswitchd
```

步驟 1 還會用到 `openstack` CLI 查 router 與 port。Day 17、18 用 admin 身分建立這些資源，Trove 的 guest VM 又建在 Trove 自己的 service project 裡，所以這一章的 `openstack` 指令也用 admin 身分執行，在同一個 shell 先照 Day 17 的做法 `source /etc/kolla/admin-openrc.sh`。

這一章的變數都在同一個 shell 裡取值、使用；換了終端機，要從上面的 `NB`、`SB` 和步驟 1 的取值重新做起。

## 步驟 1：對上 VM、switch 與 router

第一步是確認 Trove guest 接在哪台 logical switch、那台 switch 又經過哪個 port 接到 router。`ovn-nbctl show` 會列出 NB 裡全部的 switch 與 router，每個 VM 的 port 帶著 MAC 與 IP，router 的 port 標著它所在的網段：

```bash
$NB show
```

下面是 `day17-net` 與 `day17-r` 的部分。`…` 表示名稱被截短，`←` 後面是說明文字，兩者都不是輸出的一部分：

```text
switch (aka day17-net)
    port trove-a802f2…  addresses: ["fa:16:3e:f1:17:de 10.17.0.159"]
    port (type: router) router-port: lrp-25feab…       ← 接到 router 的埠
switch (aka ext-net)
    ...
router (aka day17-r)
    port lrp-25feab…  networks: ["10.17.0.1/24"]        ← 內網那一側
    port lrp-43d94f…  networks: ["172.24.4.125/24"]     ← 外網那一側
```

`aka` 後面是 Neutron 裡的名稱，所以 `day17-net` 這台 switch 就是 Day 17 建的網路。從輸出可以讀到三件事：

1. Trove guest 的 port 在 `day17-net` 上，MAC 是 `fa:16:3e:f1:17:de`，IP 是 `10.17.0.159`。
2. 同一台 switch 上有一個 `type: router` 的 port，接到 router 的 `lrp-25feab…`。
3. `day17-r` 有兩個 port：`lrp-25feab…` 在內網 `10.17.0.1/24`，`lrp-43d94f…` 在外網 `172.24.4.125/24`。

下圖把這段輸出畫成拓樸，虛線框內是 OVN 管的範圍：

![Trove guest 經 day17-net 與 day17-r 到外部網路；主機 MASQUERADE 位於 OVN 之外](../assets/diagrams/os-s4d20-topology.svg)

照著圖由左往右看，封包從 Trove VM 進 `day17-net`，經 `lrp-25feab` 進 router，再從 `lrp-43d94f` 送到 `ext-net`。router 下方的橘框是步驟 2 要找的 SNAT 規則。最下方灰框是主機上的 MASQUERADE：[Sprint 3 Day 2](sprint3-day2-openstack-resource-flow.md) 在主機加的 iptables 規則，封包從 eth0 出去前再把來源位址換成主機的 IP。它在 OVN 外面，後面的 `ovn-trace` 看不到這一段。

步驟 2、4 要用到幾個完整的識別碼，上面截短的值不能直接拿來用。Neutron 在 OVN 裡建立物件時，名稱有固定的規則（見 [Neutron 的 OVN 名稱函式](https://opendev.org/openstack/neutron/src/branch/unmaintained/2025.1/neutron/common/ovn/utils.py) 與 [DevStack 測試說明](https://docs.openstack.org/neutron/2025.1/contributor/testing/ml2_ovn_devstack.html)）：

- **router**：logical router 的名稱是 `neutron-` 加上 Neutron 的 router ID。
- **VM 的 logical port**：logical switch port 的名稱就是 Neutron port ID。`ovn-nbctl show` 每個 port 先印這個名稱，再接 `(aka <Neutron port 名稱>)`（[ovn-nbctl 原始碼的 `print_ls` 與 `print_alias`](https://github.com/ovn-org/ovn/blob/main/utilities/ovn-nbctl.c)），所以完整輸出長得像 `port <port ID> (aka trove-…)`。上面的節錄省略了 port ID，只留下 aka 的名稱；`trove-a802f2…` 是 [Trove 建 port 時](https://opendev.org/openstack/trove/src/branch/master/trove/taskmanager/models.py)取的名字，固定是 `trove-` 加上資料庫實例 ID。`ovn-trace` 要的是 port ID。
- **router 內側 port 的 MAC**：Neutron 建 logical router port 時，直接沿用那個 Neutron port 的 `mac_address`（[Neutron OVN 用戶端的 `_create_lrouter_port`](https://opendev.org/openstack/neutron/src/branch/unmaintained/2025.1/neutron/plugins/ml2/drivers/ovn/mech_driver/ovsdb/ovn_client.py)），所以用 `openstack port show` 查得到。

下面一次取好這些值。先把 `$NB show` 裡 Trove port 的 IP 填進 `VM_IP`：

!!! note "依官方文件整理，未實跑"
    來源：[OpenStackClient network 指令](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/network/v2/index.html)（`router show`、`port list` 的 `--network`、`--router`、`--fixed-ip`，以及 `port show`）

```bash
VM_IP=10.17.0.159
ROUTER_ID=$(openstack router show day17-r -f value -c id)
VM_PORT=$(openstack port list --network day17-net --fixed-ip ip-address=$VM_IP -c id -f value)
VM_MAC=$(openstack port show "$VM_PORT" -f value -c mac_address)
RTR_PORT=$(openstack port list --router day17-r --network day17-net -c id -f value)
RTR_MAC=$(openstack port show "$RTR_PORT" -f value -c mac_address)
echo "$ROUTER_ID $VM_PORT $VM_MAC $RTR_MAC"
```

`echo` 印出的四個值都不能是空的。`VM_MAC` 應該和 `$NB show` 裡 Trove port 的 MAC 相同，這是確認找對 port 最快的方法。

## 步驟 2：查來源 IP 在哪裡改寫

Trove guest 的位址 `10.17.0.159` 是私有位址，封包要出 `day17-net`，來源 IP 得先換成外網認得的位址。這個動作叫 **SNAT**（來源位址轉換）。Neutron router 設了外部閘道時可以開關 SNAT（[OpenStackClient](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/network/v2/index.html) 的 `--enable-snat`、`--disable-snat`）；開著的話，Neutron 會在 logical router 上加一條 `snat` 型別的 NAT 規則（[Neutron OVN 用戶端](https://opendev.org/openstack/neutron/src/branch/unmaintained/2025.1/neutron/plugins/ml2/drivers/ovn/mech_driver/ovsdb/ovn_client.py)），用 `lr-nat-list` 查。

指令裡的 `<router-uuid>` 填步驟 1 取到的 `$ROUTER_ID`，也就是打 `$NB lr-nat-list neutron-$ROUTER_ID`：

```bash
$NB lr-nat-list neutron-<router-uuid>
```

```text
TYPE   EXTERNAL_IP     LOGICAL_IP
snat   172.24.4.125    10.17.0.0/24
```

`LOGICAL_IP` 欄是被改寫的來源網段，`EXTERNAL_IP` 欄是改寫後的位址。這條規則讓 `10.17.0.0/24` 出站的封包改用 router 的外網位址 `172.24.4.125`，也就是步驟 1 看到 `lrp-43d94f` 上的那個位址。

Day 18 的 guest 連得到主機上的 RabbitMQ，靠的就是這條規則；不過它只負責改寫來源位址，路由與防火牆仍然要放行，連線才會通。掛了 floating IP 的 VM，規則的 `TYPE` 通常是 `dnat_and_snat`，進出兩個方向的位址都會轉換。

## 步驟 3：讀安全群組相關的 logical flow

NAT 規則存在 NB；封包實際要比對的條件，在 SB 的 logical flow 裡。封包進到 logical switch 之後，會依序通過多個 **table**，每個 table 比對條件、執行動作，這一整串處理順序叫 **pipeline**。安全群組在 pipeline 裡變成 **ACL**（存取控制規則），決定流量放不放行。

先看 `day17-net` 與 ACL 有關的行。下面節錄其中兩行：

```bash
$SB lflow-list day17-net | grep ls_in_acl | head -4
```

```text
table=7 (ls_in_acl_hint), priority=7, match=(ct.new && !ct.est), action=(...)
table=7 (ls_in_acl_hint), priority=5, match=(!ct.trk), action=(...)
```

每一行依序是 table 編號與名稱、優先權、比對條件、動作。條件裡的 `ct` 是 **conntrack**（連線追蹤）：`ct.new` 是新連線，`ct.est` 是已建立的連線，`!ct.trk` 是還沒經過連線追蹤的封包。

為什麼要追蹤連線？Neutron 的安全群組規則是有狀態的：放行了某個方向的連線，回程的封包也會自動放行（[Neutron 網路概念](https://docs.openstack.org/neutron/2025.1/admin/intro-os-networking.html)）。在 OVN 裡，Neutron 把安全群組規則寫成動作為 `allow-related` 的 ACL（[Neutron OVN 參考架構](https://docs.openstack.org/neutron/2025.1/admin/ovn/refarch/refarch.html)的範例），`allow-related` 的意思是放行這個封包以及相關的流量，例如出站連線的回應（[ovn-nb 手冊](https://www.ovn.org/support/dist-docs/ovn-nb.5.html)）。要判斷哪些封包屬於同一條連線，就得靠 conntrack。

這兩行的 table 名稱是 `ls_in_acl_hint`，作用是先替封包標好連線狀態，讓後面的 ACL table 使用；它們不對應某一條安全群組規則。想看安全群組規則本身，參考架構文件用的是 `$NB list ACL`：每筆 ACL 的 `external_ids` 帶著 `neutron:security_group_rule_id`，可以對回 Neutron 的規則。想知道某個封包實際被哪條規則處理，用下一步的 `ovn-trace`。

## 步驟 4：模擬封包經過的規則

一條條讀 logical flow 很慢：要自己串起每個 table 的條件與動作，推算同一個封包最後會走到哪裡。`ovn-trace` 把這件事交給程式做。你描述一個封包（從哪個 port 進來、MAC、IP），它照 SB 裡的規則模擬這個封包，印出沿途比對到的 table 與執行的動作，不會真的送出任何封包。

模擬的封包要描述到哪些欄位，[ovn-trace 手冊](https://www.ovn.org/support/dist-docs/ovn-trace.8.html)有說明：`inport` 是封包進來的 logical port，`eth.src`、`eth.dst` 是來源與目的 MAC；要讓 router 正常處理，還要給 `ip4.src`、`ip4.dst` 與 `ip.ttl`。這裡模擬 Trove guest 往外送到 `8.8.8.8` 的封包：來源是 VM 的 MAC 與 IP，目的 MAC 是 router 內側 port 的 MAC（也就是 `$RTR_MAC`，下面的 `fa:16:3e:27:b2:65`），因為往外的封包第一站是同網段的 router。

另外要知道一件事：手冊說明，`ovn-trace` 預設把封包當成已追蹤、已建立的連線（`trk,est`），所以下面模擬的是一條已建立連線上的封包。要模擬剛發起的新連線，加上 `--ct=new`。

照打這條指令前有兩處要換。第一，`ovn-trace` 是獨立的程式，要在 `ovn_sb_db` 容器裡直接執行，所以開頭的 `$SB` 換成 `sudo docker exec ovn_sb_db`。第二，`<vm-logical-port>` 和兩個 MAC 換成步驟 1 `echo` 印出的 `$VM_PORT`、`$VM_MAC`、`$RTR_MAC`，`10.17.0.159` 換成 `$VM_IP` 的值；運算式包在單引號裡，shell 變數不會展開，要貼上值本身。

```bash
$SB ovn-trace day17-net '
  inport=="<vm-logical-port>" &&
  eth.src==fa:16:3e:f1:17:de && eth.dst==fa:16:3e:27:b2:65 &&
  ip4.src==10.17.0.159 && ip4.dst==8.8.8.8 && ip.ttl==64
'
```

如果 `ovn-trace` 回報連不上資料庫，手冊說明可以用 `--db` 選項或 `OVN_SB_DB` 環境變數指定 SB 資料庫的位置。

完整輸出很長，下面節錄封包進入 router 之後的部分；`...` 是省略的 table，`←` 後面是說明。table 編號與優先權會隨 OVN 版本不同，讀的時候看 table 名稱與動作：

```text
ingress(dp="day17-r", inport="lrp-25feab")
  ...
3. lr_out_snat: ip4.src == 10.17.0.0/24 ... priority 153
     ct_snat(172.24.4.125);
6. lr_out_delivery: outport == "lrp-43d94f"
     output;                          ← 從外網埠送出
```

照著節錄由上往下看：

1. 第一行的 `dp="day17-r"`、`inport="lrp-25feab"`，表示封包已經通過 `day17-net`，從內側 port 進了 router。
2. `lr_out_snat` 這一級比對到來源網段 `10.17.0.0/24`，執行 `ct_snat(172.24.4.125)`，把來源 IP 改成 router 的外網位址。這就是步驟 2 那條 NAT 規則實際生效的地方。
3. `lr_out_delivery` 選定 `lrp-43d94f`，`output;` 表示封包從外網那一側送出。

下圖把整段 trace 放回處理順序，左邊是 `ovn-trace` 印出的各段，右邊是封包的來源與目的 IP 在哪裡改變：

![封包經 switch ACL 與 router 路由，再於 lr_out_snat 改寫來源 IP](../assets/diagrams/os-s4d20-trace-path.svg)

我們可以從圖上看到，來源 IP 只在橘框 `lr_out_snat` 那一級改變，前面幾段都還是 `10.17.0.159`。右側紅框是另一種可能：ACL 的動作除了放行，還有 `drop`，也就是直接丟掉封包（[ovn-nb 手冊](https://www.ovn.org/support/dist-docs/ovn-nb.5.html)）；`ovn-trace` 的詳細輸出會列出每個經過的 table 與執行的動作，封包若是被 ACL 丟掉，丟掉它的那一級就在 `day17-net` 的 ACL table 裡。

這就是除錯時的用法。trace 出現 `drop;`，看是哪個 table 丟的，再對照那個 table 的比對條件，同時確認你填的 port、MAC、IP 和真實封包一致；欄位填錯，模擬的就是另一個封包。trace 一路走到 `output;`，表示 OVN 的邏輯規則放行了這個封包，接下來要往下查：主機上的 OpenFlow 是否已經套用（步驟 5）、實體介面與 MTU，以及拓樸圖裡主機的 MASQUERADE。

開場那個情況，guest-agent 連的是主機上的 RabbitMQ（Day 18 的 `10.0.0.4`，port 5672），不是 `8.8.8.8`。模擬那條連線時，把 `ip4.dst` 換成 `10.0.0.4`，再加上 `tcp && tcp.dst==5672`；手冊說明模擬的封包用 OVN 的邏輯運算式描述，欄位寫法見 [ovn-sb 手冊](https://www.ovn.org/support/dist-docs/ovn-sb.5.html)。連線剛建立時的封包屬於新連線，可以搭配 `--ct=new` 各跑一次比較。

## 步驟 5：確認主機已有 OpenFlow 規則

前面看的都是資料庫裡的規則。真正處理封包的是主機上的 **br-int**：Open vSwitch 的整合橋接器，VM 的虛擬網卡都接在它上面。每台主機的 `ovn-controller` 把 SB 的 logical flow 翻成 br-int 上的 OpenFlow 規則。

先確認 br-int 上有規則。下面只數 `dump-flows` 印出幾行：

```bash
sudo docker exec openvswitch_vswitchd ovs-ofctl dump-flows br-int | wc -l
```

```text
2021
```

輸出有兩千多行，br-int 上確實有規則。行數只回答「有沒有」：如果接近零，照分層圖推論，該先查負責翻譯的 `ovn-controller`，而不是回頭改 NB 的設定。

要從兩千多行裡找跟某台 VM 有關的規則，[ovs-ofctl 手冊](https://www.openvswitch.org/support/dist-docs/ovs-ofctl.8.txt)說明 `dump-flows` 後面可以接比對條件，只印出符合的規則，例如 `dl_src=` 接上 `$VM_MAC`，列出比對這個來源 MAC 的規則。

## 想一想

1. `ovn-trace` 印出 `output;`，VM 卻仍然連不到外部服務。依拓樸圖，你接下來會查哪幾個地方？
2. NB 裡的 router 已經有 SNAT 規則，主機上卻看不到對應的處理。設定在 NB 之後還要經過哪兩次轉換？各由哪個程式負責？
3. 你替安全群組新加了一條放行 TCP 443 的規則，想用 `ovn-trace` 確認它生效。模擬的封包要多描述哪些欄位？要不要加 `--ct=new`？`ls_in_acl_hint` 那兩行能告訴你答案嗎？

## 小結

Neutron 的 network 與 router 在 OVN 裡是 logical switch 與 logical router，存在 NB；`ovn-northd` 把它們編譯成 SB 的 logical flow，各主機的 `ovn-controller` 再翻成 br-int 上的 OpenFlow。追查連線問題時，先用 `ovn-nbctl show` 和 `lr-nat-list` 對上 VM 的 port、所在的 switch、router 與 NAT 規則，再用 `ovn-trace` 模擬同一個封包：出現 `drop;` 就看是哪個 table 丟的；走到 `output;` 表示邏輯規則放行了，接著往主機的流表、介面與主機上的 NAT 查。Day 18 的 guest 能連回主機，在 trace 裡對應到的就是 `lr_out_snat` 那一行 `ct_snat(172.24.4.125)`。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [OVN architecture](https://www.ovn.org/support/dist-docs/ovn-architecture.7.html)：對照 NB、SB、northd 與 ovn-controller 的分工。
- [ovn-trace 手冊](https://www.ovn.org/support/dist-docs/ovn-trace.8.html)：查 microflow 欄位、連線追蹤假設與模擬限制。手冊對應網站目前版本，table 細節應再對照部署的 OVN 版本。
- [Neutron 2025.1 的 OVN 文件](https://docs.openstack.org/neutron/2025.1/ovn/index.html)：回到 Neutron 資源與 OVN 的整合方式。

## 下一步

Day 19 和這一章都是登入主機、一個指令一個指令查；服務一多，這樣很快就跟不上。[Day 21](sprint4-day21-observability.md) 把分散的服務紀錄集中起來，並用 Prometheus 與 Grafana 觀察服務和主機狀態。
