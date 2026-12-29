---
title: "2027 年真的只需要三個 Agent Skill？拆解 Lauren Tan 的自主決策最小集"
subtitle: "從 /design-principles、/project-goals 到 /empirical-research：哪些有研究撐腰、哪個前提推文沒說完"
date: "2026-12-29"
description: "拆解 Lauren Tan（@poteto）2026-12-28 UTC 推文提出的 3 個基礎 Agent Skills，對照社群直接回應、Anthropic／OpenAI／Google 官方文件與 arXiv 實證研究，補上最後一段落地寫法與失效邊界。"
---

# 2027 年真的只需要三個 Agent Skill？拆解 Lauren Tan 的自主決策最小集

![無文字的社論風格建築製圖插畫：石板玻璃方柱、黃銅藍綠水平稜鏡、放大鏡與網格卡片，以炭筆虛線圍繞發光多面體核心。](images/hero-16x9.webp)
*以建築製圖比喻三個基礎 Skill：原則方柱、量尺稜鏡、實證透鏡，共同校準中間的自主決策核心。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

## 三十秒版

台灣時間 2026 年 12 月 29 日 03:23（2026-12-28 19:23 UTC），SpaceXSI Principal Engineer、也是 React Compiler v1.0 共同作者 Lauren Tan（[@poteto](https://x.com/poteto/status/2137630422595231887)）發了一則只有 658 字元的 X 長推文。截至 09:43 擷取，約 6 小時 20 分鐘內累積 537,227 次瀏覽、13,529 讚與 16,839 書籤（書籤／讚約 1.24 倍）。

她提出一個反直覺的預測：到了 2027 年，想讓 AI agent 更自主地工作，你可能大概只需要三個最根本的 skill：

- `/design-principles`：記錄長期適用、用來做決策的原則。
- `/project-goals`：定義整體專案與子系統怎麼衡量成功。
- `/empirical-research`：拿新需求與新點子去對照原則與 skill，並做實證檢查。

對照公開文件與實證研究，現有資料對「聚焦規範＋明確評測」提供部分支持，但尚未直接驗證她點名的這三個 skill 組合。推文裡最關鍵、也最容易被跳過的是後半句條件——初期人要留在迴圈中，而且**要把原則與目標拿去做 eval（評估）**。沒有這一步，模型還是只會很聽話地執行壞原則。

[完整原文與繁中對照譯本](translation-zh.html)

---

## 寫一堆指令，為什麼反而讓 agent 更難自主？

很多團隊導入 coding agent 時，第一個反射動作都是把規範越寫越厚：專案架構說明、命名風格、審查流程、常用腳本，全部塞進 `CLAUDE.md`、`AGENTS.md` 或數十個 skill 資料夾。短期看似安心，久了卻常撞上兩個摩擦：上下文變得擁擠、指令彼此打架，每次叫 agent 改一個小按鈕，它都要先讀完整座圖書館。

Lauren Tan 自己就是最熟悉這條路的人之一。她曾在 Cursor 官方 GitHub 分享工程 skill 框架 [`pstack`](https://github.com/cursor/plugins/blob/main/pstack/README.md)，2026 年 11 月在 AI Engineer CODE 2026 的演講 [*All Code Is Slop (Except Mine)*](https://ai.engineer/code/2026/talks/lauren-tan) 中，也談到 Grok Bot 團隊的 agent 工程實務。

當有人在她這次的貼文底下追問 `pstack` 是不是要被淘汰了，她[回覆](https://x.com/poteto/status/2137646172231909722)了短短四個字：*it will shrink more*（還會再進一步縮減）。

工程紀律她沒丟，只是換了個問題。模型都會寫程式了，人還要教它什麼？她的答案大概是：怎麼選、怎麼算好、怎麼查證。

不過她的用詞其實很克制。原文寫的是 *I think in 2027 you will probably only need these 3 elemental ones*——帶著推測的保留語氣，且目前用在她的新專案（*new project*），還不是跨組織驗證過的定論。至於書籤比讚還多，只能說明很多人把它存了下來，收藏數不等於成效證明。

---

## 三個 skill 各自落在 AI 工程的哪一層？

把這三個 skill 攤平來看，很容易誤解成「三個不同的 prompt 模板」。放回 AI 應用工程的分層來看，分工清楚很多（先簡單說白話：**Context** 是餵給模型的背景與規則；**Harness** 是外圍的工具與執行環境）：

| Skill | 在迴圈裡的角色 | 核心回答的問題 |
| --- | --- | --- |
| `/design-principles` | Context：先定決策依據，供執行階段取用 | 遇到取捨時選哪邊？ |
| `/project-goals` | Context：替觀察與優化決定什麼叫進步 | 怎樣才算做得好？ |
| `/empirical-research` | 驗證迴圈：對新想法做實測檢查 | 這個想法真的成立嗎？ |

三者都不改動底層模型，但很吃外圍工具（Harness）。如果 `/empirical-research` 接不上測試環境、程式碼執行、搜尋或量測工具，「實證檢查」就會退化成模型自己推論自己。

![三個基礎 Skill 如何串成自主決策迴圈](images/fig-loop-zh.svg)
*圖：三個基礎 Skill 在決策迴圈中的位置。實線是原文直接提到的連結；虛線是本文補上的延伸檢查點——原文只說拿新想法對照 principles 和 skills，沒有明講要同時對照 goals。*

上面那條虛線很值得停下來看一眼。**原文寫的是 `research new asks and ideas against your principles and skills, empirically checked`，並未明列 `goals`。**在真實專案裡，如果實證研究只看「有沒有符合設計原則」、卻忘了核對「有沒有推著整體或子系統的成功指標走」，就可能做出一份架構很漂亮、但對目標沒什麼幫助的改動。

另外，高階決策 skill 可以精簡，不代表底層執行能力會消失。測試套件、權限邊界、錯誤回復與監控仍然少不了。

---

## 把「寫得出來」變成「改得動 agent 決策」

產生一份讀起來很順的原則文件很容易，難的是它能不能**真的改變 agent 在關鍵分岔路的決定**。多數人卡在這裡。

下面這個互動探索器整理了三個 skill 常見的空泛寫法、可執行寫法與失效訊號；即使不操作互動頁籤，也可以對照下面的說明閱讀。

要判斷一條設計原則夠不夠硬，有個簡單測試：**如果這條原則的反面沒有人會主張，它大概就太空泛了。**比如「保持程式碼簡潔」誰都點頭，但根本擋不住過度設計。換成「在〔情境〕下，優先〔A〕而非〔B〕，因為〔理由〕；例外是〔條件〕」，再補正例與反例各一，agent 才能真的拿來判斷。

同理，`/project-goals` 要同時涵蓋整體專案與子系統，建議帶齊五個欄位：**指標、基線、門檻、量測方式、護欄指標**。少了護欄指標，最常發生的就是 Goodhart 化——數字變漂亮了，實際體驗卻沒變，例如 agent 為了拉高測試通過率而刪掉難測的案例。

### 四個常見失效模式

- **目標衝突**：同類問題每次做出相反取捨。作法是明訂優先順序，超出範圍交回人類拍板。
- **指標 Goodhart 化**：單一數字進步，使用者體感持平或惡化。作法是加上護欄指標，保留 agent 看不到的評測集。
- **未經實證進決策迴圈**：一次性推論被寫成原則，之後反覆引用。作法是新原則先標「假設」，補證據與審核後才轉正。
- **自己出題自己評分**：實證結論幾乎每次都支持原提案。作法是先定否證條件，交由獨立工具或人檢查。

### 怎麼一步步放權，而不是一次全開

Lauren 特別提醒初期人要留在迴圈內，但沒有給出放權順序。比較不會翻車的節奏，是照風險與可回復性分段打開：

![自主放權的四個階段](images/fig-eval-zh.svg)
*圖：示意比例，橫軸呈現不同風險階段建議由人工把關與交由 agent 處理的權重；實際開放比例須依各專案的 eval 結果調整。*

定義原則與目標由人主導；建立 eval 與反例時人機各半；低風險、可回復的日常決策可以逐步放手給 agent 跑自動檢查；至於牽涉金錢、權限、對外發布或資料刪除的高風險不可逆動作，仍應留給人核准。如果會使用第三方 skill，安裝前也應檢查來源與內容，並用最小權限劃定授權邊界，避免供應鏈與越權風險。

---

## 網友怎麼吐槽，研究又怎麼說

這節嚴格區分「針對這則貼文的直接回應」與「獨立發布的平行對照研究」。

### 直接回應（Direct Responses）

貼文發布於台灣時間 2026 年 12 月 29 日凌晨，截至查證時僅六個多小時，國際開發者社群已有幾則切題的交鋒：

- **Daniel Miessler**：在 [2026-12-28 19:46 UTC 的回覆](https://x.com/DanielMiessler/status/2137636399398719954)中質疑，既然設計原則、目標與評估這麼根本，為什麼要封裝成按需調用的 skill，而不是放進每次都會載入的系統基礎規範？按需載入省上下文，但 agent 可能漏讀；每次都載入比較保險，代價是占空間。

![常駐載入規範與按需載入 Skill 的架構對照](images/fig-loading-zh.svg)
*圖：常駐載入（CLAUDE.md／AGENTS.md）與按需載入（Agent Skills）兩種上下文策略的取捨對照。*
- **Will（`@stillworklate`）**：在[回覆](https://x.com/stillworklate/status/2137633337313292600)中問了最難的一題——一項設計原則可能錯了好幾個月才冒出問題，到底該怎麼 eval 它？
- **Lauren Tan 本人補充**：被問到 `pstack` 是否退場時，回覆 [*it will shrink more*](https://x.com/poteto/status/2137646172231909722)，確認她正往精簡技能體系的方向走，但未承諾最後只剩三個。
- **其他社群案例**：Sebastian Bugal（`@nullnameguy`）[提到](https://x.com/nullnameguy/status/2137636344071324127)自己也在用類似的 `/decide`（無公開成效數據）；Nenad Mancevic（`@manca1`）[追問](https://x.com/manca1/status/2137649601368981769)怎麼把這套方法對應回商業指標。

> 檢索缺口：截至 2026-12-29，尚未查到國際主流科技媒體、Hacker News／Reddit 或台灣繁體中文媒體針對這則貼文的新報導。遠見雜誌 [2026-11-30 的人物報導](https://www.gvm.com.tw/article/135000)早於本貼文，屬背景資料而非直接回應。

### 平行對照研究與官方文件

以下資料均為獨立發布的文件或研究，不是針對這則貼文的回應：

- **SkillsBench v4（2026-06-14，預印本）**：[arXiv 2602.12670v4](https://arxiv.org/abs/2602.12670v4) 測試顯示，提供整理過的 Skills 可讓平均通過率從 33.9% 升至 50.5%（+16.6 個百分點）；依數量分組看，2～3 項這組改善 +19.0 個百分點（34.4% → 53.4%），4 項以上只改善 +10.1 個百分點（34.8% → 44.9%）。要特別保留限制：這是不同任務間的分組統計，不是相同任務控制技能數量的實驗，也沒有測過 Lauren 指定的三個 skill。

![SkillsBench v4 依 Skills 數量的平均通過率比較](images/fig-skillsbench-zh.svg)
*圖：SkillsBench v4 附錄 F.1 表 8 的三組平均通過率比較（嚴格依 0%–60% 比例尺繪製）。註：各組為不同任務配置統計，非同任務控制變數實驗。*
- **Evaluating AGENTS.md v3（2026-09-29，預印本）**：[arXiv 2602.11988v3](https://arxiv.org/abs/2602.11988v3) 提醒，加入通用專案層級上下文文件並未普遍提升成功率，平均推論成本反而增加超過 20%。換言之，agent 很聽話地讀完規則，不代表結果變好。本文的建議是：留專案特有、而且實際測得出差異的規範就好。
- **Anthropic《Agent Skills》與 `CLAUDE.md`**：[官方文章（2025-10-16）](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)提出漸進式揭露，[Claude Code Memory 文件](https://code.claude.com/docs/en/memory)把每次載入的常駐指引（`CLAUDE.md`）和按需載入的多步驟程序（Skills）分開。照這個分法，Daniel Miessler 的質疑確實有道理——最底層的原則未必該放成按需 skill。
- **OpenAI《Harness Engineering》與 `AGENTS.md`**：[官方文章（2026-02-11）](https://openai.com/index/harness-engineering/)用精簡 `AGENTS.md` 當索引，靠結構化文件、自訂 Linter、架構測試與 CI 真正落實約束。
- **Google ADK 與 Anthropic Evals**：[Google ADK 評估文件](https://adk.dev/evaluate/)把評估拆成最終回答與工具呼叫路徑（trajectory）；[Anthropic《Demystifying evals for AI agents》（2026-01-09）](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)強調對同一任務重複執行看穩定度，而且要檢查外部環境的真實狀態，別只信模型說「做完了」。

---

## 回到自己的專案，明天可以先試哪一步？

如果你已經在用 Claude Code、Codex 或類似的 coding agent，不需要一次砍光規則，也不用急著全自動。一個週末就能跑完的最小起手式只有三步：

1. 找出最近 5 到 10 次你推翻 agent 提案的情況，把真正決定取捨的理由壓縮成 **3 到 5 條「優先 A 而非 B」的原則**（寫不進這句型的先丟掉）。
2. 替專案挑 **1 個整體指標、1 個子系統指標、至少 1 個護欄指標**，寫下目前的基線數字。
3. 拿幾個沒放進規則裡的舊案例做對照測試，看 agent 在「有原則 vs 沒原則」時做的決定有沒有更貼近你的判斷。

檔名叫什麼都行。先看這幾條原則有沒有讓 agent 少犯你最近糾正過的錯，沒有就刪掉。

---

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。部分 arXiv 研究屬預印本；原推文截至擷取時僅發布約六個多小時，主流媒體尚未形成完整覆蓋；文中原則與目標範例數字僅供示意。另附 [原文與繁中對照譯本](translation-zh.html)。

---

## 來源清單

- [Lauren Tan（@poteto）X 原始貼文（2026-12-28 UTC）](https://x.com/poteto/status/2137630422595231887)
- [Lauren Tan 回覆 pstack 縮減計畫（2026-12-28 UTC）](https://x.com/poteto/status/2137646172231909722)
- [Daniel Miessler 直接回覆（2026-12-28 UTC）](https://x.com/DanielMiessler/status/2137636399398719954)
- [Will（@stillworklate）直接回覆（2026-12-28 UTC）](https://x.com/stillworklate/status/2137633337313292600)
- [Sebastian Bugal（@nullnameguy）直接回覆（2026-12-28 UTC）](https://x.com/nullnameguy/status/2137636344071324127)
- [Nenad Mancevic（@manca1）直接回覆（2026-12-28 UTC）](https://x.com/manca1/status/2137649601368981769)
- [Lauren Tan－AI Engineer CODE 2026 演講（2026-11-11）](https://ai.engineer/code/2026/talks/lauren-tan)
- [Cursor 官方 GitHub－pstack README](https://github.com/cursor/plugins/blob/main/pstack/README.md)
- [React Compiler v1.0 官方部落格（2025-10-07）](https://react.dev/blog/2025/10/07/react-compiler-1)
- [遠見雜誌－Lauren Tan 人物報導（2026-11-30，背景資料）](https://www.gvm.com.tw/article/135000)
- [Anthropic－Equipping agents for the real world with Agent Skills（2025-10-16）](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- [Claude Code Memory 與 CLAUDE.md 官方文件](https://code.claude.com/docs/en/memory)
- [OpenAI－Harness engineering: leveraging Codex in an agent-first world（2026-02-11）](https://openai.com/index/harness-engineering/)
- [OpenAI Codex－Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md/)
- [Google ADK－Why evaluate agents & Criteria](https://adk.dev/evaluate/)
- [Anthropic－Demystifying evals for AI agents（2026-01-09）](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [SkillsBench v4（arXiv:2602.12670v4，2026-06-14）](https://arxiv.org/abs/2602.12670v4)
- [Evaluating AGENTS.md v3（arXiv:2602.11988v3，2026-09-29）](https://arxiv.org/abs/2602.11988v3)
