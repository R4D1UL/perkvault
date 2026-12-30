# PerkVault Website

Official website of PerkVault — services, apps and community.

- Live: https://r4d1ul.github.io/perkvault
- Apps list is driven by `apps.json`. PerkVault AC v3.7.7 downloads directly from the website (no Telegram needed): the APK is stored base64-encoded at `downloads/PerkVault-AC-v3.7.7.apk.b64` because the GitHub connector used for pushes accepts text files only; the Apps button decodes it in the browser and saves the real `.apk`. SHA-256 of the decoded APK: `95bf97d8a5c382e8a4ef15b706e8060b58d6db4d2b3ca3a5fc4fdff05b51fe3f`. For a future version, either replace the `.b64` file and `apps.json`, or upload a real APK via the admin panel (then `apps.json` download points at the `.apk` and the button uses a plain download link).
- Admin panel: `/admin.html` — each admin logs in with their own GitHub fine-grained token (Contents read/write on this repo). Add admins as repository collaborators to grant permission; remove them to revoke.
