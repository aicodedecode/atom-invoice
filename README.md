# ATom Invoice

Free GST invoice, quotation and receipt generator. Runs entirely in the browser: no backend, no accounts, no tracking. Part of the ATom suite, powered by profitai.in.

**Live:** https://aicodedecode.github.io/atom-invoice/

**Features**

- Tax invoices, quotations and receipts with live preview
- CGST + SGST (intra-state) or IGST (inter-state), per-slab GST summary
- Indian amount-in-words, discount, round-off
- UPI scan-to-pay QR on the invoice
- Three document themes (Paper, Midnight, Mono); prints clean on A4 via one-click PDF
- Seller profile and saved invoices persist in localStorage only

**Stack:** single static HTML file, vanilla JS. QR via qrcode-generator (CDN), fonts via Google Fonts.

**Deploy:** any static host. On GitHub Pages, serve from the `main` branch root.

ATom Tools · powered by profitai.in
