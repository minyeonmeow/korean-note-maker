# Korean Note Maker

A single-page Korean grammar note generator for Instagram posts.

## Use
1. Open `index.html` in Chrome / Edge.
2. Upload a background once. It is stored in IndexedDB and remains on the same browser.
3. Set your IG handle and logo.
4. Add grammar sections and usages.
5. Use `**text**` inside examples to emphasize the key phrase.
6. Click `匯出 PNG` to export a 1080 × 1080 image.

## Fonts
- Nanum Pen Script — Korean handwriting-style font
- Huninn (jf open 粉圓) — Traditional Chinese rounded font, SIL Open Font License 1.1

The page loads fonts and html2canvas from the internet, so the first load/export should be done while online.

## Layout controls
- Manual line breaks are preserved.
- Base font size is adjustable; auto-fit only shrinks when content overflows.
- Korean runs use a separate taller handwriting font while Chinese uses Huninn.
