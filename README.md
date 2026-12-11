# logintest

Proof of concept: "Logga in med Microsoft" som skriver ut vilket konto (`preferred_username`, i praktiken e-postadressen) användaren loggade in med. En enda HTML-fil (`index.html`) med MSAL.js, ingen backend.

## Kom igång

1. Registrera en app i Microsoft Entra (portal.azure.com → Microsoft Entra ID → App registrations → New registration).
2. Lägg till en redirect-URI av typen **Single-page application (SPA)**, t.ex. `http://localhost:8000/`.
3. Klistra in appens **Application (client) ID** och **Directory (tenant) ID** i `index.html`.
4. Starta en lokal server och öppna http://localhost:8000/:

   ```bash
   python3 -m http.server 8000
   ```

Ska sidan ligga på GitHub Pages lägger du till den adressen (t.ex. `https://fjellandermedia.github.io/logintest/`) som ytterligare redirect-URI.

## Behörigheter

Sidan ber bara om `openid`, `profile` och `offline_access` (det MSAL alltid lägger till). Inloggningsnamnet läses direkt ur ID-token, så inga anrop till Microsoft Graph görs. Under **API permissions** i Entra behövs ingen `User.Read`.
