---
theme: default
title: Figma 也在做 spec-driven
info: Figma Config India 2026：設計端如何把 context 交給 AI
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
---

# Figma 也在做 spec-driven

## 設計端如何把 context 交給 AI

Figma Config India 2026 分享

<div class="abs-bl m-6 text-sm text-gray-400">
  Amo Wu · 2026-12-07
</div>

<!--
大家好，今天分享 Figma 在 Config India 2026 發表的新功能。

不過我不打算逐項介紹功能。我想用一個觀點把它們串起來：Figma 也在做 spec-driven。上一場我們談的是怎麼在程式碼端把 context 交給 AI；這一場要看的是，設計端怎麼做同一件事。

這場的主要聽眾是前端工程師，但之後也會傳給設計師和 PM，所以備忘稿會寫得比較完整，沒聽現場也能讀懂。
-->

---

# 今天的路線

<div class="text-lg mt-6">

| | | |
|---|---|---|
| **1** | Hook：AI 對設計還是用猜的 | 2 min |
| **2** | Map：Config India 的 7 項發表 | 3 min |
| **3** | Core：Specs、Guidelines、Code source、MCP | 10 min |
| **4** | Extension：設計稿就是程式碼之後 | 5 min |
| **5** | Reality：能用什麼、要花多少 | 3 min |
| **6** | Takeaways：明天就能做的事 | 2 min |

</div>

<div class="mt-6 text-gray-400">
  全場約 25 分鐘。第 3 段是重點，用一個真實的案例貫穿。
</div>

<!--
整場大約 25 分鐘。

前兩段很短：先接上上一場的結論，再用一張表看完 7 項發表。

第 3 段是重點，10 分鐘。我會用 Campus landing page 新版的「價格方案」區塊當案例，實際讓 AI 做兩次：一次只看設計稿，一次再加上 Figma Spec，看結果差在哪。

第 4 段談 Code layers，也就是「設計稿本身就是程式碼」之後會發生什麼事。第 5 段講現實：哪些能用、要花多少錢。最後兩分鐘是明天就能做的事。

投影片右上角的標籤是證據等級：「實測」是我親自做過、有產出；「概念」是依官方文件說明，我沒有實際套用；「未開放」是目前拿不到。
-->

---
layout: section
---

# 1 · AI 對設計還是用猜的

Hook · 2 min

<!--
先從上一場的結論開始。
-->

---

# 上一場：讓 AI 知道什麼叫「完成」

<div class="text-xl mt-10 leading-loose">

- 問題不在 AI 不夠強，而是**沒有人定義過什麼叫「完成」**
- 所以在程式碼端寫 spec：`openspec/specs/`、`DESIGN.md`
- 真正的收穫是**脈絡**：為什麼這樣決定，留在 repo 裡

</div>

<div class="mt-10 text-gray-400">
  2026-08-03 · OpenSpec：讓 AI 知道什麼叫「完成」
</div>

<!--
沒聽過上一場的人，用三句話補上。

AI 寫完程式說「我做完了」，但常常不是我們要的。問題不在模型不夠強，而是從頭到尾沒有人定義過什麼叫「完成」。

所以我們在程式碼端寫 spec：用 OpenSpec 寫行為規格，用 DESIGN.md 寫設計系統的規則。AI 開工前先讀這些，猜測的空間就小很多。

而且 spec 留下的是脈絡：為什麼這樣決定，寫在 repo 裡，而不是某個人的腦袋裡。
-->

---
layout: center
---

# 但設計呢？

<div class="text-xl mt-8 leading-loose text-left">

- AI 現在能透過 Figma MCP **讀設計稿**
- 但設計稿只畫了「長怎樣」，沒寫「為什麼」和「資料從哪來」
- 剩下的 context 散在 Notion、Sheet、畫布註記、某人的腦袋裡
- **AI 讀不到的地方，就只能猜**

</div>

<!--
程式碼端我們有 spec 了。但設計端呢？

現在 AI 已經可以透過 Figma MCP 直接讀設計稿，這很方便。但設計稿畫的是「長什麼樣子」，不會寫「為什麼這樣設計」，也不會寫「這個數字從哪裡來」。

這些 context 散在 PRD、試算表、畫布上的手寫註記，還有設計師和 PM 的腦袋裡。AI 讀不到的地方，就只能猜。

Config India 這次發表的東西，有一半就是在處理這件事：怎麼把設計端的 context 交給 AI。
-->

---
layout: section
---

# 2 · Config India 的 7 項發表

Map · 3 min

<!--
先用一張表看完全部 7 項。
-->

---

# 7 項發表

<div class="text-sm">

| 分組（非官方） | 功能 | 狀態 | 一句話 |
|---|---|---|---|
| **Build on the canvas** | Code layers | open beta | 在畫布上放一個真的在跑的程式碼原型 |
| | Payload in Figma | available now | 給 Make 與 Code layers 的開源後端（資料庫、登入、CMS） |
| **Context for AI** | Figma Specs | open beta | 畫布上的文件編輯器，寫需求給人和 AI 讀 |
| | Guidelines | open beta | 掛在 design library 上的規則檔，AI 用 library 時自動讀 |
| | Code source | closed beta | 把 GitHub repo 或 npm 套件接到 design library |
| | Figma MCP server | available now | 外部 agent 讀寫 Figma：Spec、Code layer、`html_to_figma` |
| **Governance** | Centralized design systems | preview | 把設計、程式碼 library 與 guidelines 整合成一個系統 |

