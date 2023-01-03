Webová aplikace v testovacím provozu je k dispozici na adrese http://plus.nkp.cz.

# Přihlášení

Uživatel s přidělenými právy kurátora se přihlásí kliknutím na tlačítko `Přihlásit se pomocí Keycloaku`.

![User-Prihlaseni](https://user-images.githubusercontent.com/8056045/210374092-829ad875-5a8e-47d6-b0b6-08070195dfc8.png)

Po zadání přihlašovacího jména a hesla se vrátí zpět na výchozí stránku webové aplikace.

Přihlášený uživatel má k dispozici následující položky ovládací nabídky:

- Domů
- Obohacení
  - Nové obohacení
  - Žádosti obohacení
  - Úlohy obohacení
- Publikace
- Export
  - Žádosti exportu
  - Úlohy exportování
- [Akce přihlášeného uživatele]

# Odhlášení

Uživatel se může ohlásit pomocí položky v nabídce s přihlašovacím jménem. Kliknutím na položku `Odhlásit` se odhlásí ze systému a nebude moci provádět žádné další úkony kromě přihlášení.

![User-Odhlaseni](https://user-images.githubusercontent.com/8056045/210370568-4a198de8-2cee-40cd-a6dc-30548a52c23b.png)


# Obohacení

Ukázka URL: `https://plus.nkp.cz/enrichment/new`

Během obohacovacího procesu se data a metadata dokumentů, které jsou dostupné v propojené instanci Krameria, rozšíří o další údaje, zejména o lemmatizaci a morfologickou analýzu textu, identifikaci pojmenovaných entit a údaje z balíčků NDK (pokud jsou k dispozici) a převede dokument do formátu TEI.

Ke spouštění nového procesu obohacení vyberte z nabídky `Obohacení` > `Nové obohacení`.

![Enrichment-New](https://user-images.githubusercontent.com/8056045/210376710-1e9a0cdf-1080-41b9-b7d9-1efd5677eaf6.png)


## Publikace

V části `Publikace` zadejte identifikátory obohacovaných dokumentů (např. `uuid:3a4ca630-161b-11e8-bdb0-005056827e51` pro knihu NĚMCOVÁ, Božena. _Babička: obrazy z venkovského života_. Praha: A. Hlavatá, 1914. Dostupné také z: https://www.digitalniknihovna.cz/nkp/uuid/uuid:3a4ca630-161b-11e8-bdb0-005056827e51). Identifikátory můžete přidávat zapsáním PID nebo odebírat pomocí ikony koše.

![Enrichment-New-Publikace-UUID-Babicka](https://user-images.githubusercontent.com/8056045/210370775-27e0b41f-eca8-44c9-985f-0bb0efcc8dcb.png)

## Konfigurace
V části `Konfigurace` můžete ovlivnit, jaké procesy a s jakými parametry ve fázi obohacování proběhnou:

- Inicializace dat
- Obohacení NDK
- Obohacení externími nástroji
- Obohacení TEI

### Inicializace dat

Při inicializaci dat dochází k ověření, že dokument existuje v propojené instanci Krameria, a k nahrání nezbytných metadat do systému Kramerius+. Pokud již dokument v systému Kramerius+ existuje a chcete přepsat jeho metadata novějšími (aktualizovanými v systému Kramerius), použijte volbu `Přepsat existující`.

![Enrichment-New-Konfigurace-Inicializace-dat](https://user-images.githubusercontent.com/8056045/210370957-7faae3aa-1610-4540-8c9e-c005fabdf4d3.png)


### Obohacení NDK

Při obohacení NDK dochází k tomu, že se součástí metadat k publikaci a k jednotlivým stranám stávají vybraná metadata z balíčků NDK. Tento proces proběhne pouze tehdy, pokud je balíček NDK dané publikace umístěn na souborovém úložišti serveru.

![Enrichment-New-Konfigurace-Obohaceni-NDK](https://user-images.githubusercontent.com/8056045/210370998-dc4bb7ba-c934-4ac5-ade8-f53381cfa31c.png)

### Obohacení externími nástroji

Externí nástroje `UDPipe 2` a `NameTag 2` slouží k tomu, aby se samotný text dokumentu obohatil o podstatné lingvistické údaje, a to lemmatizaci a morfologickou analýzu (UDPipe 2) a identifikaci pojmenovaných entit (NameTag 2), tj. např. jmen osob, institucí, geopolitických celků, časových údajů ap.

Uvedené nástroje vycházejí z textu dokumentu, který je součástí formátu ALTO, proto je možné nastavit pravidla, co se má s úlohou stát, pokud formát ALTO není dostupný. Tento formát nemusí být dostupný pro jednotlivé strany (pokud neobsahují žádný text), nebo pro celou publikaci (dokumenty ze starších fází digitalizace, kdy proběhlo OCR, na jehož výstupu byl pouze prostý text).

- `Přeskočit`: chybí-li formát ALTO, strana se nebude externími nástroji obohacovat
- `Chyba při prvním chybějícím`: chybí-li formát ALTO u jedné ze stran, externími nástroji se nebude obohacovat celá publikace
- `Chyba, když chybí u všech`: chybí-li formát ALTO u všech stran, externími nástroji se nebude obohacovat celá publikace

Pokud v systému Kramerius+ dokument obohacený externími nástroji již existuje a chcete jej nahradit novější verzí (např. díky lepšímu OCR v systému Kramerius nebo novější verzemi nástrojů UDPipe a NameTag), použijte volbu `Přepsat existující`.

![Enrichment-New-Konfigurace-Obohaceni-externimi-nastroji](https://user-images.githubusercontent.com/8056045/210371094-3f206b1e-7445-4325-9e42-b5f687845132.png)


### Obohacení TEI

Během tohoto procesu se na základě výstupů v předchozích fázích vytváří kompletní dokument ve formátu [TEI](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html).

Pokud v systému Kramerius+ dokument ve formátu TEI již existuje a chcete jej nahradit novější verzí použijte volbu `Přepsat existující`.


![Enrichment-New-Konfigurace-Obohaceni-TEI](https://user-images.githubusercontent.com/8056045/210371140-72d6da57-62e8-44f4-9a8a-51480f557a94.png)

### Název

V části `Název` můžete pojmenovat vytvářenou dávku obohacení (zejména pro více dokumentů) pro její snazší identifikaci při kontrole zpracování.

![Enrichment-New-Konfigurace-Nazev-Babicka](https://user-images.githubusercontent.com/8056045/210371184-f0dd684f-1bcc-46f7-b1cb-7ec25b18b5e9.png)


## Spuštění obohacení

Kliknutím na tlačítko `Vytvořit` vytvoříte proces určený pro obohacení dokumentů a spustíte jeho provádění.

![Enrichment-New-Uspesna-operace](https://user-images.githubusercontent.com/8056045/210371236-fe938386-7bac-4bd1-b139-db995fbef5d6.png)


# Žádosti obohacení

Ukázka URL: `https://plus.nkp.cz/enrichment`

Výběrem z nabídky `Obohacení` > `Žádosti obohacení` se zobrazí seznam procesů obohacení, které uživatelé s právy kurátora digitální sbírky v systému Kramerius+ zadali. Seznamy probíhajících procesů se zobrazují chronologicky od posledního zadaného. Pomocí filtrování lze vyhledat konkrétní proces podle jeho `názvu` nebo `uživatele`, který požadavek zadal (případně kombinací obou podmínek).


![Enrichment-Seznam](https://user-images.githubusercontent.com/8056045/210371299-fba59157-9327-4c8b-ba43-53e7c0c43bd7.png)


## Detail žádosti o obohacení

Ukázka URL: `https://plus.nkp.cz/enrichment/1d6c7ac5-7c29-4d04-b784-36c77746d571`

Po kliknutí na tlačítko `Detail` se zobrazí stránka s podrobnými informacemi o žádosti o obohacení, která obsahuje mj. seznam dokumentů, které jsou identifikované jejich UUID.

Po kliknutí na identifikátor se zobrazí podrobnosti o úlohách (tj. Inicializace dat, Obohacení NDK, Obohacení externími nástroji, Obohacení TEI), které daný dokument absolvoval nebo bude absolvovat. Ke každé úloze lze zobrazit detailní informace kliknutím na tlačítko `Detail`.

![Enrichment-Detail](https://user-images.githubusercontent.com/8056045/210371443-2abf35bb-72db-4cf6-b485-d6cda3c43e74.png)

### Detail úlohy

Ukázka URL: `https://plus.nkp.cz/jobs/enriching/a319b943-4171-4c63-b167-117370366d5b`

Jednotlivé úlohy jsou rozděleny na dílčí kroky, u nichž je uveden nejen čas spuštění a dokončení, ale také jeho výsledný stav. Ten může nabývat jedné z následujících hodnot:

- `CREATED` – krok byl vytvořen a čeká se na jeho spuštění
- `STARTED` – krok byl spuštěn, aktuálně probíhá a čeká se na jeho dokončení
- `COMPLETED` – krok byl dokončen bez chyb
- `FAILED` – krok skončil chybou
- `STOPPED` – provádění kroku bylo zastaveno

Ze stránky s detaily o úloze je možné proces zastavit nebo restartovat (viz odpovídající tlačítka). Kurátor si může zobrazit daný dokument v prostředí Krameria. Kliknutím na tlačítko `Znovu načíst` se aktualizují informace o zobrazené úloze.

![Enrichment-Uloha-Detail](https://user-images.githubusercontent.com/8056045/210371487-cb44e498-b05e-462d-9567-5f3f60dddcbc.png)

## Úlohy obohacení

Ukázka URL: `https://plus.nkp.cz/jobs/enriching`

Seznam úloh, které se aplikovaly na dokumenty, je vidět rovněž na samostatné stránce (z nabídky `Obohacení` > `Úlohy obohacení`). Zobrazené položky lze filtrovat podle identifikátoru dokumentu, typu úlohy nebo jejího stavu. Kliknutím na tlačítko `Detail` se zobrazí podrobné informace o zvolené úloze (viz výše).

![Jobs-Enriching](https://user-images.githubusercontent.com/8056045/210371783-7d2cb837-4aec-4b82-8763-95803846a9cd.png)


# Publikace

Ukázka URL: `https://plus.nkp.cz/publications`

Na samostatné stránce (nabídka `Publikace`) je k dispozici seznam všech dokumentů v systému Kramerius+, které prošly procesem obohacení.

![Publications-Seznam](https://user-images.githubusercontent.com/8056045/210377427-d56c3380-e9f5-41ff-b31c-16d36b72f86b.png)

Seznam zobrazených položek lze filtrovat pomocí následujících parametrů:

- název publikace
- model (podle Krameria), tj. monografie, část monografie, periodikum, ročník periodika, číslo periodika, interní část a příloha
- čas, před nímž byla úloha obohacení vytvořena
- čas, po němž byla úloha obohacení vytvořena
- zda je, nebo není publikace publikovaná pro badatele, tj. dostupná v aplikaci `DL4DH Feeder`
- čas, po němž byla publikace publikována pro badatele
- čas, před nímž byla publikace publikována pro badatele

![Publications-Seznam-Filtr](https://user-images.githubusercontent.com/8056045/210377461-dc4f209e-5a21-4e33-858f-4b6aba6f406c.png)

## Export

Obohacené dokumenty je možné exportovat do jednoho se zvolených formátů. Nejprve je třeba pomocí zaškrtávacího pole v prvním sloupci tabulky označit položky určené k exportování. Kliknutím na tlačítko `Exportovat vybrané` se označené dokumenty exportují, přičemž se v zobrazeném dialogovém vybírá jednak formát exportu, jednak je podrobnější parametry, tj. které z dostupných údajů se mají do exportovaných dat zahrnout.

_Export (jedné i více publikací) je možné vhodně pojmenovat a následně se k němu vracet._

Vygenerované soubory jsou vždy ve formátu ZIP a ukládají se na vyhrazené úložiště na serveru. Dokument ve formátu TEI obsahuje kompletní text jednoho dokumentu včetně doprovodných metadat. V případě dalších formátů se pro každou stranu generuje samostatný soubor, zároveň se generuje zastřešovací soubor s informacemi o souborech jednotlivých stran. Pokud má dokument hierarchickou strukturu (např. periodika jsou tvořena ročníky a následně jednotlivými čísly), ukládají se dokumenty jednotlivých stran do hierarchicky uspořádaných složek.

### TEXT

Exportuje pro každou stranu prostý text rozpoznaného textu.

![Publications-Export-TEXT](https://user-images.githubusercontent.com/8056045/210378035-232dccfa-86f5-4fd6-863d-406fe10f453d.png)

### ALTO

Exportuje pro každou stranu rozpoznaný text ve formátu ALTO.

![Publications-Export-ALTO](https://user-images.githubusercontent.com/8056045/210378069-2e47c65f-da46-4d3e-bfdb-98d3b7bd1dee.png)

### CSV

Exportuje pro každou stranu text v tabulkovém formátu CSV, popř. TSV (jako oddělovač se volí čárka, nebo tabulátor). Do exportu lze zahrnout jeden z následujících údajů, které budou tvořit sloupce výsledné tabulky:

- Nadpis
- Číslo strany
- NameTag - úroveň stránky
- Číslo tokenu na stránce
- Obsah tokenu
- Číslo tokenu ve větě
- Lemma
- UPosTag
- XPosTag
- Feats
- NameTag - úroveň tokenu

![Publications-Export-CSV](https://user-images.githubusercontent.com/8056045/210378153-05377522-ba03-40bb-9358-52dc2dd2a881.png)

### JSON

Exportuje pro každou stranu text v tabulkovém formátu JSON. Do exportu lze zahrnout jeden z následujících údajů, které budou tvořit hodnoty výsledného záznamu:

- Nadpis
- Číslo strany
- NameTag - úroveň stránky
- Číslo tokenu na stránce
- Obsah tokenu
- Číslo tokenu ve větě
- Lemma
- UPosTag
- XPosTag
- Feats
- NameTag - úroveň tokenu

![Publications-Export-JSON](https://user-images.githubusercontent.com/8056045/210378223-8dd9b67c-08af-40d7-95a8-f2dda3d24dcb.png)

### TEI

Exportuje text publikace včetně metadat o ní v podobě jednoho dokumentu XML ve formátu [TEI](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html).

Při exportu informací z dokumentu ALTO lze do výstupu v TEI zahrnout následující parametry:

- height – výšku rámečku s textem
- width – výšku rámečku s textem
- vpos – vertikální umístění rámečku s textem na stránce
- hpos – horizontální umístění rámečku s textem na stránce
- jiný znak

Při exportu informací z obohacení pomocí UDPipe lze do výstupu v TEI zahrnout následující parametry:

- n – pořadí tokenu ve větě
- lemma – reprezentativní podoba slovního tvaru
- pos – slovní druh
- msd – morfologické kategorie slovního tvaru
- join – informace o mezeře před interpunkcí
- jiný znak – informace o samostatném znaku (nikoli slovu)

Při exportu informací z obohacení pomocí NameTagu lze do výstupu v TEI zahrnout následující entity (podrobnější vysvětlení viz [zde](https://github.com/LIBCAS/DL4DH-TEI-Converter/issues/2#issuecomment-1342751615)):

- a – čísla (součásti adres)
- g – geografické názvy
- i – názvy institucí
- m – názvy médií
- n – čísla se specifickým významem
- o – názvy věcí
- p – jména osob
- t – časové údaje

![Publications-Export-TEI](https://user-images.githubusercontent.com/8056045/210378284-dd7758b1-f88e-4ae3-906b-0b018ed9b4e1.png)

## Publikování

Ukázka URL: `https://plus.nkp.cz/publications/uuid:54fa2540-4157-11e8-84e3-005056827e52`

Obohacené dokumenty je možné publikovat pro badatele, díky čemuž se stanou dostupné v aplikaci `DL4DH Feeder`. V seznamu publikací (nabídka `Publikace`) klikněte na tlačítko `Detail` ve sloupci `Akce`. Zobrazí se stránka s podrobnými informacemi o digitalizovaném a obohaceném dokumentu. Kliknutím na tlačítko `Publikovat` dokument zpřístupníte pro badatele. Od této chvíle bude v `DL4DH Feederu` dokument označen jako obohacený.

![Publication-Publikovat](https://user-images.githubusercontent.com/8056045/210378598-106585a4-00c7-4a2c-9de5-7af29e57f1a3.png)

Chcete-li obohacenou publikaci z `DL4DH Feederu` stáhnout, aby nebyly dostupné pokročilé funkce pro její vyhledávání nebo export, na stránce s detaily o dokumentu klikněte na tlačítko `Zrušit publikování`.

![Publication-Zrusit-publikovani](https://user-images.githubusercontent.com/8056045/210378759-e7165d59-d90c-4ee0-b31a-83f895f731d5.png)

# Export

## Žádosti exportu

Ukázka URL: `https://plus.nkp.cz/exports`

V seznamu na stránce s žádostmi o export je vidět datum vytvoření žádosti, který uživatel žádost vytvořil, do jakého formátu se data exportovala a za byl export ukončen.

Kliknutím na tlačítko `Detail` v posledním sloupci tabulky se dostanete na stránku s podrobnými informacemi.


![Exports](https://user-images.githubusercontent.com/8056045/210378927-f7b774fe-3629-4ff2-a522-c92355ff9f2a.png)

### Detail žádosti o export

Ukázka URL: `https://plus.nkp.cz/exports/5c28146b-fe68-404a-9c6b-c2f8d8ab758a`

Na stránce s detailními údaji jsou vidět podrobnosti o vytvořeném exportu včetně seznamu jednotlivých dokumentů, které se exportovaly. Na počítač uživatele je možné stáhnout exportované soubory jednotlivých dokumentů (tlačítko `Stáhnout`) i všech dokumentů zahrnutých do exportu najednou (tlačítko `Stáhnout hromadný export`).

![Exports-Detail](https://user-images.githubusercontent.com/8056045/210379015-9a3d57b5-7fe3-4780-9398-3f06aa1b92ff.png)

## Úlohy exportování

Ukázka URL: `https://plus.nkp.cz/jobs/exporting`

Na stránce s úlohami exportování je dostupný seznam exportů jednotlivých dokumentů. Zobrazené položky lze filtrovat podle identifikátoru (UUID), typu úlohy (export do formátu ALTO, CSV, JSON, TEI, TEXT) a stavu, jakým úloha skončila (CREATED, COMPLETED, STARTED, STOPPED, FAILED).

![Jobs-Exporting](https://user-images.githubusercontent.com/8056045/210379164-78b244d3-684a-43d0-bf90-a5f14d8aee26.png)

### Detail úlohy exportování

Ukázka URL: `https://plus.nkp.cz/jobs/exporting/0f1438da-3ea8-47b0-9e49-662c020966d6` 

Kliknutím na tlačítko `Detail` se přesunete na stránku s podrobnými informacemi o exportu, kde je možné zjistit podrobné informace o prováděné úloze, jednotlivých krocích i příčinách problémů.

![Jobs-Exporting-Detail](https://user-images.githubusercontent.com/8056045/210379326-d00fa49f-b2ef-40ac-b8e4-4565da8f8711.png)