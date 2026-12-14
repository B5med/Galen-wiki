---
title: "RDG – metody vyšetření, přístroje a automatické odeslání nálezu"
version: 1
updated_at: 2026-12-14
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/734101505
---

# RDG – metody vyšetření, přístroje a automatické odeslání nálezu

RDG modul FONS Galen umí vybrat v RDG žádance **metodu vyšetření**, podle které se doplní přístroj, Klasifikace ČRK a výkony, a **automaticky odeslat RDG nález** žadateli eZprávou nebo do dočasného úložiště (DÚ).

| Funkce | Kde ji najdete | Kdo ji nastavuje |
| --- | --- | --- |
| Číselník Přístroje | Nástroje → Číselníky → Přístroje | pracoviště (své přístroje), Správce (společné přístroje) |
| Šablony RDG metod | Nástroje → Šablony → RDG metody | uživatel (osobní), pracoviště, Správce (šablony společnosti) |
| Metody vyšetření v žádance | RDG žádanka → sekce Vyšetření | lékař / radiologický asistent |
| Automatické odeslání nálezu | Číselníky → Spolupracující lékaři | pracoviště |

**Předpoklady:**

- Záložky Přístroje a RDG metody se zobrazí jen pracovišti, které má zapnutou Radiodiagnostiku. Ve Správci se řídí nastavením společnosti.
- Automatické odeslání eZprávou vyžaduje zapnuté eZprávy společnosti, odeslání do DÚ zapnuté dočasné úložiště a vyplněné IČO spolupracujícího lékaře.

**Doporučený postup při zavádění:** 1. založit přístroje → 2. založit šablony RDG metod → 3. nastavit automatické odesílání u spolupracujících lékařů → 4. používat metody v žádankách.

## 1. Číselník Přístroje

V číselníku Přístroje se vedou přístroje (kód a název), které se pak vybírají v šablonách RDG metod a v RDG žádance. Najdete ho v **Nástroje → Číselníky → Přístroje** (za záložkou Sledování defektů).

**Druhy přístrojů:**

- **Přístroj pracoviště** – patří jednomu pracovišti. Pracoviště ho zakládá, upravuje a maže samo.
- **Společný přístroj** – je k dispozici všem pracovištím společnosti. Zakládá, upravuje a maže ho **jen Správce** (Správce → modul Nástroje).

### Přidání přístroje

1. Otevřete Nástroje → Číselníky → Přístroje.
2. Klikněte na **+**. Přibude nový řádek.
3. Vyplňte **Kód** (povinný, nejvýš 20 znaků) a **Název** (povinný, nejvýš 255 znaků).
4. Na pracovišti se přístroj uloží k aktuálnímu pracovišti. Ve Správci vyberte ve sloupci **Pracoviště** pracoviště; když ho necháte prázdné, vznikne společný přístroj pro všechna pracoviště.

Kód musí být jedinečný: stejný kód nesmí mít jiný přístroj na stejném pracovišti ani žádný společný přístroj. Jinak se zobrazí hláška *„Kód přístroje {kód} už v číselníku existuje.“*

![image-20261214-071408.png](<../../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/RDG žádanky/RDG – metody vyšetření, přístroje a automatické odeslání nálezu/assets/image-20261214-071408.png>)

### Co vidí pracoviště a co Správce

|  | Pracoviště | Správce |
| --- | --- | --- |
| Které přístroje vidí | své a společné | všechny přístroje společnosti |
| Sloupec Pracoviště | skrytý | zobrazený, lze měnit |
| Společné přístroje | jen ke čtení (šedé) | lze měnit i mazat |
| Přesun přístroje na jiné pracoviště nebo na společný | ne | ano (smazáním pracoviště) |

Společný přístroj má na pracovišti šedé buňky. Po najetí myší se zobrazí: *„Společný přístroj pro všechna pracoviště. Upravit nebo smazat jej lze jen v modulu Správce.“* Při pokusu o změnu nebo smazání se zobrazí *„Společný přístroj (bez pracoviště) lze upravit nebo smazat jen v modulu Správce.“*