</div>

<div class="mt-4 text-xs text-gray-400">
  狀態依官方「What's new from Config India 2026」，2026-11-30 查閱。官方頁面沒有分組，分組是講者為了今天的主軸整理的。
</div>

<!--
官方一共發表 7 項。官方頁面沒有分組，這三組是我為了今天的主軸整理的。

第一組「在畫布上做東西」：Code layers 讓你在畫布上放一個真的在跑的程式碼原型；Payload 是一個開源後端框架，讓 Make 和 Code layers 做出來的東西有資料庫、登入和後台。

第二組是今天的重點「給 AI 的 context」：Specs 是需求文件；Guidelines 是設計系統的規則；Code source 把真正的程式碼元件接到 library；MCP 讓外部的 agent，例如 Claude Code，可以讀寫這些東西。

第三組「治理」：Centralized design systems，把設計、程式碼和規則整合在一起管理。它還在 preview，今天只在這張表上出現。

注意狀態欄：大部分是 beta，Code source 是 closed beta，Centralized design systems 是 preview。今天介紹到的每一項，我都會標它的證據等級。
-->

---
layout: section
---

# 3 · Specs、Guidelines、Code source、MCP

Core · 10 min

<!--
接下來是重點。先看一張對照圖。
-->

---

# 程式碼端 ↔ Figma 端

<div class="grid grid-cols-[1fr_auto_1fr] gap-x-6 gap-y-4 items-center mt-6 text-lg">
  <div class="text-sm font-bold text-sky-500">程式碼端（我們已經有的）</div>
  <div></div>
  <div class="text-sm font-bold text-fuchsia-500">Figma 端（Config India 2026）</div>

  <div class="border-l-4 border-sky-500 bg-sky-500/10 rounded-lg px-4 py-2"><code>openspec/specs/</code><div class="text-sm opacity-70">行為規格</div></div>
  <div class="text-2xl text-violet-400">⟷</div>
  <div class="border-l-4 border-fuchsia-500 bg-fuchsia-500/10 rounded-lg px-4 py-2 font-bold">Figma Specs</div>

  <div class="border-l-4 border-sky-500 bg-sky-500/10 rounded-lg px-4 py-2"><code>DESIGN.md</code><div class="text-sm opacity-70">設計系統規則</div></div>
  <div class="text-2xl text-violet-400">⟷</div>
  <div class="border-l-4 border-fuchsia-500 bg-fuchsia-500/10 rounded-lg px-4 py-2 font-bold">Guidelines</div>

  <div class="border-l-4 border-sky-500 bg-sky-500/10 rounded-lg px-4 py-2"><code>src/components</code><div class="text-sm opacity-70">真正的元件</div></div>
  <div class="text-2xl text-violet-400">⟷</div>
  <div class="border-l-4 border-fuchsia-500 bg-fuchsia-500/10 rounded-lg px-4 py-2 font-bold">Code source</div>
</div>

<div class="mt-6 border-2 border-dashed border-violet-400 rounded-lg py-2 text-center bg-gradient-to-r from-sky-500/15 to-fuchsia-500/15">
  🌉 <b>MCP</b><br/>兩端的橋 — agent 兩邊都讀得到、也寫得進去
</div>

<!--
這張圖是今天的核心。

左邊是我們在程式碼端已經有的東西：openspec/specs 寫行為，DESIGN.md 寫設計系統的規則，src/components 是真正的元件。

右邊是 Figma 這次發表的東西，剛好一一對應：Specs 對應行為規格，Guidelines 對應 DESIGN.md，Code source 把我們的元件接到 Figma 的 library。

中間的 MCP 是橋：讓 Claude Code 這類的 agent 兩邊都讀得到、也寫得進去。

所以我說 Figma 也在做 spec-driven：它在設計端補上了跟我們同一套的 context。接下來用一個真實案例看看，這些東西實際上能不能幫上忙。
-->

---

# 案例：Campus 新版「價格方案」

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

- Hahow for Campus landing page，新版還在設計中
- 依「同時使用人數」切換三個 tab：30／60／90 人
- 每個 tab 三張方案卡：六選二、六選四、全領域
- CTA「立即諮詢」連到外部表單

</div>
<div>

![整頁 mockup 的價格方案（30 人 tab）](./assets/case-mockup-xl-tab30.png)

</div>
</div>

<!--
案例是 Hahow for Campus landing page 新版的「價格方案」區塊。舊版已經上線，新版還在設計中，還沒開始實作。

這個區塊看起來很單純：上面三個 tab，切換同時使用人數 30、60、90 人；下面三張方案卡，顯示總價和平均每項主題的價格；最下面一顆「立即諮詢」按鈕。

右邊是設計稿上 30 人 tab 的樣子。這是設計師畫好的正式 mockup。
-->

---

