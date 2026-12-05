---
title: "Novinky ve verzi k 1. 12. 2026"
version: 5
updated_at: 2026-12-04
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/709361665
---

# Novinky ve verzi k 1. 12. 2026

# Novinky a vylepšení

---

### Kalendář – vypnutí notifikací u objednávek na rozšiřující položky PLS

V nastavení kalendáře přibyla volba **„Nenotifikovat objednávky na rozšiřující položky PLS“**. Pokud ji zaškrtnete, nebudou pacientům u objednávek na rozšiřující položky PLS v tomto kalendáři chodit oznámení o vytvoření objednávky ani připomínky termínu. Objednávky na hlavní položky smlouvy se notifikují stejně jako dosud.

### eZprávy – další údaje z přijaté zprávy

U přijatých eZpráv nově uvidíte víc informací z původní zprávy, takže ji nemusíte otevírat:

- **Seznam eZpráv** v modulu **Komunikace → EZPR** a na **Dashboardu** má nové sloupce **Název zprávy**, **Datum vyšetření**, **Autor** a **Všechny diagnózy**.
- **Detail zprávy** a **dekurz** nově zobrazují blok s datem vyšetření, autorem zprávy a diagnózami.
- **Diagnózy** se nově přebírají ze všech přijatých eZpráv.
- **Odesílatel** se nově zobrazuje přesněji. Přednostně se zobrazí pracoviště, které zprávu odeslalo, a když chybí, zdravotnické zařízení nebo lékař.

Údaje se doplňují jen u zpráv přijatých po aktualizaci, starší zprávy zůstanou beze změny. Pokud odesílatel některý údaj nevyplnil, pole zůstane prázdné.

### Dashboard – zvýraznění místa podepsaného záznamu v nepodepsaných dokumentech dle pacientů

Ve widgetu **Nepodepsané dokumenty EZD** na záložce **dle pacientů** se po návratu z dokumentu zobrazí barevný proužek na místě, kde byla skupina pacienta a dne, pokud už v seznamu není (například po podpisu). Hned tak vidíte, kde jste v seznamu skončili. Proužek vypadá stejně jako na záložce „Nepodepsané dokumenty“.

### eNeschopenka a dávky ČSSZ

#### Dlouhodobé ošetřovné: lékař a datum příští kontroly

U dlouhodobého ošetřovného typu Inkurabilní stav a Navazující dlouhodobá péče můžete nově uvést, kdy a u koho proběhne příští kontrola pacienta. Údaje uvidí pacient na ePortálu ČSSZ.

- V části **Lékař příští kontroly** je ve výchozím stavu zaškrtnuto **Kontrola proběhne na aktuálním pracovišti** a předvyplní se údaje vašeho pracoviště.
- Pokud kontrola proběhne jinde, zrušte zaškrtnutí a přes šipku vyberte pracoviště ze spolupracujících lékařů, z centrálního registru nebo z pracovišť Galenu.
- Datum příští kontroly je nepovinné. Lékař příští kontroly se ČSSZ odešle jen spolu s datem kontroly.

#### Hospitalizace evidované ČSSZ

U ošetřovného a dlouhodobého ošetřovného se zobrazuje seznam hospitalizací pacienta, které eviduje ČSSZ. Seznam je jen pro čtení a aktualizuje se tlačítkem **Aktualizovat dle ČSSZ**. Vidíte ho i v okně **Aktualizace údajů**.

#### Datum storna

Pokud ČSSZ ošetřovné nebo dlouhodobé ošetřovné stornovala, zobrazí se v detailu dávky informace „Stornováno dne …“. Stornované dávky najdete v přehledu po zaškrtnutí filtru **Stornované**.

#### Aktualizace dlouhodobého ošetřovného dle ČSSZ

Při aktualizaci dlouhodobého ošetřovného podle ČSSZ se nově převezme také datum vzniku potřeby péče a diagnóza. Pokud ČSSZ diagnózu nevrátí, zůstane v Galenu původní.

#### Upozornění na neodeslanou notifikaci pacientovi

Pokud ČSSZ nemůže pacientovi odeslat oznámení (SMS nebo e-mail), například kvůli nepodporovanému telefonnímu číslu, Galen vás po odeslání upozorní a vyzve k vytištění dokladu pro pacienta. Upozornění zůstane u podání v části **Komunikace s ČSSZ**.

#### Nový správce pojištění: Úřad práce ČR (od 1. 1. 2027)

Od 1. 1. 2027 přibude v eNeschopence nový správce pojištění **Úřad práce ČR** pro klienty úřadu práce.

- Po výběru tohoto správce se předvyplní údaje zaměstnavatele: **Kontaktní pracoviště Úřadu práce ČR** a profese **klient Úřadu práce ČR**. Doplňte obec kontaktního pracoviště, je povinná.
- U neschopenky se správcem Úřad práce ČR nelze podávat žádosti ošetřujícího lékaře (o vystavení DPN zpětně, o individuální vycházky, o změnu pobytu v cizině ani o uznání DPN po ukončení orgánem nemocenského pojištění).

#### Změna správce pojištění

Když u nové neschopenky změníte správce pojištění, vymažou se údaje zaměstnavatele předvyplněné pro původního správce. Údaje, které jste ručně upravili, zůstanou zachované.

# Opravy

---

### Nepodepsané dokumenty EZD – lékařské zprávy bez vyplněného „Datum od“

Lékařské zprávy, které neměly vyplněné **Datum od**, se nezobrazovaly mezi nepodepsanými dokumenty EZD (widget **Nepodepsané dokumenty EZD** na Dashboardu, seznam nepodepsaných dokumentů ani upozornění po přihlášení). Týkalo se to uživatelů, kteří mají v nastavení EZD vyplněno **Dokumenty vztahující se k datu od**.

- U lékařských zpráv se nově rozhoduje podle data vytvoření zprávy. Mezi nepodepsanými se tak zobrazí všechny zprávy vytvořené po spuštění EZD a po datu z vašeho nastavení, i když nemají vyplněné Datum od.
- Migrované a skartované lékařské zprávy se mezi nepodepsanými dokumenty nezobrazují.
