# PRODUCT.md — 鍋序網站內容規格

<!-- impeccable:product-schema 1 -->

> 最後更新：2026-12-06（僅文件計數與同步清單校正及 `HOURS` 兩份副本登記，只文件不重構，不改商家事實／營業時間；頁面總數：12 production language pages＝中文 6＋英文 6，另加 `404.html` 共 13 頁）
> 本檔是「內容與資料」的唯一真實來源（Single Source of Truth）。改文案、改價、補資料，先改這裡或照這裡的規則改。

## Platform

web

## 1. 網站一句話
民雄・中正大學旁的個人小火鍋「鍋序」，一個 170 元起就能吃鍋的地方。
網站任務：讓人在 Google 搜「民雄 火鍋」「中正大學 附近 火鍋」時找到它，並且在 30 秒內回答三個問題——**會不會很貴、車停哪、什麼時候開**。

## 2. 頁面與搜尋意圖
| 頁面 | 主關鍵字 | 次要關鍵字 |
|---|---|---|
| `index.html`（＋`index-en.html` 英文對應頁） | 鍋序、民雄 火鍋 | 中正大學 附近 火鍋、民雄 平價 火鍋 |
| `menu.html`（＋`menu-en.html` 英文對應頁） | 鍋序 菜單、民雄 火鍋 價位 | 民雄 素食 火鍋、民雄 小火鍋 |
| `environment.html`（＋`environment-en.html` 英文對應頁） | 鍋序 店內環境、民雄 火鍋 自助吧 | 中正大學 附近 火鍋 內用、民雄 火鍋 內用環境 |
| `visit.html`（＋`visit-en.html` 英文對應頁） | 中正大學 附近 火鍋 停車 | 民雄 火鍋 怎麼去、民雄 星期六 中午 火鍋 |
| `pot.html`（＋`pot-en.html` 英文對應頁） | 鍋序 鍋品介紹、民雄 火鍋 挑選 | 中正大學 火鍋 點什麼 |
| `guide.html`（＋`guide-en.html` 英文對應頁） | 民雄 火鍋 攻略、中正大學 附近 火鍋 | 鍋序 平價 火鍋、民雄 火鍋 怎麼吃 |

- 頁首導覽（header）實際為：**首頁 → 菜單 → 怎麼來 → 鍋品介紹 → 吃鍋指南 → 店內環境**（12 production pages：中文 6 頁此順序，英文 6 頁為對應頁面＋語言切換連結）；「營業時間」的入口是 header `.open-now--head`→`index.html#hours`（英文頁連對應英文頁的時間區）、頁尾 `.footer-hours` 三列、`.footer-note` 連 `index.html#hours`；`.footer-nav` 每檔 6 項、不含營業時間（12 production＋`404.html` 共 13 檔）。使用者決策先手仍是鍋物。
- 12 production pages 每頁只有一個 `<h1>`（`404.html` 為簡化頁，不計 production）；中文首頁 h1 內含地名（`民雄 中正大學旁的個人小火鍋`），不為了大字而犧牲關鍵字，英文首頁 h1 為對應英文標題。

## 3. 價格：唯一真實來源
**完整價目只寫在 `menu.html`／`menu-en.html` 的 `<td class="price">` 文字裡（中英兩頁同價、同為唯一真實來源）。中文首頁與英文首頁（`index.html`／`index-en.html`）只在 3 張主打鍋卡用 `circle-label` 放單價（中文 190／190／180、英文 NT$190／NT$190／NT$180），作為摘要，不列完整價目。**
菜單頁是一張純 HTML 價目表，沒有 `data-*` 價格屬性、也沒有前端試算腳本。

| 位置 | 範例 | 角色 |
|---|---|---|
| `<td class="price">` 文字 | `170` | **唯一真實來源** |