# 需求散在五個地方

<div class="flex flex-col items-center mt-4">
  <div class="rounded-lg px-5 py-2 border-2 border-violet-400 bg-violet-500/10 font-bold">🤖 AI / 工程師</div>
</div>

<div class="grid grid-cols-5 text-xs items-center h-7">
  <div class="col-span-2 text-right pr-3 font-bold text-emerald-600 dark:text-emerald-300">讀得到（Figma MCP）</div>
  <div class="h-full w-0 mx-auto border-l-2 border-gray-400"></div>
  <div class="col-span-2 pl-3 font-bold text-gray-400">看不到</div>
</div>

<div class="grid grid-cols-5">
  <div class="relative h-7">
    <div class="absolute top-0 left-1/2 right-0 border-t-2 border-emerald-500"></div>
    <div class="absolute top-0 bottom-2 left-1/2 border-l-2 border-emerald-500"></div>
    <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-xs leading-none text-emerald-500">▼</div>
  </div>
  <div class="relative h-7">
    <div class="absolute top-0 left-0 right-0 border-t-2 border-emerald-500"></div>
    <div class="absolute top-0 bottom-2 left-1/2 border-l-2 border-emerald-500"></div>
    <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-xs leading-none text-emerald-500">▼</div>
  </div>
  <div class="relative h-7">
    <div class="absolute top-0 left-0 right-0 border-t-2 border-gray-400 border-dashed"></div>
    <div class="absolute top-0 bottom-2 left-1/2 border-l-2 border-gray-400 border-dashed"></div>
    <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-xs leading-none text-gray-400">▼</div>
  </div>
  <div class="relative h-7">
    <div class="absolute top-0 left-0 right-0 border-t-2 border-gray-400 border-dashed"></div>
    <div class="absolute top-0 bottom-2 left-1/2 border-l-2 border-gray-400 border-dashed"></div>
    <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-xs leading-none text-gray-400">▼</div>
  </div>
  <div class="relative h-7">
    <div class="absolute top-0 left-0 right-1/2 border-t-2 border-gray-400 border-dashed"></div>
    <div class="absolute top-0 bottom-2 left-1/2 border-l-2 border-gray-400 border-dashed"></div>
    <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-xs leading-none text-gray-400">▼</div>
  </div>
</div>

<div class="grid grid-cols-5 mt-1 text-sm">
  <div class="px-1.5">
    <div class="h-full rounded-lg p-3 bg-emerald-50 dark:bg-emerald-900/30 ring-1 ring-emerald-500/40">
      <div class="font-bold text-base">Figma frames</div>
      <div class="mt-2">長相、預設 tab 的價格</div>
      <div class="mt-3 text-red-500">示意區的價格有錯</div>
    </div>
  </div>
  <div class="px-1.5">
    <div class="h-full rounded-lg p-3 bg-emerald-50 dark:bg-emerald-900/30 ring-1 ring-emerald-500/40">
      <div class="font-bold text-base">畫布註記</div>
      <div class="mt-2">「預設 tab 選在 30」</div>
      <div class="mt-2">「點擊另開連結到表單」</div>
    </div>
  </div>
  <div class="px-1.5">
    <div class="h-full rounded-lg p-3 bg-gray-100 dark:bg-gray-800 opacity-80">
      <div class="font-bold text-base">Notion PRD</div>
      <div class="mt-2">完整價格表</div>
      <div class="mt-2">CTA 要連到哪個表單</div>
    </div>
  </div>
  <div class="px-1.5">
    <div class="h-full rounded-lg p-3 bg-gray-100 dark:bg-gray-800 opacity-80">
      <div class="font-bold text-base">Google Sheet</div>
      <div class="mt-2">其他區塊的「查看所有課程」連結</div>
    </div>
  </div>
  <div class="px-1.5">
    <div class="h-full rounded-lg p-3 bg-gray-100 dark:bg-gray-800 opacity-80">
      <div class="font-bold text-base">Google Drive</div>
      <div class="mt-2">課程封面、合作夥伴 logo</div>
    </div>
  </div>
</div>

<div class="mt-6 text-gray-400">
  價格表和 CTA 連結只在 PRD 裡。畫布註記寫了「連到表單」，但沒寫是哪一份。
</div>

<!--
這個區塊的需求散在五個地方。

Figma 的 frames 畫了長相；畫布上的手寫註記寫了「預設 tab 選在 30」「點擊另開連結到表單」；Notion 的 PRD 寫了完整的價格表和 CTA 要連到哪個 Google 表單；Google Sheet 和 Drive 則是頁面其他區塊用的資料。

AI 透過 MCP 讀設計稿時，看得到前兩個，看不到後三個。

注意畫布註記那一格：它寫了「連到表單」，但沒寫是哪一份表單。意圖寫了，資料沒寫。這種情況很常見。
-->

---

# 設計稿和 PRD 不一致

<div class="mt-6 text-lg">

| 人數 | PRD（正確） | 設計稿示意區 |
|---|---|---|
| 30 | 36,000 / 68,400 / 97,200 | <span class="text-red-500">68,400 / 129,960 / 184,680</span> |
| 60 | 68,400 / 129,960 / 184,680 | 68,400 / 129,960 / 184,680 |
| 90 | 97,200 / 184,680 / 262,440 | <span class="text-red-500">68,400 / 129,960 / 184,680</span> |

