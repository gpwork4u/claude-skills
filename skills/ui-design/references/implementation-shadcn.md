# 實作流程（shadcn/ui）

藝術方向（見 `style-genome.md`）確定後，依以下三階段實作。

拆元件清單時對照 `component-patterns.md` 的 60 項元件檢查表；
動效規格對照 `motion-patterns.md`；logo/品牌標記對照 `logo-symbols.md`。

---

## 核心原則

- **Components First**：先建立獨立元件，再組合成頁面
- **Preview Before Layout**：元件完成後先整理成 HTML 預覽檔，確認視覺正確性
- **shadcn/ui 優先**：所有 UI 元件優先使用 shadcn/ui 開源元件庫

---

## 第一階段：Component 元件建立

### 1.1 需求分析

在開始撰寫任何程式碼之前，必須先：

1. **拆解頁面結構**：將設計需求拆分為獨立的 UI 元件
2. **識別 shadcn/ui 元件**：確認哪些需求可直接使用 shadcn/ui 元件
3. **識別自訂元件**：確認哪些需求需要自訂元件
4. **列出元件清單**：產出完整的元件依賴樹

```
範例元件清單：
├── Header（自訂）
│   ├── Logo（自訂）
│   ├── NavigationMenu（shadcn/ui）
│   └── Button（shadcn/ui）
├── HeroSection（自訂）
│   ├── Badge（shadcn/ui）
│   └── Card（shadcn/ui）
├── Sidebar（自訂）
│   ├── ScrollArea（shadcn/ui）
│   └── Accordion（shadcn/ui）
└── Footer（自訂）
```

### 1.2 shadcn/ui 元件使用規範

#### 安裝方式

```bash
# 初始化 shadcn/ui（如尚未初始化）——一律帶完整參數，非互動執行
# 例：Vite + Tailwind v4（2026-12-05 實測可用）
npx shadcn@latest init -t vite -b radix -p nova --no-monorepo -y

# 安裝所需元件（可一次多個，加 -y 跳過確認）
npx shadcn@latest add button card dialog -y
# ...依需求安裝
```

> 新版 `npx shadcn@latest init` 不帶參數時會互動式詢問 preset（Nova / Vega …）等選項，agent 執行會卡在提示。`-t` 指定框架模板（vite / next …）、`-b` 指定 primitives（radix …）、`-p` 指定 preset、`--no-monorepo` 跳過 monorepo 詢問、`-y` 接受其餘預設。參數名稱以 `npx shadcn@latest init --help` 為準，CLI 改版時先查一次。preset 會帶自己的字體（例如 Nova 預設 Geist），genome 的 typography 要覆寫它，見下方 CJK 提醒與 `style-genome.md`。

#### 既有專案導入 Tailwind：漸進啟用 preflight

Tailwind 的 preflight 會重設全站基礎樣式（標題字級、清單符號、margin、按鈕外觀），既有頁面的標題與清單會直接壞掉。改版還沒落地前，先只載 theme 與 utilities：

```css
/* 過渡期：不載 preflight */
@layer theme, base, components, utilities;
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/utilities.css" layer(utilities);
```

改版的頁面全部換完後，再換回完整的 `@import "tailwindcss";`（含 preflight），並逐頁檢查舊樣式是否還依賴瀏覽器預設值。過渡期 shadcn 元件少了 preflight 可能有原生邊框或背景殘留，在預覽裡確認。

#### 深色模式跟隨系統

shadcn 預設用 `.dark` class 切換。產品要跟著作業系統時，改成 media query：

```css
/* 取代 @custom-variant dark (&:is(.dark *)); */
@custom-variant dark (@media (prefers-color-scheme: dark));

:root {
  --background: oklch(1 0 0);
  /* ...淺色變數 */
}

/* 取代 .dark { ... } */
@media (prefers-color-scheme: dark) {
  :root {
    --background: oklch(0.145 0 0);
    /* ...深色變數 */
  }
}
```

需要「跟隨系統 + 手動切換」時才保留 `.dark` class，並由 JS 依 `matchMedia("(prefers-color-scheme: dark)")` 加上 class；兩種機制不要混用。

#### Path alias（TypeScript 7）

TypeScript 7 已移除 `baseUrl`，path alias 只能用 `paths`（路徑相對於 tsconfig 所在位置）。網路上的 shadcn 範例常寫 `baseUrl`，不要照抄：

```json
{
  "compilerOptions": {
    "paths": { "@/*": ["./src/*"] }
  }
}
```

