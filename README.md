# Avenue Homes — Company Information

A click-to-copy reference page for all Avenue Homes office details agents need for transactions, MLS entries, and paperwork.

Built on the Avenue Homes brand blueprint (forest green, copper, cream, Lato).

---

## 🌐 Live Preview

If GitHub Pages is enabled, the page will be live at:

```
https://<your-username>.github.io/<repo-name>/
```

See **Deployment** below.

---

## ✨ What's on the page

**Bilingual (EN / ES)** — Toggle in the top-right of the header switches the entire page between English and Spanish instantly. No reload, no separate URL.

**Individual copy cards** — tap any field to copy it instantly:
- Office Name
- Broker
- Street Address
- Office License #
- Office MLS ID

**Pre-formatted blocks** — for forms and paperwork:
- **Address Block** — ready for mailing labels, letterheads
- **Full Company Disclosure** — ready for contracts, MLS entries *(copies with Spanish field labels when Spanish mode is active)*

**Transaction documents** — direct downloads from Zoho WorkDrive:
- **Company W-9** — for vendors, co-ops, and referral partners
- **Wiring Instructions** — for trust account deposits and escrow transfers (with a built-in security reminder about verifying wires by phone)

Every copy action triggers a brief on-screen confirmation toast (in the active language) so agents know it worked.

---

## 📁 File Structure

```
avenue-homes-company-info/
├── index.html       → The page (self-contained, no dependencies)
├── README.md
└── .gitignore
```

---

## ✏️ How to Update Company Details

All company information is stored in `index.html`. Search for the value you want to change and update it in two places:

1. The `data-copy="..."` attribute on the card (this is what gets copied)
2. The `.info-value` display text inside the card (this is what agents see)

**Example:** to update the office license number, find the card with `data-copy="CQ1058970"` and replace both instances.

For the pre-formatted blocks at the bottom, update both the `data-copy="..."` attribute and the visible `.block-content` text.

### Updating Document Links

To replace the W-9 or Wiring Instructions download links, find the `<a>` tag with class `doc-card` and update the `href` attribute to the new Zoho WorkDrive share URL.

---

## 🚀 Deployment

### Option 1: GitHub Pages (recommended)
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select `main` branch, `/ (root)` folder.
4. Save. Live at `https://<your-username>.github.io/<repo-name>/`.

### Option 2: Add to existing repo
If you already have `avenue-homes-presentations` (or similar), rename this `index.html` to `company.html` and drop it into that repo. Then access it at `https://<your-url>/company.html`.

### Option 3: GoHighLevel
Copy the full contents of `index.html` and paste into a GHL Custom Page / Raw HTML block.

---

## 🎨 Brand System

- **Forest green** `#044236` — primary
- **Copper** `#9b6b43` — accents
- **Creams** `#faf8f5` · `#f2efe9` · `#e8e4dc` — backgrounds
- **Charcoal** `#1a1a18` — body
- **Typography** — Lato (300, 400, 700)
- **Eyebrows** — 11px / 700 / 0.28em, uppercase
- **Weight-300 headlines** with `<strong>` bold + italic copper `<em>` accents

---

## 📬 Contact

**Kaitlyn Quesada** — kaitlyn@avenuehomes.net
Avenue Homes · Tampa · Cape Coral · Miami