<div class="text-sm text-gray-400 -mt-2 mb-6">三個數字依序是六選二／六選四／全領域的總價（NT$）</div>

- 整頁 mockup 只畫了預設的 **30 人** tab，價格正確
- 60、90 人 tab **只畫在示意區**，而且三個 tab 都填了 60 人那一列
- 90 人的正確價格，**整份設計稿沒有任何一處**

</div>

<!--
這個案例還有一個問題：設計稿和 PRD 的價格不一致。

設計稿上有兩個地方畫了價格。一是整頁的 mockup，只畫了預設的 30 人 tab，價格是對的。二是旁邊一塊「價格方案 spec」示意區，這是唯一畫出 60 和 90 人 tab 的地方，但三個 tab 都填了 60 人那一列。

所以 30 人在示意區是錯的，90 人在整份設計稿裡根本沒有正確的數字，只存在 PRD。

我想強調：這不是要檢討設計師。非預設的狀態只畫在示意區、示意區又剛好填錯，這是交接流程的缺口：設計稿不是設計來當資料來源的，但 AI 和工程師都把它當資料來源在讀。
-->

---

# Specs <span class="evidence evidence-tested">實測</span>

<div class="grid grid-cols-2 gap-12 mt-8 text-lg">
<div>

**是什麼**
- Figma 畫布上的文件編輯器（open beta，Starter 以上）
- 標題、表格、清單、程式碼、嵌入 Figma frame
- 可以獨立成檔，也可以嵌在設計稿或 FigJam 裡

</div>
<div>

**對前端工程師**
- 等於 Figma 版的 `openspec/specs/`
- AI 透過 MCP 讀得到，和設計稿放在一起

</div>
</div>

<!--
第一個功能：Figma Specs。

它是 Figma 畫布上的文件編輯器，可以寫標題、表格、清單、程式碼，也可以嵌入 Figma 的 frame。可以獨立成一個檔案，也可以嵌在設計稿裡。目前是 open beta，Starter 方案就能用。

對前端工程師來說，它就是 Figma 版的 openspec/specs：寫需求的地方，而且就放在設計稿旁邊，AI 讀設計稿時順便就讀得到。
-->

---

# Specs：我怎麼做的 <span class="evidence evidence-tested">實測</span>

Claude Code 讀 PRD，透過 MCP 寫入（**沒有用 Figma 的 agent**）

<div class="mt-2 h-[380px] overflow-y-auto" style="scrollbar-width: none;">
  <img src="./assets/figma-spec-screenshot.png" class="w-full" alt="Figma Specs：Campus 價格方案 Spec" />
</div>

<div class="text-sm text-gray-400 mt-2 text-center">Figma Specs 實際畫面。經銷商聯絡資訊刻意不放。</div>

<!--
我實際建了一份：把 PRD 裡跟價格方案有關的內容寫進去，包括價格表、說明文字、CTA 文字和連結。我是用 Claude Code 透過 MCP 寫的，沒有用 Figma 內建的 agent，這點跟成本有關，第 5 段會講。

PRD 沒寫的規則，例如平均價怎麼算、折扣徽章怎麼算，我在 Spec 裡標了「推算，待 PM 確認」，不假裝它是正式需求。
-->

---

# 有 Spec vs 沒有 Spec <span class="evidence evidence-tested">實測</span>

<div class="text-sm">

| 項目 | Spike 1：只有設計稿 | Spike 2：設計稿 + Spec |
|---|---|---|
| 30 人價格 | ✓ 發現示意區矛盾，選了整頁 mockup | ✓ 取自 Spec |
| 60 人價格 | ✓ 但是猜的（「剛好是 30 人的 1.9 倍」） | ✓ 取自 Spec |
| **90 人價格** | <span class="text-red-500">✗ 沿用 60 人，留下 TODO</span> | ✓ 97,200 / 184,680 / 262,440 |
| **CTA 連結** | <span class="text-red-500">✗ 站內「申請試用」頁（即將轉址）</span> | ✓ Google 表單，另開分頁 |
| 預設 tab、徽章、平均價 | ✓ | ✓ |

</div>

<div class="mt-4 text-xs text-gray-400">
  同一段提示詞、同一個模型（Claude Opus 5.5）、同一個起點 commit，各用一個全新的 subagent；唯一差別是 spike 2 多附了 Spec 連結。
</div>

<!--
然後我讓 AI 實作兩次。條件完全一樣：同一段提示詞、同一個模型、同一個起點 commit，每次都開一個全新的 subagent，避免它知道我讀過 PRD。唯一的差別是第二次多附了 Spec 的連結。

結果和我原本預期的不太一樣。我以為只看設計稿的 AI 會照抄示意區的錯誤價格，但它沒有：它發現示意區和整頁 mockup 矛盾，選了比較可信的整頁 mockup，30 人是對的。60 人它用「剛好是 30 人的 1.9 倍」猜對了。

