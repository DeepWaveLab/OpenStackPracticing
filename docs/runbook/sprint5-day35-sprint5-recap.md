# Day 35：Sprint 5 總結——租戶、用量、復原與安全

資料團隊（team-b）下個月要正式用這朵雲，提出四個要求：每月依用量分攤費用、主機壞了 VM 要能回來、用公司帳號登入、刪錯 VM 時查得到是誰。Day 27–34 各碰過其中一部分，也各自留下還沒處理的地方。

這一章不操作環境。先把這八章串起來看一遍，再談把這朵雲交給另一個團隊時怎麼取捨，最後交代這段課程沒教、但正式使用會碰到的題目。

## 走完之後

前四章其實一直在用同一個值。team-a 在 Day 27 建立時拿到一個 project ID（開頭是 `d2b25822`），後面三章都拿它來篩選或分組。下圖上排是這個 ID 在四章各自的用途，下排是後四章各補上的一件事：

![team-a 的 project ID 在 Day 27 用來掛額度、Day 28 成為計量標籤、Day 29 篩選告警查詢、Day 30 作為費用分組；Day 31 到 34 分別補上主機故障後的重建、入口加密、公司帳號對到 project，以及追查請求者](../assets/diagrams/os-s5d35-review.svg)

照著上排從左往右看。Day 27 的額度掛在這個 ID 上，第三台 VM 被拒時，403 訊息裡寫的就是它。Day 28 的計量資料帶著同一個 ID 當標籤，所以 team-a 的用量能跟 admin、Trove 的分開。Day 29 的告警用它把查詢範圍收在 team-a，Day 30 的費用摘要再按它分組。

這就是 [Day 26](sprint4-day26-sprint5-preview.md) 說的順序：先建租戶，用量才能歸屬到部門。

下排四章各補一塊。Day 31 處理主機停掉之後 VM 在哪裡重建；Day 32 讓用戶端經由 HTTPS 入口連線；Day 33 讓公司帳號對到某個 project 的角色；Day 34 讓你從紀錄裡找出是哪個帳號送出請求。

### 看同一個結果的方式變了

剛開始看 Prometheus 時，看到一個數字，多半只會問它高不高。走完 Day 28，同一個數字要先問：它屬於哪個 project、對應哪個資源、這個資源現在還在不在。第三個問題來自 Pushgateway，它會一直保留已刪 VM 的最後一筆值，Prometheus 每次抓取都會把它記成新樣本。

費用摘要也一樣要拆開看。Day 30 的計價規則每小時只問一件事：這一期裡有沒有出現過這台 VM，也就是窗口內它的 `power_state` 有沒有非零值。所以費用摘要裡的數量是週期數的加總，不是 VM 實際跑了幾小時。

狀態欄位最容易讓人提早收工。以 Day 31 為例：主機停掉之後，兩台 VM 在 comp2 回到 ACTIVE，看起來恢復完成了。可是本地根碟的 VM 是從 image 重建的，原機上後來寫進去的資料不會跟過來；只有 boot-from-volume 的那台，是重新掛上同一顆 volume。看到 ACTIVE 之後，還要回頭比對事先寫入的測試資料。

其他章也有同樣的落差，只是位置不同：

- Day 29 的告警變成 `alarm`，還要看 notifier 有沒有收到回應、Heat 有沒有更新 stack。
- Day 33 federation 認證回 201，拿到的是還沒有專案範圍的 token；要再拿到 `team-sso` 的 token，群組角色才算生效。
- Day 34 查到 `action=delete`，那是 API 收到刪除請求，VM 有沒有刪掉，要再對照回應與 Nova 的資源狀態。

## 真的要交給另一個團隊的時候

先問對方要什麼，再決定回哪幾章。一個團隊的需求，常常只用到其中幾章。

**只要幾台測試 VM。** 回 Day 27：替對方建 project 與 member 角色，CI 用 application credential，再用額度限制台數。要先補的是額度的預設值。改用 unified limits 時，切換 Nova 的額度 driver 之前，先確認每項要限制的資源都有 registered limit，否則可能被當成額度 0。也要確認這些額度記錄的 region 跟 Nova 的 endpoint 一致；Day 27 的遷移留下 `region=None` 的記錄，就得先補齊再切換。

