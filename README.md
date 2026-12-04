# Suryapratap Singh Umath — Portfolio

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript.
No package installation or build step is required.

## Add the profile photo

Place the supplied portrait at `assets/profile.png`. The page uses that image
in the hero and shows an initials fallback until the file is present.

## Add or update certificates

Edit the JSON array in the `<script type="application/json" id="certificate-data">`
block near the bottom of `index.html`. Add one comma-separated object per
certificate; optional credential details appear on the card when provided:

```json
{
  "title": "Certificate name",
  "issuer": "Issuing organization",
  "issued": "Month Year",
  "credentialId": "Credential ID",
  "credentialUrl": "https://example.com/verify"
}
```

`issued`, `credentialId`, and `credentialUrl` are optional; credential links
must use HTTPS. The page renders each entry as a certificate card. Since this
is a static site, changes take effect after saving and redeploying the site.

The projects carousel advances every three seconds and includes pause and
manual navigation controls. It pauses on hover/focus and respects reduced
motion preferences. Featured skill icons animate into view; on smaller screens
they become a horizontally scrollable strip.

## Run locally

Open `index.html` in a browser, or start a local server from the project folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.