但 90 人就猜錯了，它沿用 60 人的價格，留了一個 TODO 說要問 PM。CTA 連結也錯，它連到站內的「申請試用」頁，而 PRD 寫著那一頁即將轉址回首頁。

加上 Spec 之後，這兩項都對了。

所以重點不是 AI 不夠聰明，它其實很謹慎。問題是它需要的資料不在設計稿裡。

最後一列也要看：導覽列的「售價資訊」兩次都沒改，因為設計稿和 Spec 都沒提到。Spec 只能補上有人寫進去的 context。
-->

---

# 差別在程式碼裡長這樣

<div class="grid grid-cols-2 gap-6">
<div>

**Spike 1：只有設計稿**

```ts
// TODO: 60、90 人方案的價格尚待 PM 確認，
// 設計稿的 spec 區三個 tab 都填同一組數字，
// 90 人暫沿用 60 人的價格
{ concurrentUsers: 90, accounts: 9000,
  totalPrices: {
    'pick-two': 68400,
    'pick-four': 129960,
    'all-topics': 184680,
  } },
```

</div>
<div>

**Spike 2：加上 Spec**

```ts
{ concurrentUsers: 90, accounts: 9000,
  totalPrices: {
    'pick-two': 97200,
    'pick-four': 184680,
    'all-topics': 262440,
  } },

export const CONSULTATION_FORM_URL =
  'https://docs.google.com/forms/…';
```

</div>
</div>

<div class="mt-4 text-sm text-gray-400">
  要揭露的一點：Spec 裡有一句「示意區填錯，以本表為準」。PM 發現不一致時很可能會這樣寫，但這句確實讓 AI 更有把握。
</div>

<!--
這是兩次產出的程式碼節錄。

左邊是只看設計稿的版本：它很老實，在註解裡寫了為什麼不確定、要問誰。這其實是好行為，但如果 review 時沒注意到這個 TODO，錯的價格就會上線。

右邊是加上 Spec 的版本：90 人的價格對了，也多了一個表單連結的常數。

有一點我要揭露：我寫的 Spec 裡有一句「設計稿示意區填錯，以本表為準」。PM 發現不一致的時候，很可能也會寫類似的話，但這句確實讓 AI 處理衝突時更有把握。不過 spike 1 沒有這句也自己發現了矛盾，所以這句影響的主要是信心，不是 30、60 人的結果。
-->

---

# Guidelines <span class="evidence evidence-concept">概念</span>

<div class="grid grid-cols-2 gap-12 mt-8 text-lg">
<div>

**是什麼**
- 掛在**已發布的 design library** 上的 Markdown／JSON 檔
- AI 使用這個 library 時自動讀取（open beta，Professional 以上）
- 等於 Figma 版的 `DESIGN.md`

</div>
<div>

**我做了什麼**
- 讓 Claude 綜合 `DESIGN.md`、設計稿用的 library、codebase，**起草**一份價格方案的 guideline
- 每條規則都標來源；**尚未套用到 Figma**

</div>
</div>

<!--
第二個功能：Guidelines。

它是掛在已發布的 design library 上的規則檔，用 Markdown 或 JSON 寫。只要有人用這個 library 叫 AI 做東西，AI 就會自動讀這些規則。對我們來說，它就是 Figma 版的 DESIGN.md。

我沒辦法實際套用：Guidelines 要 Professional 以上的方案，而且要加在已發布的 library 上，我沒有那個 library 的編輯權限。所以這張標「概念」。

但我讓 Claude 綜合 DESIGN.md、設計稿用到的 library 和 codebase，起草了一份價格方案的 guideline，每一條規則都標了來源。
-->

---

# Guidelines：草稿與發現 <span class="evidence evidence-concept">概念</span>

<div class="grid grid-cols-2 gap-12 mt-8">
<div>

**草稿節錄**

<div style="--slidev-code-font-size: 16px; --slidev-code-line-height: 1.7;">

```md
- 價格數字：44 → 64，系統字體，字重 600
  （Figma 原本是 Helvetica Bold，見衝突 #1）
- 只能用 lv0–lv4〔DESIGN.md §6〕
- 576–1199 沒有設計稿。開工前要請
  設計師補稿，不要自己發明版面〔推論〕
```

</div>

</div>
<div class="text-lg">

**起草時發現**
- 設計稿用的 4 個 library，**都沒有寫規則**
- `DESIGN.md` 和設計稿有 **10 處**互相矛盾

</div>
</div>

<!--
左邊是草稿節錄。

起草的過程反而發現兩件事。第一，這份設計稿用到的 4 個 library，元件和變數都沒有寫說明。第二，DESIGN.md 和設計稿有 10 處互相矛盾，例如 DESIGN.md 禁用 700 字重，設計稿卻用 Helvetica Bold。

這對設計師的意義是：Guidelines 不只是給 AI 讀的。寫下來的那一刻，設計系統和實際設計稿之間的落差就會浮現。另外，團隊其實已經有兩個標著「AI 實驗用、code-based」的 library，在元件說明裡寫了對應哪個程式檔，這就是自製版的 Guidelines，可以從那裡開始。
-->

---

# Guidelines demo

