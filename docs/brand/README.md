# Brand assets

## Social share card

`apps/web/public/og-image.png` (1200 × 630) is the picture shown when a link to Lumen is shared on WhatsApp, LinkedIn, X, Facebook, Telegram and the like. `apps/web/app/layout.tsx` points the Open Graph and Twitter tags at it.

Its design source is [social-card.html](social-card.html): the same colours, glass and Outfit type as the home page. It loads Outfit from Google Fonts while rendering; it is not part of the site.

To change the card (for example when the numbers of concepts, labs or levels grow), edit the HTML and render it again with Edge or Chrome in headless mode, from the repo root in PowerShell:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=8000 --screenshot="$PWD\apps\web\public\og-image.png" "file:///$($PWD -replace '\\','/')/docs/brand/social-card.html"
```

Social sites cache previews. After changing the card, refresh a link's preview with the platform's own tool (for example LinkedIn's Post Inspector or Facebook's Sharing Debugger).
