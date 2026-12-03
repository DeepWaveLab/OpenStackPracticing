# Day 34：從 Nova 的稽核事件追查 VM 操作

Day 33 之後，carol 這樣的同事可以用公司帳號登入 OpenStack，在 `team-sso` 裡開關 VM。能操作的人變多，就會遇到這種問題：專案裡一台 VM 不見了，有人來問是誰送出的刪除要求、什麼時候送的。

Nova 的一般 log 也查得出來，但要從好幾種訊息裡湊出使用者、URL 和結果，每個服務的寫法還不一樣，換個人查就換一種湊法。這一章替 Nova API 加上稽核事件：每個 API 請求都留下一筆欄位固定的紀錄，再經過 Day 21 的 Fluentd 送進 OpenSearch。讀完這章，你拿到一筆事件時，能說出誰送了什麼操作、對哪個資源、結果走到哪一步；查不到事件時，也知道該先查容器設定、Nova log 還是 OpenSearch。

## 一筆稽核事件長什麼樣

先看這章最後要讀懂的東西。下面是 Nova log 裡一筆稽核事件，把欄位整理成一欄一行：

!!! note "只保留關鍵片段"
    這是整理過的欄位節錄，不是原始 JSON；user 與 target 的 ID 經過截短，`誰`、`對誰` 是加上的中文標註。

```text
typeURI    : http://schemas.dmtf.org/cloud/audit/1.0/event
action     : read
outcome    : pending
eventTime  : 2026-07-16T12:58:09
誰(initiator): user=1384190d... @ 172.17.0.2
              agent=cluster-api-provider-openstack
對誰(target) : /v2.1/servers/9d978419-...
```

第一行的 `typeURI` 指向一份格式規格，叫 **CADF**（Cloud Auditing Data Federation），是描述雲端稽核事件的標準。只要服務都照它記，「誰刪了這台 VM」和「誰改了這條網路」就能用同一套欄位查。從上往下讀這筆事件：

- `action=read`：操作類型，這筆是讀取。刪除會記成 `delete`，建立是 `create`。
- `outcome=pending`：這筆事件記下時，結果還沒出來。它是請求剛進來時寫的，不是最後的成敗。
- `eventTime`：事件時間，查詢時用它縮小範圍。
- `initiator`：送出請求的一方。`user=` 後面是 Keystone 的 user ID，`@` 後面是來源 IP；`agent` 是用戶端自己報上的 user-agent。這筆的 `cluster-api-provider-openstack` 是 [Day 7](sprint3-day7-magnum-capi-driver.md) 介紹過的 CAPO 的名字，所以這筆讀取可能是 CAPO 送的；但 user-agent 是用戶端自己填的字串，要確定是誰，還是以 user ID 對照 Keystone。
- `target`：請求針對的資源，這裡是一台 VM 的 API 路徑，路徑裡帶著 VM 的 UUID。

`pending` 這一點要先記住。OpenStack 的 API 常常先接受要求、回應呼叫端，再交給背景服務慢慢做；就算查到 `action=delete`，也只表示 Nova API 收到了刪除要求，VM 是不是真的刪掉，要另外對照 API 回應與資源狀態。

## 事件從哪裡來，又怎麼進 OpenSearch

上面那筆事件不是 Nova 本來就會寫的。Nova API 處理請求時，會依序經過一串處理元件，其中一個元件負責產生稽核事件；它產生的事件還要有人送去 log，Fluentd 才收得到。下圖把這條路畫成四段，左邊兩段是這章要設定的，右邊兩段 Day 21 已經接好：

![Nova API 的 audit middleware 產生事件，log driver 寫進 nova-api.log，Fluentd 收集後送到 OpenSearch；第二段與第四段下方各有一個檢查點](../assets/diagrams/os-s5d34-events.svg)

照著圖從左往右看四段：

1. **Middleware** 是 API 處理請求時經過的中介程式。產生事件的是 `keystonemiddleware.audit`，常簡稱 audit middleware，它讀取已經驗證過的身分和請求內容，組成 CADF 事件。
2. **Notification driver** 決定事件送去哪裡。這章選 `log`，事件會寫進 `nova-api.log`。
3. Fluentd 收集 Nova 的 log，這是 Day 21 接好的。
4. OpenSearch 存下這些 log，讓你用 VM 的 UUID 查詢。