<div class="flex justify-center mt-4">
  <Youtube id="MidLjQLejyE" width="720" height="405" />
</div>

<div class="text-sm text-gray-400 mt-2 text-center">影片：youtu.be/MidLjQLejyE</div>

<!--
先看一段 demo 影片，了解 Guidelines 實際長什麼樣子、AI 怎麼讀它。
-->

---

# Code source <span class="evidence evidence-locked">未開放</span>

<div class="text-xl mt-10 leading-loose">

- 把 **GitHub repo 或 npm 套件**接到 design library，然後發布
- 團隊成員用這個 library 叫 AI 做東西時，AI 拿到的是**真正的程式碼元件**
- 目標：讓 Code layers 用我們的 `Button`，而不是自己刻一個
- 目前是 **closed beta**，只開放給少數參與者

</div>

<!--
第三個功能：Code source。

它讓你把 GitHub repo 或 npm 套件接到 design library。之後有人用這個 library 叫 AI 做東西，AI 拿到的就是真正的程式碼元件，而不是從畫面猜出來的樣子。

對前端工程師來說，這是最直接相關的一項：它的目標是讓 Figma 裡做出來的東西，用的就是我們 src/components 裡的 Button，而不是 AI 自己刻一個長得很像的。

但它目前是 closed beta，我拿不到，所以這張標「未開放」，只照官方說明帶過。等一下 Code layers 那一段，你會看到沒有 Code source 時我得自己做什麼。
-->

---

# MCP：兩端的橋 <span class="evidence evidence-tested">實測</span>

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

**讀**
- 設計稿：frame、畫布註記、變數、library
- Spec：需求文件的內容

**寫**
- 建立 Spec 檔並寫入內容
- 把本機程式碼上傳成 Code layer
- 把跑起來的頁面擷取回 Figma（`generate_figma_design`）

</div>
<div>

**今天所有的證據，都是透過 MCP 產生的**

- Claude Code 讀 Notion PRD → 寫進 Figma Spec
- subagent 讀設計稿 + Spec → 寫出程式碼
- Claude Code 上傳程式碼 → Code layer

<div class="mt-4 text-sm">產出見：Spec（第 13–14 頁）、spike 對照（第 15–16 頁）、Code layer 與擷取（第 23–25 頁）</div>

<div class="mt-4 text-sm text-gray-400">
  官方這次新增 <code>html_to_figma</code>、<code>generate_image</code>，以及讀寫 Spec 的能力
</div>

</div>
</div>

<!--
最後一個核心功能是 MCP，它是兩端的橋。

透過 MCP，Claude Code 可以讀設計稿，包括 frame、畫布上的註記、變數、用到的 library；也可以讀 Spec。這次更新後，它還可以寫：建立 Spec、上傳程式碼成為 Code layer、把跑起來的網頁擷取回 Figma 變成可編輯的圖層。

今天簡報裡所有的證據，都是這樣產生的：Claude Code 讀 Notion PRD 寫進 Figma Spec；subagent 讀設計稿和 Spec 寫出程式碼；再把程式碼上傳回 Figma。我全程沒有打開 Figma 內建的 agent。

這點很重要，因為它決定了成本：用 Figma 的 agent 會扣 Figma 的 AI credits，用自己的 agent 透過 MCP 則是另一種計費方式。第 5 段會講實測結果。
-->

---
layout: section
---

# 4 · 設計稿就是程式碼之後

Extension · 5 min

<!--
接下來看「設計稿本身就是程式碼」之後會發生什麼事。
-->

---

# Code layers <span class="evidence evidence-tested">實測</span>

<div class="grid grid-cols-2 gap-12 mt-8 text-lg">
<div>

**是什麼**
- 畫布上一個**真的在跑的程式碼原型**（open beta）
- 可以從選取的 frame 生成、從 GitHub 匯入，或上傳本機專案
- 可以點、可以改，也可以拆回設計圖層

</div>
<div>

**我怎麼做的**
- 把 spike 2 的元件上傳成 Code layer（MCP 這條路）
- 原專案的 `Button`、GA、theme 要換成替代品
- Figma 要求附上 4 個 lifecycle 腳本，不會自動產生
- 「選取 frame 轉成 Code layer」這條路沒測，標<span class="evidence evidence-concept">概念</span>

</div>
</div>

<!--
第 4 段的主角是 Code layers：畫布上一個真的在跑的程式碼原型，目前是 open beta。它可以從選取的 frame 生成、從 GitHub 匯入，或上傳本機的專案，做好之後可以在畫布上直接點、直接改，也可以拆回一般的設計圖層。

我把 spike 2 那份 AI 寫的價格方案元件上傳成 Code layer。

但過程不是一鍵完成。原專案的 Button、GA 追蹤、theme 都不能直接帶過去，要換成替代品；Figma 還要求附上 4 個 lifecycle 腳本，它不會幫你產生。這就是 Code source 想解決的問題：如果 library 已經接上真正的程式碼，這些就不用自己處理。

官方 demo 的流程是「選取 frame，叫 Figma agent 轉成 Code layer」，那條路我沒測，所以那部分標「概念」。
-->

---

