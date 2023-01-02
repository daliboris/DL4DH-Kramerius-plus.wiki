Webová aplikace v testovacím provozu je k dispozici na adrese http://plus.nkp.cz.

# Přihlášení

Uživatel s přidělenými právy kurátora se přihlásí kliknutím na tlačítko `Přihlásit se pomocí Keycloaku`.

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

# Obohacení

Během obohacovacího procesu se data a metadata dokumentů, které jsou dostupné v propojené instanci Krameria, rozšíří o další údaje, zejména o lemmatizaci a morfologickou analýzu textu, identifikaci pojmenovaných entit a údaje z balíčků NDK (pokud jsou k dispozici) a převede dokument do formátu TEI.

Ke spouštění nového procesu obohacení vyberte z nabídky `Obohacení` > `Nové obohacení`.

## Publikace

V části `Publikace` zadejte identifikátory obohacovaných dokumentů (např. `uuid:601834f0-62fd-11dd-ad5c-000d606f5dc6` pro knihu CAMPE, Joachim, Antonín MOJŽÍŠ a Daniel DEFOE. _Robinson._ V Praze: Nákladem Aloisa Hynka, knihkupce, 1884. Dostupné také z: https://www.digitalniknihovna.cz/nkp/uuid/uuid:601834f0-62fd-11dd-ad5c-000d606f5dc6). Identifikátory můžete přidávat zapsáním PID nebo odebírat pomocí ikony koše.

## Konfigurace
V části `Konfigurace` můžete ovlivnit, jaké procesy a s jakými parametry ve fázi obohacování proběhnou:

- Inicializace dat
- Obohacení NDK
- Obohacení externími nástroji
- Obohacení TEI

### Inicializace dat

Při inicializaci dat dochází k ověření, že dokument existuje v propojené instanci Krameria, a k nahrání nezbytných metadat do systému Kramerius+. Pokud již dokument v systému Kramerius+ existuje a chcete přepsat jeho metadata novějšími (aktualizovanými v systému Kramerius), použijte volbu `Přepsat existující`.

### Obohacení NDK

Při obohacení NDK dochází k tomu, že se součástí metadat k publikaci a k jednotlivým stranám stávají vybraná metadata z balíčků NDK. Tento proces proběhne pouze tehdy, pokud je balíček NDK dané publikace umístěn na souborovém úložišti serveru.

### Obohacení externími nástroji

Externí nástroje `UDPipe 2` a `NameTag 2` slouží k tomu, aby se samotný text dokumentu obohatil o podstatné lingvistické údaje, a to lemmatizaci a morfologickou analýzu (UDPipe 2) a identifikaci pojmenovaných entit (NameTag 2), tj. např. jmen osob, institucí, geopolitických celků, časových údajů ap.

Uvedené nástroje vycházejí z textu dokumentu, který je součástí formátu ALTO, proto je možné nastavit pravidla, co se má s úlohou stát, pokud formát ALTO není dostupný. Tento formát nemusí být dostupný pro jednotlivé strany (pokud neobsahují žádný text), nebo pro celou publikaci (dokumenty ze starších fází digitalizace, kdy proběhlo OCR, na jehož výstupu byl pouze prostý text).

- `Přeskočit`: chybí-li formát ALTO, strana se nebude externími nástroji obohacovat
- `Chyba při prvním chybějícím`: chybí-li formát ALTO u jedné ze stran, externími nástroji se nebude obohacovat celá publikace
- `Chyba, když chybí u všech`: chybí-li formát ALTO u všech stran, externími nástroji se nebude obohacovat celá publikace

Pokud v systému Kramerius+ dokument obohacený externími nástroji již existuje a chcete jej nahradit novější verzí (např. díky lepšímu OCR v systému Kramerius nebo novější verzemi nástrojů UDPipe a NameTag), použijte volbu `Přepsat existující`.

### Obohacení TEI

Během tohoto procesu se na základě výstupů v předchozích fázích vytváří kompletní dokument ve formátu [TEI](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html).

Pokud v systému Kramerius+ dokument ve formátu TEI již existuje a chcete jej nahradit novější verzí použijte volbu `Přepsat existující`.

### Název

V části `Název` můžete pojmenovat vytvářenou dávku obohacení (zejména pro více dokumentů) pro její snazší identifikaci při kontrole zpracování.

## Spuštění obohacení

Kliknutím na tlačítko `Vytvořit` vytvoříte proces určený pro obohacení dokumentů a spustíte jeho provádění.

# Obohacené publikace

# Publikování

# Export
