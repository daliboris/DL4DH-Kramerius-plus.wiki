Popis REST API pro testovací prostředí je dostupný na adrese https://plus.nkp.cz/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config.

# Základní principy

Programové rozhraní REST API slouží k manipulaci s daty v prostředí Kramerius+ pomocí standardních funkcí technologie HTTP.

Práce s REST API spočívá v zasílání požadavků s náležitými parametry na koncové body (URL). Výsledkem zaslaného požadavku je odpověď ze serveru s informacemi o zpracování požadavku (úspěšném, neúspěšném ap.).

## Nástroje pro práci s REST API

Pro komunikaci s koncovými body pomocí pravidel REST lze využít volně dostupné programových knihovny a nástroje. Například:

- [Postman](https://www.postman.com)
- [SoapUI](https://www.soapui.org/tools/soapui/)
- [Newman](https://learning.postman.com/docs/running-collections/using-newman-cli/command-line-integration-with-newman/)
- [cURL](https://curl.se)
- [RCurl](https://cran.r-project.org/web/packages/RCurl/index.html)
- [PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod?view=powershell-7.3)
- [RestSharp](https://restsharp.dev)
- [Wget](https://www.gnu.org/software/wget/)

# Ukázky

Ukázky práce s REST API aplikace Kramerius+ je ve [veřejném repozitáři](https://www.postman.com/dl4dh-tests/workspace/dl4dh-kramerius) programu Postman.

## Práce s ukázkami v aplikaci Postman

Ukázková volání REST API jsou dostupná v [uvedeném](https://www.postman.com/dl4dh-tests/workspace/dl4dh-kramerius) repozitáři. Abyste mohli s projektem pracovat rovnou v prostředí programu Postman, zařiďte si [bezplatný účet](https://identity.getpostman.com/signup) a vytvořte si [klon (fork)](https://learning.postman.com/docs/collaborating-in-postman/using-version-control/forking-entities/) uvedeného projektu.

1. vytvořte pod svým účtem vhodně pojmenovaný projekt (`Workspace`), např. `Kramerius+ VK`

![Postman-Create-workspace](https://user-images.githubusercontent.com/8056045/210474516-df57b45b-cca9-4b94-8a48-b2522aae8683.png)

2. přejděte do [veřejného repozitáře](https://www.postman.com/dl4dh-tests/workspace/dl4dh-kramerius);

3. vytvořte kopii prostředí nazvanou `DEMO` (`Environments` > `DEMO`): klikněte na trojtečku u názvu prostředí a z nabídky zvolte položku `Create a fork`

![Postman-Fork-Environments-Source](https://user-images.githubusercontent.com/8056045/210474552-74ea50c7-be4b-4d90-a45f-bfa21386f204.png)

![Postman-Fork-Environments-Target](https://user-images.githubusercontent.com/8056045/210474603-c0462e82-557c-4477-b1d9-0374eb393979.png)

4. po vytvoření klonu se ocitnete ve svém repozitáři;

5. přejděte zpátky do [veřejného repozitáře](https://www.postman.com/dl4dh-tests/workspace/dl4dh-kramerius);

6. zkopírujte požadovanou kolekci volání, např. `Informace / Info`

![Postman-Fork-collection-Source](https://user-images.githubusercontent.com/8056045/210474633-eb20fdb4-87be-4dbe-93b1-41ee7cd2d65c.png)

![Postman-Fork-collection-Target-name](https://user-images.githubusercontent.com/8056045/210474643-912c3eff-066b-445a-aff2-533fe7f1fcb0.png)

### Nastavení proměnných prostředí

![Postman-Environments-DEMO](https://user-images.githubusercontent.com/8056045/210474672-c9c8fd6f-f4b9-4150-bfd0-442155483870.png)

Abyste mohli volat koncové body, je potřeba nastavit některé proměnné, s nimiž připravená volání počítají.

- `baseUrl` – výchozí adresa (URL) serveru, na němž běží aplikace `Kramerius+` (např. `https://plus.nkp.cz`)
- `feederBaseUrl` – výchozí adresa (URL) serveru, na němž běží aplikace `DL4DH Feeder` (např. `https://feeder.nkp.cz`)
- `user` – přihlašovací jméno uživatele (s právy kurátora)
- `password` – heslo přihlašující se uživatele
- `keycloackServer` – výchozí adresa (URL) serveru, na němž běží ověřovací služby `Keycloak`
- `realm` – proměnná používaná ověřovací službou `Keycloak` 
- `jwClient` – proměnná používaná ověřovací službou `Keycloak`

Hodnoty proměnných, které souvisejí s autentizací se nastavují automaticky v průběhu provádění skriptů. Jedná se o následující proměnné:

- `refresh_token` – token uživatele pro obnovení seance
- `access_token` – přístupový token uživatele
- `expires_in` – doba, po níž vyprší platnost přístupového tokenu
- `refresh_expires_in` – doba, po níž vyprší platnost tokenu pro obnovení seance
- `now` – údaj, kdy došlo k vydání nebo obnově tokenu

Aby byl nastavené proměnné prostředí funkční, musíte zvolené prostředí (v našem případě `DEMO`) nastavit jako aktivní:

![Postman-Environments-activation](https://user-images.githubusercontent.com/8056045/210474704-1c8494c6-fb4c-4d69-8082-31974e6c9857.png)

## Volání koncových bodů

Na záložce `Collections` si vyberte (naklonovaou) složku a v jejím rámci volání požadované funkce. Volání `Informace o verzi Krameria+ a napojeném Krameriu` z kolekce `Informace / Info` vrací v odpovědi informace o aktuální verzi systému `Kramerius+` a o propojené instanci systému `Kramerius`. (Tento požadavek nevyžaduje autentizaci, takže je nezbytné nastavit pouze hodnotu proměnné `baseUrl`).

![Postman-Collection-Informace-o-Krameriovi-Response](https://user-images.githubusercontent.com/8056045/210476225-36924ca9-4e18-4099-a1a5-9915d343610d.png)

Záložka s testy může ukázat na příčinu problémů, pokud k nějakým dojde.

![Postman-Collection-Informace-o-Krameriovi-Tests](https://user-images.githubusercontent.com/8056045/210476244-64211173-dc31-424c-ab02-7c54538df5c7.png)

# Přehled koncových bodů

Koncové body jsou seskupeny podle toho, s jakými objekty pracují. 

## Práce s obohacením

- `/api/enrichment`
- `/api/enrichment/{id}`
- `/api/enrichment/list`

## Práce s úlohami

- `/api/jobs/{id}/stop`
- `/api/jobs/{id}/restart`
- `/api/jobs/{id}`
- `/api/jobs/list/exporting`
- `/api/jobs/list/enriching`

## Práce s dokumenty (publikacemi)

- `/api/publications/{id}`
- `/api/publications/{id}/pages`
- `/api/publications/{id}/pages/{pageId}`
- `/api/publications/{id}/children`
- `/api/publications/{id}/unpublish`
- `/api/publications/{id}/publish`
- `/api/publications/list`
- `/api/publications/list/published`

## Práce s exporty

- `/api/exports/text`
- `/api/exports/tei`
- `/api/exports/json`
- `/api/exports/csv`
- `/api/exports/alto`
- `/api/exports/{id}`
- `/api/exports/list`

## Práce se soubory

- `/api/files/{id}`

## Informace

- `/api/info`
- `/api/users/me`

