# 香港內地 AI 合規清單 HK–Mainland AI Compliance

香港與內地 AI 使用限制檢查：兩地官方支援、註冊付款、個人資料與跨境數據、AI 內容標識、出版銷售限制；適用於面向香港及內地讀者嘅課程、教材同程式。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 香港與內地 AI 使用限制檢查：兩地官方支援、註冊付款、個人資料與跨境數據、AI 內容標識、出版銷售限制；適用於面向香港及內地讀者嘅課程、教材同程式。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/hk_mainland_ai_compliance/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「逐個工具查香港同內地官方支援、註冊付款同數據去向，標查證日期。」
- “Check whether this course toolset works officially in both Hong Kong and the mainland.”

## 限制同安全邊界
- 唔教用 VPN、虛假地區、代充、買帳戶等方法繞過地區、帳戶或付款限制。
- 法規內容只係一般資訊，唔係法律意見；重大決定諮詢合資格專業人士。查唔到官方資料標未核實。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Hong Kong–mainland AI compliance checklist: official support in each place, registration and payment, personal-data and cross-border rules, AI-content labelling, and publishing/sales restrictions.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check whether this course toolset works officially in both Hong Kong and the mainland.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
