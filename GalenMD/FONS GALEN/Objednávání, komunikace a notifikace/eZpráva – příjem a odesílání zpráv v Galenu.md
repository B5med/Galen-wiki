---
title: "eZpráva – příjem a odesílání zpráv v Galenu"
version: 2
updated_at: 2026-11-30
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/420151298
---

# eZpráva – příjem a odesílání zpráv v Galenu

Zprávy v Galenu je možno přijímat a odesílat pomocí programu [eZpráva](https://ezprava.net).

| **Příjem zpráv** | Zprávy přicházejí na server Galenu a jsou automaticky zpracovány do dekurzu pacienta | > [!abstract] > zdarma |
| --- | --- | --- |
| **Odesílání zpráv** | Odesílání lékařských zpráv, dekurzu a výsledků přes eZprávy | > [!abstract] > placená funkcionalita |

## **Příjem eZpráv**

![Snímka obrazovky 2026-05-25 100436.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/eZpráva – příjem a odesílání zpráv v Galenu/assets/Snímka obrazovky 2026-05-25 100436.png>)
Příjem zpráv funguje automaticky po  nastavení na straně klienta eZprávy.

1. Otevřete klientskou aplikaci eZprávy
2. **Účet** → **Nastavení** → **Obecné**
3. Zaškrtněte možnost doručování zpráv do Galenu
4. Uložte nastavení

Po příchodu zprávy se Galen automaticky pokusí spárovat zprávu s pacientem podle jména a čísla pojištěnce. Pokud pacient v databázi Galenu je zpráva se zobrazí přímo v dekurzu pacienta. Pokud pacient není rozpoznán, všechny zprávu naleznete v modulu **Komunikace** a je nutné ručně spárovat pomocí tlačítka **Spárovat**. Poté se zpráva automaticky přenese do dekurzu daného pacienta.

V dekurzu pacienta se u přijaté zprávy zobrazuje datum vyšetření, autor zprávy a diagnózy. Seznam všech přijatých zpráv s těmito údaji najdete v modulu **Komunikace → EZPR**.

Přes eZprávy mohou přicházet laboratorní výsledky, externí zprávy (textové), přílohy (víc v [[Modul komunikace|modulu komunikace]]).

## **Odesílání eZpráv**

Odesílání zpráv je placená funkcionalita. Je nutné zakoupit funkcionalitu přes FONS Galen a být registrován jako zákazník eZprávy. Je možné odesílat správy z dekurzu a lékařské správy. Nelze odeslat zprávu libovolnému příjemci – příjemce musí být registrován v systému eZprávy (seznam adresátů se v Galenu aktualizuje každou noc).

Lze odesílat:

- [[Odesílání zpráv z dekurzu|Dekurz]]
- [[Odesílání lékařských zpráv|Lékařskou zprávu]]

> [!warning]
> Doručení zprávy není v Galenu automaticky potvrzováno. Pokud potřebujete ověřit, zda byla zpráva doručena příjemci, ověření provedete přímo v klientské aplikaci eZprávy.
