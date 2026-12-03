# Day 21：集中查詢服務紀錄與監控指標

一台 VM 建立失敗。你照 Day 19 的做法拿到 server UUID，接著登入主機，對 `nova_compute`、`placement_api`、`neutron_server` 的 log 一個一個 grep。單機還應付得來，但 Day 23 之後服務會分散到好幾台主機，同一個 UUID 要在每台機器上各搜一次。

另一種問題更麻煩：根本沒有錯誤。磁碟每天少一點、某個服務悄悄停止回報，在有人建 VM 失敗之前，沒有任何一行 log 會提醒你。這種問題要看的是數值怎麼隨時間變化，不是某一筆事件。

Day 20 用 OVN 的規則追一個封包怎麼走；這一章換個方向，把整座雲的數值和事件收到同一個地方：先把兩條收集路徑接好，確認數值和事件都進得來，再用 UUID 實際搜一次 log。讀完之後，遇到圖表空白、監控對象顯示 down、或 UUID 搜不到東西，你能判斷問題卡在收集、儲存還是查詢介面，也知道每一段用哪個指令檢查。

## 兩種問題，兩條收集路徑

開場的兩件事，對應到兩種資料。

「磁碟還剩多少」「RabbitMQ 佇列積了幾則訊息」是數值，每隔一段時間量一次，連起來就是趨勢。這種資料叫**指標（metric）**。「這台 VM 在哪台主機 claim 資源成功」是一筆事件，有時間、有內容，這就是你在 Day 19 grep 過的 **log**。

兩種資料的收集方式不同。指標由 **Prometheus** 定期去問 **exporter**：exporter 是把主機或服務的狀態轉成 Prometheus 格式的程式，在一個 HTTP 埠上等著被讀取。Kolla 替主機和部分服務各部署了對應的 exporter。log 則由 **Fluentd** 讀各容器寫出的 log 檔，主動轉送到 **OpenSearch** 儲存。

存好的資料各有一個網頁介面可以查：指標用 **Grafana**，它把 Prometheus 裡的數值畫成圖表；log 用 **OpenSearch Dashboards**，它是 OpenSearch 的搜尋網頁，可以輸入關鍵字、依時間篩選。

下面這張圖把兩條路徑上下排開，由左到右是資料流向，橘色標籤是本章哪一步在檢查那一站：

![上排是指標路徑：主機與各服務經 exporter 被 Prometheus（9091 埠）抓取，再由 Grafana（3000 埠）查詢，步驟 2 檢查 Prometheus、步驟 4 檢查 Grafana。下排是 log 路徑：各容器的 log 檔由 Fluentd 讀取並轉送到 OpenSearch（9200 埠），再由 OpenSearch Dashboards（5601 埠）查詢，步驟 3 和 6 檢查 OpenSearch、步驟 6 檢查 Dashboards](../assets/diagrams/os-s4d21-two-paths.svg)

從圖上可以看到兩件事。第一，兩條路徑都分成收集、儲存、查詢三段，任何一段斷掉，最右邊的畫面都會是空的。所以看到圖表空白，先往左查：儲存那一站有沒有資料，再看介面連不連得到它。第二，灰色的儲存站是本章檢查的重點，Prometheus 有沒有抓到、OpenSearch 有沒有收到，都有指令可以直接問。

## 開始之前

除了步驟 4 的 SSH 轉送在你自己的電腦上執行，這一章的指令都在單機 Kolla 主機上執行，用前幾章同一個 SSH 登入的帳號。`kolla-ansible` 指令要先進入 Kolla 的虛擬環境，`openstack` 指令要先載入管理員的 openrc（`/etc/kolla/admin-openrc.sh`）。

指令裡的 `10.0.0.4` 是這台主機的管理位址，照打時換成你自己的。OpenSearch 的索引會持續寫入磁碟，開始前先看一下 `/var/lib/docker` 所在的分割區還有多少空間。

## 步驟 1：啟用收集服務

在 `globals.yml` 打開三個開關，再部署對應的元件。`enable_central_logging` 會讓 Kolla 一併部署 OpenSearch 和 OpenSearch Dashboards；Fluentd 原本就在跑，它的設定屬於 `common` 這個 tag，所以 tag 清單裡要帶上 `common`，讓 Fluentd 改把 log 送進 OpenSearch：