圖下方的兩個檢查點把問題切成兩半：Nova log 裡有沒有事件、OpenSearch 查不查得到。前一個沒有，問題在 Nova；前一個有、後一個沒有，問題在收集那一段。

## 開始之前

你需要 Day 21 的 Fluentd、OpenSearch 與 OpenSearch Dashboards，而且查得到一般的 Nova log；連一般 log 都查不到，先回 Day 21 修好收集那一段。設定與部署都在 Kolla 的部署主機上，用管理員身分操作。

這章練的是看懂稽核設定與事件；`config.json` 怎麼改只走讀，沒有修改內容與套用指令，完整寫法見 [Kolla Images API 文件](https://docs.openstack.org/kolla/2025.1/admin/kolla_api.html)。

## 設定走讀：替稽核事件指定 log driver

Day 28 為了計量，把各服務的通知 driver 設成 `messagingv2`，通知送進 RabbitMQ 給 Ceilometer，不會寫進 log。稽核事件要讓 Fluentd 收到，得寫進服務的 log。

audit middleware 有自己的通知設定段，可以只替稽核事件指定 driver，不動原本的計量通知。這段寫進 Nova 的設定覆寫，也就是 Kolla 的 `/etc/kolla/config/nova.conf` 這類位置（支援的位置見 [Kolla-Ansible 的服務設定說明](https://docs.openstack.org/kolla-ansible/2025.1/admin/advanced-configuration.html#openstack-service-configuration-in-kolla)）：

```ini
[audit_middleware_notifications]
driver = log
```

覆寫檔改好之後，要讓 Kolla 重新產生 Nova 的設定。Kolla-Ansible 用 `reconfigure` 套用服務設定的變更：

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 2025.1 Operating Kolla](https://docs.openstack.org/kolla-ansible/2025.1/user/operating-kolla.html)

```bash
kolla-ansible reconfigure -i INVENTORY
```

`INVENTORY` 換成你部署時用的 inventory 檔。順序要記住：先用 reconfigure 套用 `nova.conf` 的設定，下一節才手改 `config.json`；手改之後再跑 reconfigure，加上的兩筆會被蓋掉。

設好之後，稽核事件走 `log`，Ceilometer 要的服務通知照樣走 `messagingv2`。這是兩條各自的路，不是同一批事件複製成兩份；[keystonemiddleware 的 audit 指南](https://docs.openstack.org/keystonemiddleware/2025.1/audit.html)舉的正好就是這個例子：服務通知已經送進佇列，稽核另外寫 log。

## 設定走讀：讓 audit filter 進到 Nova 容器

### filter 要放在 pipeline 的哪裡

Nova API 的 **pipeline** 是請求依序經過的一串處理元件，定義在 `api-paste.ini`；pipeline 裡每個元件稱為 **filter**。audit 這個 filter 要放在 `authtoken` 後面：`authtoken` 先驗證 token、把使用者身分放進請求，audit 才拿得到 initiator 的 user ID。

!!! note "只保留關鍵片段"
    本節的區塊都是片段，不能照打：pipeline 的 `...` 是其他既有元件，兩段 `config.json` 是檢查結果的摘要；`config.json` 的格式見 [Kolla Images API](https://docs.openstack.org/kolla/2025.1/admin/kolla_api.html)。

```text
... authtoken audit keystonecontext osapi_compute_app_v21
             ↑ 插在 authtoken(確認身分)之後
```

`audit` 這個名字對應到 `api-paste.ini` 裡的 filter 定義，它指定載入哪個 middleware、用哪一份對應表：

```ini
[filter:audit]
paste.filter_factory = keystonemiddleware.audit:filter_factory
audit_map_file = /etc/nova/nova_api_audit_map.conf
service_name = nova
```

`audit_map_file` 是 **audit map**，把 API 路徑對應到 CADF 的 action 與資源類型，例如 `/v2.1/servers/<uuid>` 上的 DELETE 要記成哪種操作。Nova 用的範本由 pyCADF 提供（[`nova_api_audit_map.conf`](https://github.com/openstack/pycadf/blob/master/etc/pycadf/nova_api_audit_map.conf)），檔案路徑要跟容器裡實際的位置一致。

### Kolla 只複製清單上的檔案

改好 `api-paste.ini` 後，直覺是把它放進 Kolla 的設定覆寫目錄再部署。部署可能成功、容器也正常運作，進容器一看，`api-paste.ini` 卻沒有換成你改的版本，pipeline 裡也沒有 audit。

下圖把這件事牽涉的三個位置並排：左邊是主機上準備好的檔案，右邊是容器裡的 `/etc/nova`，中間是一份清單。

![主機上的 nova.conf 經 config.json 清單複製進 nova_api 容器；api-paste.ini 不在清單上，容器裡的 api-paste.ini 不會換成主機上改好的版本](../assets/diagrams/os-s5d34-copy-list.svg)

照著圖從左往右看：`nova.conf` 經過中間的清單進了容器；`api-paste.ini` 走到清單前面就停了，因為清單上沒有它。查 nova-api 的這份清單，複製項目正是圖中間那三筆：

```text
config.json COPY: nova.conf, nova-api-uwsgi.ini, ca-certificates
```

中間這份清單叫 **`config.json`**。Kolla-Ansible 把每個服務的設定檔產生在主機的 `/etc/kolla` 底下，再掛進容器的 `/var/lib/kolla/config_files`（[兩個目錄的預設值](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/group_vars/all.yml)）；容器啟動時，由 [`kolla_set_configs`](https://docs.openstack.org/kolla/2025.1/admin/kolla_api.html) 照 `config.json` 把檔案複製到該去的位置。

照這個機制推論，清單沒列的檔案不會被複製進容器，所以只把 `api-paste.ini` 和 audit map 放在主機的覆寫目錄不會生效。這份清單由 Kolla-Ansible 的 [`nova-api.json.j2` 模板](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/roles/nova/templates/nova-api.json.j2)產生；模板裡依部署選項才加入的條件項目，不論怎麼開，都沒有 `api-paste.ini`。

接下來要把 `api-paste.ini` 和 `nova_api_audit_map.conf` 加進主機上 `config.json` 的複製清單。Kolla-Ansible 預設的 [`config_strategy` 是 `COPY_ALWAYS`](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/group_vars/all.yml)，主機上的變更要到容器下次重啟才會套用。

手改之後再跑 reconfigure，加上的兩筆會被蓋掉：Nova 的 reconfigure 任務就是重跑 deploy，會[依模板重寫 `config.json`](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/roles/nova/tasks/config.yml)。

改完後查三個地方：清單裡有沒有這兩個檔、容器裡的 `api-paste.ini` 有幾段 `[filter:audit]`、pipeline 裡 `audit` 是否排在 `authtoken` 後面。

```text
config.json COPY: ..., api-paste.ini, nova_api_audit_map.conf
容器內 filter:audit 段數: 1
pipeline: authtoken audit ...
```

三行分別對應剛才那三個檢查：清單多了兩個檔，容器裡的 `api-paste.ini` 有一段 audit filter 定義，pipeline 的順序也對。

主機上改過的 `config.json` 在容器之後每次重啟時都會照新清單複製。不過它是 Kolla 產生的檔案，下次 deploy 或 reconfigure 照模板重新產生時，加上去的兩筆可能就沒了。要長期使用，把修改放進你自己版本管理的 `nova-api.json.j2`，或做一個把 `api-paste.ini` 內建好的自訂映像檔；每次重新部署後，再用上面三個檢查和下一節的 log 確認一次。

## 判讀：從 Nova log 到 OpenSearch

設定好之後，照圖上的兩個檢查點往下看，最後回到開場的問題。

!!! note "只保留關鍵片段"
    log 行的 `...` 是截掉的事件本文；OpenSearch 的兩段是查詢結果摘要，查詢寫法見 [Day 21 步驟 5](sprint4-day21-observability.md)；建立指令省略了參數，不能原樣執行，參數照 Day 21 步驟 5 補；UUID 經過截短，換成自己的值。

### 檢查 1：Nova log 裡的 request 與 response

Nova 的 log 在容器裡的 `/var/log/kolla/nova/` 底下（`nova-api.json.j2` 模板的 permissions 段設定了這個目錄）。對一台已經存在的測試 VM 做幾次 list、show 這類讀取操作，再看 `nova-api.log`，會出現兩種事件：

```text
INFO oslo.messaging.notification.audit.http.request  ...
INFO oslo.messaging.notification.audit.http.response ...
```

每個 API 請求會留下一對事件：`audit.http.request` 在收到請求時寫，就是開頭那筆 `outcome=pending` 的事件；`audit.http.response` 在 API 回應時寫。依 [keystonemiddleware 的 audit 原始碼](https://github.com/openstack/keystonemiddleware/blob/master/keystonemiddleware/audit/__init__.py)，response 事件沿用 request 那筆事件，把 `outcome` 改成 `success`（HTTP 狀態碼 200–399）或 `failure`，並在 `reason` 記下狀態碼；兩筆的事件 `id` 相同。追查刪除時，就用 `payload` 裡的 `id` 把同一個請求的兩筆配成一對。

事件本文是一段 JSON。外層是通知本身的資訊，例如 event type；CADF 的欄位都放在 **`payload`** 底下，也就是事件資料本體。寫程式或在 OpenSearch 抽欄位時，先進到 `payload`，再取 `action`、`initiator`、`target`。在最外層找，會拿到一整排空值。

### 檢查 2：OpenSearch 收到稽核事件

沿用 Day 21 的 Dashboards 登入與 `flog-*` 索引，時間範圍設在剛才測試操作的前後，搜尋 `audit.http.request`，看命中的紀錄是不是來自 `programname=nova-api`：

```text
flog-2026.07.16 索引  →  420419 筆
查 audit.http.request  →  命中 40 筆,programname=nova-api
```

第一行是當天索引的總筆數，第二行才是重點：`audit.http.request` 有命中，而且來源是 `nova-api`，表示 Nova 的稽核事件已經走完整條路進到索引。命中幾筆會隨你的操作量和背景查詢變動，不用拿 40 筆當標準；要確認的是你剛才做的那幾次操作找得到。

### 用 VM UUID 查出刪除要求 {#step-5}

建一台可以丟掉的測試 VM，記下它的完整 UUID，刪掉，再到 OpenSearch 用 UUID 查。這一步要用有權在該專案建立與刪除 VM 的身分執行，事件裡的 initiator 就會是這個身分的 user ID。

自己照打時，建立參數可沿用 Day 21 步驟 5 的寫法，用 `-f value -c id` 把 UUID 存進變數，刪除和查詢都用它。下面是這一步的指令片段：

```bash
openstack server create audit-victim ... --wait    # 5ffbfcd0-...
openstack server delete 5ffbfcd0-...
# 從 OpenSearch 查這個 VMID 的稽核事件
```

查詢時用完整 UUID 搜尋，再依時間排序。命中 7 筆，下面列出最新的 3 筆，其餘省略：

```text
命中 7 筆含此 VMID 的稽核事件:
  12:59:14 | action=delete | user=1384190dc012 | path=/v2.1/servers/5ffbfcd0-...
  12:59:13 | action=read   | user=1384190dc012 | path=/v2.1/servers/5ffbfcd0-...
  12:59:12 | action=read   | user=1384190dc012 | path=/v2.1/servers/5ffbfcd0-...
  ...
```

由上往下讀。最上面那筆就是要找的刪除要求：`12:59:14`，`user=1384190dc012` 對這台 VM 送出 `delete`。下面兩筆 `read` 是同一個 user 在前兩秒讀取同一台 VM。[Day 19](sprint4-day19-api-request-lifecycle.md) 看過，CLI 送出真正的請求之前會先查詢資源；這兩筆讀取可能就是 `server delete` 自己先查了一次，要確定的話，用 Day 19 的 request-id 對照。

這份清單回答了「誰送出刪除要求」，還沒回答兩件事：

- 刪除有沒有完成。列出的 3 筆裡沒有對應的 `audit.http.response`，也看不到 VM 在背景被清掉的紀錄。要確認，用 delete 那筆事件的 `id` 找出它的 response，看 `outcome` 與狀態碼；再用 `openstack server show` 確認這台 VM 已經查不到。
- 是哪一個人。`user=1384190dc012` 是 Keystone 帳號。對照開頭那筆 agent 是 CAPO 的事件，它的 user ID 開頭也是 `1384190d`（那裡截短了，無法比對完整值）。這只是推測兩者可能是同一個帳號；如果真是如此，CLI 和自動化元件共用身分，光看 user ID 分不出是人還是程式。要能指認到人，每個人和每個自動化元件就得各用自己的帳號，例如 Day 33 那樣讓同事用自己的公司帳號登入。

查不到任何事件時，照圖上的檢查點倒著找：先看 OpenSearch 的時間範圍與索引，再看 `nova-api.log` 有沒有這個 UUID，最後才回頭看容器裡的 filter。Nova 沒產生事件和 OpenSearch 沒收進事件，修法完全不同。

## 疑難排解

### deploy 成功，容器卻沒有 audit filter {#mine-1}

deploy 成功、nova-api 也正常運作，pipeline 裡卻沒有 audit。先看容器裡 `/var/lib/kolla/config_files/config.json` 的複製清單：沒有 `api-paste.ini`，放進主機覆寫目錄的檔案就不會進容器。處理方式見「Kolla 只複製清單上的檔案」一節。

### 原始事件有內容，抽出的欄位卻全是空值 {#mine-2}

原始 log 明明有一整段 JSON，抽 `action`、`initiator` 卻全是空的，通常是抽錯層。CADF 欄位在 `payload` 底下，外層只有 event type 這類通知資訊。先把一筆事件的完整結構印出來看清楚，再改抽取的路徑。

### Nova log 與 OpenSearch 都沒有稽核事件 {#mine-3}

filter 已經在容器裡、pipeline 順序也對，log 卻沒有 `audit.http.request`：檢查 `[audit_middleware_notifications]` 有沒有設成 `driver = log`。Day 28 設的 `messagingv2` 是給計量用的，不會把稽核事件寫進 `nova-api.log`；少了專用的 log driver，Fluentd 就收不到。

### 重新部署後 audit 設定消失 {#mine-4}

之前查得到稽核事件，某次 deploy 或 reconfigure 之後突然沒了：如果當初是直接改 Kolla 產生的 `config.json`，deploy 或 reconfigure 照模板重新產生時，加上去的兩個檔案可能又不見了。把修改放進自己維護的部署模板或自訂映像檔，重新部署後再跑一次複製清單、filter 段數與 pipeline 三個檢查，最後用一次測試操作確認 log 裡有新事件。

## 想一想

- 你在 OpenSearch 找到某台 VM 的 `action=delete`，同事據此說「VM 已經被刪了」。你會再查哪兩樣東西，才能這樣說？
- 某次升級之後，Nova 的 `audit.http.request` 從 OpenSearch 消失了，但一般的 Nova log 還在。照這章的檢查點，你會依什麼順序找，第一個看的是哪個檔案？
- 有一筆刪除事件的 `agent` 寫著 `cluster-api-provider-openstack`，user ID 是一個多人共用的服務帳號。要能回答「是誰刪的」，帳號應該怎麼分配？

## 小結

audit middleware 放在 Nova API 的 pipeline 裡、`authtoken` 之後，把每個請求寫成 CADF 事件；`log` driver 把事件寫進 `nova-api.log`，再經 Day 21 的 Fluentd 進到 OpenSearch。在 Kolla 上，最容易漏的一步是 `api-paste.ini` 根本不在容器的複製清單裡。查到事件後，`action=delete` 加上 `pending` 只表示 API 收到刪除要求，完成與否要看 response 和資源狀態；user ID 能指到 Keystone 帳號，能不能指到一個人，取決於帳號是不是一人一個。這章只接了 Nova，其他服務、事件的保存期限與防竄改，要另外規劃。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [keystonemiddleware 2025.1 audit 指南](https://docs.openstack.org/keystonemiddleware/2025.1/audit.html)：filter 定義、pipeline 位置與獨立的通知 driver。
- [Kolla-Ansible 2025.1 的 nova-api 設定模板](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/roles/nova/templates/nova-api.json.j2)：容器啟動時實際複製哪些設定檔。
- [Kolla Images API](https://docs.openstack.org/kolla/2025.1/admin/kolla_api.html)：`config.json` 的格式、`kolla_set_configs` 的處理方式與 `COPY_ALWAYS`。
- [Kolla-Ansible 2025.1 的 group_vars/all.yml](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/group_vars/all.yml)：`config_strategy` 預設值，以及主機與容器的設定目錄。
- [Kolla-Ansible 2025.1 的 Nova 設定任務](https://github.com/openstack/kolla-ansible/blob/unmaintained/2025.1/ansible/roles/nova/tasks/config.yml)：deploy 與 reconfigure 怎麼依模板重寫 `config.json`。
- [pyCADF 文件](https://docs.openstack.org/pycadf/latest/)：CADF 事件模型，以及各服務 audit map 的來源。

## 下一步

[Day 35](sprint5-day35-sprint5-recap.md) 把 Sprint 5 的租戶、計量、復原與安全放在一起回顧：如果要把這朵雲交給另一個團隊，哪些能力已經驗過，哪些還要補上營運設計。
