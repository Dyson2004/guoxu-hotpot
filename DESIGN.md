---
name: 鍋序網站
description: 民雄・中正大學旁個人小火鍋「鍋序」——門口價目牌式的新粗野主義紙感網站
colors:
  primary: "#8e2428"
  primary-deep: "#622027"
  ink: "#382620"
  cream: "#faf6ec"
  paper: "#fffdf7"
  sand: "#f5e8d1"
  highlight: "#fdf3d8"
  mustard: "#f4cb5a"
  line: "#d9c9b4"
  open-green: "#3f7f52"
  board: "#fff8e8"
  contact: "#f0dfc6"
  dash: "#9a8a74"
  note: "#6b5346"
  on-red: "#fff7e7"
  brown-deep: "#5c1d23"
  dot-idle: "#6b5346"
  arc: "#eed2b0"
typography:
  display:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: "clamp(34px, 4.2vw, 58px)"
    fontWeight: 900
    lineHeight: 1.16
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: "clamp(30px, 3.6vw, 48px)"
    fontWeight: 900
    lineHeight: 1.35
    letterSpacing: "-1.3px"
  title:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: "24px"
    fontWeight: 900
    lineHeight: 1.4
  body:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.9
  label:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: "13px"
    fontWeight: 900
    lineHeight: 1.4
    letterSpacing: "2px"
rounded:
  xs: "4px"     # 既有貼紙級（歷史）
  sm: "6px"     # --radius-sm
  md: "8px"     # --radius-md
  lg: "10px"    # --radius-lg
spacing:
  xs: "8px"
  sm: "12px"
  md: "22px"
  lg: "32px"
  xl: "44px"
  section: "84px"         # .section（@680px 收 section-mobile）
  section-mobile: "64px"  # .section @680px
  pad-page-head: "54px 0 46px"  # .page-head（@680px: 40px 0 34px）
  pad-menu-page: "72px 0 64px"  # .menu-page（菜單內頁主軸；@680px 見 pad-sides）
  pad-sides: "44px 0 40px"      # .menu-page @680px
  pad-contact: "80px 0"         # .contact
  pad-band: "76px 0"            # .menu-section（紅底精選帶；@680px: 64px 0）
  # gap-layout：三處 grid 版面統一 90px（2026-11-13 code 已收斂；@920px 全收 40px、.about-layout 80px、@680px .contact-layout 30px）
  gap-layout: "90px"            # .menu-layout／.about-layout／.contact-layout
  gap-pot-grid: "22px"          # .pot-grid（@920px 12px／@680px 20px；.pot-cards 同 22px）
  gap-hours: "44px"             # .hours-wrap（@920px 28px；.guide-lead 同 44px）
  gap-hero-links: "25px"        # .hero-links（首屏按鈕列）
  scroll-padding-page: "calc(var(--header-h) + 14px)"  # html（scroll-padding-top）；section[id]／main[id]／#pot-nav 的 scroll-margin-top 已歸零，避免雙重偏移
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-red}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "15px 23px"
    boxShadow: "4px 4px 0 {colors.ink}" # 靜態（2026-11-21）
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-red}"
    rounded: "{rounded.md}"
    padding: "15px 23px"
    transform: "translateY(-2px)" # 懸停／焦點浮起（只動 Y，2026-11-24）
    boxShadow: "6px 6px 0 {colors.ink}" # hover 6px（2026-11-21）
    # active：transform 改為 translateY(2px)、box-shadow 縮至 2px 2px 0 {colors.ink}
  button-outline:
    backgroundColor: "transparent"
    textColor: "currentColor"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "15px 23px"
  button-header-cta:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    fontSize: "14px"
    letterSpacing: "normal"
    fontWeight: 900
    rounded: "{rounded.md}"
    padding: "12px 19px"
  card-pot:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "24px 23px 30px"
  badge-menu:
    backgroundColor: "{colors.mustard}"
    textColor: "{colors.primary-deep}"
    fontSize: "14px"
    letterSpacing: "0.5px"
    fontWeight: 900
    rounded: "{rounded.sm}"
    padding: "3px 10px"
  status-open-now:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    fontSize: "13px"
    fontWeight: 900
    padding: "5px 12px"
---

# Design System: 鍋序網站

## Overview

**Creative North Star: "門口價目牌"**

本站像一面掛在店門口的價目牌：奶油紙底、粗黑描邊、深紅標題、芥末黃貼紙，30 秒內回答「貴不貴、停哪、什麼時候開」。語氣誠實直白，不編品牌故事、不寫招牌／評分，只呈現已確認的事實——170 元起、多數 190、週六唯一中午時段。密度偏舒適，桌面以寬敞留白撐起層次，手機收斂為單欄掃讀。

設計哲學是新粗野主義的「粗實可按」：不用漸層、不用模糊柔光，表情只靠字重（900）、2px 描邊、硬陰影與微傾斜（貼紙級 −1°～−6°）＋主紙片元素僅三個校準值：hero／menu-board 1°、circle-label 7°（見 Density Budget Rule）完成。吉祥物、手寫字條與紙邊照片卡是唯一的手感裝飾，且只出現在 hero 與介紹區。

**Key Characteristics:**
- 奶油紙底＋墨棕粗邊＋鍋湯深紅，誠實、好讀、不花俏
- 硬陰影 2/4/6px 為唯一深度語言，無模糊陰影
- Noto Sans TC 400/700/900 單一字體，900 承擔標題與價格
- 微傾斜徽章／字條作人工貼紙感，但不犧牲可讀性

## Colors

鍋湯深紅是唯一的行動色，奶油與紙白承擔底面，芥末黃只給需要被注意的價格與素食標籤。