Vite 專案的 `tsconfig.json` 與 `tsconfig.app.json` 都要有這段（shadcn CLI 讀根目錄的 `tsconfig.json`），`vite.config` 的 `resolve.alias` 也要對應設定。

#### 品牌 token → shadcn 變數

改版時既有品牌色是硬性錨點（見 `style-genome.md` 的「Existing brand anchors」）。先把品牌 token 對應到 shadcn 變數，再改元件：

| 品牌 token | shadcn 變數 | 注意 |
|-----------|------------|------|
| 品牌主色 | `--primary` | 主要按鈕底色、重點連結 |
| 主色上的文字 | `--primary-foreground` | 對 `--primary` 至少 4.5:1；不夠時改深色文字，或另做加深的填色版主色 |
| 品牌淡色 / 次色 | `--accent`、`--accent-foreground` | shadcn 把 accent 用在 hover / 選取底，放淡色，不要放飽和主色 |
| 品牌中性色 | `--background`、`--foreground`、`--card`、`--muted`、`--muted-foreground`、`--border`、`--input` | `--muted-foreground` 對 `--background` 至少 4.5:1 |
| focus 色 | `--ring` | 對相鄰背景至少 3:1；常用主色，但淺色主色要加深 |
| 錯誤 | `--destructive` | 品牌主色是紅 / 橘時，destructive 要拉開色相或明度，避免「主要動作」跟「危險動作」看起來一樣 |
| 圖表 / 側欄 | `--chart-1`…`--chart-5`、`--sidebar-*` | 從同一組品牌 token 推導，不要另起色票 |

**對比檢查步驟**（淺色、深色各跑一次）：

1. 列出實際會疊在一起的配對：`foreground/background`、`muted-foreground/background`、`primary-foreground/primary`、`accent-foreground/accent`、`destructive` 文字或填色、`ring/background`、logo 對它實際擺放的底色。
2. 用工具算出數值（瀏覽器 DevTools 的對比資訊，或用 `culori` 之類的套件寫小腳本，oklch 先轉 sRGB 再算 WCAG 對比），不要目測。
3. 門檻：內文 4.5:1、大字（≥ 24px 或 ≥ 18.66px 粗體）與 UI 元件 / focus 指示 3:1。
4. 數值寫進 StyleGenome 或 tokens 檔的註解；不過的配對調 token，不要在元件裡個別覆寫。

#### 常用元件對照表

| 需求場景 | shadcn/ui 元件 | 說明 |
|---------|---------------|------|
| 按鈕操作 | `Button` | 支援 variant: default, destructive, outline, secondary, ghost, link |
| 卡片容器 | `Card`, `CardHeader`, `CardContent`, `CardFooter` | 內容區塊容器 |
| 對話框 | `Dialog`, `AlertDialog` | 彈出式互動 |
| 表單輸入 | `Input`, `Textarea`, `Select`, `Checkbox`, `RadioGroup` | 表單元素 |
| 導覽列 | `NavigationMenu`, `Menubar` | 頁面導覽 |
| 資料表格 | `Table`, `DataTable` | 結構化資料展示 |
| 標籤頁 | `Tabs` | 內容分頁 |
| 側邊欄 | `Sheet`, `Sidebar` | 側邊面板 |
| 通知提示 | `Toast`, `Sonner` | 操作回饋 |
| 下拉選單 | `DropdownMenu`, `Command` | 選項操作 |
| 骨架屏 | `Skeleton` | 載入狀態 |
| 頭像 | `Avatar` | 使用者頭像 |
| 標記 | `Badge` | 狀態標記 |
| 分隔線 | `Separator` | 內容分隔 |
| 工具提示 | `Tooltip` | hover 提示 |
| 日曆 | `Calendar`, `DatePicker` | 日期選擇 |
| 圖表 | `Chart` (基於 Recharts) | 資料視覺化 |

#### 元件撰寫規範

```tsx
// ✅ 正確：從 shadcn/ui 匯入元件
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'

// ✅ 正確：使用 cn() 合併 className
import { cn } from '@/lib/utils'

// ✅ 正確：自訂元件包裝 shadcn/ui
export function FeatureCard({ title, description, icon, className }) {
  return (
    <Card className={cn('hover:shadow-lg transition-shadow', className)}>
      <CardHeader>
        <div className="flex items-center gap-2">
          {icon}
          <CardTitle>{title}</CardTitle>
        </div>
      </CardHeader>
      <CardContent>
        <p className="text-muted-foreground">{description}</p>
      </CardContent>
    </Card>
  )
}

// ❌ 錯誤：不要重新造輪子
// 不要自己寫 Button、Dialog 等 shadcn/ui 已提供的元件
```

