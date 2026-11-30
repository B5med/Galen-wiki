---
title: "Modul komunikace"
version: 5
updated_at: 2026-11-30
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/48365658
---

# Modul komunikace

![image-20250618-110454.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110454.png>)

V modulu Komunikace najde zdravotní personál mj. informace o laboratorních výsledcích. V tomto modulu lze také provést finanční uzávěrku za minulá období nebo logy zaslaných e-mailů či sms pacientům, logy eReceptů, eNeschopenek a další.

## **Laboratorní výsledky**

![image-20250618-110529.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110529.png>)
…slouží k zobrazení a případnému párování přijatých laboratorních výsledků (např. pokud nedošlo k automatickému párování z důvodu chyby v RČ). Program využívá služeb serveru k automatickému načítání laboratorních výsledků. Lékař tak nemusí využívat různé pomocné programy jako je např. MISE apod., laboratorní výsledky se mu automaticky objeví v jeho počítači.

![image-20250618-110556.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110556.png>)
Všechny načtené laboratorní výsledky se objeví právě zde. Podle rodného čísla se automaticky párují k pacientovi. Laboratorní výsledek je zobrazen v dekurzu pacienta jakožto samostatný záznam s datem zpracování výsledku s možností prokliku na detail naměřených hodnot.

![image-20250618-110617.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110617.png>)
V případě nenapárování, např. z důvodu překlepu laborantky v RČ, je možné výsledek napárovat ručně. Lékař vybere záznam, u kterého není rodné číslo a klikne na tlačítko Spárovat. Vybere pacienta ze zobrazeného seznamu (kartotéky) a výsledek tak napáruje ručně. Vpravo jsou zobrazené laboratorní výsledky v dlaždicovém zobrazení. Pokud dá lékař Tisk, tisknou se v klasickém řádkovém zobrazení. Výsledky je možné také tisknout rovnou v dekurzu pacienta.

![image-20250618-110712.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110712.png>)
Laboratorní výsledek slouží zároveň jako hypertextový odkaz pro zobrazí detailních informacích. Zobrazené laboratorní výsledky je možné vytisknout kliknutím na tlačítko Tisk.

## **Uzávěrka**

Modul **Uzávěrka** slouží k oznámení účetní firmě (pokud lékař tuto službu využívá), že jsou všechna data na vyúčtování pojišťovnám připravená a je možné provést vyúčtování.

![image-20250618-110828.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110828.png>)

## **Log**

**Log** umožňuje zpětné dohledání elektronické komunikace lékaře. V záložkách Notifikace, eRecepty, eNeschopenky, Elektronické žádanky a Očkování lze vyfiltrovat potřebná data dle zadaných údajů, kterými jsou Číslo pojištěnce, Datum od a Datum Do, Stav hledaných komunikací a v záložce Notifikace lze ještě hledat dle názvu a Typu komunikace.

![image-20250618-110852.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110852.png>)

## **EZPR**

Pod ikonou EZPR jsou uvedeny všechny přijaté externí zprávy (eZprávy), např. propouštěcí zprávy, a pracuje se s nimi stejným způsobem jako se strukturovanými laboratorními výsledky.

![image-20250618-110922.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110922.png>)
Po vybrání konkrétní zprávy se její obsah zobrazí v pravé části obrazovky.

![image-20250618-110957.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-110957.png>)

### **Údaje z přijaté eZprávy**

V seznamu zpráv jsou k dispozici sloupce **Název zprávy**, **Datum vyšetření**, **Autor** a **Všechny diagnózy**. V detailu zprávy se zobrazuje blok s datem vyšetření, autorem a diagnózami. Jako odesílatel se přednostně zobrazí pracoviště, které zprávu odeslalo, a když chybí, zdravotnické zařízení nebo lékař. Pokud odesílatel některý údaj nevyplnil, pole zůstane prázdné. Údaje se plní u zpráv přijatých od verze k 1. 12. 2026.

Přílohy externí zprávy lze v roli Správce pouze zobrazit.

![image-20250618-111012.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-111012.png>)

![image-20250618-111027.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-111027.png>)

Pokud máme nezpracovanou externí zprávu, zobrazí se Oznámení GALEN s textem “*Počet nezpracovaných lab. Výsledků: X “* prostřednictvím pop up okna v pravé spodní části obrazovky.

V případě nepřiřazené externí zprávy je možné ji přiřadit ke kartě pacienta stisknutím tlačítka Spárovat. Následně se táto zpráva zobrazí i v dekurzu u daného pacienta – pod ikonou modré obálky.

![image-20250618-111053.png](<../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Modul komunikace/assets/image-20250618-111053.png>)

## **ECHO**

Z uživatelské role Správce se v modulu Komunikace zobrazí také ikona Echo. Slouží ke shromažďování příchozích zpráv uživatele. Je možné si je filtrovat, editovat, označovat za přečtené nebo přímo upozornění i vytvořit a zaslat vybranému adresátovi na pracovišti.
