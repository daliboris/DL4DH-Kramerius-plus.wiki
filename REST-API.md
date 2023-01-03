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