### 1.3 自訂元件規範

- 檔案位置：`components/` 目錄下，依功能分類
- 命名規則：PascalCase，語義化命名
- 樣式方案：Tailwind CSS + shadcn/ui 的 CSS 變數
- 每個元件必須是獨立、可複用的單元

```
components/
├── ui/              # shadcn/ui 元件（自動生成）
│   ├── button.tsx
│   ├── card.tsx
│   └── ...
├── layout/          # 布局元件
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── Sidebar.tsx
├── features/        # 功能元件
│   ├── FeatureCard.tsx
│   ├── PricingTable.tsx
│   └── TestimonialSlider.tsx
└── shared/          # 共用元件
    ├── Logo.tsx
    ├── ThemeToggle.tsx
    └── SearchBar.tsx
```

---

## 第二階段：HTML 預覽檔整理

### 2.1 建立預覽檔

在所有元件建立完成後，**必須**先產出預覽，用於檢視所有元件的視覺呈現。兩種形式擇一：

- **獨立 HTML 預覽檔**：命名規則 `preview-[功能名稱].html`，適合還沒有 app 或只做設計探索的情況。
- **app 內預覽路由**（Vite / Next 等既有 app 建議用這個）：例如 `/preview/[功能名稱]`，直接 import 真實元件與 tokens，不會跟實際主題脫節。只在開發模式掛載，例如 Vite 用 `import.meta.env.DEV` 判斷後才註冊路由，Next 在頁面裡於 `process.env.NODE_ENV === "production"` 時回傳 `notFound()`，確保不會進正式版。

獨立 HTML 預覽檔範本（Tailwind v4 + 新版 shadcn 主題變數）：

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>UI Component Preview - [功能名稱]</title>
  <!-- Tailwind CSS v4 瀏覽器版 -->
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  <!-- shadcn/ui 主題變數：從專案的 globals.css / index.css 原樣複製 :root 與深色區塊 -->
  <style type="text/tailwindcss">
    @custom-variant dark (@media (prefers-color-scheme: dark));

    @theme inline {
      --color-background: var(--background);
      --color-foreground: var(--foreground);
      --color-card: var(--card);
      --color-card-foreground: var(--card-foreground);
      --color-primary: var(--primary);
      --color-primary-foreground: var(--primary-foreground);
      --color-secondary: var(--secondary);
      --color-secondary-foreground: var(--secondary-foreground);
      --color-muted: var(--muted);
      --color-muted-foreground: var(--muted-foreground);
      --color-accent: var(--accent);
      --color-accent-foreground: var(--accent-foreground);
      --color-destructive: var(--destructive);
      --color-border: var(--border);
      --color-input: var(--input);
      --color-ring: var(--ring);
      --radius-lg: var(--radius);
    }

    :root {
      --background: oklch(1 0 0);
      --foreground: oklch(0.145 0 0);
      --card: oklch(1 0 0);
      --card-foreground: oklch(0.145 0 0);
      --primary: oklch(0.205 0 0);
      --primary-foreground: oklch(0.985 0 0);
      --secondary: oklch(0.97 0 0);
      --secondary-foreground: oklch(0.205 0 0);
      --muted: oklch(0.97 0 0);
      --muted-foreground: oklch(0.556 0 0);
      --accent: oklch(0.97 0 0);
      --accent-foreground: oklch(0.205 0 0);
      --destructive: oklch(0.577 0.245 27.325);
      --border: oklch(0.922 0 0);
      --input: oklch(0.922 0 0);
      --ring: oklch(0.708 0 0);
      --radius: 0.625rem;
    }
  </style>
</head>
<body class="bg-background text-foreground p-8">

  <h1 class="text-3xl font-bold mb-8 border-b border-border pb-4">Component Preview</h1>

  <!-- 每個元件一個區塊 -->
  <section class="mb-12">
    <h2 class="text-xl font-semibold mb-4 text-muted-foreground">
      元件名稱
    </h2>
    <div class="border border-border rounded-lg p-6">
      <!-- 元件 HTML 預覽 -->
    </div>
  </section>

  <!-- 依序排列所有元件... -->

