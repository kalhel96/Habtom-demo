# Habtom bete-webet — Website (GitHub Pages ready)

This folder is a complete, self-contained website. Everything runs from the single
`index.html` — no build step, no server, no dependencies to install.

## Host it free on GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `habtom-bete-webet`).
2. Upload **`index.html`** to the repository root (drag-and-drop works in the GitHub web UI).
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch** → branch **main** → folder **/ (root)** → **Save**.
5. Wait ~1 minute. Your site goes live at:
   `https://<your-username>.github.io/<your-repo>/`

That's it — it's free and updates whenever you push a new `index.html`.

## Good to know

- **Internet required at runtime.** Fonts, React, and the stylist/product photos load
  from public CDNs (Google Fonts, unpkg, Unsplash). This is normal and free.
- **Languages.** English, አማርኛ, Afaan Oromoo, and ትግርኛ are built in (switcher in the nav).
- **The booking & cart are a front-end demo** (no payment/backend). They work for
  showing the experience but don't send real orders.
- **The admin panel is not included here.** It needs PHP, which GitHub Pages can't run.
  Host the admin on any cheap PHP host (cPanel, etc.) if you need it — see `ADMIN-SETUP.md`.

## Want a custom domain?

In **Settings → Pages → Custom domain**, enter your domain (e.g. `habtombetewebet.com`)
and add the DNS records GitHub shows you. HTTPS is automatic and free.
