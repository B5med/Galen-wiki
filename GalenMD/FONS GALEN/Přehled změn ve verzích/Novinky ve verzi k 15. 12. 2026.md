---
title: "Novinky ve verzi k 15. 12. 2026"
version: 6
updated_at: 2026-12-14
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/734756865
---

# Novinky ve verzi k 15. 12. 2026

# Novinky a vylepšení

---

## Vyúčtování zdravotním pojišťovnám

### Vyúčtování zdravotním pojišťovnám – změny od 1. 1. 2027

Od 1. 1. 2027 platí nová Metodika pro pořizování a předávání dokladů a Datové rozhraní VZP ve verzi 6.2.49. Galen podle nich upravuje vyúčtování za období od 01/2027. Vyúčtování za rok 2026, včetně opravných dávek, se vytváří stejně jako dosud.

**Společné vykázání druhu pojištění 1 a 4**
V dialogu Vyúčtování je nová volba **Vykazovat DP 1 a 4 v jedné dávce**. Zobrazí se jen pro období od 01/2027 a je vždy předvyplněná jako zaškrtnutá. Péče o pojištěnce s druhem pojištění 4 (pojištění EU a mezinárodní smlouvy) se pak vykáže společně s druhem pojištění 1 na společné faktuře, a to u všech pojišťoven. Odškrtněte ji jen tehdy, když vaše pojišťovna společné vykázání nepřijímá. Volba platí pro všechny pojišťovny vybrané ve vyúčtování.

![image-20261214-111643.png](<../../../pages/FONS GALEN/Přehled změn ve verzích/Novinky ve verzi k 15. 12. 2026/assets/image-20261214-111643.png>)
**Smluvní připojištění (druh pojištění 2)**
Datové rozhraní hodnotu 2 ruší. Péče o tyto pojištěnce (komerční pojišťovny) se od 01/2027 vykazuje jako druh pojištění 1, bez ohledu na volbu výše. V kartě pacienta ani u výkonů se nic nemění.

**Vyúčtování přes přelom roku 2026/2027 není možné**
Vyúčtování nemůže zahrnovat zároveň období do 12/2026 a od 01/2027. Vytvořte je zvlášť za prosinec 2026 a zvlášť za leden 2027.

**Identifikátor eŽádanky**
V okně externí žádanky, RDG žádanky a Poukazu FT je nové pole **Identifikátor eŽádanky**. Vyplňte ho jen u péče vyžádané elektronickou žádankou. Identifikátor se předá pojišťovně ve vyúčtování na dokladu 06. Doklady s identifikátorem Galen automaticky zařadí do samostatné dávky, jak vyžaduje nové datové rozhraní. Pole je nepovinné a lze ho upravit i po vykázání výkonů.

**Verze datového rozhraní**
Dávky za období od 01/2027 se automaticky vytvářejí ve verzi 6.2.49.

### Sjednocení názvosloví faktur

Názvy ve vyúčtování nově odpovídají názvosloví VZP – například **Druh faktury** (Faktura za dávky / Faktura za období), **Řada faktur** nebo **Paušály – MÚ**. V dialogu Vyúčtování se u každé vybrané vyúčtovací skupiny zobrazuje písmeno **D** (faktura za dávky) nebo **O** (faktura za období), takže předem vidíte, jaký druh faktury vznikne. U položek vyúčtovací skupiny a v dialogu Vyúčtování přibyla ikona ⓘ s vysvětlením, kdy kterou volbu použít.

### Samostatná číselná řada faktur pro podřízené společnosti

Podřízená společnost s vlastním IČO může mít nově vlastní číselnou řadu faktur, nezávislou na nadřízené společnosti i na ostatních podřízených společnostech. Stačí v **Správa organizace → Agendy → Číselné řady → Faktura** přidat kritérium **Podřízená společnost**. V dialogu číselných řad ve vyúčtování se pak pro každou podřízenou společnost zobrazí samostatný řádek s číslem, které lze upravit. Pokud kritérium nepřidáte, číslování se nemění a již vystavené faktury se nepřečíslují.

## Kalendář

### Kalendář – Sledování externích objednávek

Nově můžete sledovat objednávky, které do vašeho kalendáře zadal někdo jiný než odpovědné pracoviště, například jiné pracoviště, recepce, call centrum, Portál pacienta nebo API. Sledování zapnete v Nastavení kalendáře volbou *Sledovat externí objednávky*.

