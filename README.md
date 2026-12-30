# Yayoi Accounting 25-Column Shift-JIS (CP932) Import Samples & Tax Reference

Headerless 25-column Shift-JIS (CP932) CRLF sample files and 2026–2027 Invoice System 70% transitional tax-category strings (`課対仕入込10%区分70%`) for Yayoi Accounting (弥生会計 / やよいの青色申告).

> **Browser-local converter & E0903 error checker (zero upload, strict CSP):** [shiwake.online](https://shiwake.online/) · [E0903エラー無料診断・自動修復](https://shiwake.online/e0903-checker) · [25列仕様・税区分表](https://shiwake.online/yayoi-25-columns)

## Why Yayoi CSV Imports Fail (Error E0903)

1. **Wrong encoding**: Saving as UTF-8 instead of Shift-JIS (CP932).
2. **Header row left in**: Yayoi import expects headerless 25 columns with identifier flag `2000` (single) or `2110/2100/2101` (compound) in column 1.
3. **Environment-dependent characters**: Characters like `髙`, `﨑`, `〜`, or emoji fail strict CP932 encoding.
4. **Summary byte length**: Column 17 (摘要) exceeds 64 Shift-JIS bytes (32 full-width characters).
5. **2026-10 Tax category change**: Transitional deduction for non-qualified invoices switches from `区分80%` to `区分70%` starting October 1, 2026 (`課対仕入込10%区分70%`).

## Disclaimer

Independent compatibility reference not affiliated with Yayoi Co., Ltd. (弥生株式会社).

## License

MIT