**改價 SOP（中英同步，不改數值規則）**：改 `menu.html`／`menu-en.html` 的 `<td class="price">` 數字 → `index.html`／`index-en.html` hero「170 元起」／「From NT$170」與價目牌 `board-row` 區間 → 兩首頁各 3 個 `circle-label` → `menu.html`／`menu-en.html` 內文與 figcaption 的文字價格（價位帶、換肉加肉、拼盤）→ `title`／`meta description`／`og:*` 與 JSON-LD `description` 逐頁掃價格字串（中文 index／menu／pot／guide 與英文 index-en／menu-en／pot-en／guide-en 共 8 production pages；pot 兩頁 title／og 刻意引導看菜單頁）→ JSON-LD `priceRange`（上列 8 頁同值；environment／visit 中英兩頁與 404 無 `priceRange`）→ `pot.html`／`guide.html`／`pot-en.html`／`guide-en.html` 內文價位帶 → 內容有改才同步 `sitemap.xml` 對應頁 `lastmod`（sitemap 共 12 production URLs，404 不在內；本輪純文件計數校正不 bump）。

### 3.1 換肉與加肉通則
豬肉為底價；牛肉 +10、羊肉 +10、雞肉不加價；加肉 +30。素食三款不分選肉，價格即表定價。

### 3.2 價位帶（誠實揭露，不要拿掉）
170–250，**16 種鍋物中 10 種是 190**。文案一律寫「170 元起，多數 190」，不可只寫「170 元起」；英文頁須以對等 NT$ 字串同步（如「From NT$170」「Mostly NT$190」），數值不得改動，也不得只更新中文頁。

## 4. 營業時間：以 Google 商家檔案為權威源
| 星期 | 時間 |
|---|---|
| 一～五 | 17:00–21:30 |
| 六 | **11:00–21:30** |
| 日 | 17:00–21:30 |

**關鍵事實：星期六是唯一有中午時段的一天。** 以下各處必須一致（少一處就會矛盾，中英同步）：
1. 12 production pages header `.open-now-text` 靜態字串（中文 index／menu／environment／pot／guide／visit ＋英文 index-en／menu-en／environment-en／pot-en／guide-en／visit-en；404 無狀態列）
2. 13 頁的 footer `.footer-note`（12 production ＋ 404 的簡化頁尾）；另 12 production 頁尾 `.footer-hours` 三列時刻表同步（404 無此欄）
3. `index.html`／`index-en.html` 逐日表（`table.hours-table`）
4. `index.html`／`index-en.html` JSON-LD `openingHoursSpecification`（週六單獨一條；其餘時段現況分組不屬本輪改寫）
5. `script.js`（中文頁，`script.js:69`）與 `script-en.js`（英文頁，`script-en.js:68`）的 `HOURS` 物件——兩份副本目前同值（週一至週五與週日 17:00–21:30、週六 11:00–21:30，平日無午間時段），不是單一真相、並非僅存於中文那一支；2026-12-06 使用者裁決只做文件登記，不重構／不收斂為單一真相、不去重。改時間須 `script.js`＋`script-en.js`＋靜態字串＋中英 `data-mobile` 短句＋footer／hours 與 JSON-LD `openingHoursSpecification` 同步（見上列 1–4、6），不得只改一支 script
6. `visit.html`／`visit-en.html` 摘要句、`guide.html`／`guide-en.html` FAQ

`index.html`／`index-en.html` 的狀態列以 `Asia/Taipei` 判斷開鍋中／倒數，取不到時區時保留 HTML 靜態說明（不顯示空白）；關閉 JS 時中英兩語言的靜態字串、時刻表與 nav 扁平清單仍須可讀（中文由 `script.js`、英文由 `script-en.js` 驅動，兩者皆靠 12 production pages 的 `.js` gate，404 無 `.js` gate）。