### Smazání přístroje

Vyberte řádek a klikněte na **−**.

- **Přístroj není v žádné šabloně RDG metody** – systém se zeptá „Opravdu smazat vybraný záznam?“, Ano přístroj smaže.
- **Přístroj je v šabloně RDG metody** (jakéhokoli rozsahu) – smazat ho nelze. Zobrazí se: *„Přístroj {kód} – {název} je použit v šablonách RDG metod: {kódy}, a proto jej nelze smazat. Nejprve smažte tyto metody v Nástroje → Šablony → RDG metody, poté lze přístroj smazat.“* Vypíše se nejvýš 5 kódů metod a „a další (n)“. Místo smazání metody stačí v šabloně vybrat jiný přístroj.
- **Přístroj je jen v uložených žádankách** – smazání to nebrání. Žádanka si přístroj pamatuje a u kódu přístroje zobrazí „(smazán z číselníku)“.

Pracoviště nevidí šablony jiných pracovišť ani osobní šablony kolegů, proto hláška může jmenovat metodu, kterou nenajde. Ve Správci jsou vidět všechny.

## 2. Šablony RDG metod

Šablona RDG metody říká, jaký přístroj, jaké kódy Klasifikace ČRK a jaké výkony se do žádanky doplní, když uživatel vybere metodu. Najdete je v **Nástroje → Šablony → RDG metody** (za záložkou Kategorie upozornění).

Vlevo je seznam šablon (Kód, Název, Pracoviště, Uživatel), vpravo detail vybrané šablony.

### Rozsah šablony

| Rozsah | Pro koho platí | Kdo ji zakládá a mění | Jaký přístroj lze vybrat |
| --- | --- | --- | --- |
| Společnost | všechna pracoviště a všichni uživatelé | jen Správce (Správce → modul Nástroje) | jen společné přístroje |
| Pracoviště | uživatelé vybraného pracoviště | pracoviště (své šablony), Správce | přístroje pracoviště šablony a společné |
| Osobní | jen vybraný uživatel | uživatel (své šablony), Správce | přístroje aktuálního pracoviště a společné; ve Správci libovolný |

Na pracovišti seznam ukazuje šablony společnosti, šablony aktuálního pracoviště a vlastní osobní šablony. Šablony společnosti jsou tu jen ke čtení (i pro uživatele s rolí Správce) a u nich se zobrazí *„Šablona s rozsahem Společnost – jen ke čtení. Upravit ji lze jen v modulu Správce.“* Ve Správci jsou vidět všechny šablony a filtry Pracoviště a Uživatel.

### Založení šablony

1. Klikněte na **+** nad seznamem.
2. Zvolte **Rozsah** a podle něj **Pracoviště** nebo **Uživatele** (předvyplní se aktuální). U rozsahu Společnost se zobrazí „Šablona platí pro všechna pracoviště a všechny uživatele společnosti.“
3. Vyplňte **Kód** a **Název** metody. Kód musí být jedinečný v rámci rozsahu; stejný kód může mít například šablona pracoviště i osobní šablona.
4. Vyberte **Kód přístroje** z číselníku Přístroje (psaním kódu nebo tlačítkem ⌄). **Přístroj** (název) se doplní sám.
5. V sekci **Klasifikace ČRK** přidejte tlačítkem + kódy ČRK.
6. V sekci **Výkony** přidejte výkony a u každého **Poč.** (1 až 99, výchozí 1), případně **Hlav.Dg.** a **Řádk.Dg.**

Kód ČRK, výkon a diagnózy se vybírají z číselníků platných k dnešnímu dni; název se doplní sám. Každý kód ČRK a každý výkon smí být v šabloně jen jednou.

![image-20261214-071742.png](<../../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/RDG žádanky/RDG – metody vyšetření, přístroje a automatické odeslání nálezu/assets/image-20261214-071742.png>)