**要依用量分攤費用。** 回 Day 28 與 Day 30。先跟對方講好按什麼計價、計價週期多長。之後要改週期長度，記得把費率一起重新確認一次。另外要先決定哪些 `power_state` 應該計費，因為這套規則會把任何非零狀態都算進來。出第一張帳之前，還要先處理已刪 VM 的舊序列，見「[這段課程沒教的](#not-covered)」。

**要自動擴縮。** 回 Day 29。範本只跑了一輪擴縮，給真實服務用之前，要一起評估 VM 啟動時間、分開的擴縮門檻、持續條件與冷卻時間。還要提醒對方：範本以 project 分組，這個 project 只能放這一組工作負載；混放其他 VM，平均值就會被拉偏。

**要承諾故障後恢復。** 回 Day 31。先跟對方談能接受多久的中斷、哪些資料不能丟，再選儲存。資料不能丟，就要選 boot-from-volume 或共享儲存。但要提醒對方，Day 31 的 Cinder 後端放在 controller 上，本身仍是單點。主機故障的偵測與隔離，見「[這段課程沒教的](#not-covered)」。

**要從別台電腦、用公司帳號登入。** 回 Day 32 與 Day 33。入口改成 HTTPS 之後，手動覆寫過的設定不會跟著改，Day 27 的 `[oslo_limit]` 若還指向舊位址，Nova API 會回 500；別台電腦也要拿到公開的 CA 憑證，CA 私鑰不能跟著出去。Day 33 的 mapping 讓所有通過 Keycloak 驗證的人都進 `sso-users`。只想開放給某個部門，要先讓 Keycloak 把群組資訊放進 token，再在 mapping 加上比對條件。

**要能追查是誰做的。** 回 Day 34。要先提醒對方，Day 34 只接了 Nova API；帳號怎麼分配也會影響查得到什麼，見「[這段課程沒教的](#not-covered)」。

### 照著別的教學做之前

網路上的 OpenStack 教學，常用另一套計量後端 Gnocchi。Day 29 碰過：別的範例用 Gnocchi 的 metadata 選擴縮群組，但這門課的 Prometheus 資料沒有那個標籤，只好改用 project ID。Day 30 也碰過：CloudKitty 套件預設走 Gnocchi，collector 沒設對，驗證設定時就會要求 Gnocchi 才需要的欄位。

所以讀到另一份教學，先對三個地方：計量資料存在哪裡、告警查的是哪個後端、計價服務從哪裡讀用量。再確認那份教學用的 OpenStack 系列。這門課是 2025.1；CLI 與服務的版本也要對得上，細節見 Day 30。

## 這段課程沒教的 {#not-covered}

各章都碰到了下面這些題目的邊緣，但沒有往下做。前三項跟上面的交付情境關係最直接。

第一是刪掉 VM 之後的計費。Pushgateway 會一直保留已刪 VM 的最後一筆值，直到有人透過它的 API 刪除。Day 28 提到的做法，是讓資源刪除與 Pushgateway 序列的刪除同步；刪之前先確認範圍，不要刪到仍存在的 VM，計費前再核對資料是否新鮮、租戶清單是否正確。Day 28 指出了問題，沒有做成自動機制。[Prometheus 對 Pushgateway 的使用建議](https://prometheus.io/docs/practices/pushing/)寫了它為什麼會保留序列，以及什麼情境不適合用它。

第二是主機故障的自動偵測與隔離。Day 31 的主機演練是先確認來源主機已停止，再由人工送通知觸發疏散；負責自動偵測的 hostmonitor 要靠 Pacemaker／Corosync 叢集，Day 31 明確關掉了它。補上偵測之後，還要有 fencing（確實隔離來源主機），否則監控一報失聯就疏散，同一台 VM 可能在兩邊同時寫同一份儲存。可以從 [masakari-monitors 19.0.0 的 hostmonitor 說明](https://raw.githubusercontent.com/openstack/masakari-monitors/19.0.0/doc/source/hostmonitor.rst)和 [Pacemaker 2.1 的 fencing 章節](https://clusterlabs.org/projects/pacemaker/doc/2.1/Pacemaker_Explained/html/fencing.html)讀起。

第三是追查到人。Day 34 的稽核事件記下 user ID 與來源，但對方若用共用的服務帳號操作，user ID 只能指到那個帳號，指不到某一位同事。稽核本身也只接了 Nova API，Kolla 產生的 `config.json` 下次部署還可能被重新產生；其他服務的 pipeline、事件保存期限、防竄改，以及誰能讀取或刪除紀錄，都得另外設計。[Kolla-Ansible 2025.1 設定覆寫](https://docs.openstack.org/kolla-ansible/2025.1/admin/advanced-configuration.html#openstack-service-configuration-in-kolla)說明各服務的設定放哪裡，[keystonemiddleware 2025.1 audit 指南](https://docs.openstack.org/keystonemiddleware/2025.1/audit.html)說明 middleware 怎麼插進其他服務。

其餘幾項範圍比較清楚，各給一個入口。

CloudKitty 只做 rating，稅與幣別換算要交給帳務軟體，見 [CloudKitty 2025.1 文件](https://docs.openstack.org/cloudkitty/2025.1/)；Day 30 也提醒過，付款、發票、退款都不在它的範圍。

Day 32 只加密了用戶端到 HAProxy 這一段，HAProxy 到後端的加密由 `kolla_enable_tls_backend` 控制，寫在 [Kolla-Ansible 2025.1 TLS 指南](https://docs.openstack.org/kolla-ansible/2025.1/admin/tls.html)。

Day 33 為了把注意力放在 Keystone 的 mapping 與角色，選了 CLI 的 password grant。要讓使用者從 Horizon 用瀏覽器登入（WebSSO），得另外設定授權碼流程，從 [Keystone 2025.1 Federation 指南](https://docs.openstack.org/keystone/2025.1/admin/federation/configure_federation.html)的 WebSSO 設定開始。

在 Keycloak 停用帳號之後，已發出的 Keystone token 與應用憑證也要另外處理；Keycloak 這一側的使用者與工作階段管理，寫在 [Keycloak 26.0.8 管理指南](https://www.keycloak.org/docs/26.0.8/server_admin/index.html)。

## 想一想

回到開頭資料團隊的四個要求。

- 第一個月的帳單出來，team-b 說他們上週就刪掉的 VM 還在計費。你會先查 CloudKitty 的設定，還是 Pushgateway？為什麼？
- team-b 說某台 VM 磁碟上的資料一筆都不能丟。依 Day 31 的兩種根碟，你會讓這台 VM 從哪裡開機？主機停掉後，另一種根碟會留下什麼？
- 公司帳號登入開放後，發現不屬於資料團隊的人也能進 `team-sso` 開 VM。依 Day 33 的設計，要限縮誰能進來，該改 mapping 還是群組的角色指派？

## 小結

Sprint 5 從一個 project ID 開始：額度、計量、告警與費用都掛在它上面，後四章再補上故障恢復、入口加密、外部身分與追查。交給其他團隊時，先問清楚對方要什麼，只開需要的部分，並在給出承諾前補上對應的缺口：計費前先處理刪除同步，承諾恢復前先決定儲存與 fencing，開放登入前先限定 mapping 的範圍。

## 延伸閱讀

想再深入，可以從這幾份開始：

- [CloudKitty 2025.1 文件](https://docs.openstack.org/cloudkitty/2025.1/)：rating 的範圍，以及和帳務軟體的分工。
- [Nova 2025.1 evacuate 指南](https://docs.openstack.org/nova/2025.1/admin/evacuate.html)：疏散前來源主機要停止、從 image 或 volume 重建，以及共享儲存的條件。
- [OpenStack 發行資訊](https://releases.openstack.org/)：對照其他教學使用的系列與各專案版本。
- [OpenStack 官方專案團隊](https://governance.openstack.org/tc/reference/projects/)：查一個專案目前是否在 OpenStack 治理範圍內。

## 下一步

[結語](epilogue.md) 回到整門課，從建立第一台 VM 一路看到這裡，再依你目前的工作挑下一個練習。