# Code layer 在 Figma 裡跑起來 <span class="evidence evidence-tested">實測</span>

<div class="mt-4 h-[380px] overflow-auto" style="scrollbar-width: none;">
  <img src="./assets/codelayer-figma-screenshot.png" class="w-full" alt="Code layer 在 Figma 裡執行，預設 30 人 tab" />
</div>

<div class="text-sm text-gray-400 mt-2 text-center">Code layer 在 Figma 裡的實際畫面</div>

<!--
這是它在 Figma 裡跑起來的樣子：左邊是 Code layer 的 AI 對話面板，右邊是真的在跑的元件，可以直接點 tab 切換。

這對設計師的意義是：設計稿裡可以直接放一個會動的元件，tab 切換、hover 狀態都不用再畫三張圖。上一段的案例裡，非預設狀態就是因為「要另外畫」才出錯的。
-->

---

# 程式碼 → 回到 Figma <span class="evidence evidence-tested">實測</span>

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

```mermaid {scale: 0.8}
flowchart TB
  A["設計稿<br/>（Figma）"] -->|MCP 讀取| B["程式碼<br/>（AI 寫的元件）"]
  B -->|上傳| C["Code layer<br/>（會動的原型）"]
  B -->|generate_figma_design| D["可編輯的設計圖層"]
  D -.->|設計師接著改| A
```

</div>
<div>

<img src="./assets/mcp-capture-back-to-figma.png" alt="擷取回 Figma 的畫面" class="max-h-88 mx-auto" />

<div class="text-xs text-gray-400 mt-2 text-center">擷取時的瀏覽器寬度是 882px，所以是窄版版面</div>

</div>
</div>

<!--
MCP 還能反方向走：把跑起來的網頁擷取回 Figma，變成可以編輯的設計圖層。

我用 generate_figma_design 把同一個元件擷取回來，右邊就是結果。擷取時的瀏覽器寬度是 882px，所以拿到的是窄版版面。

這樣就走完一整圈：設計稿經過 AI 變成程式碼，程式碼又回到 Figma，設計師可以接著改。

要注意擷取回來的是一般的圖層，不是設計系統的元件，所以它比較適合當參考，不適合直接取代設計稿。
-->

---

# Payload 與交接點的移動 <span class="evidence evidence-concept">概念</span>

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

**Payload in Figma**（available now）
- 開源、有型別的後端框架
- 讓 Make 和 Code layers 有資料庫、檔案儲存、登入、後台（CMS）
- 由 Figma 代管；會比不用時花更多 credits

</div>
<div>

**交接點會移到哪裡？**
- 以前：設計稿 → 工程師讀稿 → 程式碼
- 現在：設計稿裡就有會動的元件，甚至有後端
- 工程師的工作，從「把稿刻出來」移向**確認 context 對不對**：資料從哪來、環境一不一樣、元件是不是真的那一個

</div>
</div>

<!--
最後一個是 Payload。它是開源、有型別的後端框架，現在可以直接用在 Figma Make 和 Code layers 裡，讓原型有資料庫、檔案儲存、登入和後台。後端由 Figma 代管。我沒有實際試，所以標「概念」；官方也寫了，加上 Payload 會比不加花更多 credits。

把 Code layers 和 Payload 放在一起看，會發現交接點在移動。

以前是設計師畫稿、工程師讀稿、工程師刻出程式碼。現在設計稿裡就可以有會動的元件，甚至有後端。

那工程師要做什麼？從今天的案例看，我覺得是從「把稿刻出來」移向「確認 context 對不對」：90 人的價格是從哪來的？預覽環境跟正式環境一不一樣？用的 Button 是不是我們真正的那一個？
-->

---

# Payload in Figma 長什麼樣子 <span class="evidence evidence-concept">概念</span>

<div class="mt-2 h-[380px] overflow-auto" style="scrollbar-width: none;">
  <img src="./assets/payload-figma-help-cms.png" class="w-full" alt="Figma 官方說明文件中的 Payload CMS 後台畫面" />
</div>

<div class="text-sm text-gray-400 mt-2 text-center">圖片來源：Figma Help Center〈Add a backend to a functional prototype or web app〉</div>

<!--
這張是 Figma 官方說明文件裡的截圖，不是我實測的畫面。

左邊是用一段 prompt 請 AI 做一個眼鏡店的預約網站，後端用 Payload；右邊是 Payload 的 CMS 後台，已經有 Services、Appointment Requests 這些資料表，還用 Payload 的 MCP 塞好了範例資料。

也就是說，原型不只是會動，還有真的資料庫和後台可以管理內容。
-->

---
layout: section
---

# Demo

---
layout: section
---

# 5 · 能用什麼、要花多少

Reality · 3 min

<!--
講到這裡，大家應該會想問：這些現在能用嗎？要花多少錢？
-->

---

# 釋出狀態與成本

<div class="text-sm">

