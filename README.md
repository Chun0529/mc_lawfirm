# mc_lawfirm (QBX / FiveM)

## 功能
- 律師資格考試（10 題香港法律 MC）
- 考試改為伺服器端評分（防止客戶端改分）
- 通過考試後自動成為 `lawyer` 職業
- 客戶法律諮詢申請
- 律師接案、案件狀態管理
- 法律文件與證據管理
- 律師向客戶收費（銀行扣款）
- 平板 NUI（案件/文件/證據/收費一站式管理）
- `lawfirm_table` 事務所管理資料（例如 office_fund）
- 可選法庭場景排程
- 支援 `okokBilling`（發票）與 `okokBanking`（銀行）
- 支援 map preset：`gabz-townhall`

## 依賴
- `qbx_core`
- `oxmysql`
- `ox_lib`
- `ox_target`
- (可選) `qb-management`（事務所公帳入帳）

## 安裝
1. 將資料夾放入伺服器資源目錄並命名為 `mc_lawfirm`
2. 匯入 `sql/lawfirm.sql`
3. 在 `server.cfg` 加入：
   - `ensure oxmysql`
   - `ensure ox_lib`
   - `ensure ox_target`
   - `ensure qbx_core`
   - `ensure mc_lawfirm`
4. 如需管理員撤銷資格，加入 ACE：
   - `add_ace group.admin lawfirm.admin allow`

## 使用
- 玩家到考試 NPC 互動，完成考試並達到及格分數
- 律師在案件板管理客戶請求和案件
- 客戶在諮詢櫃位提交法律諮詢
- 指令：
  - `/lawexam` 手動開啟考試
  - `/lawcase` 開啟案件管理
  - `/lawtablet` 開啟法律平板（預設快捷鍵 `F6`）
  - `/lawlicense_revoke [citizenid]` 撤銷資格（需 ACE）

## 可調整設定
請編輯 `config.lua`：
- 律師職業名稱、最低職級
- 考試及格分數
- `MapPreset`（`default` / `gabz-townhall`）與互動座標
- 收費範圍、公帳設定
- `BillingProvider`（`native` / `okokBilling`）
- `BankingProvider`（`qbx` / `okokBanking`）
- 法庭事件功能開關

## 第三方整合提示
- `okokBilling`：建議先把 `Config.BillingProvider = 'okokBilling'`，再按你伺服器使用的 okokBilling 版本，核對事件參數是否一致。
- `okokBanking`：設置 `Config.BankingProvider = 'okokBanking'` 後，會優先嘗試常見 `AddMoney/RemoveMoney` 或 `AddBankMoney/RemoveBankMoney` 介面。
