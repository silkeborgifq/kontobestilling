# SIF Q – Bestil ny konto

## a. Hvad det er

En lille hjemmeside, hvor frivillige i Silkeborg IF Q kan bestille en ny brugerkonto i klubbens Microsoft 365.

1. Den frivillige åbner siden og logger ind med sin egen SIF Q-konto.
2. Vedkommende udfylder skemaet (navn, rolle, startdato, mobilnummer, privat mail, ny mailadresse og licens).
3. Når der trykkes på **Send bestilling**, sender siden en mail til den delte postkasse **kontobestilling@sifq.dk** via Microsoft Graph. Et Power Automate-flow (ejet af marco@sifq.dk) sender bestillingen til godkendelse hos formand@sifq.dk. Godkendt: den sendes videre til it@sifq.dk. Afvist: bestilleren får svar med begrundelsen. I begge tilfælde slettes mailen fra kontobestilling@ bagefter. Mailen sendes fra den indloggede brugers egen postkasse og ligger i brugerens "Sendt post".

Siden er ren HTML og JavaScript (ingen server, ingen database). Den bruger Microsofts login-bibliotek MSAL Browser **v4.30.0**, som ligger i mappen (`msal-browser.min.js`), så siden ikke henter noget fra internettet ud over Microsoft selv.

Filer:

| Fil | Indhold |
|---|---|
| `index.html` | Selve siden og `CONFIG`-blokken |
| `msal-browser.min.js` | Microsoft MSAL Browser v4.30.0 (uændret UMD-build fra npm) |
| `logo.png` | Klubbens logo (header og favicon) |
| `.nojekyll` | Fortæller GitHub Pages, at filerne skal vises som de er |

## b. Læg siden på GitHub Pages

1. Log ind på github.com og opret et nyt repository, fx `kontobestilling` (Public, ellers virker gratis Pages ikke på alle kontotyper).
2. Klik **Add file → Upload files**, træk alle filer fra mappen ind (husk `.nojekyll`; skjulte filer kan være svære at se, så slå "vis skjulte filer" til i Stifinder/Finder) og tryk **Commit changes**.
3. Gå til **Settings → Pages**. Under *Build and deployment* vælges **Source: Deploy from a branch**, **Branch: `main`**, mappe **`/ (root)`**. Tryk **Save**.
4. Efter et par minutter står adressen øverst på samme side:
   `https://<konto>.github.io/<repo>/` – fx `https://sifq.github.io/kontobestilling/`

Bemærk: Siden er offentlig tilgængelig på internettet, men man kan kun logge ind med en konto fra SIF Q (se punkt c), og den indeholder ingen hemmeligheder. Client ID er ikke en hemmelighed.

## c. Registrér appen i Microsoft Entra

1. Gå til **entra.microsoft.com** og log ind som administrator i SIF Q.
2. **Identity → Applications → App registrations → New registration**.
3. Udfyld:
   - **Name:** `SIF Q Kontobestilling`
   - **Supported account types:** *Accounts in this organizational directory only (single tenant)*
   - **Redirect URI:** vælg platform **Single-page application (SPA)** og skriv præcis adressen fra punkt b **med skråstreg til sidst**, fx `https://sifq.github.io/kontobestilling/`
4. Tryk **Register**.
5. Gå til **API permissions → Add a permission → Microsoft Graph → Delegated permissions** og tilføj:
   - `User.Read`
   - `Mail.Send`
6. Tryk **Grant admin consent for SIF Q** og bekræft. Der skal stå en grøn markering ud for begge rettigheder.
7. Gå til **Overview** og kopiér **Application (client) ID**.
8. Åbn `index.html` på GitHub (blyanten ✏️), find blokken `CONFIG` øverst i scriptet og indsæt ID'et i `clientId: ""`. Tryk **Commit changes**.

`tenantId` er allerede sat til SIF Q (`6bc87dad-76fb-48df-92e4-6c99f053c104`). Det gør, at kun konti i SIF Q kan logge ind.

## d. Valgfrit: begræns hvem der må bruge skemaet

Som standard kan alle brugere i SIF Q's tenant logge ind. Vil I begrænse det:

1. **Entra → Enterprise applications →** vælg *SIF Q Kontobestilling*.
2. **Properties → Assignment required? = Yes** → Save.
3. **Users and groups → Add user/group** og tilføj de personer eller den gruppe, der må bestille konti.

Andre får så beskeden AADSTS50105 ved login.

## e. Test

1. Åbn adressen fra punkt b i et privat vindue.
2. Der skal stå en rød knap **Log ind med din SIF Q-konto**. Log ind med en SIF Q-konto med en postkasse (licens).
3. Du skal se "Logget ind som <navn> (<mail>)" og skemaet. Startdato står til i dag.
4. Udfyld skemaet med testdata og tryk **Send bestilling**. Der skal komme en grøn **Bestillingen er sendt**.
5. Tjek at mailen er kommet til it@sifq.dk (og ligger i "Sendt post" hos afsenderen).

Står der i stedet "Skemaet er ikke sat op endnu", mangler `clientId` i `CONFIG`.

## f. Fejlfinding

| Fejl | Årsag og løsning |
|---|---|
| **AADSTS50011** (redirect URI mismatch) | Adressen i browseren matcher ikke redirect URI i Entra. Den skal være en SPA-URI, præcis lig siden, med skråstreg til sidst og med små/store bogstaver som i adressen. |
| **AADSTS65001** (consent missing) | Admin har ikke givet samtykke. Entra → appen → API permissions → *Grant admin consent for SIF Q*. |
| **AADSTS50105** | "Assignment required" er slået til, og brugeren er ikke tildelt appen (punkt d). |
| **AADSTS50020 / AADSTS700016** | Brugeren er fra en anden tenant (fx privat Microsoft-konto), eller `clientId`/`tenantId` er forkert. Log ind med den rigtige SIF Q-konto, og tjek `CONFIG`. |
| **Beskeden "Din konto har ikke lov til at sende mail…" (HTTP 403)** | `Mail.Send` mangler eller mangler samtykke, eller brugeren har ingen licens/postkasse i Microsoft 365. Tjek punkt c.5-6 og at brugeren har en licens med Exchange. |
| **HTTP 401** | Loginnet er udløbet. Log ud og ind igen. |
| **"Ingen forbindelse…"** | Brugerens internet eller en blokering af graph.microsoft.com. |
| Siden bliver hvid, eller Pages viser 404 | Tjek at filerne ligger i roden af `main`, og at Pages er slået til (punkt b.3). |

Hvis noget går galt ved afsendelsen, bliver det udfyldte skema stående, og brugeren kan trykke **Kopiér bestillingen** og sende teksten som en almindelig mail til it@sifq.dk. Siden siger aldrig "sendt", medmindre Microsoft har svaret 202.

## g. Opdatering af skemaet

- Ret filerne på GitHub (blyanten ✏️ → **Commit changes**). Siden opdateres efter et minut eller to; tryk Ctrl+F5 for at se ændringen.
- Skift modtager: ret `modtager` i `CONFIG`.
- Flyt siden til en anden adresse: tilføj den nye adresse som ekstra SPA redirect URI i Entra.
- Opdatering af MSAL: hent en nyere version med `npm pack @azure/msal-browser@<version>`, pak ud og erstat `msal-browser.min.js` med `package/lib/msal-browser.min.js`. Test derefter punkt e.