| 功能 | 狀態 | 會不會扣 Figma AI credits（依官方文件） |
|---|---|---|
| Specs | open beta | 手寫不扣；**用 Figma agent 會扣** |
| Guidelines | open beta | 用到有 guidelines 的 library，prompt 可能扣比較多 |
| Code layers | open beta | 會扣；付費方案的免費期**已於 2026-11-04 結束** |
| Payload | available now | 會扣，而且比不用時多 |
| MCP | available now | `generate_image` 會扣；寫入畫布 beta 期間免費，之後改用量計費 |
| Code source | closed beta | 官方未說明 |

</div>

<div class="grid grid-cols-2 gap-6 mt-4 text-sm">
<div>

**Path A：Figma 內建 agent**
推理在 Figma 端，扣 Figma AI credits

</div>
<div>

**Path B：自己的 agent 透過 MCP**
推理由 agent 的訂閱支付，Figma 端主要受 rate limit 限制

</div>
</div>

<!--
先看官方文件怎麼說。

Specs 手寫不扣 credits，用 Figma 的 agent 寫才扣。Guidelines 本身不扣，但用到有 guidelines 的 library 時，prompt 可能會扣得比較多。Code layers 會扣，付費方案的免費期已經在 11 月 4 號結束。Payload 會扣，而且比不用的時候多。MCP 的 generate_image 會扣，寫入畫布在 beta 期間免費，之後會改成用量計費。Code source 官方沒說。

所以有兩條路。Path A 是用 Figma 內建的 agent，推理在 Figma 那邊做，扣 Figma 的 AI credits。Path B 是用我們自己的 agent，例如 Claude Code，透過 MCP 操作 Figma：推理的成本由我們自己的訂閱支付，Figma 那端主要是 rate limit。

今天的實驗全部走 Path B。
-->

---

# 我們實測到的 credits

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

| 操作（全部透過 MCP） | Figma AI credits |
|---|---|
| 建立 Spec 並寫入內容 | 0 |
| 上傳 Code layer（第 1 次） | 0 |
| 上傳 Code layer（第 2 次） | 0 |
| 擷取頁面回 Figma | 0 |

<div class="mt-4 text-sm text-gray-400">
  Full seat，每月 3,000 credits。只代表一個帳號、一天的結果；官方文件對 MCP 寫入的計費仍寫「之後會改用量計費」。
</div>

</div>
<div>

![AI balance](./assets/reality-ai-balance.png)

</div>
</div>

<!--
實測結果：今天所有透過 MCP 的操作，包括建立 Spec、上傳兩次 Code layer、把頁面擷取回 Figma，Figma 的 AI credits 一點都沒扣，餘額一直是 3,000。右邊是做完之後的截圖。

但我要強調兩件事。第一，這只是一個帳號、一天的結果。第二，官方文件寫了 MCP 寫入畫布在 beta 期間免費，之後會改成用量計費，所以這個結果隨時可能改變。

推理的成本當然還是有，只是付在 Claude 那邊：spike 2 的 subagent 用了大約 23 萬 tokens、11 分鐘。
-->

---
layout: section
---

# 6 · 明天就能做的事

Takeaways · 2 min

<!--
最後兩分鐘，講明天就能做的事。
-->

---

# 前端工程師可以先試的事

<div class="text-lg mt-6 leading-loose">

1. **用 MCP 讀整個 section，不只讀 frame**：畫布註記也是 context
2. **拿到設計稿先問兩件事**：非預設狀態畫了嗎？資料從哪來？
3. **把 PRD 的關鍵資料寫成 Spec**，和設計稿放在一起（Starter 就能用）
4. **把 `DESIGN.md` 整理成 Guidelines 草稿**，交給 library 擁有者
5. **Code layer 用 production build 驗**，不要只看本機

</div>

<div class="mt-6 text-sm text-gray-400">
  每一項都只用到目前已開放的功能（available now 或 open beta）。
</div>

<!--
五件明天就能做的事，每一項都只用到現在已經開放的功能。

第一，用 MCP 讀設計稿時，讀整個 section，不要只讀 frame。spike 1 能拿到「預設 tab 選 30」，就是因為它讀到了畫布上的註記。

第二，拿到設計稿先問兩件事：非預設的狀態有畫嗎？畫面上的資料是從哪裡來的？今天的案例，這兩個問題都會直接命中。

第三，把 PRD 裡的關鍵資料寫成 Spec，放在設計稿旁邊。Specs 是 open beta，Starter 方案就能用。

第四，把我們的 DESIGN.md 整理成 Guidelines 的草稿，交給 library 的擁有者。光是整理的過程，就會發現設計系統和設計稿的落差。

第五，如果要用 Code layer，記得用 production build 驗證，不要只看本機。

回到開頭的問題：AI 對設計還是用猜的嗎？今天的答案是：它其實很謹慎，猜的只是它拿不到的那一部分。我們要做的，是讓它少一點拿不到的東西。
-->

---
layout: center
class: text-center
---

# Q&A

<div class="mt-8 text-gray-400">
  官方說明：What's new from Config India 2026（help.figma.com）
</div>

<!--
以上，謝謝大家。有問題歡迎現在提出，也可以之後私訊我。

事後閱讀的人：官方說明在 Figma Help Center 的「What's new from Config India 2026」，今天所有的狀態和計費說明都以那一頁為準，查閱日期是 2026-11-30。
-->
