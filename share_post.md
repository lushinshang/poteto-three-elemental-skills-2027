# LINE 分享文（5 則純文字）

## 則 1｜反直覺切角

寫一堆規則給 AI agent，反而可能更難自主。React Compiler v1.0 共同作者、現任 SpaceXSI Principal Engineer 的 Lauren Tan（@poteto）最近拋出一個很精簡的假說：到了 2027 年，你大概只需要 /design-principles、/project-goals、/empirical-research 這三個基礎 skill。但推文最關鍵的是後半句——沒有把原則拿去做 eval，模型只會很聽話地執行壞原則。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887

## 則 2｜實用測試句切角

想判斷一條給 AI agent 讀的設計原則夠不夠硬，有個超好用的測試法：如果這條原則的反面沒有人會主張，它大概就太空泛了。「保持程式碼簡潔」誰都點頭，換成「在什麼情境下優先 A 而非 B，例外是什麼」，agent 才真的改得動決策。這篇導讀把三個 skill 的空泛寫法跟可執行寫法整理成互動對照卡。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887

## 則 3｜外部數據對照切角

Skill 越少真的越好嗎？兩份 arXiv 預印本剛好給了很值得對照的線索：SkillsBench v4 觀察到 2 到 3 項整理過的 skills 平均改善幅度最高（+19.0 個百分點），4 項以上掉回 +10.1；而 Evaluating AGENTS.md v3 更直接提醒，通用專案上下文文件並未普遍提高成功率，平均推論成本還多了超過 20%。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887

## 則 4｜社群交鋒切角

這則貼文底下最精彩的交鋒是 Daniel Miessler 的質疑：既然設計原則與目標這麼根本，為什麼要做成按需調用的 skill，而不是每次都會載入的系統規則？再加上另一位網友問「原則可能錯好幾個月才浮現，到底怎麼 eval」，這篇導讀把直接回應和 Anthropic、OpenAI、Google 的官方分法一起拆解了。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887

## 則 5｜週末動手切角

不需要一次砍光專案裡的規則，也不急著全自動。這個週末只要挑最近 5 到 10 次你推翻 AI 提案的理由，濃縮成 3 到 5 條「優先 A 而非 B」的原則，再加一組整體指標與護欄指標，拿沒看過的舊案例測一次就知道有沒有差。導讀裡也附了 30 秒自主度自檢表。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887

## 則 6｜作者背景切角

這次喊出「2027 年大概只需要三個基礎 skill」的 Lauren Tan（@poteto），不是只會寫 prompt 的 KOL。她是 React Compiler v1.0 共同作者、曾任 Meta、Netflix 與 Cursor 工程師，現任 SpaceXSI Principal Engineer 參與 Grok Bot 開發。更關鍵的是，她自己就在 Cursor 官方維護過很厚的工程 skill 框架 pstack，現在親自說它還會再縮減——踩過規範膨脹之後的反思，特別值得一看。

導讀：https://lushinshang.github.io/poteto-three-elemental-skills-2027/
原文：https://x.com/poteto/status/2137630422595231887