Po zapnutí se u tlačítka Objednat zobrazí počet nepřečtených externích objednávek. V seznamu objednávek jsou nepřečtené zvýrazněny tučně a přibyly sloupce Vytvořil a Datum vytvoření, filtry Vytvořil a Jen nepřečtené. Objednávky lze označit jako přečtené, i hromadně.

Podrobný popis najdete v manuálu [[Sledování externích objednávek]].

## RDG

### RDG – metody vyšetření, číselník Přístroje a automatické odeslání nálezu

**Metody vyšetření v žádance**

V RDG žádance lze nově vybrat metodu vyšetření. Podle šablony metody se do žádanky doplní přístroj, kódy Klasifikace ČRK a výkony.

**Kde se metody nastavují:**

- Šablony metod se zakládají v **Nástroje → Šablony → RDG metody** s rozsahem Společnost, Pracoviště nebo Osobní.
- Přístroje se vedou v novém číselníku **Nástroje → Číselníky → Přístroje**.

**Automatické odeslání nálezu**

Dokončený RDG nález se může žadateli odeslat automaticky, například eZprávou. Zapíná se u spolupracujícího lékaře v číselníku Spolupracující lékaři.

**Úpravy obrazovky žádanky:**

- Jednotlivé části žádanky lze skrýt a znovu zobrazit ikonou ▾ / ▸. Volba se zapamatuje pro další otevření.
- Mezi levou a pravou částí žádanky přibyl posuvník, kterým si upravíte šířku obou částí. Nastavení se také zapamatuje.

Podrobný návod: [[RDG – metody vyšetření, přístroje a automatické odeslání nálezu]]

## Fyzioterapie – FT poukaz

### Nové uspořádání okna FT poukazu

Okno FT poukazu má pro lepší přehlednost nové rozložení. Pole jsou logicky seskupena, diagnózy a náhrady jsou zobrazeny pod sebou přes celou šířku okna a stav a účel terapie mají vlastní sekci. Sekci Adresa péče lze sbalit, tabulka výkonů využívá celou šířku okna a text v poli Upřesnění se zalamuje, takže je vždy vidět celý.

### Šablony FT poukazu

V **Nástroje → Šablony → FT poukazy** si nově můžete založit šablonu FT poukazu a při vystavování poukazu ji pak načíst a použít. Šablonu lze vytvořit také přímo při vyplňování poukazu tlačítkem **Uložit šablonu**, kterým můžete uložit novou šablonu nebo aktualizovat již použitou. Šablona může mít rozsah uživatelský, pracoviště, společnost nebo recepce.

## Pokladna – EET 2.0

### Číslo evidenční jednotky se zadává u pokladny

Číslo evidenční jednotky pro EET 2.0 se nově zadává v nastavení pokladny v poli **Č. ev. jednotky**, nikoli u pracoviště. Dosavadní čísla se z pracoviště přenesou na jeho pokladny. Pokud číslo chybí nebo má neobvyklý tvar, Galen vás na to při uložení pokladny upozorní.

# Připravujeme

---

Další verze bude nasazena **4. 1. 2027 od 19:00 do 20:00 hodin**. Její součástí budou další úpravy FT poukazu a info panelu pacienta:

### Změna pracoviště realizace FT poukazu

Před zahájením terapie bude možné poukaz předat na jiné pracoviště, například při změně kapacit nebo na žádost pacienta. Změnu provede žádající lékař nebo recepce, uvede její důvod a změna se zapíše do historie poukazu. Galen přitom upozorní na již objednané termíny a nabídne jejich zrušení.

### Evidence tisku a převzetí originálu FT poukazu

U poukazu bude vidět, zda a kdy byl vytištěn a zda byl převzat jeho originál. Pokud originál převzat nebyl, Galen na to upozorní při změně pracoviště, objednání pacienta i vykázání prvního výkonu.

### Pořadí objednávky v rámci FT poukazu

Při objednání pacienta na FT poukaz se v okně objednávky zobrazí, kolikátá návštěva z poukazu to je (např. 2/5, při opakovaném objednání 2–4/7).

### Výchozí hodnoty FT poukazu podle pracoviště

U pracoviště rehabilitace bude možné nastavit výchozí platnost poukazu, lhůtu pro zahájení terapie a počet návštěv. Po výběru pracoviště na FT poukazu se tyto hodnoty předvyplní a dají se ručně upravit.

### Info panel pacienta – volba zobrazených údajů

V nastavení info panelu bude možné u sekcí Dekurzy a Vyšetření zvolit, které údaje se zobrazí: odpovědný lékař, diagnóza, poznámka a detail. Recepce tak může vidět například poznámky lékaře k návštěvám bez přístupu k diagnózám a zdravotní dokumentaci.