</body>
</html>
```

> 新版 shadcn 的主題變數是完整色值（oklch 或 hex），不是 `0 0% 100%` 這種 HSL 三元組。用 `bg-background`、`text-muted-foreground` 這類 Tailwind v4 class，或直接寫 `var(--muted-foreground)`；**不要**再包 `hsl(var(--…))`，包了會變成無效色值。

### 2.2 預覽檔檢查清單

在進入第三階段前，確認：

- [ ] 所有元件都已在預覽檔中展示
- [ ] 元件在不同狀態下的外觀（default, hover, active, disabled）
- [ ] 顏色、字體、間距符合設計規範
- [ ] 響應式斷點表現正確（mobile / tablet / desktop）
- [ ] 元件之間的視覺一致性

---

## 第三階段：頁面 Layout 設計

### 3.1 Layout 組合規範

確認元件預覽無誤後，才開始進行頁面 layout 組裝：

```tsx
// 頁面 layout 範例
export default function DashboardPage() {
  return (
    <div className="min-h-screen flex flex-col">
      {/* 頂部導覽 */}
      <Header />

      <div className="flex flex-1">
        {/* 側邊欄 */}
        <Sidebar />

        {/* 主內容區 */}
        <main className="flex-1 p-6">
          <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <FeatureCard />
            <FeatureCard />
            <FeatureCard />
          </div>
        </main>
      </div>

      {/* 底部 */}
      <Footer />
    </div>
  )
}
```

### 3.2 Layout 設計原則

#### 響應式斷點（Tailwind CSS）

| 斷點 | 寬度 | 用途 |
|------|------|------|
| `sm` | 640px | 手機橫向 |
| `md` | 768px | 平板 |
| `lg` | 1024px | 小螢幕桌面 |
| `xl` | 1280px | 標準桌面 |
| `2xl` | 1536px | 大螢幕 |

#### 常用 Layout 模式

```tsx
// 聖杯布局（Header + Sidebar + Content + Footer）
<div className="min-h-screen flex flex-col">
  <Header />
  <div className="flex flex-1">
    <aside className="hidden md:block w-64 border-r" />
    <main className="flex-1" />
  </div>
  <Footer />
</div>

// Dashboard 布局（使用 shadcn/ui Sidebar）
import { SidebarProvider, SidebarTrigger } from '@/components/ui/sidebar'

<SidebarProvider>
  <AppSidebar />
  <main>
    <SidebarTrigger />
    {children}
  </main>
</SidebarProvider>

// 內容居中布局
<div className="container mx-auto max-w-4xl px-4 py-8">
  {children}
</div>
```

#### 間距系統

使用 Tailwind CSS 的 spacing scale 保持一致性：

- 元件內部間距：`p-4` 至 `p-6`
- 元件之間間距：`gap-4` 至 `gap-8`
- 區段之間間距：`space-y-8` 至 `space-y-16`
- 頁面邊距：`px-4 md:px-6 lg:px-8`

---

## 工作流程摘要

```
需求分析
  │
  ▼
┌─────────────────────────────┐
│  第一階段：建立 Components   │
│  1. 拆解元件清單             │
│  2. 安裝 shadcn/ui 元件      │
│  3. 撰寫自訂元件             │
│  4. 每個元件獨立可運作        │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  第二階段：預覽              │
│  1. 整理元件到 HTML 預覽檔   │
│     或 app 內 /preview 路由  │
│  2. 檢視視覺呈現             │
│  3. 確認一致性與正確性        │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  第三階段：Layout 組裝       │
│  1. 建立頁面結構             │
│  2. 組合元件到 layout        │
│  3. 加入響應式設計            │
│  4. 微調間距與視覺層次        │
└─────────────────────────────┘
```

**重要**：嚴禁跳過任何階段。每個階段完成後，必須向使用者確認再進入下一階段。小範圍工作可依 `SKILL.md` 的「輕量路徑」把階段 0 + 1 合併成一次確認，階段 2 仍要單獨確認。

---

## 技術棧偏好

| 類別 | 技術 |
|------|------|
| UI 元件庫 | shadcn/ui |
| CSS 框架 | Tailwind CSS |
| 圖示 | Lucide React |
| 動畫 | Tailwind CSS animations / Framer Motion（規格見 `motion-patterns.md`） |
| 主題 | shadcn/ui CSS 變數系統（支援 dark mode） |
| 工具函式 | `cn()` from `@/lib/utils`（clsx + tailwind-merge） |
