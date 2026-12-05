# Next#2 第二工具主題評估卡

> 產出：2026-12-05（第 3 天 carry-forward，HM 直接產出，待用戶拍板）
> 前提：Next#1（service-cta 橫幅 rollout）已完成（commit b4b597b）。

## 候選主題比較

| # | 主題 | 流量潛力（月搜尋） | 工時 | 複用度 | 競爭強度 |
|---|------|-------------------|------|--------|----------|
| A | PH Salary / Take-Home Pay Calculator（月薪 → SSS+PhilHealth+Pag-IBIG+BIR withholding → 淨薪） | PH 市場 salary ~40K + tax ~30K（REFERENCE_KEYWORD_DATA.md 5 月調查） | 高（8-12h 首版） | 高 | 中高 |
| B | Loan / Mortgage Calculator（分期攤還） | 全球數十萬級（industry-typical 估計，未本地驗證） | 中（4-6h） | 中高 | 極高 |
| C | Word Counter 文字工具組（字數/字元/句子/閱讀時間） | 全球數萬級（industry-typical 估計，未本地驗證） | 低（3-4h，可加長尾） | 高 | 中 |

## 各案細節

### A. PH Salary Calculator
- **流量**: PH 市場 salary/tax 合計 ~70K/mo。競品已存在（taxcalculator.com.ph、sweldoph.com、cloudcfo.ph，2026 費率均已更新）→ 主關鍵字 KD 偏高；可切長尾（13th month pay tax、final pay、overtime computation）。
- **工時**: 首版 8-12h。難點 = TRAIN withholding 表 + SSS/PhilHealth/Pag-IBIG 2026 費率表需查證；**每年費率更新是持續維護成本**。
- **複用度**: premium.css / i18n.js / service-cta 全套直接沿用。**客群與 Philippine Translation 付費服務重疊最大**（在菲工作者查薪資 → 需文件翻譯）。
- **風險**: 費率查錯損信任；法規更新滯後。

### B. Loan Calculator
- **流量**: 高，但 SERP 由 bankrate/各銀行壟斷，新站短期難起量。
- **工時**: 攤還公式單純，4-6h。純前端無維護成本。
- **複用度**: 標準 calculator 版型；可後續加 amortization table / extra payment。
- **風險**: 投入低但回報也低 — 大紅海。

### C. Word Counter
- **流量**: 中低量級，AdSense 天花板最低，但長尾多且 KD 低。
- **工時**: 3-4h 即可上線；可擴充成文字工具群（case converter、remove duplicates）。
- **複用度**: 全套沿用；快速堆頁面數。
- **風險**: 單頁流量低，靠工具群規模取勝。

## HM 建議

**首選 A（PH Salary Calculator，先做簡版）**：monthly withholding + net pay 一頁上線，13th month/overtime/final pay 做後續迭代。理由：與站台的 PH 市場定位和 Translation 服務 CTA 客群重疊最高，是唯一有「工具→付費服務」轉換路徑的候選；缺點是工時最高、需每年維護費率表。

若求本週快速見效（低工時先堆頁），選 C；B 不建議（紅海無差異化）。

## 待用戶拍板

- [ ] 選 A / B / C（或調整）
- [ ] 若選 A：費率表資料來源確認（BIR 2026 withholding table + SSS/PhilHealth/Pag-IBIG 官方公告）
- [ ] 確認後進 templates/article_tool_template.html 起步流程