```bash
sudo tee -a /etc/kolla/globals.yml << 'EOF'
enable_prometheus: "yes"
enable_grafana: "yes"
enable_central_logging: "yes"
EOF
source ~/kolla-venv/bin/activate
kolla-ansible deploy -i ~/all-in-one --tags prometheus,grafana,common,opensearch
```

`tee -a` 會把內容附加在檔尾。如果你之前已經寫過其中某個開關，重跑會在 `globals.yml` 留下重複的 key，執行前先打開檔案看一下。`source ~/kolla-venv/bin/activate` 只對目前這個終端機有效，換了新的終端機，跑 `kolla-ansible` 之前要再執行一次。另外留意 tag 清單裡沒有 `rabbitmq`，步驟 2 會再回來談這件事。

部署結束時看最後的 `failed=0`。這只表示 Ansible 的部署工作都完成了，資料有沒有真的流進來，要靠接下來兩步確認。

## 步驟 2：確認 Prometheus 抓得到指標

Prometheus 把每一個要去抓的 exporter 端點叫做 **target**。它的 API 會列出所有 target 和最近一次抓取的結果。Kolla 把 Prometheus 放在 `9091` 埠，並加上 basic auth：帳號是 `admin`，密碼是 `passwords.yml` 裡的 `prometheus_password`。下面先把密碼取到 `PW`，再統計各種狀態的 target 有幾個：

```bash
PW=$(sudo grep '^prometheus_password:' /etc/kolla/passwords.yml | awk '{print $2}')
curl -s -u admin:$PW http://10.0.0.4:9091/api/v1/targets \
  | python3 -c "import sys,json,collections; \
    t=json.load(sys.stdin)['data']['activeTargets']; \
    print(collections.Counter(x['health'] for x in t))"
```

```text
Counter({'up': 36, 'down': 1})
```