### Uložení

Šablona se ukládá celá najednou: při výběru jiné šablony, při založení nové, při Aplikovat / Zrušit filtru a při odchodu ze Šablon. Šablonu s chybou nejde opustit; při odchodu ze Šablon se zobrazí „Metoda obsahuje chyby a nebude uložena. Opravdu odejít?“

Uložení neblokují, ale upozorní:

- „Vyplňte prosím Kód přístroje – metoda bez přístroje se v žádance nenabízí.“
- „Metoda nemá přiřazené výkony.“

Pokud přístroj po změně rozsahu nebo pracoviště šabloně nepasuje, uložení zobrazí „Vybraný přístroj nelze u šablony s tímto rozsahem použít. Vyberte jiný přístroj.“

### Smazání šablony

Vyberte šablonu a klikněte na **−**. Po potvrzení „Opravdu smazat vybraný záznam? Smažou se i navázané výkony.“ se šablona smaže i s kódy ČRK a výkony. Uložené žádanky se nemění, metodu si pamatují. Šablonu společnosti smaže jen Správce.

## 3. Metody vyšetření v RDG žádance

V RDG žádance vyberete metodu vyšetření a systém podle její šablony doplní přístroj, kódy Klasifikace ČRK a výkony. Sekce **Metody vyšetření** je v části Vyšetření, pod Poznámkou a nad Expozičními hodnotami.

Tabulka má sloupce **Kód metody**, **Název metody**, **Počet**, **Kód přístroje** a **Přístroj**. Název metody a Přístroj se doplňují samy.

### Přidání metody

1. Klikněte na **+** v liště tabulky. Přibude prázdný řádek.
2. Do buňky **Kód metody** začněte psát kód. Našeptávač nabídne až 20 metod podle začátku kódu; vyberte šipkami a Enterem nebo myší. Druhá možnost: tlačítko **⌄** otevře okno **Výběr metody**.
3. Metoda se přidá až po potvrzení celého kódu. Našeptávač kód sám nedoplňuje: Enter po pouhém začátku kódu zobrazí *„Metoda s kódem „{kód}“ nebyla nalezena. Vyberte metodu tlačítkem ⌄.“* a nic nepřidá.

![image-20261214-072029.png](<../../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/RDG žádanky/RDG – metody vyšetření, přístroje a automatické odeslání nálezu/assets/image-20261214-072029.png>)
**Okno Výběr metody** ukazuje Kód, Název, Kód přístroje, Přístroj, Všechny výkony a kódy ČRK metody (oddělené čárkou). Filtr hledá v Názvu a Přístroji. Metodu vyberete dvojklikem nebo OK.

![image-20261214-072314.png](<../../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/RDG žádanky/RDG – metody vyšetření, přístroje a automatické odeslání nálezu/assets/image-20261214-072314.png>)
**Které metody se nabízejí:** šablony společnosti, šablony pracoviště žádanky a osobní šablony přihlášeného uživatele, které mají přístroj (společný nebo pracoviště žádanky). Když pracoviště žádnou takovou šablonu nemá, zobrazí se „Pro toto pracoviště nejsou k dispozici žádné metody. Šablony metod se zakládají v Konfiguraci, Šablony, RDG metody.“ Mají-li dvě šablony stejný kód (různý rozsah), otevře se okno Výběr metody jen s nimi.

### Co se po výběru metody stane

1. Žádanka se uloží a do tabulky se vloží metoda s přístrojem ze šablony.
2. Na záložku **Klasifikace ČRK** se doplní kódy ČRK šablony. Kód, který v žádance už je, se nezdvojí.
3. Doplní se výkony s dnešním datem: počet = Poč. ze šablony × Počet řádku, diagnózy ze šablony, jinak diagnóza ze žádanky. Když stejný výkon (stejný kód, datum a diagnózy) na žádance už je, jen se mu zvýší počet.
4. Je-li žádanka ve stavu Nová a doplnil se aspoň jeden výkon, žádanka se převezme (stav Přijatá) a při napojení na PACS se zařadí k odeslání.
5. Zobrazí se záložka Klasifikace ČRK s informací, co se doplnilo. Když některý výkon doplnit nešlo, zobrazí se záložka Výkony s upozorněním. Skrytá sekce Klasifikace se na této žádance sama otevře.