## 5. 店家事實（未經確認一律標「待補」，不得代填）
| 欄位 | 內容 | 狀態 |
|---|---|---|
| 店名 | 鍋序（GUO XU HOT POT） | ✅ |
| 類別 | 個人小火鍋 | ✅ |
| 鄉鎮 | 嘉義縣民雄鄉 | ✅ |
| 門牌 | 621嘉義縣民雄鄉三興村神農路186巷2-7號 | ✅ |
| 電話 | 05-272-2525 | ✅ |
| 評分／評論數 | — | ⬜ 待店家 |
| 停車 | 店旁公共開放停車場，機車汽車皆可，步行約 1 分鐘 | ✅ |
| 周邊路名 | 富農路、神農一街、神農路（位置示意圖上的三面路牌） | ✅（2026-11-14 使用者確認名稱；各路所在方位未逐一確認） |
| 方位 | 國立中正大學在店址北方；位置示意圖上北方落在畫面左下方 | ✅（2026-11-14 使用者確認） |
| 外帶 | 電話或現場皆可，無價差 | ✅ |
| 訂位 | 不做，現場候位 | ✅ |
| 用餐時間 | 90 分鐘 | ✅ |
| 共鍋費 | 每人 100 元，可折抵單點加購；身高 120 公分以上適用 | ✅（2026-04 菜單板照片） |
| 自助吧 | 內用免費含（所有內用鍋物、不加價）；外帶不提供；品項：飲料（含咖啡）、水果、布丁、小美冰淇淋、地瓜片、王子麵＆白飯；品項以現場供應為準 | ✅（2026-11-29 店家回饋；導語原文「無限享用」，王子麵項原文「吃到飽」，「吃到飽」只出現在 `environment.html`、不出現在其他頁面；原文另有「香醇咖啡」「金黃酥脆的地瓜片」，照登） |
| 鯛魚鍋／海鮮鍋換肉 | 換肉欄打 X，不可換牛／羊／雞（2026-04 板） | ⬜ 待店家確認（板子可能為舊版） |
| 座標 | 23.5572127, 120.472024 | ✅ |
| 社群 | Instagram @hot_pot_03_20（https://www.instagram.com/hot_pot_03_20/）：IG 官方 QR 圖按鈕 assets/ig-qr.png；LINE：lin.ee/pNhpsoc 頻道官方 QR 圖按鈕 assets/line-qr.png（皆自官方 QR 衍生、用戶裁決；來源圖不入版控） | ✅（2026-11-13 用戶裁決＋兩次改版） |

**菜單板照片（2026-04）增補事實**（未納入網站正文，只作查證依據）
- 共鍋費 100 元／人、可折抵單點加購（英文原文 `Sharing Charge: NT$100 per peace (for guests 120 cm and above).`；括號內「童」為板上用字）。
- 單點海鮮每樣 65 元（魚片／白蝦／蛤蜊／魷魚圈）；拼盤 A／B／C／D 各 99 元，內容見板子（照片已對位）。
- 拼盤品名「超值海鮮拼盤」為板上原文（板上英文 `Seafood Combo Platter` 不上站）；四張實拍檔名與板子品名一致。
- 板上另有蟹黃 10 元、起司 15 元、餃子三兄弟 30 元；站上未列出，是否仍在售待店家確認。
- 2026-04 菜單板照片為舊版（只有 16 鍋）→ 板子只用於補缺（共鍋費、拼盤內容），不用於改價；現站 16 鍋（無「童心椰奶鍋」「叛逆不乖鍋」）價位與板子一致。
- 板子英文品名有誤植（`per peace`、`Vegetables Vegetable Hot Pot`）→ 不採用寫入網站。

**同一筆資料的寫法（避免三處不一致）**

| 位置 | 寫法 |
|---|---|
| 頁面文字 | `621嘉義縣民雄鄉三興村神農路186巷2-7號`／`05-272-2525` |
| 電話 | 純文字（2026-11-12 起首頁資訊卡不做 tel: 連結）；頁首 CTA 仍只有「導航」一顆 |
| JSON-LD | `streetAddress`＋`postalCode` 放進 `address`，`telephone` 寫 `+886-5-272-2525`（共 10 production pages：中英 index／menu／pot／guide／visit 各一處；environment 中英兩頁與 404 無 `telephone`） |

