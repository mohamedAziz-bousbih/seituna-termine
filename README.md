# Seituna Terminbüro (service page)

A one-page website that replaces the WhatsApp bot. People scan the QR code, pick a service
(Eheschließung, Scheidung, Fatwa, Familienberatung), see the papers and fees, type their name and a
short summary, and tap **احجزوا موعداً**. WhatsApp opens the Sheikh's chat (0152 1294 2508) with the
message already written. No SIM, no server, no costs, nothing to top up.

Address: **https://mohamedaziz-bousbih.github.io/seituna-termine/**
Every service also has its own address, for example `…/seituna-termine/#marriage`.

## Publish (once, about 5 minutes)

1. On GitHub: **New repository** → name exactly `seituna-termine` → **Public** → Create.
   (The printed QR code points to this name. Another name means a new QR code.)
2. **uploading an existing file** → drag in everything from this folder (`index.html`, `fonts` folder,
   the `.png` files, this README) → **Commit changes**.
3. **Settings → Pages → Deploy from a branch → main / (root) → Save.**
4. After 1–2 minutes the page is live at the address above. Open it on your phone and test one service.

## Change texts

Open `index.html` → pencil ✏️. Everything you can change is in the first block at the top
(until `END OF TEXTS`), with the rules written there. **Commit changes**, and the page updates in about
a minute. If the page then shows a red box, the last edit broke something: fix it or revert that commit.

## Good to know

- Never rename the repository or your GitHub account: the printed QR code would stop working.
- Nothing is stored anywhere. The name and summary only go into the WhatsApp message on the person's
  own phone. The fonts are in the `fonts` folder, so the page loads nothing from other websites.
- GitHub Pages is free for public repositories. There is no workflow, so nothing pauses after 60 days.