### Primary
- **鍋湯深紅** (#8e2428): 主按鈕底色、標籤字、連結下劃線、頁首色帶與跑馬燈底色——全站行動與強調只用這一紅。
- **燉煮深紅** (#622027): 大標題與 Logo 字色、深色狀態底，比主紅更暗，用於需要穩定、不刺眼的文字重量。

### Secondary
- **芥末黃** (#f4cb5a): 菜單分類徽章、素食提示與價目標籤（`.circle-label`）底色。只用在價格帶或需要快速掃到的分類，不作大面積底色（2026-11-24 唯一例外：首頁 `.hero-media::before` 疊紙底板改芥末黃，僅 hero 一處，不得擴散）。

### Tertiary
- **開鍋綠** (#3f7f52): 僅作營業中狀態圓點，不進其他元件，避免第二口音色。

### Neutral
- **奶油底** (#faf6ec): 全站頁面底色。
- **紙白** (#fffdf7): 卡片、表格、頁首底色，與奶油底靠 2px 墨棕邊分明。
- **沙米** (#f5e8d1): 首屏與表頭的淺米色面，暖但不搶主紅。
- **亮黃紙** (#fdf3d8): 今日／週六與價目列懸停的極淺黃，提示「今天／週六」而不另造色。
- **墨棕描邊** (#382620): 2px 粗邊、陰影色與內文字色，承擔結構。
- **舊紙線** (#d9c9b4): 低強度分隔線（表格列間等）。

### 區塊面與低強度色
- **看板紙** (#fff8e8): 『門口價目牌』看板（menu-board）的底色。
- **聯絡米** (#f0dfc6): 找我們／聯絡區塊的整段底面。
- **虛線灰棕** (#9a8a74): 表格列間等 1px 虛線（#c3b09a（--dash-soft，已於 2026-11-13 停用））。
- **腳註棕** (#6b5346): 腳註、待補 chip 與小型附註文字，比墨棕輕一階，不用其他灰。
- **反紅奶白** (#fff7e7): 鍋湯深紅／燉煮深紅底上的文字與內縮焦點框顏色。
- **深紅陰影** (#5c1d23): 看板 6px 硬陰影的實色（僅看板使用，等於比 --ink 更暖的一級偏移）。

### Named Rules
**The One Voice Rule.** 紅只說一件事：可點、重要、或現在。不要再引入第二口音色去稀釋它。
**The Paper-Grain Token Rule.** `--paper-grain` 為非顏色 token（`assets/paper-grain.png` 位圖 texture，alpha ≤12），不是漸層、不是色票，不進配色決策；見 Components「紙紋材質 `.paper-grain`」登記。
IG 與 LINE 官方 QR 圖按鈕（assets/ig-qr.png、assets/line-qr.png，用戶提供之官方素材；scdn.line-apps.com 已退役）為唯二外部品牌素材例外，不入 :root；2026-11-13 用戶裁決＋改版，見 PRODUCT.md §7。

### YAML ↔ :root 命名對照

YAML（本檔 `colors:`）與 styles.css `:root` 的對應；值一一全等，僅名稱不同。`--dash-soft` 已於 2026-11-13 停用，不列。

| YAML | :root |
|---|---|
| primary | --red |
| primary-deep | --deep |
| ink | --ink |
| cream | --cream |
| paper | --paper |
| sand | --sand |
| highlight | --highlight |
| mustard | --yellow |
| line | --line |
| open-green | --green |
| board | --board |
| contact | --contact |
| dash | --dash |
| note | --note |
| on-red | --on-red |
| brown-deep | --brown-deep |
| dot-idle | --dot-idle |
| arc | --arc |

## Typography

**Display Font:** Noto Sans TC (with sans-serif fallback)
**Body Font:** Noto Sans TC (with sans-serif fallback)

**Character:** 單一字體靠重量說話。900 是招牌字體，400 只作內文，700 作次標籤。價格用 tabular-nums 對齊，讓價目掃讀像數字一樣整齊。

### Hierarchy
- **Display** (900, clamp(34px, 4.2vw, 58px), 1.16, -0.02em): 首屏大標題，含地名關鍵字，不為大字犧牲 SEO（58px 上限，2026-11-24）。
- **Headline** (900, clamp(30px, 3.6vw, 48px), 1.35, -1.3px): 區塊標題與內頁 h1 副級。
- **Title** (900, 24px, 1.4): 卡片標題如鍋物名稱。
- **Body** (400, 16px, 1.9–2.0): 16px（內文唯一正文級；hero 導言 19px/400 `--ink` 為首屏特例，2026-11-24），行高偏鬆，適合手機長時間閱讀。
- **Label** (900, 13px, 1.4, 2px): 小標籤如「今日菜單」「推薦」。

### 例外（登記，2026-11-13）

- **Label-sm**（menu-badge--sm，11px/900）：小於 label 下限 13px 的刻意小寫徽章，僅用於菜單徽章。
- **Price 主視覺**（td.price，23px/900、tabular-nums）：菜單價格唯一特例。
- **Board-title 收尾字**（`b` 24px／`span` 20px，900）：『門口價目牌』看板裝飾級，不入 display 階；`span` 為芥末黃底（--yellow）深紅字（--deep）價位帶（2026-11-15）。

### Named Rules
**The Weight-Only Rule.** 不引入第二字體；層次只靠 400/700/900 與大小、行高、字距區分。

## Layout

容器寬 `min(1140px, calc(100% - 44px))` 居中。首頁 hero 為海報式第一屏：`min-height:calc(100svh - var(--header-h) - 2px)`（無上限；860px 上限於 2026-11-24 由檔尾追加覆蓋，原 clamp 規則仍留在 `styles.css:1141` 未刪）＋`.hero-content{flex:1 0 auto}` 撐底、內容垂直置中、底部四格資訊帶 `.hero-ribbon` 貼齊視窗底緣。桌面多為雙欄（首屏 1.02fr/.98fr、菜單 1fr/.86fr、關於 .8fr/1.1fr）與三欄鍋物格（repeat(3,1fr)，gap 22px）。區塊上下留白大（`.section` 84px，手機 64px；`.menu-page`／`.section-last` 例外維持），區塊標題以 2px 墨棕底線＋右側說明文字作分隔。首頁 hero 於 `<h1>` 前有地名徽章列 `.hero-tag-lead`（紅底 `.hero-subbadge`；`.hero-subtext` 已無虛線底線，2026-11-24）。斷點 1100px 先收窄頁首導覽間距（26px→18px），920px 收為單欄，680px 再壓字級與間距；頁首高度桌機 `min-height` 64px，920px 以下與 680px 以下 `min-height` 64px（logo 只留圖示、CTA 隱藏，見 Navigation）。錨點捲動留白只靠 `html` 的 `scroll-padding-top: calc(var(--header-h) + 14px)`（`section[id]`／`main[id]`／`#pot-nav` 的 `scroll-margin-top` 已歸零，避免雙重偏移），`--header-h` 64px，避免 sticky header 遮住標題。觸控目標最小 44px，價目與營業時間在關 JS 時仍完整可讀。

## Elevation & Depth

深度只來自硬陰影，沒有模糊、沒有色彩漸層（`.hero` 點陣底紋是 1px 圓點圖案，不是色彩漸層，見登記）。陰影三級：徽章 2px、靜態按鈕與分類捷徑 4px、按鈕懸停與大面板（訪問卡・地圖・看板）6px；靜態卡片依層級可有 2–6px 硬陰影（鍋卡靜態無陰影、hover 才 6px），皆為不透明色塊偏移。互動位移只動 Y 軸（2026-11-24）：懸停／焦點向上抬起（主按鈕 `translateY(-2px)`、晶片與導覽 `translateY(-1px)`），按壓向下（主按鈕 `translateY(2px)`、晶片與導覽 `translateY(1px)`），不碰水平軸，避免推開鄰居；陰影同時 4→6→2 或 2→4→2，像紙板被壓下。主按鈕靜態 4px 硬陰影，懸停／焦點 6px，按壓 2px（2026-11-21）。

### Shadow Vocabulary
- **徽章 2px** (`box-shadow: 2px 2px 0 var(--ink)`): 菜單徽章、開鍋狀態徽章、價目列（`.board-row`）、導覽貼紙 hover。
- **元件 4px** (`box-shadow: 4px 4px 0 var(--ink)`): 靜態主按鈕（`.main-btn`／`.outline-btn`／`.header-cta`）、分類捷徑、價目列 hover。
- **hover 6px** (`box-shadow: 6px 6px 0 var(--ink)`): 按鈕懸停／焦點、鍋卡 hover。
- **面板 6px** (`box-shadow: 6px 6px 0 var(--ink)`): 地圖、訪問大卡、價目牌看板。
- **頁首現行頁**（桌機 ≥921px `--shadow-1`）: `aria-current="page"` 為紅底奶油字貼紙（≤920px 砂底紅字），不是下劃線（2026-11-24）。

### 吉祥物輪廓陰影例外（2026-11-08 登記）
首頁 Hero 大吉祥物是全站唯一使用 `filter: drop-shadow` 的元素（2026-11-18 起首頁 hero 已改為照片卡、無使用者，規則本身保留待未來獨立呈現），為 Hard-Shadow Rule 的明文例外：吉祥物是透明底 PNG，`drop-shadow` 能讓陰影貼著鍋體輪廓走；若改用 `box-shadow` 實色硬陰影會框出方形色塊、印在透明圖下變成「第二個鍋」，破壞原始視覺。規格：
- **吉祥物基準（已退役 2026-11-13）**: 舊 `.mascot` 基礎規則（12px 20px／11%／-5°）已由 V3（10px 12px／14%／-4°）覆寫並清除；此處僅存歷史登記。
- **吉祥物 V3** (`filter: drop-shadow(10px 12px 0 …)`，取樣 `--deep` 14%：`color-mix(in srgb, var(--deep) 14%, transparent)`): V3 覆寫後生效值（配 `rotate(-4deg)`、`width:min(430px,89%)`）。首頁 hero 自 2026-11-18 起不再使用此寬度與陰影。

規則：blur 恆為 0（仍是實色偏移，不是柔光模糊），但顏色必須用 `--deep` 的低透明取樣（`color-mix`，不新增色簿 hex）；吉祥物保持微傾 `-4°`。其餘元件仍一律遵守 Hard-Shadow Rule。

**2026-11-18 起首頁 hero 已無 `drop-shadow` 使用者**（大吉祥物由 `.hero-photo` 照片卡取代，卡上的吉祥物貼紙走 `box-shadow`）；本規格保留給未來吉祥物獨立呈現（如 `.about-image`／`.guide-lead` 若改為透明底大圖）時沿用。

### Named Rules
**The Hard-Shadow Rule.** 陰影只用實色偏移，不用 blur；需要深度就加一級偏移，不要加柔光。

## Shapes

圓角 4／6／8／10px（2026-11-21 起擴充；--radius-sm/md/lg），圓形只給狀態圓點。邊框一律 2px 實線墨棕（看板 3px），表格內分隔用 1px 虛線。少量元件微傾斜（貼紙級 −1°～−6°）＋主紙片元素僅三個校準值：hero／menu-board 1°、circle-label 7°（見 Density Budget Rule）營造貼紙感，但文字本身不傾斜，傾的是容器。首屏自 2026-11-18 改為紙邊照片卡，原「吉祥物後有機形狀弧（52%/48% 橢圓、`.hero-arc`）」已隨大吉祥物退役；整體不用幾何裝飾。

## Components

元件觸感統一為「粗實可按」：粗邊、硬陰影、按下去會凹陷。圓角三級 6／8／10px（`--radius-sm`／`--radius-md`／`--radius-lg`），`.map-studio` 仍例外使用 8／10／18px 與漸層。

### 2026-11-21 紙板新粗野主義對齊（_1 參考版，登記）
- **Token**：`--radius-sm:6px`／`--radius-md:8px`／`--radius-lg:10px`；`--shadow-1/2/3` = 2/4/6px 實色偏移（--ink）。仍無 blur、無漸層。
- **按鈕**：靜態 4px → hover/focus 6px＋`translateY(-2px)` → active 2px＋`translateY(2px)`；`.main-btn` focus-visible 仍用 `--on-red` 內縮框（2026-11-24 移除水平位移）。
- **導覽貼紙**：`.header nav a` 6px 圓角＋2px 透明框；非現行頁 hover = `--sand` 底＋墨棕框＋2px 陰影＋`translateY(-1px)`；`aria-current="page"` 桌機為 `--red` 底＋`--on-red` 字貼紙（≤920px 砂底紅字），非 inset 底線。
- **區塊節奏**：`.section` 84px（≤680px 64px）、`.menu-section` 76px（≤680px 64px）；`.section.menu-page` 與 `.section.section-last` 例外以更高特異性保留。
- **首頁 hero 徽章列**：`.hero-tag-lead`（`.hero-subbadge` 紅底 on-red 字 13px 900＋2px 框＋2px 陰影；`.hero-subtext` `--note` 字，2026-11-24 起無虛線底線）；`.hero-facts` 已於 2026-11-24 自 `index.html` 移除，改由首屏底部四格 `.hero-ribbon` 承接；2026-12-01 #3 已將 `styles.css` 內全部 `.hero-facts` 規則與共用清單成員移除，`styles.css` 不再有 `.hero-facts` 規則，見本檔末尾「2026-11-24 登記：首頁改海報式首屏」與「2026-12-01 登記」。
- **價標與價目列**：`.circle-label` 改 `--yellow` 底 `--deep` 字；`.board-row` 紙白卡（2px 框＋2px 陰影＋12px 14px 內距＋10px 下距），hover 裝置上 `translateY(-1px)`＋4px、active `translateY(1px)`＋2px（2026-11-24 改純垂直）；2026-11-24 補 6px 圓角（`--radius-sm`）與窄版 `flex-wrap` 韌性（`gap:2px 12px`、`span:first-child{min-width:0}`，寬螢幕因 `span:last-child{margin-left:auto}` 不換行）。
- **鍋卡 hover**：`@media(hover:hover)` 下 `translateY(-3px)`＋6px；靜態無陰影。
- **FAQ**：`.faq-item summary` 圓角 8px；`[open]` 時下緣歸零。
- **深色頁尾** `footer.footer--deep`：四欄（1.25fr/1fr/1fr/1fr、gap 40px；≤920px 2 欄、≤680px 1 欄），`--ink` 底；文字只用 `--on-red`／`--sand`／`--yellow`／`--line`（**禁用 `--note`**）；`.footer-heading` `--yellow` 14px 900＋2px `--line` 底線；底部兩行 `.footer-note`。404 維持原本紙白簡化頁尾。

### Buttons
- **Shape:** 圓角 8px（`--radius-md`），2px 描邊
- **Primary:** 鍋湯深紅底＋反紅奶白字（var(--on-red)），padding 15px 23px，字重 900；靜態 4px 硬陰影（2026-11-21）；懸停／焦點 6px＋`translateY(-2px)`，按壓 2px＋`translateY(2px)`（2026-11-24 只動 Y 軸）
- **404 例外：** 404／錯誤頁唯一紅主按鈕指向 `index.html`（錯誤頁最普適的恢復路徑）；其餘頁紅主按鈕一律指向向前動作。
- **Hover / Focus:** 輕微位移＋硬陰影；焦點外框 3px，紅底上改用奶油色內縮框確保可見
- **Secondary / Ghost:** 描邊按鈕用 currentColor 描邊，深紅底區用米色描邊；頁首 CTA 為白底紅字描邊版

### Chips
- **Style:** 紙白或芥末黃底，2px 墨棕邊，字重 900
- **State:** 菜單徽章微傾 -1°；開鍋狀態圓點綠（營業中）／紅（未營業），營業中帶脈動環（reduced-motion 下關閉）

### Cards / Containers
- **Corner Style:** 6／8／10px（`--radius-sm`／`--radius-md`／`--radius-lg`）；狀態點為正圓
- **Background:** 紙白 (#fffdf7) 卡片，沙米 (#f5e8d1) 或鍋湯深紅作區塊底
- **Shadow Strategy:** 見 Elevation & Depth 三級硬陰影
- **Border:** 2px 墨棕實線；看板 3px 實線＋雙線標題分隔
- **Internal Padding:** 24px 左右，卡片內文 24px 23px 30px

### 營業狀態徽章（.open-now--head）（2026-11-13 登記）

首頁 hero 與內頁頁首的唯一動態營業狀態來源（首頁以 .open-now--hero 置於 hero 按鈕列下方，內頁留在頁首）；script.js 以 Asia/Taipei 每 60 秒判斷並寫入（文字不變就不覆寫，避免 aria-live 打斷讀屏）。

- **佈局**: inline-flex、gap 7px、margin 0；paper 底＋2px 墨棕框＋2px 硬陰影（`2px 2px 0 var(--ink)`）；font-size 13px、字重 900、line-height 1.4；padding 5px 12px；`font-variant-numeric: tabular-nums`；`white-space: normal`；`min-height: 44px`（觸控目標下限，2026-11-15 補，取代原本 28px 實高的例外）。
- **圓點** `.dot`: 8px、正圓；營業中 var(--green)（帶脈動環，reduced-motion 下關閉）、未營業 var(--red)、閒置 var(--dot-idle)。
- **≤920px**: 內頁徽章併入頁首第一行（order 2、padding 5px 10px）；首頁徽章改置 hero，同樣轉短句；`.open-now-text` 退為 sr-only 全句，`::after` 改顯示 `data-mobile` 短字（開鍋中・21:30／N 分後開鍋／今天 17:00 開鍋／明天 17:00 開鍋／週六 11:00 開鍋）；JS 關閉時 `data-mobile` 缺席，以 CSS2.1 相容雙宣告 fallback 為「營業時間」（2026-11-13：預設 `.open-now--head::after{content:"營業時間"}`、`.open-now--head[data-mobile]::after{content:attr(data-mobile)}`；雙參數 `attr(name,fallback)` 為 CSS Values Level 4 語法，Firefox 會整行丟棄）。`.open-now` 連結（6 頁）內另有句首全形逗號的 sr-only「，看完整營業時間」，讀屏在連結後補讀目的地。
- **`aria-live="polite"`**: 掛在徽章本體；script.js 只在文字實際改變時寫入。
- **靜態 fallback**: JS 關閉時桌機讀到 HTML 靜態句「平日晚間 17:00–21:30，週六 11:00–21:30」。

### 實拍照片元件（2026-11-12 登記）

**照片帶 4px 陰影的鍋物卡本體不加陰影**（`.pot-card`）——照片自帶深度，再疊會過重；訪問卡／地圖／看板等無照片者用 6px。

- **首頁三卡** `.pot-picture--photo`：照片取代湯色展示面（退役 Soup 三色）；img 撐滿卡片寬、aspect-ratio 1440/1053、object-fit cover；價格以 `.circle-label` chip 標示於右上（`--yellow` 底、`--deep` 字、2px 墨棕邊、7° 微傾、字重 900）。 **2026-11-24 起整卡可點**：既有 h3 a 擴展 ::after 覆蓋整張 .pot-item（含照片、價格、描述），單一 tab stop、單一連結名稱；.pot-item{overflow:visible} 讓絕對定位生效、.circle-label{pointer-events:none} 避免攔截點擊；焦點由 .pot-item:focus-within 畫整卡紅框（關掉 h3 a:focus-visible 的雙重框），forced-colors 下用 CanvasText 保持可見。**2026-11-24：照片上兩角隨卡片圓角收邊（`calc(var(--radius-md) - 2px)`）＋下緣 2px 墨棕分隔線；整卡按下回饋 `translateY(1px)`＋`--shadow-2`**。
- **鍋物卡照片** `.pot-photo`（pot.html）：2px 墨棕邊＋4px 硬陰影（var(--ink)）、aspect-ratio 1440/1053、object-fit cover；內文排列不受影響。
- **首屏 hero 吉祥物**（2026-11-14，**2026-11-18 退役**）：`<picture>` 先給 `assets/mascot-hero.webp`（377×391、約 18KB）＋PNG fallback `assets/mascot-hero.png`；`.hero-right picture{display:contents}` 讓 `<img>` 仍是 `.hero-right` 的 flex item，原 `.mascot` 寬度、rotate(-4deg)、drop-shadow 不變；`fetchpriority="high"` 保留在 img（首屏不 lazy）。**2026-11-18 起首頁 hero 不再使用大吉祥物與 `.hero-right`／`.hero-arc`**：改由照片卡 `.hero-photo` 領銜（見下節），吉祥物只在卡右下角以 78px 小貼紙出現（紙白底＋2px 框＋2px 硬陰影、`−6°`，非 `drop-shadow`）。
- **吉祥物對外圖**（2026-11-14）：`index.html` `.about-image`（377×391）與 `guide.html` `.guide-lead`（188×195）同一張改用 `mascot-transparent.png`＋`mascot-transparent.webp`（377×391，webp 21,416B／png 131,872B），皆為 `<picture>`＋WebP `<source>`、PNG 作 `<img src>` fallback；`.about-image picture,.guide-lead picture{display:contents}` 沿用 hero 的做法，讓 `<img>` 繼續當版面盒，尺寸與間距不變。
- **照片 fallback 的 `srcset`**（2026-11-14）：`index.html`／`pot.html`／`menu.html` 每張照片的 `<img>` 除 `src` 外再帶 `-800.jpg 800w`＋`-400.jpg 400w`，`<source>` 仍先給 WebP（首頁 hero 卡照片除外：單一 JPEG、無 `<source>`、無 `srcset`，見下節）。注意 `<img>` 未帶 `sizes`，`w` 描述子按預設 `sizes="100vw"` 換算，手機 DPR≥2 仍會選 800w，400w 主要只在 DPR 1 生效。
- **文字卡 `.pot-photo--text`（pot.html）**（2026-11-14；**2026-11-30 起 pot.html 已無使用者，改由 `.pot-photo--brand` 接手，規則保留未刪**）：5 張無照片鍋物用 `--board` 底＋2px 墨棕邊＋4px 硬陰影，內縮 10px `--dash` 虛線框；中央單字 monogram 48–56px／900／`--deep`，整塊 `aria-hidden`，名稱由 `<h3>` 提供。足印同 `.pot-photo`（aspect-ratio 1440/1053、14px 下距），13 張有照片的卡不受影響。
- **`.pot-photo--brand`（2026-11-30 登記）**：用途——4 個無實拍照鍋物改用吉祥物圖（`mascot-transparent.png`／`.webp`，377×391），取代原文字 monogram 卡；`.pot-photo--text` 自 `pot.html` 全面退場（規則保留未刪）。規格——沿用 `.pot-photo` 的 2px 墨棕邊＋4px 硬陰影＋`aspect-ratio:1440/1053`；`--board` 底、內縮 10px `--dash` 虛線框（與 `.pot-photo--text` 同語彙）；`picture{display:contents}` 讓 `<img>` 直接當 flex item、`.pot-photo.pot-photo--brand img{width:52%;height:auto}` 置中、不被 cover 裁切（2026-12-01 #2 提高特異性 (0,2,1) > `.pot-photo img` (0,1,1)，不靠載入順序；`.pot-photo--brand` 本身與 `.nav-sub` 不動）。為何用 `display:contents`——`.pot-photo picture{width:100%;height:100%}`（`styles.css:405`）會讓 `<picture>` 撐滿卡片，`<img>` 只會靠左；沿用 `.hero-right picture`／`.about-image picture` 的既有做法。無新增色票、無漸層、無 `filter`、無模糊陰影；素食鍋不得配葷食照，此寫法符合紅線。
- **超值海鮮拼盤格** `.platter-grid`／`.platter-item`（menu.html）：桌機 4 欄 → 920px 以下 2 欄；格項紙白底、2px 邊＋2px 硬陰影、內距 8px；figcaption 14px，`<b>` 為深紅 var(--deep) 字重 900。
- **內文 inline 連結**（`.ink-link`）：鍋湯深紅字＋900 字重，紅色 `text-decoration` 下劃線（thickness 2px、offset 6px）貼著字形畫；跨行時 `box-decoration-break:clone` 讓每行片段各自完整呈現 3px 水平內距與下劃線（內距對稱抵消 margin，不影響字位）；行內連結屬 WCAG 2.5.8 inline 例外，不強求 44px 觸控目標（2026-11-13 移除 padding-block:14px——hover 底色曾遮蓋上下行）。**無 hover 底色**（2026-11-13，附註性質；亮黃紙底 hover 僅保留給 `a.board-row`、`.menu-shortcut a`、`.faq-item summary` 等區塊連結）；下劃線＋紅字為連結訊號，鍵盤由全域 `a:focus-visible` 3px 紅框負責。電話在首頁資訊卡為純文字，不做 tel: 連結（2026-11-12）。

#### 首頁 hero 照片卡 `.hero-photo`（2026-11-18 登記）

首頁 hero 右欄自 2026-11-18 起由「大吉祥物」改為**紙邊照片卡**，是實拍照片元件在首屏的延伸，不是新元件家族。

- **外殼**：`<figure class="hero-photo">`，紙白襯邊 `padding:12px 12px 0`（≤680px 為 0）、`3px` 墨棕框、`6px 6px 0 var(--brown-deep)` 硬陰影、`rotate(1deg)`（>920px 桌機；≤920px 起 `transform:none`，2026-11-18 追加五）；`width:100%`、桌機 `max-width:560px`（`.hero-media` 同寬）；桌機靠右由 `.hero-media{justify-self:end}` 決定；本條目 `.hero-photo` 的 `justify-self:end`（styles.css:832）為遺留死宣告，與 styles.css 現況一致，不動舊規則。傾斜在容器上（>920px 桌機），文字與 figcaption 不傾斜。
- **照片（2026-11-30 改版）**：改用專用 16:10 裁切組 `<picture>`——WebP `assets/hero-photo-{400,800,1000}.webp`（20,108／49,326／66,288B）＋ JPEG fallback `assets/hero-photo-{400,800,1000}.jpg`（22,644／58,948／71,493B），`sizes="(min-width:921px) 620px, 100vw"`；`<head>` 另有 `<link rel="preload" as="image" type="image/webp" imagesrcset=… imagesizes=… fetchpriority="high">` 與 `<picture>` 同組。來源為 `assets/og-image.jpg`（1200×630）中央裁成 1008×630 後縮放（400×250／800×500／1000×625），畫面與 `aspect-ratio:16/10`＋`object-fit:cover` 一致，等於把原本由瀏覽器吸收的左右裁切移到編碼前，少下載邊角像素。`og-image.jpg` 保留為 `og:image`／JSON-LD `image`／`twitter` 社群卡（1200×630 比例正確），**不再當 hero 圖**。`img` 帶 `width="1000" height="625"`、`fetchpriority="high"`、`decoding="async"`、**不 lazy**（首屏）；`img` 為 `width:100%;height:auto;display:block`，滿版貼齊紙邊。舊紀錄「單一 og-image.jpg、不另給 WebP」成立於 1200×630 全尺寸重壓（webp 87,646B 反而更大）；改三寬後 webp 才真正變小，手機 360px（DPR2 取 800w）由 66KB JPEG 降到 49KB WebP。
- **左上價標 `.hero-photo__price`**：`--yellow` 底＋`--deep` 字、`2px` 墨棕框＋`2px 2px 0 var(--ink)` 硬陰影、`−6°`、`tabular-nums`、15px／900、`white-space:nowrap`；內容「170 元起・多數 190」。**2026-11-24 起退役**：元素已自 `index.html` 移除，hero 的價格來源移交首屏底部 `.hero-ribbon` 第 1 格（「170 元起」＋「多數 190・經典 170–200」），hero 內價格自此只有一個來源。
- **右下吉祥物貼紙 `.hero-photo__mascot`**：`mascot-hero-148.png`（`74w`／`148w` srcset、`sizes="78px"`）顯示 78px；紙白底＋`2px` 墨棕框＋`2px 2px 0 var(--ink)` 硬陰影、圓角 4px、`−6°`；`alt=""`（裝飾）、`loading="lazy"`。
- **圖說**：`<figcaption>` 在照片下方襯邊內，13px／`--note`／1.7 行高，文案「照片為入鍋前的生鮮食材配置。」（照 `PRODUCT.md` 文案紅線：不得寫成成品湯照）。
- **桌機版面**：`.hero` 維持沙米底並加 `2px` 墨棕下框（與下方區塊切開）；`.hero-content` 改 `grid-template-columns:1.02fr .98fr`、`gap:56px`（文字 1.02／照片 .98，2026-11-23）。
- **≤920px**：`.hero-content` 收單欄、hero-left 文字在前、`.hero-photo` 在後（無 order）；`.hero-media{justify-self:stretch;max-width:none}`（疊紙成對傾斜在單欄也不再成立，疊紙改 `rotate(-0.8deg)`，`translate(-7px,9px)` 不變）；`.hero-photo` `width:100%`＋`max-width:none`（滿版撐欄，2026-11-18 追加五）；取消傾斜（`transform:none`，2026-11-18 追加五，全 ≤920px 區間生效含 ≤680px）；681–920px 照片底距 `margin:0 0 28px`（2026-11-18 追加五）；≤680px 由既有滿版出血規則接手（`margin:0 -22px 24px`、`padding:0`、上下 `2px` 墨棕框、`box-shadow:none`）。
- **≤680px**：照片左右出血滿版（`margin:0 -22px 24px`、`width:calc(100% + 44px)`，不用 `100vw`，避免捲軸寬差造成水平捲動）；拆掉紙邊與外框陰影，只留上下 `2px` 墨棕框；價標改釘在照片內側（`top:12px`／`left:14px`、14px 字）；吉祥物貼紙縮為 60px。
- **疊紙 `.hero-media`（2026-11-18）**：`<figure class="hero-photo">` 外包 `<div class="hero-media">`（`.hero-left` 不動、figure 內容不動）；`.hero-media` 為疊紙的定位錨點與左下露邊的參考框（`position:relative`、`width:100%`、桌機 `max-width:560px`、`justify-self:end`）。疊紙 `.hero-media::before`：`--yellow` 紙底（2026-11-24 由 `--board` 改，是芥末黃唯一大面積用法）＋2px 墨棕框、`rotate(-1.2deg) translate(-7px,9px)`、**左下露邊**、`z-index:0`（`.hero-photo` 以 `z-index:1` 壓在疊紙上）；`.hero-photo` 保留 `rotate(1deg)`（>920px 桌機），兩張紙成對（一張反傾 −1.2°、一張正傾 1°）。≤920px 疊紙改 `rotate(-0.8deg)`（translate 不變）；≤680px `content:none`。≤920px 起 `transform:none`（2026-11-18 追加五），桌機才有 `rotate(1deg)`。
- **襯紙細線 `picture::before`（2026-11-18）**：`.hero-photo picture{position:relative}`；`.hero-photo picture::before{inset:0;border:1px dashed var(--dash);pointer-events:none;z-index:2}`——1px `--dash` 虛線只貼在照片外緣（照片框內的裁切線感），不跨 figcaption；`--dash` 僅作虛線分隔、不得當文字色。≤680px `content:none`。
- **右上摺角（2026-11-18）**：`.hero-photo::after` 看板紙色三角形（`width:0;height:0`、`border-top:34px solid var(--board)`、`border-left:34px solid transparent`、`z-index:2`、`pointer-events:none`，**無 `filter`、無 `drop-shadow`**；2026-11-23 由 `--sand` 改 `--board`）＋ `.hero-photo::before` 48px×2px 墨棕折線（`left:calc(100% - 34px)`、`top:0`、`width:48px`、`height:2px`、`background:var(--ink)`、`rotate(45deg)`、`transform-origin:0 50%`、`z-index:4`、`pointer-events:none`）——折線與摺角三角形**同座標系、同隨 `.hero-photo` 的 `rotate(1deg)` 旋轉（僅 >920px 桌機生效；≤920px 起 transform:none，2026-11-18 追加五）**。**無 `drop-shadow` 仍成立**。另：疊紙 `.hero-media::before` 有 `pointer-events:none`。≤680px 收起清單：`.hero-media::before`（疊紙）、`.hero-photo::before`（折線）、`.hero-photo picture::before`（襯紙細線）、`.hero-photo::after`（摺角三角）全 `content:none`。
- **≤680px 三項物理線索全部收起、紙紋保留**：疊紙／襯紙細線／摺角在 ≤680px 都是 `content:none`，但 `.hero-photo` 的紙紋 texture（見「紙紋材質 `.paper-grain`」登記）不受影響，仍疊 `--paper-grain`。
- **不加 `drop-shadow`**：照片與貼紙一律用 `box-shadow` 實色偏移；**hero 無 drop-shadow（已移除摺角的 drop-shadow 實作，摺角改為無 filter 的沙色三角形＋墨棕折線）**。

#### hero 事實帶 `.hero-facts`（2026-11-18 登記；2026-11-24 除役）

**2026-11-24 除役**：`index.html` 已無 `.hero-facts` 元素，內容改由首屏底部 `.hero-ribbon` 承接；本節保留作歷史紀錄；2026-12-01 #3 已將 `styles.css` 內全部 `.hero-facts` 規則（含共用清單成員）移除，不再有死規則殘留，HTML 仍無 `.hero-facts` 元素。

首頁 hero 左欄自 2026-11-18 起，把三個 `<li>`（素食三款／不用訂位／店旁公共停車場，步行約 1 分鐘）從**三個獨立 chip** 收斂成**單條紙白事實帶**——HTML 結構不動（`<ul class="hero-facts">` ＋ 三個 `<li>`、順序不變），改的是 CSS 呈現。

- **單條紙白盒子**：整列以 `--paper` 紙白底＋2px 墨棕框＋`2px 2px 0 var(--ink)` 硬陰影作為單一外殼；三項不再各自帶底色、框與陰影。
- **虛線分隔**：項與項之間以 1px `--dash` 虛線分隔（`--dash` 僅作虛線分隔，不得當文字色）；外殼承擔結構、虛線承擔項界，不再有個別的盒子輪廓。
- **第 3 項（停車，最長的一項）≤680px 整列**：`nth-child(3)` 在 `≤680px` 改佔滿整列顯示，分隔由左側虛線改為上邊 1px dashed `--dash`——避免三項在窄寬下擠成三行或讓停車資訊斷行。
- **921–1100px 兩欄**：桌機中段改 `grid-template-columns:1fr 1fr`、`width:100%`，第 3 項跨兩欄並改成上邊 1px 虛線（2026-11-23 追加九），避免三欄在窄桌機被 `overflow:hidden` 裁切。
- **無框 chip 的調整**：`<li>` 移除原獨立 chip 樣式（各自紙白底＋2px 框＋2px 硬陰影、4px 圓角、`gap:9px`，`≤680px` 原 `gap:6px`），改為無框的純文字項（字重 900、15px、line-height 1.5；第 3 項 ≤680px 為 14px）；事實帶是資訊列，不是徽章群——不傾斜、不加芥末黃底。
- **無價格**：全三項皆非價格項；當時 hero 唯一價格是照片卡左上 `.hero-photo__price`（「170 元起・多數 190」），事實帶不得再加價格（2026-11-24 後價格改由 `.hero-ribbon` 第 1 格承擔）。
- **間距（2026-11-18 收緊，2026-11-23 再調）**：h1 → 段落 **18px**；段落 → 事實帶 **28px**（`.hero-facts` 上距）；事實帶 → CTA **24px**（`.hero-links` 上距）、CTA 之間 gap **14px**；CTA → 開鍋晶片 **14px**（`.open-now--hero` 上距）。事實帶與按鈕列、晶片之間的垂直節奏以此為準。
- **JS**：事實帶為靜態資訊列，無 JS 行為；關 JS 時三項事實仍完整可讀。

#### 紙紋材質 `.paper-grain`（2026-11-18 登記）

整站紙面鋪一層極淡位圖噪點，讓「紙」不只是一個色值——這是 2026-11-18 使用者裁定「手工／實體紙」方向的一部分（疊紙／襯紙細線／摺角見上節；膠帶與裁切線本輪不做）。

- **檔案**：`assets/paper-grain.png`，96×96、32bpp ARGB PNG（colortype 6、8-bit）、4,827 bytes；alpha max=10、avg≈2.23，色相為墨水色 `#382620`（＝`--ink`）。文件規範 alpha 上限 **12**（現值 max=10）；以 96px 磚平鋪（`background-size:96px 96px;background-repeat:repeat`）。
- **非顏色、非漸層**：低透明位圖 texture，不是 CSS 漸層、不是色票、不是陰影；不入 `colors:` 與「YAML ↔ :root 命名對照」，配色決策不引用它。
- **token**：`:root{--paper-grain:url("assets/paper-grain.png")}`——**非顏色 token**（見 Colors／Named Rules「The Paper-Grain Token Rule」）。
- **適用表面（實際 5 個；選擇器 5 個）**：`.header`、`.hero-photo`、`.pot-item`、`.menu-board`、`.contact`。`.hero-facts` 已於 2026-11-24 自 HTML 移除，2026-12-01 #3 其 CSS 規則與共用清單成員亦全數移除，不在此列；只疊 `background-image`＋`background-size`／`background-repeat`，不改原本的背景色、邊框與陰影。`body` 於 2026-11-23 追加八改 `background-image:none`、`.hero` 改點陣底紋（見下節），兩者不再套 `--paper-grain`。
- **無障礙**：`forced-colors: active` 與 `prefers-contrast: more` 下，上述 5 個選擇器一律 `background-image:none`。
- **對比不變**：`--ink`/`--paper` 14.08:1（`--ink`/`--cream` 13.27:1，見 AGENTS.md 無障礙實測）；紋理即使以 alpha 上限（10/255）均勻覆蓋，最差擾動後仍 >12.8:1（實測約 13.14:1），遠高於 WCAG 2.2 AA 文字 4.5:1 下限。
- **調整強度只改圖檔**：要調紋理強度就改 `paper-grain.png` 的 alpha（上限 12），不改版面 CSS；顏相、尺寸、`repeat` 方式都不在調整範圍。
- **commit 前先實機檢視**：紋理是否搶過照片與邊框、投影／印刷下是否顯髒，都要在 commit 前用瀏覽器實測一輪；不滿意就改圖檔，不改版面。

### `.hero` 專用做舊紙紋 `hero-cover`（2026-11-19 登記，**2026-11-24 停用，資產保留**）

> 2026-11-24 起 `.hero` 改用點陣底紋（見下節）；本節與 `hero-fiber` 的兩層 `.hero` CSS 宣告原先被追加八覆蓋不生效，**2026-12-01 #4 已自 `styles.css` 移除**（不再有 `hero-cover`／`hero-fiber` CSS），資產保留、不再載入。

2026-11-19 使用者裁示：**只把 `.hero`（米沙色頁首背景）的紙紋換成滿版單張覆蓋 `assets/hero-cover.webp`**（取代 2026-11-19 上午登記的專用磁磚方案）；其餘 7 處紙紋與 The Density Budget Rule「僅此五類」維持不動。

- **檔案**：`assets/hero-cover.webp`，1600×600、INK alpha max≈60／avg≈25／std≈13、16 階量化、~80KB WebP（含 alpha）。文件規範：`.hero` 專用 alpha 上限 **60**；**非磁磚、不平鋪**（滿版單張覆蓋）。
- **來源與授權**：Meshy AI CC0（free texture library，<https://www.meshy.ai/textures>；LICENSE.txt），取 `stained-old-parchment_1k_displacement.jpg` 後製——裁切 box=(0,0)–(1024,384)（全寬 8:3 橫幅）、縮放 1600×600、INK alpha。（2026-11-19 加強二版：percentile stretch p2=3/p98=247＋unsharp 1.2px/60% threshold 1，INNK alpha 對比曲線 raise、16 階量化；實測 avg≈25.1 std≈12.8 ~80KB）**非自生成材質**；CC0 可自由使用、修改、再分發，無需署名。
- **使用**：**僅 `.hero`**，`background-size:cover;background-repeat:no-repeat;background-position:center 45%`；**滿版單張覆蓋、非磁磚、不平鋪**。其餘 7 處紙紋仍套 96px `--paper-grain`（≤12），Density Budget 不變。經 `styles.css` 追加八覆蓋 `.hero` 的 `background-image`／`background-size`／`background-repeat`／`background-position`；當時由 styles.css 追加九改為**兩層疊加（纖維在上、cover 在下）**，已於 2026-11-24 停用。`body`、`.header`、`.hero-photo`、`.pot-item`、`.menu-board`、`.contact` 的 `--paper-grain` 不變（`.hero-facts` 已於 2026-12-01 #3 全數移除、不在此列）。
- **token**：不新增 token；`:root` 的 `--paper-grain` 維持指向 `assets/paper-grain.png`，覆蓋只發生在 `.hero` 的 `background-image`，不動 token 與其他選擇器。
- **無障礙**：`forced-colors: active` 與 `prefers-contrast: more` 下，`.hero` 一律 `background-image:none`（追加八 media，與 `--paper-grain` 選擇器規則一致）。
- **豁免範圍**：`.hero` 專用 alpha 上限 **60**（非磁磚版；比照前次 56 版豁免，限 `.hero`）；`body`／`.header`／`.hero-photo`／`.pot-item`／`.menu-board`／`.contact` 的 `--paper-grain` 一律 ≤12；Density Budget「僅此五類」不動，本節不因此放寬通用上限（`.hero-facts` 已於 2026-12-01 #3 全數移除、不在此列）。
- **調整強度只改圖檔**：要調 `.hero` 紋理強度就改 `hero-cover.webp` 的 alpha（上限 60），不改版面 CSS、不必改其他 7 處、不動 Density Budget；不動 `--paper-grain`。
- **刪除記錄**：舊 96×96 `hero-grain.png`（max 12→56 曾登記）於 2026-11-19 刪除，未曾 commit。
- **Density Budget**：分類維持「紙紋（整站紙面）」同一類，**不增加手工元素類別**；「僅此五類」維持不動，本登記不另計、不放寬上限。
- **加強二版與加強一版的差異**：alpha max 44→60、avg 19.5→25.1、std 8.6→12.8、12→16 階、59.5KB→80KB，bytes ≤90KB 不變；整片覆蓋仍非磁磚，cover/no-repeat，中心 weighted 45%，不平鋪。

### `.hero` 顆粒層 `hero-fiber`（2026-11-19 登記，**2026-11-24 停用，資產保留**）

> 同 `hero-cover`：2026-11-24 起不再載入；**2026-12-01 #4 已自 `styles.css` 移除兩層 `.hero` CSS 宣告**（不再有 `hero-fiber` CSS），檔案保留。

- **檔案**：`hero-fiber.png`、384×384、**13,134 bytes**、**palette PNG (P) + tRNS（每索引 alpha，等效 per-pixel alpha）**、ink `#382620`、alpha max **22**、levels **{0,8,14,18,22}**、alpha>0 **25.00%**、來源 `assets/stained-old-parchment-pbr-1k/stained-old-parchment_1k_color.jpg`（CC0，見 `LICENSE.txt`）後製、**無接縫比值 1.023**（wrap adjacency/內部比值 ≤1.2）、**mean|hp| 全圖 0.829／內部 256×256 0.804**（blur1.0）。
- **製法概述**：灰階化高頻反差映射到 {8,14,18,22}，wrap-around 雙軸位移＋餘弦交叉淡化使可平鋪，量化為 4 個非零等級。CSS 顯示尺寸 192×192 repeat。
- **使用方式**：**僅 `.hero`**，疊在 `hero-cover.webp` 之上。經 `styles.css` 追加九：`.hero` 使用兩層 `background-image` `url("assets/hero-fiber.png"), url("assets/hero-cover.webp")`，`background-size` `192px 192px, cover`，`background-repeat` `repeat, no-repeat`，`background-position` `0 0, center 45%`（纖維層在上、cover 在下）。`forced-colors: active` 與 `prefers-contrast: more` 下，`.hero` 一律 `background-image: none`。**2026-12-01 #4 已移除此兩層 CSS（含相鄰 `forced-colors`／`prefers-contrast` `.hero{background-image:none}`）**；以上保留原 2026-11-19 登記歷史；`.hero` 現為點陣底紋（見下節），資產 `assets/hero-fiber.png` 保留、不再載入。
- **設計規範**：alpha 上限 **24**（本檔 max 22），不新增 token（仍以 `.hero` 覆蓋 `background-image` 為準）；不改其他 7 處 `--paper-grain`（`body`／`.header`／`.hero-photo`／`.pot-item`／`.menu-board`／`.contact` 仍 ≤12；`.hero-facts` 已於 2026-12-01 #3 全數移除、不在此列）。**Density Budget**：維持「紙紋（整站紙面）」同一類，**不新增手工元素類別**；此為 `.hero` 的第二層紙紋例外（與 `hero-cover` 並列），「僅此五類」不因此改動。
- **備註**：`hero-fiber.png` 不屬於 `--paper-grain` token，僅 `.hero` 使用；若要調整強度請改圖檔 alpha（≤24）或調整層級，不改其他 7 處與 Density Budget 通用上限。

### `.hero` 點陣底紋（2026-11-24 生效，取代 hero-cover／hero-fiber）

2026-11-24 hero 海報化時，`.hero` 的紙紋改成 CSS 產生的點陣底紋；`hero-cover.webp` 與 `hero-fiber.png` 停用（檔案保留，見上兩節）。

- **實作**：`.hero{background-color:var(--sand);background-image:radial-gradient(color-mix(in srgb,var(--ink) 13%,transparent) 1px,transparent 1px);background-size:22px 22px}`（`styles.css:1137`）。
- **不是色彩漸層**：`radial-gradient` 在此只畫 1px 圓點、22px 磚距，視覺是點陣紙面；`color-mix` 取樣既有 `--ink` 13%，不新增色票、不改 `:root`。
- **無障礙**：`forced-colors: active` 與 `prefers-contrast: more` 下 `.hero{background-image:none}`；後者由 2026-11-24 追加二十一補在點紋之後（原 `prefers-contrast` 規則被點紋覆蓋）。
- **Density Budget**：點陣底紋歸入「紙紋（整站紙面）」同一類，五類不變，不新增手工元素類別。
- **HTML／token**：不改 HTML、不新增 token；`--paper-grain` 仍只給其餘 5 個表面（`.header`／`.hero-photo`／`.pot-item`／`.menu-board`／`.contact`；`.hero-facts` 已於 2026-12-01 #3 全數移除、不在此列）。

### The Density Budget Rule（視覺密度預算，2026-11-18 登記）

2026-11-18 外部建議主張把紙感寫成「Handmade Neo-Brutalism」並提出 70/20/10 視覺密度比例；本條將該觀念登記為本站的密度上限，不因此改動任何現有視覺。紙感可以加，但加之前先對照預算。

- **比例（約）**：70% 乾淨紙面與清楚排版；20% 紙片、貼紙、剪貼等手作元素；10% 強烈的粗獷裝飾（框線、硬陰影、傾斜、印章式強調）。
- **全站僅三個已校準主傾斜（主紙片元素）**：hero 照片 `rotate(1deg)`（>920px 桌機）、`.menu-board` `rotate(1deg)`、`.circle-label` `rotate(7deg)`。**不得再新增第四個主紙片旋轉**；貼紙／徽章／疊紙等既有微傾（±1°～−6° 範圍，例如 `.hero-photo__mascot` −6°、菜單徽章 −1°、`.hero-media::before` −1.2°／≤920px −0.8°）屬微傾裝飾，不另計、亦不得放大或新增更大的主傾。
- **紙紋 alpha 上限 12**：`assets/paper-grain.png`（現值 max=10）不得為了任何視覺效果上調；要調整紙感強度就改圖檔，不改版面 CSS。
- **新增前先對照本預算**：新增任何手工元素前，先對照本預算；超過即屬超量，應優先刪減而非再加。
- **性質**：這是控制視覺密度的起點，不是精確計量；適用於所有新紙張／印刷／手作類改動的審查。
- **現用手工元素（20% 桶，僅此五類）**：紙紋（整站紙面）、疊紙（`.hero-media`）、襯紙細線（`picture::before`）、摺角（三角＋折線）、價格貼紙。

### 位置示意圖元件 `.map-studio`（2026-11-14 登記，設計稿移植）

`visit.html` 的地圖區塊整包移植自設計稿 `鍋序位置地圖-html/Main.dc.html`。**這是本站第二個明文視覺例外**（第一個是吉祥物的 `drop-shadow`）：使用者裁定保留設計稿的木框、黃銅排字牌、銅釘、漸層與點陣字，因為那個區塊的設定是「掛在網頁上的一塊實體招牌」，不是頁面內容的一部分。

- **例外邊界**：木框的顏色**只在 `:root` 的 `--map-*` 群組裡**（26 個 token，含 `--map-canvas`、`--map-wood`、`--map-brass`、`--map-sign`、`--map-pin` 等）。`--map-*` 出了 `.map-studio` 就不得使用；本站的 `--red` 仍是唯一行動色，木框的黃銅與路牌藍不參與任何 UI 狀態。漸層同理：只出現在 `.map-frame`、`.map-plaque`、`.gx-glow`、`.map-address` 與 `.map-studio` 的點紋底。
- **沒有搬進來的東西**：React runtime（`vendor/react*.js` 142KB＋`support.js` 46KB）只為了渲染一個靜態版面，一行都不進 repo；`<x-dc>`、`<helmet>`、`text/x-dc` 區塊也一併拆掉。
- **版面**：不用 `transform:scale`、不用 JS，靠百分比 `padding`（`62/50/76` 相對 1100 寬）＋ `cqw` 等比縮放。`.map-studio` 與 `.map-window` 各自是 `container-type:inline-size`，所以外框與圖上的 overlay 可以分別以各自的寬度換算字級。這是全站唯一的 container query。
- **字型**：`DotGothic16` 自架 subset（`assets/fonts/dotgothic16-subset.woff2`，只用得到的約 45 字），`font-family:'DotGothic16','Noto Sans TC',sans-serif`。**DotGothic16 只有 400 一個字重**，所以 `.map-studio *{font-weight:400}` 是必要的——否則繼承到 900 會觸發合成粗體，把像素邊緣糊掉。繁體專用字（鄉／縣／號／圖／際／實／義）若不在字型裡，會逐字落回 Noto Sans TC，這是可接受的混字而不是壞字。
- **圖**：`map-guoxu.png`／`map-guoxu.webp`（20,890／7,948B），`<picture>` 先給 WebP。原生設計稿只有 480×256，資產是 2× NEAREST 倍增值，顯示寬度約 1:1，`image-rendering:pixelated` 在 ≤680px 關閉（那裡是縮圖，像素內插會鋸齒）。
- **方位**：中正大學在畫面左下方。設計稿原本只有**指北針**是錯的（`rotate(-63.4 37 37)` 指左上），改為 `rotate(-116.6 37 37)`；「往國立中正大學」那支箭頭的 SVG 本身是朝左繪製，`rotate:-26.6deg` 正好使它指向左下，**沿用設計稿原值不動**。
- **動態**：`gx-bob`／`gx-ring`／`gx-ring2`／`gx-glow`／`gx-shadow` 全部由 `infinite` 改為 **3 次**（最長 7.2 秒），避免 WCAG 2.2.2 的「超過 5 秒的並行動畫需提供暫停機制」。`prefers-reduced-motion` 下全關。
- **≤680px**：路牌、指北針、停車 chip、地址牌、示意圖角標全部隱藏，字級改用固定 px 下限；停車資訊已寫進 `.map-sub`，收掉 chip 不掉資訊。1100px 的構圖在 320px 本來就不可能等比可讀（13px 標籤會縮成 3px），所以低於斷點是換一套簡化版，不是縮小版。

### Inputs / Fields
本站無表單輸入；僅有連結與按鈕。焦點一律 3px 外框，紅底區塊用奶油色內縮框。

### Navigation
頁首 min-height 64px（內容多時可長）紙白底＋2px 墨棕底邊；logo 吉祥物 40px、店名 19px；導覽主軸 14px/900、次要 13px/400，懸停變鍋湯深紅，現行頁為常駐貼紙（桌機紅底奶油字、手機砂底紅字）。首頁開鍋晶片置於 hero（.open-now--hero），內頁留在頁首。手機版 44px 漢堡選單展開為整列，桌面版常駐。≤680px 頁首收為 64px 單行：logo 只留吉祥物圖示 44px（實渲染 44×46px，2026-11-18 追加六）（文字隱藏）、頁首「導航」CTA 隱藏（404 保留「回首頁」），狀態晶片保留完整短字。非現行頁 hover／focus-visible 變 `--sand` 底＋2px 墨棕框＋2px 硬陰影＋`translateY(-1px)`；`aria-current="page"` 桌機為 `--red` 底＋`--on-red` 字＋2px 墨框＋`--shadow-1`，≤920px 砂底紅字；≤920px 抽屜內只換底色、不位移。

### 社群 QR 按鈕（.ig-qr／.line-qr）（2026-11-14 登記）
2026-11-14 用戶裁決：**QR 維持現狀**——不加可見文字標籤、不改手機文字按鈕；`visit.html` 資訊卡與 footer 兩組 QR 都保留（footer IG 80px／LINE 72px，visit 144px／136px）。

### Tables
價目與營業時間皆為 2px 墨棕邊表格，表頭沙米底，列間 1px 虛線；今日／週六用亮黃紙整列標示，今日加紅色「今天」貼標，不另加圖示。

### The 元 Rule（價格文案「元」一致性，2026-11-18 登記）

單筆金額一律帶「元」；價格區間、以「起」結尾、純數量不帶；同句的多數值沿用前句語境。2026-11-18 P3 基礎項實測現況已自洽，本條為明文化登記，不改任何 HTML。

- **帶「元」**：單筆金額（含「N 元起」的「N 元」、冒號後單一數字）。例：`.hero-ribbon` 第 1 格的「170 元起」、`.circle-label` 的 190 元／190 元／180 元、`.board-row` 的 100 元・可折抵單點。
- **不帶「元」**：價格區間（A–B）、以「起」結尾（N 起）、純數量。例：`.board-row` 的 170–200、190–250（區間）、30 起（「起」尾）、190（三款）（純數量）。
- **同句多數值沿用語境**：hero 價標「170 元起・多數 190」中的「多數 190」沿用前句「170 元起」的「元」語境，不重加元。
- **稽核準則**：修改或稽核價格文案時以此規則為準；新增任何單筆金額數字必帶元。

**`environment.html` 元件組成（2026-12-03 登記，取代 2026-11-30 的 `space.html` 文字版）**：照片版由隊友提交，**無 inline `<style>`、無 `style=` 屬性；樣式只來自共用 `styles.css`**，新增 CSS 一律 **append-only** 檔尾追加、**不改舊規則、不重排**（該頁自身無頁內樣式、無兩份真相）。元件——`.page-head`（h1＋p）、`.menu-shortcut`（4 連結）、`section.menu-block`＋`#interior`／`#buffet`／`#staple`＋新增 `#info`、`.environment-intro`、`.environment-photo`（用餐空間大圖）、`.buffet-grid`／`.buffet-card`／`.buffet-picture`／`.buffet-content`／`.buffet-number`（`01 / BEVERAGES` 這類序號標）、`.staple-card`、`dl.info-rows`（內用資訊，沿用 `styles.css` 既有規則）、`.page-cta`、`footer.footer--deep`。**與舊版差異**：`.page-head` 改用 `.small-label`（舊登記的「不用」僅適用舊版）；`#staple` 的 `menu-badge` 為「無限供應」，**不得寫「吃到飽」**。

**`space.html` 元件組成（2026-11-30 登記，已於 2026-12-02 改名、2026-12-03 被照片版取代，保留作歷史）**：全部重用既有元件——`.page-head`（h1＋p，**不用** `.small-label`，`styles.css:347` 已登記該寫法退場）、`.section-top`、`.pot-cards`／`.pot-card`／`.pot-lede`（自助吧 6 張，無照片）、`.table-note`、`dl.info-rows`、`.page-cta`、`footer.footer--deep`。**本輪未新增任何 CSS。**

## Do's and Don'ts

### Do:
- **Do** 用 900 字重與硬陰影說話，保留 Noto Sans TC 400/700/900 單一字體。
- **Do** 價格只寫在菜單頁 `<td class="price">` 文字；首頁只寫摘要「170 元起，多數 190」。
- **Do** 週六是唯一中午時段，所有時間呈現必須與 PRODUCT.md 一致。
- **Do** 觸控目標至少 44px，關 JS 時菜單與營業時間仍可讀。
- **Do** 互動位移只動 Y 軸（懸停抬起 −1/−2px、按壓下沉 +1/+2px），不碰水平軸。

### Don't:
- **Don't** 用模糊陰影、色彩漸層或第二口音色稀釋鍋湯深紅（`.hero` 點陣底紋是圖案，不是色彩漸層）。
- **Don't** 編品牌故事、寫「招牌」、評分或自創品名（如「沙茶豬肉鍋」）。
- **Don't** 一句 `17:00-21:30` 打天下，營業時間與 JSON-LD 必須逐日分開。
- **Don't** 在首頁逐項列價或在菜單頁加價格 JS 試算。

## 2026-11-24 登記：首頁圓角收邊、按壓回饋與營業資訊列

本輪六項集中於首頁（`styles.css` 追加二十五／追加二十六＋`index.html` 兩處），都是既有元件的收邊與互動一致化：不新增元件、不新增色票、不新增斷點，也沒有改動任何價格與營業時間事實。

- **鍋卡照片上兩角收邊**（追加二十五）：`.pot-picture.pot-picture--photo` 補 `border-start-start-radius`／`border-start-end-radius: calc(var(--radius-md) - 2px)`（實際 6px），並補 `border-block-end: 2px solid var(--ink)`。問題：`.pot-item` 自 2026-11-24 改整卡可點後為 `overflow:visible`（絕對定位的連結覆蓋層不能被裁切），照片方角因此不再被卡片的 8px 圓角切掉，會在圓角缺口外溢成直角。收邊取「卡片圓角 − 照片框線 2px」，讓照片內緣與卡片外框同心；下緣 2px 墨棕線接手原本由裁切提供的照片／文字分界。
- **鍋卡按壓回饋**：`.pot-item:active{transform:translateY(1px);box-shadow:var(--shadow-2)}`。`.pot-item` 靜態無陰影、`@media(hover:hover)` 抬起 −3px＋6px（見「鍋卡 hover」），按壓落 1px＋4px，只動 Y 軸，與 `.board-row`、主按鈕同一套按壓語言。`:active` 特異性高於既有的 `.pot-item`，因此 `prefers-reduced-motion:reduce` 下另補 `.pot-item:active{transform:none}` 回寫。
- **首頁價目列 `.board-row`**：補 `border-radius:var(--radius-sm)`（6px），讓紙白卡與其他紙片的圓角級距一致；另補 `flex-wrap:wrap`、`gap:2px 12px`、`.board-row span:first-child{min-width:0}` 作為窄版韌性。寬螢幕不換行——既有 `span:last-child{margin-left:auto}`（2026-11-15）已把價位推到右緣，`justify-content:space-between` 的視覺結果不變。
- **深色頁尾 QR 按壓回饋**：`footer.footer--deep .footer-social>a` 在 `@media(hover:hover)` 內補 `transition:transform .14s cubic-bezier(.4,0,.2,1)`、`:hover{transform:translateY(-2px)}`、`:active{transform:translateY(1px)}`，與全站 140ms 無回彈曲線一致。`prefers-reduced-motion:reduce` 下把 `:hover`／`:active` 一併回寫 `transform:none`（新規則特異性高於原本的 `:hover`，不回寫會被蓋掉）。QR 連結盒維持 88px、圖 80px（`styles.css:1223-1224`），「不加可見文字標籤」的 2026-11-14 裁決不變。
- **`#about` 手寫字條 `.handwriting`**：`rotate(7deg)` → `rotate(-4deg)`，並補 `border:2px solid var(--ink)`、`border-radius:var(--radius-sm)`、`box-shadow:var(--shadow-1)`；padding `20px 26px`、`--red` 底 `--on-red` 字與絕對定位（`right:0;bottom:-32px`，≤680px `bottom:-22px`）不動。理由：`7deg` 是 Density Budget 登記給 `.circle-label` 的主紙片角度，手寫字條屬微傾裝飾（−1°～−6° 範圍）；**主傾斜仍只有 hero 照片 1°、`.menu-board` 1°、`.circle-label` 7° 三個，本輪未新增第四個主旋轉**。
- **`#hours` 營業說明改資訊列**（追加二十六＋`index.html`）：`#hours` 右欄原本四段 `<p>` 改為 `<dl class="info-rows hours-note">`，內容為四組 `<div><dt>用餐／訂位／外帶／共鍋費</dt><dd>…</dd></div>`，沿用 `#contact` 與 `visit.html` 既有的 `.info-rows` 語言（`dt` 56px 紅字 900、`dd` 16px、列間 1px `--dash` 虛線）。四項事實不變，只是原本的粗體標籤拆成 `dt`／`dd`。`#hours .info-rows{margin-top:0}` 讓右欄首列與左側營業表格頂端對齊。`.hours-note p`／`.hours-note li` 舊規則保留：`menu.html` 的 `ul.hours-note` 仍在用，首頁已無 `<p>` 可比對。
- **首屏吉祥物貼紙去掉 `lazy`**：`img.hero-photo__mascot` 移除 `loading="lazy"`（首屏元件延後載入等於等它進視窗才下載，沒有好處）；`decoding="async"`、`srcset`（`74w`／`148w`）、`sizes="78px"`、`width="74" height="77"`、空 `alt` 全部保留。照片本體的 `fetchpriority="high"` 不受影響。
- **Density Budget**：本輪不動預算——照片收邊與分隔線屬既有框線語言、`.board-row` 圓角只是換級距、頁尾 QR 只加位移、`info-rows` 是既有資訊列樣式；手寫字條由 7° 收斂到 −4° 是**降低**一個大角度。「現用手工元素（五類）」與「全站僅三個主傾斜」兩條都不變。

## 2026-11-24 登記：首頁改海報式首屏（底部四格資訊帶）

本輪集中於首頁（`styles.css` 追加二十七＋`index.html` 三處），把首屏從「有上限、置中、資訊散在文字欄」改成「撐滿視窗、收邊交給底部帶」。不新增元件類別（`.hero-ribbon`／`.hero-ribbon__list` 是一條版面帶，不是紙片、也不是手工元素）、不新增色票（只用既有 `--ink`／`--yellow`／`--sand`／`--on-red`／`--dash`／`--deep`）、不新增斷點（仍為 1100／920／680px）、不改動任何價格與營業時間事實。

- **`.hero` 高度**：`min-height:calc(100svh - var(--header-h) - 2px)`，**以檔尾追加覆蓋**原本 `clamp(600px, calc(100svh - var(--header-h) - 2px), 860px)` 的 860px 上限（該上限原登記於「已登記例外」，本輪同時除役；原 clamp 規則未刪，仍在 `styles.css:1141`，`:1140` 註解已同步標明失效）。理由：860px 上限是為了避免舊版「內容矮、框很高」的上下留白；改由底部帶收邊後，上限反而讓帶子在超高視窗浮在半空——2560×1440 的可視高約 1300px 時，帶子會停在離視窗底部 300px 以上處，下方留一整片沙米。
- **撐底機制**：`.hero{justify-content:flex-start}` ＋ `.hero-content{flex:1 0 auto}`；`styles.css:830` 既有的 `.hero-content{align-items:center}` 在撐滿的容器內把兩欄垂直置中。不要改用 `justify-content:space-between`——它會與 `flex-grow` 搶自由空間，內容就不會置中。
- **`.hero-ribbon`（新元件）**：`--ink` 底、`--on-red` 字、`margin-top:28px`（≤920px 降 20px）；內層 `ul.container.hero-ribbon__list` 為 `repeat(4,1fr)` grid；`strong` 22px／900／`--yellow`／`font-variant-numeric:tabular-nums`（≤680px 19px），`span` 13px／`--sand`；`li` 內距 `18px 20px`、`flex-direction:column`、`gap:4px`（≤920px `14px 16px`、≤680px `13px 16px`）。`li+li` 用 `border-inline-start:1px dashed var(--dash)` 分隔——虛線只作裝飾分隔，`--dash` 在 `--ink` 底上約 2.4:1，不得當文字色；強制色彩下改 `1px solid CanvasText`（`@media(forced-colors:active)`）。≤920px 改 `repeat(2,1fr)` 2×2：第 3 格取消左虛線（`:nth-child(3){border-inline-start:0}`）、第 3／4 格補 `border-block-start:1px dashed var(--dash)`，另有一段 `@media(forced-colors:active) and (max-width:920px)` 把該上緣也改 `solid CanvasText`（兩段 forced-colors 各自獨立、未互相巢狀）。≤680px `margin-top:0`＋`width:100%`，與上方照片卡無縫——照片底框同為 `--ink`，因此不需額外分隔線。全帶沒有自體 `border-top`：底色已是 `--ink`，同色描邊是無效宣告。
- **`<h1>` 不做片語強調**：曾試過兩種寫法並都撤回——(a) `<mark class="hero-mark">` 黃底方塊：在本站 `line-height:1.22` 的中日韓大字下會跨進上一行字身，`padding:0 5px` 的硬邊矩形又壓到相鄰字空隙，且無框無圓角的硬邊色塊與站上貼紙語言（2px 墨棕框）不同類；(b) 同一元素改黃色粗底線（`text-decoration-thickness:.09em`）：不壓字但仍顯突兀，`--yellow` 在奶油底僅 1.4:1，視覺上像一條「不確定該不該看到」的線。結論：**h1 只靠 900 字重與 `--deep`，不加底色、不加底線、不改字色**；hero 已有五個視覺層級（地名徽章、58px 標題、四格帶、紅主按鈕、開鍋晶片），片語強調會變成第六個。`styles.css` 內已無 `.hero-mark` 規則。
- **照片比例**：`.hero .hero-photo picture img{aspect-ratio:16/10;object-fit:cover}`。2026-11-30 起 hero 改用 `assets/hero-photo-{400,800,1000}` 專用 16:10 裁切組（見「首頁 hero 照片卡 `.hero-photo`」），圖檔本身即 16:10，`object-fit:cover` 已無實際裁切量；`width`／`height` 屬性改寫 `1000×625`，預留空間與 CLS 不受影響。`og-image.jpg`（1200×630）只作為社群卡與 JSON-LD `image`。**三鍋完整**已目視確認（800w 版本：三鍋與醬料碟皆在框內）。
- **價格來源移交**：`.hero-photo__price` 與 `.hero-facts` 同輪自 `index.html` 移除；價格改由 `.hero-ribbon` 第 1 格（`170 元起`／`多數 190・經典 170–200`）與第 2 格（`16 種鍋物`／`特色 190–250・素食三款同價 190`）承擔。hero 內價格自此**只有一個來源**；原「hero 唯一價格來源＝照片左上價標」條目已改寫為退役紀錄。
- **開鍋晶片**：全域 `a.open-now--head{box-shadow:none}`（`styles.css:1364`）不變；只在 hero 覆寫 `.hero .open-now--hero{box-shadow:var(--shadow-1)}`，hover／`:focus-visible` 給 `--shadow-2`，`:active` 回 `none`（只換陰影層級，不加位移）。新增 `.open-now__arrow`（`▾`、`aria-hidden="true"`）作為「跳至 `#hours`」的視覺暗示：12px、`line-height:1`、`opacity:.85`；不動觸控尺寸，連結本身仍靠 `min-height:44px`。
- **≤920px 的頂部間距**：`.hero{min-height:auto}` 之後，`.hero-left` 不再有被撐高容器置中時留下的空間，而 `styles.css:843` 的 `.hero-left` 上內距是 0，因此在檔尾補 `.hero-left{padding:24px 0 28px}`（≤680px `22px 0 24px`）。`styles.css:843` 本身不動——該條是內頁與首頁共用的排版邏輯，改了會連帶影響其他頁。
- **≤680px 照片滿版修正**：`.hero .hero-photo{padding:0;margin:0 -22px}`。這修掉一個長年問題：`styles.css:1170` 的 `.hero .hero-photo{padding:12px 12px 0}` 是無條件宣告、且排在 `:1129` 的 `@media(max-width:680px){.hero .hero-photo{padding:0;border-radius:0}}` 之後；兩者特異性相同（0,2,0），由排在後面的 `:1170` 勝出，因此手機照片其實一直沒有真正滿版。同段補 `.hero-photo figcaption{padding:12px 22px 14px}` 蓋回 `:850` 的手機內距，讓圖說在照片出血後仍對齊 22px 容器邊。
- **Density Budget**：疊紙維持 `rotate(-1.2deg)`、≤920px `-0.8deg`（本輪未改值）；全站主傾斜仍只有 hero 照片 1°、`.menu-board` 1°、`.circle-label` 7° 三個，不新增第四個角度、不新增手工元素類別。本輪唯一新增的 `--yellow` 大面積用法是 `.hero-media::before` 疊紙底板（見 Colors 例外）；`.hero-ribbon` 是版面元件，不計入紙片或手工元素。

## 2026-11-30 登記：頁尾快速導覽收斂與營業時間時刻表

本輪只動深色頁尾（`footer.footer--deep`）的第二、第三欄：`styles.css` 追加三十＋7 檔 HTML 的 `.footer-nav`（每檔刪一個連結）＋6 頁的營業時間欄改 `dl.footer-hours`。不新增色票、不新增斷點、不改任何營業時間字串與價格。

- **快速導覽 7 → 6 項**：移除 `<a href="index.html#hours">營業時間</a>`，其餘 6 項與 header 導覽逐項相同（首頁／菜單／怎麼來／鍋品介紹／吃鍋指南／店內環境）。理由：營業時間在頁尾出現三次（nav、隔壁整欄時刻表、`.footer-bottom` 的 `.ink-link`），砍掉 nav 那一個不損失入口，且讓 header 與 footer 導覽一字不差。7 檔（含 404 簡化頁尾）同步。
- **桌機 ≥921px 改 2 欄**：`grid-template-columns:repeat(2,1fr)`＋`gap:0 12px`＋`a{padding:12px 6px}`，欄高由 7×44≈308px 收到 3 列×44≈132px，四欄高度才站得平。不是新模式——≤680px 自 2026-11-23 追加十二起本來就是 2 欄（`styles.css:1212`），桌機只是把同一套拉到 ≥ 側；681–920px 維持既有單欄（該區間頁尾是 2 欄 grid，導覽單欄才不會擠）。
- **`.nav-sub` 虛線在頁尾內收掉**：原本 `a[href="visit.html"] + .nav-sub::before` 的虛線分隔掛在「怎麼來」後面，進格子後會歪在「鍋品介紹」左側，故 `footer.footer--deep .footer-nav a[href="visit.html"]+.nav-sub::before{content:none}` 並把 `margin-inline-start` 歸零。次要項的層級改由既有 `nav-sub`（13px／400／`--sand` 較淡）表達，不另加線索。header 導覽的虛線不受影響。
- **`.footer-hours`（新元件類別，只存在於深色頁尾）**：`<dl>` 內三個 `<div>`，每列 `display:flex;align-items:baseline;gap:8px`——`dt` 固定寬（`flex:0 0 auto`，`--sand` 14px）、`dt::after` 是 `flex:1 1 auto` 的 `border-bottom:1px dashed var(--line)` 引導線（`translateY(-3px)` 對齊基線）、`dd` 右對齊（`flex:0 0 auto`，`--on-red` 14px／900／`font-variant-numeric:tabular-nums`）。`--line` 只作虛線、不作文字色；三行時間右緣成一直線。
- **週六標記**：`.footer-hours .is-sat dd{color:var(--yellow)}`——`--yellow` 是深色頁尾既有可用色（與 `.footer-heading`／`.footer-phone` 同），用來標記「唯一中午開鍋」。`--note` 仍不得用於深底。
- **內容搬移**：「（全日供餐）」原本夾在週六時間前、把三行時間推歪，改為下方 `.footer-muted` 一行「週六全日供餐・唯一中午開鍋」；時間字串 `17:00–21:30`／`11:00–21:30` 一字未改，「用餐 90 分鐘・免訂位・現場候位」保留。404 是簡化頁尾（無營業時間欄），只改 nav。

## 2026-12-01 登記：#1-#4 頁尾窄欄／特異性／.hero-facts 除役／.hero 兩層除役

本輪四項（#1-#4）只動 `styles.css`，**不動任何 HTML／`script.js`／`PRODUCT.md`／`sitemap.xml`／assets**；本登記只記錄現狀，**append-only**（不重排、不刪歷史；既有 `2026-11-24` 各登記與 `.hero-cover`／`hero-fiber`／`.hero-facts` 歷史登記保留）。**不新增色票（no new hex）、不新增 token、不新增字串、不新增 npm、不新增斷點**（斷點仍只 1100／920／680px，`min-width:921px` 為 920 斷點的 ≥ 側寫法、非新斷點）。`sitemap.xml` **未 bump** `lastmod`（本輪僅 CSS／文件，不改內容；此處不虛構已改內容）。**`.nav-sub` 不動**；**`.pot-photo--brand` 本身不動**；**`.hero-photo__price` 不清理**（元素已自 `index.html` 移除、其 CSS 舊規則仍在 `styles.css`，不在本輪範圍）；**`.hero-facts` 無 HTML**（2026-11-24 已自 `index.html` 移除、本輪不補回）；**`forced-colors: active`／`prefers-contrast: more`／no-JS／paper-grain／`.hero` 点紋保留**；**no CDP、不做 rendered-diff 聲明、no test**（未做瀏覽器渲染比對或自動化測試，僅靜態核對；`grep hero-facts` `styles.css` 無 match）。

### #1 頁尾窄欄 `.footer-hours dt`（`@media(min-width:921px) and (max-width:1100px)`）
- `styles.css` 檔尾追加：`@media(min-width:921px) and (max-width:1100px){ footer.footer--deep .footer-hours dt{font-size:13px} }`。
- `.footer-hours dt` 基準 **14px** 不變；窄桌機 **921–1100px 收為 13px**；`footer.footer--deep` 限定不外溢。
- 不變：**字串 `平日（一至五）` 不變**（no string change）；`dd` 不變（`flex:0 0 auto;margin:0;font-size:14px;line-height:1.8;font-weight:900;color:var(--on-red);font-variant-numeric:tabular-nums`，`.is-sat dd{color:var(--yellow)}`）；`gap` 不變（`.footer-hours` `gap:2px`、`dt`/`dt::after` `gap:8px`）；`--line` 不變（`dt::after` `border-bottom:1px dashed var(--line)`，`--line` 只作虛線不作文字色）；`white-space` 不變（`dt` `white-space:nowrap`）；`dt::after` 引導線不變；`forced-colors` 既有 `.hero-ribbon` 等不影響。
- 不新增斷點、不新增色票；**`.nav-sub` 與頁尾 `.nav-sub` 處理不動**；`.hero-ribbon` 不是 `.hero-facts`。

### #2 `.pot-photo--brand img` 特異性
- `.pot-photo--brand img` → **`.pot-photo.pot-photo--brand img`**（保留其餘宣告）；特異性 **(0,2,1) > `.pot-photo img` (0,1,1)**；`width:52%;height:auto` 不變；覆寫 `.pot-photo img` 的 `width/height` **不依賴載入順序（no order reliance）**；**不加 `object-fit`**。
- `.pot-photo--brand picture{display:contents}` 不受影響；**`.pot-photo--brand` 本身不動**（`.pot-photo--brand` `display:flex;align-items:center;justify-content:center;background:var(--board);position:relative`、`::before` 內縮 `--dash` 虛線框、**仍為 `styles.css` 檔尾追加二十九**；此次只改 `.pot-photo.pot-photo--brand img` 檔尾登記）；**`.nav-sub` 不動**。

### #3 `.hero-facts` 全數除役
- 移除 `styles.css` 內全部 `.hero-facts` 規則與 `.hero-facts` 在共用清單中的成員：原 `:25-27` 基礎、`:218-219` ≤680px、原 `:863-873` 事實帶（含 ≤680px 雙欄）、`2026-11-23 追加九` 921–1100px `.hero-facts` 兩欄、`2026-11-24 追加二十四` `.hero-facts li` reflow／`max-width`、`:858` 除役註解、`.pot-item,…,.hero-facts{border-radius}` 成員、paper-grain `.hero-facts` 成員、`forced-colors`／`prefers-contrast` `.hero-facts` 成員、註解引用。
- **`styles.css` 不再有任何 `.hero-facts`**（no rule、no shared-list member、no empty `@media`、no comment 殘留需求）；**no HTML change**（`.hero-facts` 本就無 HTML；不補回）；hero 改由**`.hero-ribbon`**承接（`.hero-ribbon` 不是 `.hero-facts`，`.hero-ribbon` 不受影響）。
- paper-grain 實際表面**不變**，只是**移除原本就不存在的 `.hero-facts`**：5 個表面 `.header`／`.hero-photo`／`.pot-item`／`.menu-board`／`.contact`；`body` 與 `.hero` 不套 `--paper-grain`（`body{background-image:none}`、`.hero` 點紋；`.hero` 原 `:868` `--paper-grain` 被點紋覆蓋）；**`.hero-photo__price` 不清理**；`.hero-photo__price` 退役紀錄不刪。
- `forced-colors`／`prefers-contrast` `background-image:none` 清單不變（去掉 `.hero-facts`）；`.hero-facts` 歷史登記（2026-11-18／2026-11-24 等）**保留作歷史，不刪**；僅修正「CSS 舊規則留待除役」「死規則」等已不實述語。

### #4 `.hero` 兩層（`hero-fiber`＋`hero-cover`）除役；`.hero` 點紋保留
- 移除 `2026-11-19 追加九` 的 `.hero{background-image:url("assets/hero-fiber.png"),url("assets/hero-cover.webp");background-size:192px 192px,cover;background-repeat:repeat,no-repeat;background-position:0 0,center 45%}`；**不再有 `hero-fiber`／`hero-cover` CSS**；CSS 宣告已移除（非「CSS 宣告雖在但被覆蓋」）；**`assets/hero-fiber.png` 與 `assets/hero-cover.webp` 資產保留、不再載入**；`.hero-cover`／`hero-fiber` 歷史登記保留、`2026-11-24 停用，資產保留` 段落保留。
- 同時移除相鄰的 `@media (forced-colors: active){.hero{background-image:none}}` 與 `@media (prefers-contrast: more){.hero{background-image:none}}`（`2026-11-19 追加九` 內）；`.hero` 在 `forced-colors`／`prefers-contrast` 下仍 `background-image:none`——由 `2026-11-23 追加十一`（`@media(forced-colors:active)`）與 `2026-11-24 追加二十一`（`@media(prefers-contrast:more)`）的 `.hero{background-image:none}` 負責，**不丟 `forced-colors`／`prefers-contrast`**；紙紋重置 `body,.header,.hero,.hero-photo,.pot-item,.menu-board,.contact` 不變（去掉 `.hero-facts`）；**no-JS 不受影響**。
- **現用 `.hero` 點紋保留**：`.hero{background-color:var(--sand);background-image:radial-gradient(color-mix(in srgb,var(--ink) 13%,transparent) 1px,transparent 1px);background-size:22px 22px}`（`2026-11-23 追加八`／`2026-11-24` 點紋；1px 圓點、22px 磚距、`color-mix(in srgb,var(--ink) 13%,transparent)`、**不是色彩漸層、不新增色票、不改 `:root` token**；`.hero` `background-color` 不動；`.hero` `background-image:none` under `forced-colors`／`prefers-contrast` 不動）；`.hero` paper-grain `2026-11-18 追加三` 被點紋覆蓋不變；**paper-grain 不因移除兩層改變**。
- **`.hero` `min-height` 歷史全保留、不重新編號**：`2026-11-23 追加七` `.hero{min-height:calc(100vh - var(--header-h))}` → `.hero{min-height:calc(100svh - var(--header-h) - 2px);display:flex;flex-direction:column;justify-content:center}`；`2026-11-23 追加八` **`.hero{min-height:clamp(600px,calc(100svh - var(--header-h) - 2px),860px);display:flex;flex-direction:column;justify-content:center}`**（**`.hero` `:1141` clamp 歷史保留、未刪**；註解「此 clamp 已被檔尾同特異度覆蓋、實際不生效，保留僅為歷史紀錄」）；`2026-11-24 追加二十七` `.hero{min-height:calc(100svh - var(--header-h) - 2px);justify-content:flex-start}` + `.hero-content{flex:1 0 auto}`；≤920px `.hero{min-height:auto}`；**860px 上限 `2026-11-24` 已除役**（`.hero` 無上限 `min-height:calc(100svh - var(--header-h) - 2px)`）；本輪 #4 **不動 `.hero` `min-height`**；`.hero-content` 撐底、底部 `.hero-ribbon` 不動。
- 不新增色票／token／斷點／字串；**`.hero-facts` 仍無 CSS、無 HTML**；**`.hero-photo__price` 不清理**；`.nav-sub` 不動；`.pot-photo--brand` 不動；**no CDP、no rendered-diff claim、no test**。

### 本輪不變與驗證界線
- `.hero-facts` 的 `--paper-grain` 清單**本來就不含 `.hero-facts`**；移除後清單不變。**`.hero-ribbon` 不是 `.hero-facts`**；首頁價格／營業事實不改（`PRODUCT.md` 不動）。
- **`.hero` 原 clamp `styles.css:1141` 歷史保留**；`.hero` `styles.css:945`／`:1137` 兩層 `hero-fiber`＋`hero-cover` 死規則記述**已因 CSS 移除而改為「CSS 宣告已移除、資產保留、不再載入」**（styles.css 內行號隨移除位移、不重新編號）。
- `.hero-facts` 歷史不刪；僅修正與 `styles.css` 現況衝突的「舊規則留待除役／仍保留／死規則」述語；`.hero-photo__price` 退役紀錄、`.pot-photo--text`、`.hero-cover`、`hero-fiber` 等**其他未清理技術債不動**。
- 本輪**no CDP、no rendered-diff claim、no test**；`styles.css` 行號不重新編號；`sitemap.xml` 未 bump；不 commit、不 push。


## 2026-12-03 登記：pot.html 素食鍋（田園番茄／養身藥膳）改用風味參考圖

本輪只動 `pot.html` 的素食兩卡（田園番茄鍋、養身藥膳鍋）：改用與特色區同名鍋的食材照（`pot-garden-tomato-*`、`pot-herbal-health-*`），`<figcaption>` 寫「風味示意圖，素食鍋實際配料以現場供應為準。」；經典／特色分區的 section-top `<p>` 改為 origin 短版（移除「價位帶…逐項價目」句）。`.pot-photo--brand` 在 HTML 已無使用者（`grep` 全站 0 match），規則保留未刪。

### 素食兩卡
- 圖：`<figure class="pot-photo">` + `<picture>`/`<source>`/`<img>`，src/srcset/sizes 與特色區同名鍋卡一致（`pot-garden-tomato-800/400`、`pot-herbal-health-800/400`）。
- caption：`<figcaption>風味示意圖，素食鍋實際配料以現場供應為準。</figcaption>`。
- alt：`鍋序田園番茄鍋風味參考圖片`、`鍋序養身藥膳鍋風味參考圖片`（風味參考圖，非成品湯照）。
- 文字（h3／`pot-lede`）不變。

### 經典／特色／素食 section-top
- 經典 `<p>` 改為兩行：「從清甜高湯到濃郁鮮香，細細品味經典鍋物的不同風貌，找尋屬於自己的暖心滋味。」
- 特色 `<p>` 改為兩行：「跳脫經典，探索更多風味。從濃郁奶香、酸甜蔬果到獨具特化的台式鍋物，為日常增添不一樣的美味體驗。」
- 素食 `<p>` 改為三行：素食鍋物獨立一區、與葷食同價。／素食三鍋的逐項價格與完整價目，／見菜單頁素食鍋物。
- 移除「價位帶…逐項價目…」句（經典／特色；價位本頁不列）。

### `.pot-photo--brand` 現況
- `grep` 全站 HTML 0 match；`.pot-photo--brand` CSS 規則保留（技術債，未清理）。

### 本輪不變與驗證界線
- h1／title／meta／og／JSON-LD 保持 16 種（本輪未動）；menu-shortcut 保持「經典 5 鍋／特色 8 鍋／素食 3 鍋」；頁尾 footer 與 head 保持本地版本；`AGENTS.md` 素食照片規則已同步。
- **no CDP、no rendered-diff claim、no test**；`sitemap.xml` 未 bump；不 commit、不 push。

## 2026-12-03 登記：文案以遠端 origin/main 為底，鍋數維持 16 種（特色 8 鍋）

本輪只改文案與 meta／`<title>`／JSON-LD `dateModified`／頁尾「資訊更新」與 `sitemap.xml` 三筆 `lastmod`；**不動價格、營業時間、地址、電話、共鍋費**，**不動 `script.js`／`styles.css`／`PRODUCT.md`／`AGENTS.md`／`assets/`／`404.html`**；**不新增童心椰奶鍋、叛逆不乖鍋**（遠端有 18 種／特色 10 鍋版本，已決：現站 16 鍋，依 PRODUCT.md §88「現站 16 鍋」）。**no CDP、no commit、no push**。

### index.html
- `<title>` → `鍋序｜民雄中正大學旁平價個人小火鍋，中正大學附近美食推薦`（遠端版，含「中正大學附近美食推薦」關鍵字）
- meta description → `尋找中正大學附近美食？「鍋序」提供170元起的平價小火鍋，包含16種湯底與素食鍋物。適合一個人用餐或聚餐，店旁附設停車場，步行約 1 分鐘。`（遠端文案、18→16 種）
- `og:description`、JSON-LD `description`：本地已是 16 種版本，與目標一致，未改動
- `<h1>` → `鍋序 民雄中正大學旁的個人小火鍋`（遠端版，去掉「民雄」與「中正大學」之間的空格差異）
- 菜單段落兩句 → `經典、特色到素食火鍋，16 種鍋物全部透明標價。`／`還能自己選肉、加肉，高CP值價格全寫在表上。`（遠端文案、18→16 種）
- 營業段句子 → `平日只有晚上開鍋；星期六是唯一中午吃得到的一天，假日聚餐別錯過。`（遠端句，修掉遠端原句結尾重複的句號「錯過。。」為單一句號；保留 `<strong>` 包覆）
- about 段 → `鍋序是民雄中正大學旁的平價小火鍋。一個人 170 元起，多數 190，16 種鍋物、3 款素食同價 190——不用揪團。`（遠端版；「個人小火鍋」→「平價小火鍋」）
- hero-ribbon 第 2 格、pots 導語、photo-note 已是 16，不動
- JSON-LD `dateModified` 2026-11-30 → 2026-12-03；頁尾「資訊更新」2026-11-30 → 2026-12-03

### menu.html
- `<h1>` → `菜單價目｜鍋序火鍋完整價位表 <span class="nowrap">16 種鍋物</span>`（遠端版；`nowrap` 包裝保留，16 種）
- `<title>` → `菜單與價目｜鍋序 — 民雄平價個人小火鍋 170 元起，含素食`（遠端版）
- meta description → `170 元起，16 種鍋物中多數是 190。內用與火鍋外帶同價，換牛肉或羊肉 +10、加肉 +30。`（遠端版）
- `og:description` 本地已是 16 種，不動
- **不**恢復童心椰奶鍋／叛逆不乖鍋兩列；**保留**「內用自助吧無限享用（外帶不提供，品項以現場供應為準），內容見店內環境與自助吧。」用餐須知
- JSON-LD `dateModified`、頁尾「資訊更新」→ 2026-12-03

### environment.html
- 主食卡 `<span class="menu-badge">` `無限供應` → `吃到飽`（依遠端改回；僅此 badge 文字改動）
- alt 文字（王子麵…吃到飽）、h3「主食無限供應」、meta description 不動；`#info` 內用資訊整段與捷徑第 4 項保留
- 本頁無 JSON-LD `dateModified`、頁尾無「資訊更新」字樣，無可 bump 項

### pot.html
- 導言 → `鍋序火鍋（GUO XU HOT POT）開在嘉義縣民雄鄉、中正大學旁，做的是一個人也吃得舒舒服服的平價火鍋。這一頁詳細介紹 16 種湯底與鍋物，實際風味以店家現煮為準。`（遠端版、17→16；保留 `<strong>實際風味以店家現煮為準</strong>`）
- 錯字修正：`獨具特化` → `獨具特色`（該錯字由 2026-12-03 commit 46092ad 引入）
- 素食田園番茄鍋 lede：`不分選肉，不加肉` → `不分選肉、不加肉`
- `<title>` → `鍋品介紹｜鍋序 16 種湯底與鍋物一覽 — 民雄火鍋推薦`（遠端版、17→16）
- meta description → `鍋序火鍋提供16種特色鍋物，包含經典原味、沙茶、麻辣、海鮮、黃金南瓜、養身藥膳、香醇牛奶及素食鍋物。嘉義民雄中正大學旁的平價個人小火鍋，內用自助吧無限享用。`（遠端文案、17→16）
- `og:title` 本地已是 `鍋序鍋品介紹｜16 種鍋物一鍋一則說分明`，不動；`og:description` → `探索鍋序16種經典、特色與素食鍋物，找尋屬於自己的暖心滋味。逐項價格請看菜單頁。`（遠端版、17→16）
- h1、「16 種」、菜單捷徑、素食兩張風味示意圖、section-top 三段 `<p>` 不動（已是目標狀態）
- JSON-LD `dateModified`、頁尾「資訊更新」→ 2026-12-03

### guide.html
- `<title>` → `吃鍋指南｜鍋序火鍋攻略 — 民雄平價火鍋價位、時段與停車`（遠端版）
- 正文 `價位、分區、營業時段、停車` → `價位、分區、營業時間、停車`
- 保留本地 meta description／og:title／og:description（遠端這些是空的，不可刪）
- 保留本地「內用有自助吧嗎？」FAQ
- JSON-LD `dateModified`、頁尾「資訊更新」→ 2026-12-03

### visit.html
- `<title>` → `怎麼來｜店址與旁附停車場資訊`
- meta description → `鍋序怎麼去：店在嘉義縣民雄鄉、中正大學旁，店旁即有公共開放停車場，機車與汽車皆可停放，步行約 1 分鐘。平日晚間 17:00–21:30 營業，週六中午 11:00–21:30。`（遠端 origin/main 原文）
- 正文完全不動；`dateModified`、頁尾「資訊更新」、`sitemap.xml` lastmod 皆不動（本頁只改 meta／title）→ `lastmod` 維持 2026-11-30

### sitemap.xml
- `index.html`、`menu.html`、`guide.html` 三筆 `<lastmod>` 2026-11-30 → 2026-12-03
- `pot.html`／`environment.html` 已是 2026-12-03，不動；`visit.html` 維持 2026-11-30

### 本輪不變與驗證界線
- 價格、營業時間、地址、電話、共鍋費、`script.js`、`styles.css`、`PRODUCT.md`、`AGENTS.md`、`assets/`、`404.html` 一律未動；不新增童心椰奶鍋／叛逆不乖鍋；menu 仍不含此二鍋（依 PRODUCT.md §88「現站 16 鍋」）。
- **no CDP、no rendered-diff claim、no test**；未 commit、未 push；DESIGN.md 本節為 append-only 追加。

## 2026-12-05 登記：Google Tag Manager full snippet KEEP + UPDATE_DOCS

- **GTM KEEP，不是 REMOVE/MINIMAL_KEEP**：7 頁（`index.html`、`menu.html`、`environment.html`、`pot.html`、`guide.html`、`visit.html`、`404.html`）皆保留 Google Tag Manager `GTM-PHSNV5QQ`，改為官方完整片段；不改 container ID；不發明 `G-...`。
- `<head>` 內放 `<!-- Google Tag Manager -->` + `<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src='https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);})(window,document,'script','dataLayer','GTM-PHSNV5QQ');</script>` + `<!-- End Google Tag Manager -->`；移除舊半套 `window.dataLayer = window.dataLayer || []; function gtag(){dataLayer.push(arguments);}` 與 `gtag('js', new Date());`。
- `<body...>` 後立即 `<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-PHSNV5QQ" height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>`；`style="display:none;visibility:hidden"` is official noscript, not repo styling redesign；no `@import`；noscript 不影響 `.js` gate、`script.js`、no-JS readable。
- no `gtag('config','G-*')` unless user supplies `G-*`; no invented `G-*`; no secret；如需 GA `gtag config`, 先回報等用戶提供 `G-*`。
- `404` 仍 no `script.js`, `noindex,follow` unaffected；6 頁 `.js` inline 與 `visit.html` map gate unaffected；`script.js`／`styles.css`／`sitemap.xml`／`robots.txt`／`assets` unaffected；no CDP、no headless Chrome、no 進階量測、no npm、no commit、no push。
- 文件：`PRODUCT.md §7` 外部依賴 add **Google Tag Manager (`GTM-PHSNV5QQ`) on all 7 pages; no `gtag('config','G-*')` unless user supplies `G-*`; no other external**, keep Google Fonts + Maps；`AGENTS.md` note GTM full snippet + no-JS + `404`, no `G-*`, `noindex`, `script.js`, styles unaffected, see `PRODUCT.md §7`; `DESIGN.md` append-only no reorder；`PRODUCT.md §8`/`§88` not relevant; `PRODUCT.md §3.7` doesn't exist; `PRODUCT.md §88` → `PRODUCT.md §5 第 88 行` if encountered.

## 2026-12-05 登記：Batch 1（GTM 之後的文件與 sitemap 對齊，append-only）

本節 **append-only** 追加於上一節 GTM 登記之後，不重排、不改寫既有登記。GTM 已是本批 **#1** 並先行登記（見上一節「2026-12-05 登記：Google Tag Manager full snippet KEEP + UPDATE_DOCS」），與 `PRODUCT.md §7` 的對應亦在上一節寫明，本節只補 Batch 1 其餘實際現況，不重複宣稱 GTM 為本節新增。既有合法引用章節為 `PRODUCT.md §5`、`§6`、`§7`、`§8`、`§3.1`、`§3.2`、`§2`；本節不新增店家事實，僅登記程式、圖檔與 sitemap 現況；鍋數陳述如需引用，以 `PRODUCT.md §5 第 88 行` 為準。

### 各頁實際變更（Batch 1，GTM 全 7 頁完整片段除外另見上一節 #1）

- **`visit.html`**：`<title>` 改為「怎麼來｜中正大學附近火鍋，店旁停車場｜民雄火鍋怎麼去」，另有 GTM head 片段與 body 後 GTM `<noscript>`；正文未改。`dateModified`、頁尾「資訊更新」、sitemap `lastmod` 維持 2026-11-30（title／meta 類變更不 bump）。Inline 姿態不得概述為「無 inline」：本站內有 `.js` inline、GTM inline 與 `style=`（GTM `<noscript>` iframe）例外，另有 `visit.html` 地圖閘門 inline script 與其 `<noscript>` 替代導覽。
- **`index.html`**：meta description 改寫，另有 GTM；`dateModified`、頁尾「資訊更新」、sitemap `lastmod` 維持 2026-12-03（meta-only 不 bump）。
- **`menu.html`**：補 `og:image:type`；海鮮拼盤列名改「超值海鮮拼盤」；漢堡按鈕補 `type="button"`（U1）；JSON-LD `dateModified` → 2026-12-05、頁尾 `.footer-note`「資訊更新」→ 2026-12-05、sitemap `lastmod` 同步 2026-12-05。
- **`pot.html`**：`<title>` 用語改「鍋物一覽」；補 `og:image:type`；導言去掉「湯底與」與 `<strong>` 包覆；漢堡按鈕補 `type="button"`（U1）；牛奶鍋照片改 `<picture>`（見 assets 節）；JSON-LD `dateModified` → 2026-12-05、頁尾 `.footer-note`「資訊更新」→ 2026-12-05、sitemap `lastmod` 同步 2026-12-05。
- **`guide.html`**：僅 GTM head 片段與 body 後 `<noscript>` 變更；title／meta／`dateModified`（2026-12-03）／頁尾「資訊更新」／sitemap `lastmod` 皆不動、不 bump。
- **`environment.html`**：新增 `robots` meta；meta／`og:description` 用語調整；補 `og:image:type`／`width`／`height`／`alt`；營業晶片補 sr-only「看完整營業時間」；漢堡按鈕補 `type="button"`（U1）；用餐空間大圖、自助吧 5 卡與主食卡改 `<picture>` WebP `<source>`＋JPG `<img>`（`srcset`／`sizes` 與改版前同組）；主食卡 alt 改寫；頁尾 `.footer-note` 新增「資訊更新：2026-12-05」。本頁 JSON-LD **無 `dateModified`**，無可同步欄位；sitemap `lastmod` → 2026-12-05。本頁無頁內 inline `<style>` 區塊、無頁面專屬 `style=`，樣式只來自共用 `styles.css`（全 7 頁 GTM `<noscript>` iframe 的官方 `style="display:none;visibility:hidden"` 屬 GTM 例外，不計頁面樣式）。

### U1／U2／U4／A2（no U3）與 CSS append-only

- **U1 `type=button`**：漢堡按鈕補 `type="button"`，現況見於 `menu.html`／`pot.html`／`environment.html`／`visit.html` 四頁；不宣稱未見於其餘頁面者已補。
- **U2**：`styles.css` 檔尾 append-only 追加的兩組規則——`@media (prefers-reduced-motion: reduce){.faq-item summary{transition:none}}`（`.faq`）與 `.buffet-picture picture{display:block;width:100%;height:100%}`、`.buffet-picture picture>img{width:100%;height:100%;object-fit:cover}`（供 environment 新增的 `<picture>` 撐滿 `.buffet-picture`）。
- **U4**：`.hero .hero-left > p:not(.hero-tag-lead){font-weight:400}`；未引入 `font-weight:500`。
- **no U3**：本批無 U3 已完成項，不把 U3 登記為落地；hero 段落字重實際為 U4 的 400。
- CSS 紀律不變：檔尾按日期/批次追加、**不改舊規則、不重排**、不新增色票／斷點／token；字重仍只用既有字型體系，無 `font-weight:500`。

### Assets：`pot-milk` 與 `guoxu` 系列（A2）

- **`pot-milk-{400,800}`**：新增 `pot-milk-400.webp`（21,746 bytes）／`pot-milk-800.webp`（52,598 bytes），既有 JPG 重壓為 29,538／84,422 bytes；`pot.html` 牛奶鍋卡改 `<picture>` 先給 WebP `<source>`、JPG `<img>` fallback，`srcset`／`sizes` 不變，`width`／`height` 改 800×600。
- **`guoxu` 系列**：`guoxu-hotpot-spacious-seating-{400,800}` 與自助吧 `guoxu-buffet-{drinks,seasonal-fruit,egg-pudding,mimei-ice-cream,sweet-potato-chips,noodles-rice}-{400,800}` 新增同名 `.webp`，既有 JPG 全數重壓；`environment.html` 對應圖改 `<picture>` WebP＋JPG，`srcset`／`sizes` 與改版前同組、不變。
- **已登記 >90KB 例外（單檔）**：`guoxu-buffet-drinks-800.jpg` 實際 **112,058 bytes**，超過單檔 ≤90KB 上限，登記為例外並保留；本批**未新增 600w**，既有 400w／800w `srcset` 與 `sizes` 不變。其 WebP `guoxu-buffet-drinks-800.webp` 為 **89,172 bytes**，在 ≤90KB 內、非例外。其餘 `guoxu`／`pot-milk` JPG 本批重壓後均在上限內。

### sitemap.xml（本批結尾同步）

- Bump 至 **2026-12-05** 三筆：`menu.html`（`dateModified`＋`.footer-note`＋`lastmod` 同步）、`pot.html`（同上三同步）、`environment.html`（無 `dateModified`，僅 `.footer-note`＋`lastmod`）。
- 不 bump：`index.html`（meta-only＋GTM，維持 2026-12-03）、`guide.html`（維持 2026-12-03）、`visit.html`（title 變更屬 meta 類，維持 2026-11-30）；`404.html` 為 `noindex,follow`、不在 sitemap。

### 本輪不變與驗證界線

- 本文件登記時點 Batch 1 程式與圖檔已在 working tree；本次文件同步僅改 `sitemap.xml`、`AGENTS.md`、`DESIGN.md`，未改 HTML／`styles.css`／`script.js`／assets／`PRODUCT.md`。
- **no rendered claim**（no rendered-diff、無視覺渲染結論）、**no tests**、**no CDP**（未開 headless Chrome／進階量測），僅靜態比對 diff 與檔案大小；**no commit、no push**。

## 2026-12-05 addendum：guide／visit 補登（append-only）

- `guide` 完整範圍為 #6：GTM + `og:image:type` + `type=button` + JSON-LD `營業時段→營業時間`，no `lastmod`。上一節 Batch 1 的 `guide.html` 條目僅記 GTM（GTM-only）**不完整**；依 append-only 不改寫舊條目，在此補登實際現況：`guide.html` 除 GTM 外，另有 `og:image:type`、hamburger `type="button"`（U1）、JSON-LD `name` 的「營業時段→營業時間」；`visit.html` 另有 `og:image:type`。`guide` + `visit` 兩頁的 `og:image-type` 已補（即 `og:image:type`，`content="image/jpeg"`，緊接 `og:image` 之後）。
- 本次補登不 bump：`guide.html`／`visit.html` 皆 **no `lastmod`**（`visit` 維持 2026-11-30），no `dateModified` 變更、no `.footer-note` 變更；no `PRODUCT.md`、no `styles.css`、no `script.js`、no `sitemap.xml` 變更。
- U1 `type="button"` 範圍：U1 six pages `index.html`／`menu.html`／`environment.html`／`pot.html`／`guide.html`／`visit.html`；`404.html` no hamburger。
- **no rendered** claim（no rendered-diff、無視覺渲染結論）、no tests；本次僅 `DESIGN.md` append-only 追加，不重排、不刪改舊條目，未 commit、未 push。

## 2026-12-06 登記：English pages 加入後頁面計數校正（append-only）

本節以 append-only 追加，不改寫、不重排既有登記：既有各 dated 登記（2026-11-13 營業狀態徽章、2026-11-24、2026-11-30、2026-12-01、2026-12-03、2026-12-05 GTM 與 Batch 1 等）中「6 頁／7 頁／7 檔」等計數為**當時**中文 6 頁（＋404）狀態的歷史紀錄，保留作歷史；自本節起，現況真值以本節為準。本節僅校正文件計數與中英同步清單的對應位置，未改商家事實、未改 HTML／CSS／JS／`sitemap.xml`、未 bump 任何 `lastmod`。

- **頁面總數**：12 production language pages＝中文 6（`index.html`／`menu.html`／`environment.html`／`pot.html`／`guide.html`／`visit.html`）＋英文 6（`index-en.html`／`menu-en.html`／`environment-en.html`／`pot-en.html`／`guide-en.html`／`visit-en.html`）；另加 `404.html`（zh-only、簡化頁、`noindex,follow`、無 `script.js`／`script-en.js`、有 GTM、不進 sitemap）共 **13 頁**。根目錄 `google371311c1ce0371c1.html` 為站點驗證檔，不計 production 頁、不入 sitemap。
- **共用機制計數**：`.js` gate 12 production pages（404 無 `.js` gate）；Google Tag Manager 官方完整片段 **13 頁**（12 production＋404），無 `gtag(`、未發明 `G-*`；`canonical`／`og:url`／`og:image`／`twitter:card`／reciprocal `hreflang`／`aria-current="page"`／語言切換連結存在性 各 12 production pages；`theme-color`（`#8e2428`）12 production（＋404 共 13 檔）。
- **頁尾計數**：`footer.footer--deep` 12 production pages（404 維持簡化紙白頁尾）；`.footer-nav` 共 13 檔（12 production＋404）、每檔 6 連結；`.footer-hours` 12 production（404 無此欄）；footer IG→LINE 順序 12 production 一致（404 無社群）。
- **JSON-LD／sitemap 計數**：JSON-LD 可解析、`priceRange` 8 production pages（中英 index／menu／pot／guide），只放 `priceRange`、不逐項列 MenuItem；`telephone` 10 production（environment 中英兩頁除外）；`dateModified` 10 production（同樣排除 environment 中英兩頁，本輪不改）；營業時間週六單獨一條、Mon–Fri＋Sun 現況分組，本節不改 JSON-LD 結構。`sitemap.xml` **12 筆** production URLs（`lastmod` 12 筆），不含 404 與驗證檔；本輪純文件校正不 bump `lastmod`。
- **scripts／notice-bar／同步位置**：中文頁載 `script.js`、英文頁載 `script-en.js`，兩份 `HOURS` 目前同值但為兩份副本，改時間與 `data-mobile` 短句須中英兩檔同步（是否收斂單一真相未決，本節不裁決）；`notice-bar` 中文 6 頁有註解公告位、英文 6 頁目前無，本輪不新增。價格、營業時間、電話／IG／LINE、鍋數、自助吧的中英同步位置見 `PRODUCT.md` §3／§4／§5／§7／§9 與 `AGENTS.md`「改資料的連動清單」（含英文頁 `index-en`／`menu-en`／`pot-en`／`guide-en` 的價格字串查核範圍、`index-en`／`visit-en`／`guide-en`＋`script-en.js`＋英文頁尾的營業時間、英文鍋數寫法 `16 total including 3 vegetarian`／`16 soup bases including 3 ...`）。
- **明確不裁決（留待後續專門登記）**：本節**不**登記 `.lang-switch` 的完整視覺規格，**不**宣稱 `styles.css` 檔尾的 1200px media 為已登記斷點；本站斷點仍只 1100／920／680px，本節不新增斷點、不改 CSS。`.map-studio` 例外不變（`visit.html`／`visit-en.html`），`--map-*` 出了 `.map-studio` 不得使用。

## 2026-12-06 登記：921–1200 header open-now 狀態晶片 1200px 例外（不改 CSS）

本節以 append-only 追加於上述 2026-12-06 計數校正節之後，不改寫、不重排舊登記。本節僅登記 `styles.css` 檔尾既有 1200px media 為例外，不將 1200px 列為基礎斷點；本站基礎斷點仍只 1100／920／680px（桌機側以 `min-width:921px` 表示 >920px）。上一節當時「不宣稱 1200px media 為已登記斷點」的歷史文字保留不動，本節為其後續專門登記。

- **使用者裁決**：登記 1200px 例外，不改 CSS。本次不是 `1200→1100`，不新增 query、不移除 query、不改 breakpoint 基礎 1100／920／680px、不改 `styles.css`。
- **既有精確 query 與 declarations**（`styles.css` 檔尾，921px–1200px）：

  ```css
  @media (min-width: 921px) and (max-width: 1200px) {
    .header .open-now--head {
      max-width: 220px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }
  ```

- **作用範圍**：921px–1200px 內只影響 `.header .open-now--head`（`max-width: 220px`、`overflow: hidden`、`text-overflow: ellipsis`、`white-space: nowrap`）；≤920px 與 >1200px 不受這段 query 影響；本段未直接作用於 `.lang-switch`，亦未改變 sr-only／`data-mobile` 機制。
- **append-only 紀律**：本次未改 `styles.css`、未改舊 `DESIGN.md` 段落、未新增真正的 CSS query，只登記既有 query 的例外；如之後要調整此段，只能 append-only 追加，並另案授權與量測，不得改寫舊規則、不得重排。
- **驗證界線**：**no rendered claim**、not measured；本次無 rendered／screenshot／CDP／headless 驗證，不宣稱視覺通過，亦不宣稱實際溢出狀況已驗證。
- **分開未決**：`.lang-switch` 的完整視覺規格仍分開未決、不在本節裁決（不做 T9）；`.map-studio` 例外與本節不相關，維持不變。

## 2026-12-06 登記：HOURS 兩份副本，只文件不重構

本節以 append-only 追加於上述 2026-12-06 1200px 例外節之後，不改寫、不重排既有登記。上一節計數校正中關於收斂與否的未決文字僅為該節當時的歷史文字，保留不動；自本節起，`HOURS` 現行政策以下述本節為準。

- **使用者裁決**：`HOURS` 只做文件登記，不重構／不收斂為單一真相、不去重，無去重計畫。本次不改 JS、不改營業時間、不改 no-JS／static、不改 HTML／CSS／sitemap。
- **現況證據（兩份同值副本）**：`script.js:69` 的 `HOURS` 與 `script-en.js:68` 的 `HOURS` 完全相同，均為週日與週一至週五 17:00–21:30、週六 11:00–21:30；平日無午間時段，不靜默改時。兩檔檔頭註解稱 single source of truth／單一真相，但程式現況是中英兩份副本，文件真值以兩份副本登記為準，不宣稱 `HOURS` 僅存於中文那一支。
- **兩支共備的四行為**：漢堡選單、`.open-now` 營業狀態（`Asia/Taipei`、取不到時區保留 HTML 靜態字）、分類捷徑 scroll-spy、營業表「今天」列，中英兩支皆備；`data-mobile` 中文由 `script.js`、英文由 `script-en.js` 寫入；關 JS 時靜態字串、時刻表與 nav 扁平清單仍可讀（no-JS readable），本次不改此設計。
- **改時間同步**：須 `script.js`＋`script-en.js`＋靜態字串＋中英 `data-mobile`＋footer（`.footer-note`／`.footer-hours`）／hours 表與 JSON-LD `openingHoursSpecification` 同步；權威同步清單見 `PRODUCT.md` §4 第 5 點與 §7「共用 JS」列，以及 `AGENTS.md`「`script.js`／`script-en.js` 與刻意的免 JS 設計」、「改資料的連動清單」營業時間列與詞彙表 `HOURS`。
- **驗證界線**：本登記僅改文件文字，不宣稱任何 CSS 變更、JS 變更或 rendered／視覺結果；不改 `script.js`／`script-en.js`、`styles.css`、`sitemap.xml` 或任何頁面 JSON-LD，營業時間數值不變。

## 2026-12-06 登記：`.lang-switch` 語言切換、English pages 與 `script-en.js`

本節以 append-only 追加於上述 2026-12-06 HOURS 節之後，不改寫、不重排既有登記。前節計數校正中「不登記 `.lang-switch` 完整視覺規格」與 1200px 例外節中「`.lang-switch` 分開未決」的文字，僅為各該節當時的歷史文字，保留不動；自本節起，`.lang-switch`、English pages 導覽與 `script-en.js` 的現行登記以本節為準。本節不改 CSS、JS、HTML 或 `sitemap.xml`，不新增店家事實，不改營業時間與價格。

### `.lang-switch` DOM、狀態與既有 CSS 登記邊界

- **DOM 與文字**：12 production pages 各有一個 `.lang-switch`，位於 `.header nav` 內，形式為 `.header nav a.lang-switch` 的一般 `<a>` 連結；中文頁文字為 `EN`（`lang="en"`、`aria-label="Switch to English version"`），連到對應 `-en.html` 英文頁；英文頁文字為 `中文`（`lang="zh-Hant"`、`aria-label="切換至繁體中文版"`），連到對應中文頁。連結為 reciprocal 對應頁，不是語言首頁總入口。
- **既有樣式來源**：本節只登記 `styles.css` 檔尾既有 `.header nav a.lang-switch` 規則，不新增色票、hex、token 或斷點。既有預設狀態使用 `var(--yellow)` 底、`var(--deep)` 字、`2px solid var(--ink)` 邊、`var(--shadow-1)` 硬陰影與字重 900，並以 `white-space: nowrap`、`flex-shrink: 0` 避免語言切換被擠成直行；`hover` 與 `focus-visible` 共用同一組狀態，改為 `var(--red)` 底、`var(--on-red)` 字與 `border-color: var(--ink)`。本節不杜撰未見於該規則的 `:active`、位移或像素規格，不改動既有宣告。
- **無障礙與免 JS**：`.lang-switch` 是普通錨點，不依賴 JS、不是 `.js` gate 控制的漢堡專屬元素，也未登記為 mobile-only hidden；關 JS 時仍隨頁首導覽以扁平清單出現並可點。`forced-colors` 方面，本節不新增 `.lang-switch` 專屬覆寫、不宣稱專屬補丁；既有 `.header nav a[aria-current="page"]` 等 forced-colors 非顏色線索保留不動，未來若需專屬處理須另案 append-only 登記。**no rendered claim**、not measured（無渲染、截圖、CDP 或量測結論）。

### 12 production pages、hreflang 與 locale

- **頁面範圍**：中文 6 頁（`index.html`／`menu.html`／`environment.html`／`pot.html`／`guide.html`／`visit.html`）各有一個 `.lang-switch` 且載 `script.js`；英文 6 頁（`index-en.html`／`menu-en.html`／`environment-en.html`／`pot-en.html`／`guide-en.html`／`visit-en.html`）各有一個且載 `script-en.js`；`404.html` 無 `.lang-switch`、無 `.js` gate、無 `script.js`／`script-en.js`，維持不變。
- **語言標記**：中文頁 `lang="zh-Hant"`、英文頁 `lang="en"`；12 production pages 皆有 reciprocal `hreflang`（`zh-Hant`／`en`／`x-default`），`x-default` 指向中文對應頁；英文頁 `og:locale` 為 `en_US`、中文頁為 `zh_TW`；每頁 `canonical` 指向自己，現行頁導覽另以 `aria-current="page"` 標示（與 `.lang-switch` 本身不同，不混用）。
- **sitemap 界線**：英文 6 頁已在 `sitemap.xml` 的 12 production URLs 內（見 2026-12-06 計數校正節），本節僅交叉引用，不改 SEO 欄位、不 bump `lastmod`、不改 `sitemap.xml`。

### `script-en.js` 行為（與 `script.js` 對應四行為）

- **四項共備行為**：`script-en.js` 與 `script.js` 對應四件事——漢堡選單（`aria-expanded`／Esc／`focusout`／點外面關閉）、`.open-now` 營業狀態、分類捷徑 scroll-spy、營業表「今天」列；英文頁的 `.js` gate、關 JS 時 nav 扁平清單可讀與靜態字串可讀設計不變。
- **營業狀態與 `data-mobile`**：英文版 `HOURS` 位於 `script-en.js:68`，以 `Asia/Taipei` 判斷，取不到時區時在 `catch` 返回並保留 HTML 靜態字；英文短句由 `script-en.js` 寫入 `data-mobile`。此處僅交叉引用上一節 HOURS 登記：`script.js:69` 與 `script-en.js:68` 是兩份同值副本，只做文件登記、不重構、不收斂，本節不改 JS、不改時間。
- **scroll-spy 與今天列**：`.menu-shortcut a` scroll-spy 在英文頁同樣寫 `aria-current="location"` 並切換 `is-current`；營業表今天列的英文 chip 文字為 `Today`（`.today-chip`／`.today-dot`／`tr.is-today`），與中文頁對應但文字不同，本節不改此行為。
- **與 GTM／地圖閘門分離**：`script-en.js` 不寫 GTM／`dataLayer`；GTM 仍依 2026-12-05 登記為 13 頁官方完整片段（12 production＋404），本節不重複宣稱容器細節、不發明 `G-*`。`visit-en.html` 的地圖閘門仍是該頁 inline script 與其 `<noscript>` 替代導覽，不屬於 `script-en.js`。

### 交叉引用（不重複登記、不擴大宣稱）

- **`notice-bar`**：現況為中文 6 頁有註解公告位（`environment.html` 已還原為 comment-only slot）、英文 6 頁目前無 notice slot，不捏造公告內容，本節不新增元件、不改 CSS；公告政策以計數校正節與各頁現況為準。
- **1200px 例外**：見上一專門節登記的 `@media (min-width: 921px) and (max-width: 1200px)`，該 query 只直接作用於 `.header .open-now--head`，未直接作用於 `.lang-switch`；基礎斷點仍為 1100／920／680px，1200px 是例外不是新基礎斷點，本節不改 CSS。
- **`HOURS`**：見上一節——兩份副本同值、只文件不重構；改時間仍須雙檔＋靜態字串＋中英 `data-mobile`＋footer／hours＋JSON-LD 同步，本節不改營業時間數值。
- **`.map-studio`**：`visit.html`／`visit-en.html` 的 `.map-studio` 第一個明文視覺例外不變，`--map-*` 出了 `.map-studio` 不得使用；本節的 `.lang-switch` 不使用 `--map-*`，亦不因此取得漸層或點陣字例外。

### 本輪界線

- **append-only**：本節追加於檔尾，不改寫舊登記、計數、既有未決文字或歷史行號；若未來再調整，只能在本節之後 append-only 補登。
- **未改檔案**：本次僅 `DESIGN.md` 本節為本任務變更（加上既有 working tree 先前變更），未改 `styles.css`、`script.js`、`script-en.js`、任一 HTML、`sitemap.xml`、`PRODUCT.md`、`AGENTS.md` 或 `README.md`；未改任何店家事實，未 commit、未 push、未合併。

## 2026-12-06 登記：頁首桌機導覽收緊間距＋禁止折行（方案 A，append-only）

本節以 append-only 追加於 `.lang-switch` 登記節之後，不改寫、不重排既有登記。先前 1200px 例外節中「921–1200px 晶片 `max-width:220px`」的文字保留為當時歷史；自本節起，≥1101px 的晶片上限由本節後追加規則中和為 `max-width:none`，921–1100px 仍續用 220px 上限與追加三十一的收緊規則。本節不新增基礎斷點（沿用 1100 的 ≥ 側寫法 `min-width:1101px`）、不新增色票／hex／token、不改圓角、陰影、字級與觸控下限。

- **使用者裁決**：方案 A——收緊間距＋禁止折行，保留 7 項導覽（含 `.lang-switch`）與狀態晶片，不提早收成漢堡、不移除晶片、不折到第二列。
- **問題成因（靜態估算）**：內頁 header 一列合計（logo＋晶片＋7 項導覽＋CTA＋間距）在容器上限 `min(1140px, 100% - 44px)` 下超出可寬，flex 壓縮連結後 CJK 文字逐字折行；既有防護只涵蓋 921–1100px，1101px 以上無 `nowrap`。首頁晶片在 hero 不在 header，不受影響；受影響為 5 個中文內頁＋5 個英文內頁。本節估算未經渲染量測，不宣稱實測寬度。
- **新增規則**（`styles.css` 檔尾，緊接 1200px 例外之後）：`@media (min-width:921px)` 時 `.header nav{flex-wrap:nowrap}`、`.header nav a{white-space:nowrap}`，晶片 `flex:0 1 auto;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis` 且圓點 `flex-shrink:0`、文字 span `min-width:0;overflow:hidden;text-overflow:ellipsis`，讓晶片成為唯一的收縮點；`@media (min-width:1101px)` 時 `.navwrap{gap:20px}`、`.header nav{gap:16px}`、`.header nav a{padding-inline:6px}`（`.lang-switch` 維持 `padding-inline:12px`；`aria-current="page"` 貼紙既有較高特異性 `padding-inline:10px` 不受影響）、晶片 `max-width:none` 中和 220px 上限。
- **不變界線**：≤920px 行為（漢堡、晶片 `data-mobile` 短句、CTA 順序）不變；921–1100px 追加三十一（`gap:14px`／`gap:8px`／`padding-inline:6px`／CTA 內距）與 1200px 例外（220px）仍續用，只新增較寬側的覆蓋；`forced-colors`／`prefers-reduced-motion`／`prefers-contrast`、44px 觸控下限、no-JS 扁平導覽、`.map-studio` 例外與 `--map-*` 隔離均不變；不改任何 HTML／JS／`sitemap.xml`，不 bump `lastmod`／`dateModified`。
- **驗證界線**：**no rendered claim**、not measured；本次未做 CDP／headless／截圖量測，未宣稱 1101–1920px 視覺通過。靜態檢查僅 `git diff --check` 與 CSS 追加位置確認；實際寬度驗收（1101／1200／1201／1366／1512px、200% 縮放、關 JS、320／360px 不變、無水平捲動）留待使用者同意量測後另案。
