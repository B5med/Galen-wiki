---
title: "Podřízené společnosti"
version: 5
updated_at: 2026-12-07
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/75563053
---

# Podřízené společnosti

Správce -> Správa organizace -> Agendy -> záložka Podřízené společnosti

![image-20250618-123855.png](<../../../../../pages/FONS GALEN/Správce a nastavení/Správa organizace/Agendy/Podřízené společnosti/assets/image-20250618-123855.png>)
Uživatel v roli správce organizace zadává novou podřízenou společnost po stisku zeleného +. Stisknutím malé modré tužky otevřeme po označení příslušného řádku s existující podřízenou společností stejné okno, které umožňuje editovat zadané údaje.

![image-20261207-061145.png](<../../../../../pages/FONS GALEN/Správce a nastavení/Správa organizace/Agendy/Podřízené společnosti/assets/image-20261207-061145.png>)

Podřízená společnost má své IČO, které se následně generuje do dokladů, např. do faktur při vyúčtování zdravotních výkonů. Podřízená společnost se přiděluje na úrovni IČZ.

![image-20250618-123944.png](<../../../../../pages/FONS GALEN/Správce a nastavení/Správa organizace/Agendy/Podřízené společnosti/assets/image-20250618-123944.png>)

Po uložení údajů podřízené společnosti se v dokumentech obsahujících IČO společnosti objevuje IČO podřízené společnosti. Uživateli je tato funkce často využívána v situaci, kdy lékař koupí praxi jiného lékaře s vlastním číslem IČO. Podřízené společnosti jsou v tomto dokumentu zmiňovány u některých funkcionalit, u kterých hraje nastavení podřízené společnosti nějakou roli.

## Deaktivace podřízené společnosti

Podřízenou společnost, kterou již nepoužíváte, lze označit jako neaktivní. V detailu podřízené společnosti stačí odškrtnout pole **Aktivní** a uložit. Nová podřízená společnost je aktivní automaticky. Neaktivní společnost lze kdykoli znovu aktivovat zaškrtnutím pole **Aktivní**.

Neaktivní podřízená společnost:

- se přestane nabízet ve výběrech – např. při přiřazení podřízené společnosti k zařízení (IČZ), v eShopu, v oprávnění uživatele k vyúčtování, v kurzech, ve smlouvách a fakturách PLS a ve filtrech hromadného vykazování,
- zůstává zobrazena na všech již existujících záznamech, které na ni odkazují – žádná data se nemažou ani nemění.

V seznamu podřízených společností je sloupec **Aktivní**. Neaktivní společnosti jsou zobrazeny šedě a ve výchozím stavu se nezobrazují – pro jejich zobrazení vypněte filtr **Jen aktivní**.

> [!abstract]
> Podřízenou společnost nelze deaktivovat, pokud je přiřazena k některému zařízení (IČZ). Systém v takovém případě zobrazí seznam zařízení, u kterých je nejprve potřeba podřízenou společnost změnit nebo odebrat.

## Smazání podřízené společnosti

Smazat lze pouze podřízenou společnost, na kterou nejsou navázány žádné záznamy (např. zařízení, objednávky a faktury eShopu, kurzy, oprávnění k vyúčtování, smlouvy či faktury PLS). Navázané záznamy jsou součástí historické evidence, a proto se nemažou.

- Je-li podřízená společnost přiřazena k zařízení, systém vypíše tato zařízení a smazání nedovolí.
- Existují-li na ni jiné navázané záznamy, systém nabídne místo smazání tlačítko **Označit jako neaktivní**, kterým ji rovnou deaktivujete.

| Stav podřízené společnosti | Smazat | Deaktivovat |
| --- | --- | --- |
| Bez navázaných záznamů | Ano | Ano |
| Navázané záznamy, ale není přiřazena k žádnému zařízení | Ne | Ano |
| Přiřazena k zařízení (IČZ) | Ne | Ne – nejprve je nutné ji u zařízení změnit nebo odebrat |