Výkon se nedoplní, když není na pracovišti nasmlouván, neprojde některým pravidlem vykazování nebo by jeho počet přesáhl 99. Ostatní výkony a kódy ČRK se doplní.

### Změny a mazání

| Akce | Jak | Co se stane |
| --- | --- | --- |
| Změna Počtu | přepsáním buňky Počet (1 až 99) | přepočítají se výkony z této metody; ručně upravené a vyúčtované výkony se nemění |
| Změna metody | přepsáním kódu nebo tlačítkem ⌄ v řádku | bez dotazu; výkony a ČRK původní metody zůstanou a doplní se nové |
| Změna přístroje | výběrem jiného Kódu přístroje | název přístroje se doplní, výkony se nemění |
| Smazání metody | vybrat řádek a kliknout na **−** | bez dotazu se smaže jen řádek; výkony a ČRK zůstanou |

Metodu maže jen tlačítko −. Pozor: při změně metody, která má stejné výkony jako původní, se jejich počet sečte a je potřeba ho opravit ručně na záložce Výkony.

### Skrývání sekcí žádanky

Sekce Identifikace žadatele, Požadované vyšetření, Klasifikace, Vyšetření, Nález a Metody vyšetření jde skrýt a znovu zobrazit ikonou **▾ / ▸** u nadpisu. Hlavička žádanky se neskrývá.

- Stav každé sekce si systém pamatuje pro uživatele a použije ho při dalším otevření žádanky.
- S Metodami vyšetření se skrývají i Expoziční hodnoty. Skrytá sekce ukazuje počet metod, například „Metody vyšetření (2)“.
- Mezi levou a pravou částí žádanky je posuvník; nastavený poměr šířek se zapamatuje.

## 4. Automatické odeslání RDG nálezu žadateli

Dokončený RDG nález se může žadateli odeslat sám, eZprávou nebo do dočasného úložiště (DÚ). Nastavuje se u žadatele v číselníku spolupracujících lékařů.

### Nastavení u spolupracujícího lékaře

1. Otevřete **Nástroje → Číselníky → Spolupracující lékaři** a kartu lékaře.
2. Ve skupině **Automatické odesílání RDG nálezu** (pod Pracoviště radiodiagnostiky) zaškrtněte **eZprávou**, **do dočasného úložiště (DÚ)** nebo obojí. Vysvětlení je v tooltipu ikony „i“ u nadpisu.
3. Kartu uložte.

- Volba je vidět, jen když má společnost eZprávy nebo DÚ zapnuté. Bez obou se skupina nezobrazí.
- **DÚ jde zaškrtnout jen s vyplněným IČO.** Bez IČO se zobrazí okno „Pro automatické odesílání do dočasného úložiště (DÚ) je potřeba vyplnit IČO.“ a volba zůstane nezaškrtnutá. Smazání IČO zaškrtnutí DÚ zruší.
- Seznam lékařů má sloupce eZpráva a DÚ.
- **Odesílají se jen nálezy s datem nálezu ode dne zaškrtnutí kanálu.** Starší žádanky se automaticky neodešlou. Když volbu odškrtnete, uložíte a znovu zaškrtnete, počítá se nový den.

![image-20261214-072653.png](<../../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/RDG žádanky/RDG – metody vyšetření, přístroje a automatické odeslání nálezu/assets/image-20261214-072653.png>)

### Kdy se nález odešle

Nález se odešle, když jsou splněné všechny podmínky:

- žádanka je ve stavu **Popsaná**, má text nálezu, datum nálezu a zaškrtnuté **Nález dokončen**,
- IČP žadatele je mezi aktivními spolupracujícími lékaři pracoviště, které žádanku provádí, a lékař má kanál zaškrtnutý,
- datum nálezu je stejné nebo pozdější než den zaškrtnutí kanálu.

Odeslání proběhne po **uložení** detailu žádanky (Uložit, OK, odchod z detailu) nebo po **elektronickém podpisu** v detailu či v seznamu žádanek. Odesílá jen pracoviště, které žádanku provádí.

- **Každým kanálem jednou.** Opravený nález se automaticky znovu neodešle; opravu pošlete ručně tlačítkem **Odeslat**.
- **Na podpis se nečeká.** Do DÚ odejde podepsaný dokument s nálezem, pokud už existuje, jinak PDF z tisku nálezu. Chcete-li do DÚ poslat podepsanou verzi, podepište nález tlačítkem EZD dřív, než ho uložíte.
- eZpráva má předmět „Žádanka RDG ze dne …“ a v těle text nálezu, stejně jako při ručním odeslání.
- Uložení tlačítkem stavu odeslání nespustí; nález odejde při dalším uložení nebo odchodu z detailu.

### Co uživatel uvidí

Po uložení se zobrazí jedna hláška:

| Situace | Hláška |
| --- | --- |
| Odesláno | Žádanka uložena (stav Popsaná). RDG nález byl automaticky odeslán žadateli: eZprávou, do DÚ. |
| Už odesláno dříve | … Nález už byl automaticky odeslán – znovu se automaticky neodesílá … |
| Žadatel nemá nic zaškrtnuté | … Nález nebyl automaticky odeslán – žadatel nemá nastaveno automatické odesílání. Odešlete nález ručně nebo jej vytiskněte. |
| Žadatel není mezi spolupracujícími lékaři | … žadatel s IČP {icp} není mezi spolupracujícími lékaři pracoviště. |
| Chyba odeslání | Nález nebyl automaticky odeslán {kanálem}: {důvod}. Odeslání se zopakuje při dalším uložení žádanky. |

Hláška se nezobrazí, když pracoviště automatické odesílání nepoužívá (žádný lékař nemá kanál zaškrtnutý) nebo když jde o starou žádanku s datem nálezu před dnem zaškrtnutí. Po podpisu se hláška „už odesláno“ nezobrazuje.

## 5. Časté dotazy

**Metoda se v žádance nenabízí.** Zkontrolujte, že šablona má přístroj a že je to přístroj společný nebo přístroj pracoviště žádanky. Osobní šablona se nabízí jen svému autorovi, šablona pracoviště jen na daném pracovišti.

**Výkon se po výběru metody nedoplnil.** Výkon není na pracovišti nasmlouvaný, neprošel pravidlem vykazování nebo by jeho počet přesáhl 99. Důvod je v upozornění na záložce Výkony.

**Po smazání metody zůstaly výkony.** Tak to má být. Smazání i změna metody výkony a Klasifikaci ČRK nemažou; nepotřebné výkony smažte na záložce Výkony.

**Nejde smazat přístroj.** Přístroj je použitý v šablonách RDG metod. Nejdřív smažte tyto metody v Nástroje → Šablony → RDG metody.

**Nejde upravit společný přístroj nebo šablonu s rozsahem Společnost.** Společné záznamy se spravují jen v modulu Správce.

**Nález se žadateli neodeslal.** Zkontrolujte, že žadatel je mezi aktivními spolupracujícími lékaři pracoviště a má kanál zaškrtnutý, že nález je dokončený a že datum nálezu není starší než den zaškrtnutí kanálu. Pro DÚ musí mít lékař vyplněné IČO.

**Po opravě nálezu má žadatel starou verzi.** Automaticky se každým kanálem odesílá jen jednou. Opravu pošlete ručně tlačítkem Odeslat.