## 6. 文案紅線
- **不編品牌故事**（來源未確認 = E-E-A-T 風險）。「鍋序」名稱由來不寫。
- **不宣稱「招牌」**：店家尚未回答招牌是哪一鍋；首頁三張卡為實拍鍋物照片卡（黃金南瓜／養身藥膳／沙茶鍋＋價格 chip），不涉及「招牌」宣稱。
- 菜單有「沙茶鍋 180」，**沒有「沙茶豬肉鍋」**——文案不要自創品名。
- 臭臭系列（沙茶臭臭／麻辣臭臭）是本體，但只在菜單與價目摘要出現，不搶首頁定位。
- 不寫評分、評論數、媒體報導（皆未經證實）。
- 自助吧是已確認事實，只寫「內用免費含、所有內用鍋物不加價、外帶不提供、品項以現場供應為準」；不寫誇大數量（不寫「數十種」「應有盡有」）、不得寫成外帶可用。
- 頁面一律用「**無限享用**」描述自助吧；「吃到飽」只出現在 `environment.html`、不出現在其他頁面。
- 自助吧與共鍋費、身高 120 公分以下幼童的關係尚未確認，**不得代寫**。
- 自助吧 6 張卡的說明句為店家 PDF 原文，照登不潤稿：原文出現的具體品項（如咖啡）與描述（如「金黃酥脆的地瓜片」）不因未列入 §5 品項清單而刪改；仍不得新增原文沒有的品項，也不得改寫成誇大數量（「數十種」「應有盡有」）。

## 7. 技術約定
| 項目 | 規則 |
|---|---|
| 價格與 JS | 菜單頁完全沒有價格 JS：價目表是純 HTML，關閉 JS 也能完整閱讀 |
| JSON-LD | 只放 `priceRange`，**不逐項列 MenuItem**（避免出現第二份價格清單；`priceRange` 共 8 production pages：中英 index／menu／pot／guide，environment／visit 中英兩頁與 404 無） |
| 營業時間 | JSON-LD 週六須單獨一條，不可用一句 `17:00-21:30` 打天下（其餘時段現況分組，結構不在本輪改寫） |
| 共用 JS | 漢堡選單、營業狀態（`HOURS`）、scroll-spy（含 menu/guide/pot 分類捷徑）中文頁在 `script.js`、英文頁在 `script-en.js`；兩份 `HOURS` 目前同值但為兩份副本（`script.js:69`、`script-en.js:68`，均為週一至週五與週日 17:00–21:30、週六 11:00–21:30），不是單一真相、並非僅存於中文那一支。2026-12-06 使用者裁決：`HOURS` 只做文件登記，不重構／不收斂為單一真相、不去重，不改 JS、不改營業時間；改時間須 `script.js`＋`script-en.js`＋靜態字串＋中英 `data-mobile` 手機徽章短句＋footer／hours 與 JSON-LD `openingHoursSpecification` 同步，關 JS 時靜態字串仍須可讀（no-JS readable）。歷史註記「兩支 script 本身不受 GTM 文件同步影響」僅指 GTM 登記當時不改 script，不代表 `HOURS` 是單一真相；Google Tag Manager full snippet 另以 inline 全 13 頁載入（12 production＋404），不寫入任一支 script；`visit.html`／`visit-en.html` 的地圖載入閘門是站內頁內 inline |
| 字型 | Noto Sans TC，僅 400／700／900 三種字重 |
| 外部依賴 | Google Fonts + Google Maps iframe（皆有 `loading="lazy"`；地圖 iframe 由點按「看地圖」才注入，本身也帶 `loading="lazy"`） + **Google Tag Manager (`GTM-PHSNV5QQ`) on all 13 pages (12 production pages + `404.html`); no `gtag('config','G-*')` unless user supplies `G-*`; no other external**；2026-11-13 LINE 綠按鈕退役後，站內無任何第三方熱連結圖 |
| 圖片 | 一律給 `width`／`height`，首屏吉祥物 `fetchpriority="high"`，其餘 `loading="lazy"`；所有圖檔集中在 `assets/` |
| 網址 | 正式站 `https://guoxuhotpot.github.io/guoxu-hotpot/`；若換自訂網域，需同步 12 production pages 的 `canonical`／`og:url`／`og:image`／`twitter:*`、reciprocal `hreflang`、`sitemap.xml`（12 production URLs）／JSON-LD 的 `url` 與 `hasMenu` |
- IG 與 LINE 官方 QR 圖按鈕（assets/ig-qr.png、assets/line-qr.png，皆官方素材、用戶裁決；scdn.line-apps.com 綠按鈕已退役）為全站唯二外部品牌素材例外（2026-11-13 用戶裁決＋改版）；其他顏色仍只取 styles.css :root。JSON-LD sameAs=[IG, LINE]（`index.html`／`index-en.html`，共 2 production pages；`404.html` 無社群連結與 QR）。
- **QR 按鈕維持現狀**（2026-11-14 用戶裁決）：不加可見文字標籤、不改手機文字按鈕；`visit.html`／`visit-en.html` 資訊卡與 footer QR 都保留。

