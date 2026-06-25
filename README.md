# Reconcile App public site

Static public pages for the private QuickBooks Online reconciliation integration.

These pages are intended to satisfy Intuit Developer production app fields:

- Terms/EULA URL: `https://360e.github.io/qbo-reconcile-app-public/terms.html`
- Privacy policy URL: `https://360e.github.io/qbo-reconcile-app-public/privacy.html`
- Launch URL: `https://360e.github.io/qbo-reconcile-app-public/`
- Connect/Reconnect URL: `https://360e.github.io/qbo-reconcile-app-public/connect.html`
- Disconnect URL: `https://360e.github.io/qbo-reconcile-app-public/disconnect.html`
- OAuth redirect URL: `https://360e.github.io/qbo-reconcile-app-public/callback.html`

Publish these files only after review. The OAuth callback page displays the
authorization code and realm ID so the local poster can exchange them for
tokens with:

```powershell
node .\qbo-auth.mjs exchange-url "<full callback URL>"
```
