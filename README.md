# Reconcile App public site

Static public pages for the private QuickBooks Online reconciliation integration.

These pages are intended to satisfy Intuit Developer production app fields:

- Terms/EULA URL: `/terms.html`
- Privacy policy URL: `/privacy.html`
- Launch URL: `/index.html`
- Connect/Reconnect URL: `/connect.html`
- Disconnect URL: `/disconnect.html`
- OAuth redirect URL: `/callback.html`

Publish these files only after review. The OAuth callback page displays the
authorization code and realm ID so the local poster can exchange them for
tokens with:

```powershell
node .\qbo-auth.mjs exchange-url "<full callback URL>"
```

