# MV3 Paid Chrome Extension SaaS Boilerplate (React 18 + TypeScript + Vite 5 + Gumroad License Gate)

Ship a monetized Manifest V3 Chrome Extension in an afternoon instead of spending 20+ hours fighting MV3 service workers, Vite multi-entry builds, and license verification.

**[Get Full Source Code + Unit Tests + Pre-Built MV3 Dist ( One-Time) ->](https://datphantom.gumroad.com/l/mv3-paid-extension-starter)**

## Why Indie Hackers Buy This Starter
- **Zero-Backend Monetization:** Verifies Gumroad license keys directly via POST https://api.gumroad.com/v2/licenses/verify, automatically blocking refunded, chargebacked, or cancelled subscriptions.
- **Strict MV3 Multi-Entry Vite Build:** Compiles popup.html, options.html, ackground.js (module service worker), and content.js cleanly in ~1 second (	sc --noEmit && vite build).
- **Synced Pro State & 7-Day Silent Re-Check:** Uses chrome.storage.sync so paying users stay unlocked across devices.
- **Vitest Unit-Tested Core:** Includes tests covering valid activation, refund rejection, and cache expiration.

## Architecture
- public/manifest.json — Production Manifest V3 config (storage, ctiveTab, https://api.gumroad.com/*)
- src/shared/license.ts — Gumroad v2 license verification + refund/cancellation guard
- src/background/serviceWorker.ts — Async message router + synced Pro cache
- src/popup/main.tsx & src/options/main.tsx — Dark-mode SaaS UI with Free/Pro badge & 1-click key activation
- src/content/contentScript.ts — Active DOM context bridge

**[Download Full Starter Kit ( on Gumroad)](https://datphantom.gumroad.com/l/mv3-paid-extension-starter)**