## 8. 未決清單（等店家）
- [x] 門牌地址（→ `visit.html`、`index.html` 資訊卡、JSON-LD `address`）
- [x] 電話（2026-11-12：首頁資訊卡改純文字、不做 tel: 連結；JSON-LD `telephone` 保留；頁首 CTA 維持「導航」，不加電話按鈕）
- [ ] 評分／評論數
- [ ] 招牌是哪一鍋
- [x] 共鍋費原文（2026-11-12：每人 100 元、可折抵單點加購、身高 120 公分以上適用；來源：2026-04 菜單板照片。2026-11-14：全站移除「菜單板標示」內部查證語）
- [ ] 鯛魚鍋／海鮮鍋可否換牛／羊／雞肉（2026-04 板打 X，與現行 +10 寫法牴觸；待店家確認）
- [x] Instagram／LINE 官方帳號網址（2026-11-13：IG @hot_pot_03_20 → https://www.instagram.com/hot_pot_03_20/ 去 ?dlrf= 追蹤參數；LINE 加好友 https://lin.ee/pNhpsoc；現況已上站：12 production pages footer＋`visit.html`／`visit-en.html` 資訊卡＋`index.html`／`index-en.html` JSON-LD sameAs，共各 16 處（footer ×12、visit 資訊卡 ×2、sameAs ×2），`404.html` 無）
- [ ] IG bio 營業時間寫「一～五、日｜17:00－22:30」，與站上以 Google 商家檔案為權威源的 21:30 不一致；2026-11-13 記錄，待店家確認（網站維持 21:30 不動）
- [ ] 共鍋費的計費對象（同桌每人／加人每人／全桌都點鍋時是否收取）待店家確認。
- [ ] 單點「軟絲」與拼盤「魷魚圈」是否同一品項，待店家確認。
- [x] 店內環境照（2026-12-03 併入隊友照片版：用餐空間＋自助吧 5 類實拍照）
- [ ] 自助吧品項是否常態固定為 6 項（現以現場供應為準）

## 9. 上線檢查清單
- [x] `robots.txt`、`sitemap.xml`
- [x] 12 production pages `canonical`、`og:*`、`twitter:card`、reciprocal `hreflang`、`aria-current="page"`（404 除外）
- [x] favicon（32／180）與 `og:image`（1200×630）
- [x] 中英首頁 `Restaurant` JSON-LD（含營業時間（週六單獨一條）、geo、hasMenu；`priceRange` 只在 index／menu／pot／guide 中英共 8 頁，不逐項列 MenuItem）
- [x] 免 `noindex`（本站即為正式站；`404.html` 例外為 `noindex,follow`、不進 sitemap）
- [x] `404.html`
- [x] skip link、44px 觸控區、`aria-expanded`／`aria-controls`
- [x] 關閉 JS 時中英菜單與營業時間仍可讀（中英菜單頁皆無任何價格腳本；12 production pages 的 `.js` gate 以 `script.js`／`script-en.js` 驅動，404 無 `.js` gate）
- [x] 地址、電話已補齊並同步 JSON-LD（10 production pages `telephone`，environment 中英兩頁除外；`priceRange` 為 index／menu／pot／guide 中英共 8 頁）與資訊卡；電話維持純文字、不做 `tel:`
- [x] `og:image` 換成實拍版本（2026-11-12：listing 食材照裁 1200×630）
