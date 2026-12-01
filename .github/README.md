<div align="center">
  <img src="../assets/logo.svg" alt="StepVault logo" width="72" height="72" />
  <h1>StepVault — Local SOP &amp; Step-by-Step Guide Recorder</h1>
  <p>
    <strong>100% local browser extension for Chrome, Edge, Brave &amp; Firefox.</strong><br />
    Record browser workflows into clean, PII-redacted PDF, HTML, Markdown &amp; ZIP guides in 60 seconds — with zero cloud uploads and no subscriptions.
  </p>
  <p>
    <a href="https://giuseeee88.github.io/StepVault/">Official Website</a> •
    <a href="https://chromewebstore.google.com/detail/stepvault-guide-e-sop-loc/kkfphbohicmjnggkepmnbkbpdagelohk">Chrome Web Store</a> •
    <a href="https://addons.mozilla.org/firefox/addon/stepvault-local-sop-recorder/">Firefox Add-ons</a>
  </p>
</div>

---

## Install the Extension

| Browser | Store | Link |
| :--- | :--- | :--- |
| **Google Chrome, Edge, Brave** | Chrome Web Store | [Install StepVault for Chrome & Chromium](https://chromewebstore.google.com/detail/stepvault-guide-e-sop-loc/kkfphbohicmjnggkepmnbkbpdagelohk) |
| **Mozilla Firefox** | Firefox Add-ons (AMO) | [Install StepVault for Firefox](https://addons.mozilla.org/firefox/addon/stepvault-local-sop-recorder/) |

---

## What is StepVault?

**StepVault** is a privacy-first browser extension built as a local, GDPR-safe alternative to cloud SOP tools (such as Scribe or Tango). Every screenshot, DOM label, redaction mask, and exported document stays **100% inside your browser** (stored locally via IndexedDB) without touching external servers.

### Key Capabilities

- **Zero-Cloud Capture Engine:** Automatically records clicks, text inputs, `[contenteditable]` editors, and dropdown selections across pages with a closed Shadow-DOM HUD that hides itself during screenshot capture.
- **Smart Zoom Crop & Click Rings:** Frames every click with numbered highlight badges or switches any step to full-viewport view non-destructively.
- **On-Device PII Detection & Irreversible Redaction:** Scans visible fields for **Emails, IBANs, Luhn-validated Credit Cards, Tax IDs (*Codice Fiscale*), Phone Numbers, JWTs, and API Keys**, plus interactive **Blur**, **Blackout**, and **Highlight** canvas tools baked permanently into exported JPEG images.
- **Bilingual Support (EN / IT):** Switch both the extension interface and generated step instructions between English and Italian.
- **Local Export Suite:**
  - **Free forever:** Unlimited local recording, smart crops, manual blur/blackout/highlight tools, plain Markdown copy, and `.stepvault.json` backup/restore.
  - **Pro (€19 one-time lifetime license, up to 3 browsers):** Branded A4 PDF manuals, standalone offline HTML guides, Notion/GitHub/Confluence ZIP bundles (`guide.md` + `guide.html` + `images/`), 1-click Auto-Blur All PII, and custom company/agency branding.

---

## Repository Contents

This repository hosts the static landing page and legal documentation published via GitHub Pages at **[https://giuseeee88.github.io/StepVault/](https://giuseeee88.github.io/StepVault/)**:

```text
StepVault/
├── index.html      # Bilingual (EN/IT) landing page with Light/Dark theme
├── styles.css      # Responsive styling & theme variables
├── main.js         # Language switcher (EN/IT), theme toggle & store link handler
├── privacy.html    # GDPR Privacy Policy
├── terms.html      # Terms & 14-day Refund Policy
├── assets/         # Logo, favicon & Open Graph cover image
├── robots.txt      # Search engine crawl directives
└── sitemap.xml     # XML sitemap
```

---

## Links & Legal

- **Website:** [https://giuseeee88.github.io/StepVault/](https://giuseeee88.github.io/StepVault/)
- **Privacy Policy (GDPR):** [privacy.html](../privacy.html) ([online](https://giuseeee88.github.io/StepVault/privacy.html))
- **Terms & Refund Policy:** [terms.html](../terms.html) ([online](https://giuseeee88.github.io/StepVault/terms.html))