這裡共有 37 個 target，36 個 `up`，1 個 `down`。target 的數量取決於你啟用了哪些服務，你的數字和這裡不同是正常的，要看的是有沒有 `down`。`up` 表示最近一次抓取成功；`down` 的意思要看清楚：依 [Prometheus 對 target 的定義](https://prometheus.io/docs/concepts/jobs_instances/)，它表示「這次抓取失敗」，問題可能在 exporter、埠、認證，也可能是被監控的服務本身。

上面那 1 個 `down` 是 RabbitMQ 的 target。依 Kolla 的預設設定，RabbitMQ 指標的抓取埠是 `15692`（[group_vars 的 `rabbitmq_prometheus_port`](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/group_vars/all.yml#L710)）。下面這張圖把這個 target 和 RabbitMQ 本身拆開來看：

![左側兩個橢圓是 Prometheus 和 Nova 各元件。Prometheus 對 rabbitmq 容器的 15692 埠抓取失敗，記為 down；依 Kolla 預設值推斷，可能原因是 rabbitmq_prometheus plugin 還沒套用。Nova 各元件透過 RPC 連到同一個容器裡的 RabbitMQ 本體，這條路和抓取是兩件事](../assets/diagrams/os-s4d21-target-down.svg)

從圖上可以看到，同一個 rabbitmq 容器裡有兩件事：Prometheus 抓的是 `rabbitmq_prometheus` plugin 開出的埠，Nova 各元件收發 RPC 用的是 RabbitMQ 本體。抓取失敗只說明前一段有問題，RabbitMQ 本體的狀況要另外用 Day 19 的 `rabbitmqctl list_queues` 看。依 Kolla rabbitmq role 的[預設值](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/rabbitmq/defaults/main.yml)，一個可能的原因是 plugin 還沒套用到既有的容器，追查與處理見[疑難排解：RabbitMQ target 持續 down](#mine-3)。

在你自己的環境裡，要知道是哪一個 target 在 down，可以把狀態為 `down` 的項目連同抓取網址和錯誤訊息一起列出來。`scrapeUrl`、`lastError` 是 targets API 回傳的欄位，`lastError` 會寫出這次抓取失敗的原因：

!!! note "依官方文件整理，未實跑"
    來源：[Prometheus HTTP API：Targets](https://prometheus.io/docs/prometheus/latest/querying/api/#targets)

```bash
curl -s -u admin:$PW http://10.0.0.4:9091/api/v1/targets \
  | python3 -c "import sys,json; \
    t=json.load(sys.stdin)['data']['activeTargets']; \
    [print(x['scrapePool'], x['scrapeUrl'], x['lastError']) for x in t if x['health']=='down']"
```

這條指令沿用上一個區塊取到的 `PW`，要在同一個終端機執行。

另一個常見狀況是 cAdvisor（收集各容器 CPU、記憶體用量的 exporter）的容器 `prometheus_cadvisor` 一直重啟。如果它的 log 出現 `inotify_init: too many open files`，照[疑難排解](#mine-1)調整主機限制。

## 步驟 3：確認 log 進了 OpenSearch

OpenSearch 把資料存在 **索引（index）** 裡，每個索引是一批可以一起搜尋的文件。Kolla 每天開一個新的 log 索引，名稱是 `flog-` 加上日期（Fluentd 輸出設定用的是 [`logstash_format true`](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/common/templates/conf/output/01-es.conf.j2)）。先問 OpenSearch 自己的健康狀態，再列出名稱含 `flog` 的索引：

```bash
curl -s http://10.0.0.4:9200/_cluster/health?pretty | grep status
curl -s http://10.0.0.4:9200/_cat/indices | grep flog
```

```text
"status" : "yellow",
yellow open flog-2026.07.12  ... 3857
```

先看第一行的 `yellow`。OpenSearch 會替每份資料準備一份副本，放在另一個節點上；單機只有一個節點，副本沒有地方放，狀態就停在 yellow，主要的那份資料仍然可以讀寫。要是出現 `red`，代表有主要資料無法使用，那就要先處理（三種顏色的定義見 [OpenSearch Cluster Health API](https://docs.opensearch.org/latest/api-reference/cluster-api/cluster-health/)）。

第二行是當天的索引 `flog-2026.07.12`。`_cat/indices` 預設會印出 health、status、index、uuid、pri、rep、docs.count、docs.deleted、store.size、pri.store.size 十個欄位（見 [OpenSearch CAT indices](https://docs.opensearch.org/latest/api-reference/cat/cat-indices/)），這份輸出是節錄，省略了中間和後段的欄位，依欄位位置判斷，留下的 `3857` 是 docs.count，也就是這個索引收進來的 log 筆數。

輸出沒有欄名，自己對欄位容易數錯。加上 `v` 會印出欄名，`h` 只留下指定的欄位：

!!! note "依官方文件整理，未實跑"
    來源：[OpenSearch CAT indices](https://docs.opensearch.org/latest/api-reference/cat/cat-indices/)

```bash
curl -s "http://10.0.0.4:9200/_cat/indices/flog-*?v&h=index,docs.count"
```

索引按日期分，Fluentd 只寫入當天的索引（[`logstash_format`](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/common/templates/conf/output/01-es.conf.j2) 依日期決定索引名稱），換日之後舊索引就不再增加。要確認 Fluentd 還在送，看的是當天那個索引：隔幾分鐘再查一次，當天的文件數一直不動，才懷疑 Fluentd。

## 步驟 4：從本機瀏覽器打開 Grafana

Grafana 用 `3000` 埠，OpenSearch Dashboards 用 `5601` 埠（見 [Kolla-Ansible 2025.1 的預設設定](https://raw.githubusercontent.com/openstack/kolla-ansible/2025.1-eom/ansible/group_vars/all.yml)）。這兩個服務聽在主機的管理位址上，從自己電腦的瀏覽器連，需要一條 SSH 轉送；如果你的電腦本來就連得到管理網路，可以跳過轉送，直接用管理位址開。

先在 Kolla 主機上取出兩個網頁介面的登入密碼。Grafana 的帳號是 `admin`，密碼是 `grafana_admin_password`；OpenSearch Dashboards 的帳號是 `opensearch`，密碼是 `opensearch_dashboards_password`，兩個 key 都在 `passwords.yml`：

!!! note "依官方文件整理，未實跑"
    來源：[Kolla-Ansible 2025.1 的 passwords.yml](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/etc/kolla/passwords.yml)、[2025.1 集中式 log 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/central-logging-guide.html#opensearch-dashboards)

```bash
sudo grep -E '^(grafana_admin_password|opensearch_dashboards_password):' /etc/kolla/passwords.yml
```

接下來的 SSH 轉送在**你自己電腦**的終端機執行，不是在 Kolla 主機上。SSH 金鑰和 VM 公網 IP 沿用 [Day 13](sprint4-day13-skyline.md#open-skyline) 的設定，把角括號換掉，兩處 `10.0.0.4` 換成 VM 的管理私有 IP：

!!! note "依官方文件整理，未實跑"
    來源：[OpenSSH ssh(1) 手冊](https://man.openbsd.org/ssh.1)

```bash
ssh -N -T -o ExitOnForwardFailure=yes \
  -i "<SSH金鑰絕對路徑>" \
  -L localhost:3000:10.0.0.4:3000 \
  -L localhost:5601:10.0.0.4:5601 \
  "azureuser@<VM公網IP>"
```

`-L` 把本機的埠接到主機上的對應埠，`-N` 表示只做轉送、不開 shell。`ExitOnForwardFailure=yes` 讓本機埠已經被占用時直接結束，而不是看起來連上了卻轉送不了；遇到這種情況，先到舊的終端機按 `Ctrl+C` 結束舊的轉送再重跑。這個終端機要一直開著，練習結束後同樣按 `Ctrl+C` 關掉。

瀏覽器開 `http://localhost:3000`，用 `admin` 和剛才取出的 `grafana_admin_password` 登入。Grafana 自己不存資料，它從**資料源（data source）**讀資料，所以先打開資料源頁：在左側選單點 Connections，再點 Data sources，也就是截圖上方路徑顯示的那一頁。

![Grafana 資料源頁列出 Prometheus 與 OpenSearch 兩個資料源](../assets/screenshots/day21-grafana-datasources.png)

畫面上有兩個資料源，是 Kolla 部署時透過 Grafana API 建好的（見 grafana role 的 [post_config.yml](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/grafana/tasks/post_config.yml)）：`opensearch` 指向 `http://10.0.0.4:9200`，`Prometheus` 指向 `http://10.0.0.4:9091`，正好是步驟 2、3 查過的兩個埠。這表示 Grafana 知道去哪裡讀資料；某張圖有沒有線，還要看提供那項指標的 target 在步驟 2 是不是 `up`。

這一章在 Grafana 做到資料源為止，確認它讀得到兩個儲存站。要開圖表看趨勢，得有 dashboard：依 [Kolla 的 Grafana 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/grafana-guide.html)，放在 `{{ node_custom_config }}/grafana/dashboards/` 的 dashboard JSON 檔，部署時會匯入 Grafana 的 General 資料夾。有了圖表之後，建議由下往上看：先看主機的磁碟與記憶體，再看各服務是否存活，最後才看 API 錯誤率和佇列長度。

## 步驟 5：讓 Skyline 接上 Prometheus

Day 13 提過，Skyline 的設定是在部署當下依照雲裡已經有哪些服務產生的，Prometheus 裝好之後，要再跑一次 `--tags skyline`，Skyline 的監控頁面才會更新。現在 Prometheus 已經在跑，回到 Kolla 主機，重新部署 Skyline，讓它取得 Prometheus 的 endpoint 和認證資料。

動手前先確認 Day 15 加進 `globals.yml` 的 `ceph_rgw_swift_compatibility: "false"` 還在。Skyline 的設定範本會讀這個變數，少了它，這次重新產生設定時物件儲存的路徑會和 Day 15 不一致。用 `grep` 找出這一行：

!!! note "依官方文件整理，未實跑"
    來源：[GNU grep 手冊](https://www.gnu.org/software/grep/manual/grep.html)；變數值見 [Day 15](sprint4-day15-object-storage-rgw.md)

```bash
grep -n '^ceph_rgw_swift_compatibility' /etc/kolla/globals.yml
```

印出的那一行要和 Day 15 寫入的值相同；什麼都沒印出來，就照 Day 15 補上再部署。如果這是新開的終端機，先 `source ~/kolla-venv/bin/activate`：

```bash
kolla-ansible deploy -i ~/all-in-one --tags skyline
```

部署成功後，打開 Day 13 提過的 Skyline 監控頁面，看是否能載入資料。

## 步驟 6：用 UUID 跨服務搜尋

回到開場的情境：拿一個 UUID，一次搜遍所有服務的 log。這一步在 Kolla 主機上以管理員身分執行。先建一台測試 VM、取得它的 UUID，再對 OpenSearch 查詢。查詢用的是 `Payload` 欄位，也就是每筆 log 的訊息本文。

指令假設 Day 17 建的 `day17-net`，以及 `cirros` 映像和 `m1.tiny` 規格都還在。如果已經有一台叫 `obs-vm` 的 VM，先確認它是不是之前練習留下的，避免建出兩台同名 VM：

```bash
# 開一台 VM,拿它的 UUID
VM=$(openstack server create obs-vm --flavor m1.tiny --image cirros --network day17-net -f value -c id)
sleep 20
# 用 UUID 在所有服務的 log 裡一次搜(Day 19 的技巧 × 集中式)
curl -s http://10.0.0.4:9200/flog-*/_search -H 'Content-Type: application/json' \
  -d "{\"query\":{\"match_phrase\":{\"Payload\":\"$VM\"}},\"size\":5}" \
  | python3 -c "import sys,json; \
    d=json.load(sys.stdin); \
    print('命中', d['hits']['total']['value'], '筆'); \
    [print(' ', h['_source']['Payload'][:80]) for h in d['hits']['hits']]"
```

幾個地方說明一下。`flog-*` 讓查詢涵蓋所有日期的 log 索引。`match_phrase` 要求整串 UUID 依序出現，不會因為只對到 UUID 的一小段就算命中。`size` 是 5，所以最多只傳回 5 筆內容，但 `hits.total` 會告訴你總共有幾筆符合。`sleep 20` 是留給 VM 開始建立、log 被送進索引的時間；如果搜不到，先等一下再查一次，再檢查 UUID 和索引名稱。如果 `server create` 那一行印出錯誤，`VM` 會是空字串，後面的查詢就不是在找這台 VM，要先處理建立失敗的原因。

以下是搜尋結果的節錄：

```text
命中 19 筆
  [instance: ee9d0bd4-…] Claim successful on node openstack-lab
  10.0.0.4 "GET /allocations/ee9d0bd4-…" status: 200
  10.0.0.4 "PUT /allocations/ee9d0bd4-…" status: 204
```

第一行說總共有 19 筆 log 提到這個 UUID。下面三行來自兩個服務：`Claim successful on node openstack-lab` 是 Nova compute 在主機上替這台 VM 保留資源，`/allocations/` 的 GET 和 PUT 是 Placement 收到的資源配置請求。Day 19 要分別到兩個容器 grep 才看得到的東西，這裡一次查詢就並排出現。

19 筆裡只取回了 5 筆，要看完整的經過，就把 `size` 加大，或改用下面的 Dashboards 依時間排列。如果要追的是某一次 API 請求，而不是整台 VM，改用 Day 19 的 request-id 搜尋，範圍會小很多。

同樣的查詢也可以在網頁上做。瀏覽器開 `http://localhost:5601`（步驟 4 的 SSH 轉送要開著），用 `opensearch` 和步驟 4 取出的 `opensearch_dashboards_password` 登入。第一次登入要先建立 index pattern，告訴 Dashboards 要查哪些索引：填 `flog-*`，時間欄位選 `@timestamp`。完整步驟見 [2025.1 集中式 log 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/central-logging-guide.html#opensearch-dashboards)。接著到 Discover 頁，選好時間範圍，搜尋 UUID：

![OpenSearch Dashboards 的 Discover 頁以 VM UUID 過濾，結果列出多筆來自不同 programname 的服務紀錄](../assets/screenshots/day21-opensearch-uuid.png)

截圖搜的是另一台 VM 的 UUID，index pattern 也寫成 `f*log-*`；這個寫法同樣涵蓋 `flog-` 開頭的索引，你照上面填 `flog-*` 即可。上方的長條圖是每分鐘命中幾筆，下方每一列是一筆 log。`programname` 欄位記的是這筆 log 來自哪個程式，截圖裡有 `placement-api`、`neutron-server`、`nova-api` 三個服務：同一個 UUID 出現在 Placement 的 allocations、Neutron 的 ports 查詢和 Nova 的 API 請求裡。照這一欄看，就知道這個 UUID 碰過哪些服務。

搜不到東西時，先看右上角的時間範圍有沒有涵蓋建 VM 的時間。時間對了還是沒有，再分辨是這個服務本來就不會記下 UUID，還是 Fluentd 還沒把 log 送進來；後者回到步驟 3，看當天索引的文件數有沒有增加。

練習結束後，用 `openstack server delete obs-vm` 刪掉測試 VM。

## 疑難排解

### cAdvisor 持續重啟並回報 inotify 限制 {#mine-1}

`inotify` 是 Linux 讓程式監看檔案變化的機制，每個使用者能建立的監看數量有上限。cAdvisor 要監看每一個容器，主機上的容器一多，就可能用完這個上限，log 會出現 `inotify_init: too many open files`。先在 `prometheus_cadvisor` 的 log 確認是這個訊息，再提高限制並重啟這個容器：

```bash
echo 'fs.inotify.max_user_instances=1024' | sudo tee /etc/sysctl.d/99-inotify.conf
echo 'fs.inotify.max_user_watches=524288' | sudo tee -a /etc/sysctl.d/99-inotify.conf
sudo sysctl -p /etc/sysctl.d/99-inotify.conf
sudo docker restart prometheus_cadvisor
```

寫進 `/etc/sysctl.d/` 的設定在主機重開後仍然有效。如果重啟的原因是別的訊息，例如記憶體不足，調這兩個值沒有用，要照實際的錯誤處理。

### RabbitMQ target 持續 down {#mine-3}

步驟 2 那個 down 的 target 要抓 RabbitMQ 容器 `15692` 埠上的指標，這個埠由 RabbitMQ 的 `rabbitmq_prometheus` plugin 提供。依 Kolla rabbitmq role 的預設值，`enable_prometheus` 為 `yes` 時，role 會把這個 plugin 寫進容器的 `enabled_plugins` 設定檔。步驟 1 的 tag 清單沒有 `rabbitmq`，那次部署沒有執行 rabbitmq role，所以一個可能的原因是既有的容器還沒套用新的 plugin 清單。先用步驟 2 列出 down target 的指令看 `lastError`，確認錯誤是連不上 `15692` 埠，再照下面做。

做法是只重新部署 rabbitmq 這個 role。依 role 的 handler 與 restart 任務，設定檔有變化時會重啟 rabbitmq 容器。重啟期間，各服務應該會暫時連不上 RabbitMQ（這是推論），挑沒有人在建立或刪除資源的時候做：

!!! note "依官方文件整理，未實跑"
    來源：Kolla-Ansible 2025.1 rabbitmq role 的[預設值](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/rabbitmq/defaults/main.yml)（`rabbitmq_enable_prometheus_plugin` 與 `rabbitmq_plugins`）、[handler](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/rabbitmq/handlers/main.yml)、[restart 任務](https://github.com/openstack/kolla-ansible/blob/2025.1-eom/ansible/roles/rabbitmq/tasks/restart_services.yml)

```bash
kolla-ansible deploy -i ~/all-in-one --tags rabbitmq
```

完成後回到步驟 2，再跑一次統計指令或列出 down target 的指令，看 RabbitMQ 的 target 是否變成 `up`。在 target 修好之前，佇列狀況照樣可以用 Day 19 的 `rabbitmqctl list_queues` 查。

## 想一想

1. 某個 target 是 down，但 VM 照樣建得起來。你會先查被監控的服務，還是抓取的埠和認證？用哪個指令把兩者分開？
2. 搜尋某個 UUID 沒有結果，在斷定 Nova 沒處理這台 VM 之前，你要先排除哪兩種可能？
3. 同一台 VM 有 19 筆 log，查詢只傳回 5 筆。這 5 筆夠回答「VM 在哪台主機 claim 資源」嗎？夠回答「VM 從建立到 ACTIVE 經過了哪些服務」嗎？

## 小結

指標和 log 回答的是不同的問題：Prometheus 定期抓數值，看出狀態與趨勢；Fluentd 把事件送進 OpenSearch，讓你用 UUID 一次追到跨服務的紀錄。兩條路都分成收集、儲存、查詢三段，部署完成之後，用 targets API 確認抓取、用索引的文件數確認匯入，再到 Grafana 或 Dashboards 查詢。畫面是空的，就從右往左一段一段查。集中查詢省掉的是逐台登入的時間，讀懂結果仍然要靠 Day 19 對各服務分工的理解。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [Kolla-Ansible 2025.1 Prometheus 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/prometheus-guide.html)：查看 exporter、認證與抓取設定。
- [Kolla-Ansible 2025.1 集中式 log 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/central-logging-guide.html)：對照索引、保留期限、Discover 與 Fluentd 設定。
- [Kolla-Ansible 2025.1 Grafana 指南](https://docs.openstack.org/kolla-ansible/2025.1/reference/logging-and-monitoring/grafana-guide.html)：查登入與資料源設定。
- [Prometheus 概念導覽](https://prometheus.io/docs/introduction/overview/)：理解時間序列與抓取模型。

## 下一步

[Day 22](sprint4-day22-upgrade-backup.md) 要更新服務映像、演練資料庫還原。更新前後各看一次這一章的 targets 狀態與 log，就能比較服務在更新之後有沒有回到原來的樣子。
