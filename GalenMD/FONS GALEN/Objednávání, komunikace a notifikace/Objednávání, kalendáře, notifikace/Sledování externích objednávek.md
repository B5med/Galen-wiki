---
title: "Sledování externích objednávek"
version: 2
updated_at: 2026-12-10
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/728465409
---

# Sledování externích objednávek

Funkce upozorní odpovědné pracoviště kalendáře na objednávky, které do jeho kalendáře zadal někdo jiný – například jiné pracoviště, recepce, operátor call centra, objednávka přes API nebo z Portálu pacienta.

## Co je externí objednávka

Interní je jen objednávka, kterou vytvořil uživatel přihlášený na **odpovědném pracovišti kalendáře**. Všechny ostatní objednávky jsou externí:

- objednávka z jiného pracoviště, které má ke kalendáři právo přístupu,
- objednávka z recepce,
- objednávka od operátora CC,
- objednávka přes API,
- objednávka z Portálu pacienta,
- objednávka vytvořená systémem.

Jako nepřečtená se objednávka zobrazí nejen při externím vytvoření, ale i při externí změně nebo stornu.

## Zapnutí sledování

V *Nastavení kalendáře* na záložce *Obecné* zaškrtněte **Sledovat externí objednávky** a vyplňte pole **Objednávky vztahující se k datu od**. Při zapnutí se předvyplní dnešní datum. Upozornění se týkají jen externích objednávek vytvořených, změněných nebo stornovaných od tohoto data.

Sledování lze zapnout jen u kalendáře, který má vyplněné odpovědné pracoviště.

![image-20261210-090647.png](<../../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Objednávání, kalendáře, notifikace/Sledování externích objednávek/assets/image-20261210-090647.png>)

## Počet u tlačítka Objednat

U tlačítka **Objednat** v hlavní liště se zobrazuje červené kolečko s počtem nepřečtených externích objednávek. Počítají se aktivní kalendáře, jejichž odpovědné pracoviště je to, na kterém jste přihlášeni, a které mají sledování zapnuté. Když nejsou žádné nepřečtené objednávky, kolečko se nezobrazí.

![image-20261210-090853.png](<../../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Objednávání, kalendáře, notifikace/Sledování externích objednávek/assets/image-20261210-090853.png>)

## Seznam objednávek

V Kalendáři na záložce *Seznam → Objednávky*:

- nepřečtená externí objednávka je zobrazena **tučně**,
- sloupec **Vytvořil** ukazuje pracoviště nebo způsob vzniku a v závorce autora, např. *Interna (Novák Jan)*, *Recepce (Nováková Jana)*, *Portál pacienta*,
- sloupec **Datum vytvoření**,
- filtr **Vytvořil** a zaškrtávací pole **Jen nepřečtené**.

![image-20261210-091105.png](<../../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Objednávání, kalendáře, notifikace/Sledování externích objednávek/assets/image-20261210-091105.png>)

## Označení jako přečtené

Klikněte pravým tlačítkem na objednávku a zvolte **Označit jako přečtené** (nebo **Označit jako nepřečtené**). Označit lze i více objednávek najednou – vyberte je pomocí Ctrl nebo Shift a klikněte pravým tlačítkem. Volbu vidí jen uživatelé přihlášení na odpovědném pracovišti kalendáře. Označení platí pro všechny uživatele kalendáře.

![image-20261210-091204.png](<../../../../pages/FONS GALEN/Objednávání, komunikace a notifikace/Objednávání, kalendáře, notifikace/Sledování externích objednávek/assets/image-20261210-091204.png>)

## Upozornění

- Seznam zobrazuje jen kalendáře zaškrtnuté v liště a řídí se svými filtry (datum, rezervace, stornované záznamy). Počet u tlačítka Objednat proto může být vyšší než počet řádků v seznamu.
- Objednávku, kterou některé API smaže místo storna, sledování nezachytí.
- Zrušení storna vytvoří novou objednávku. Ve sloupci Vytvořil se proto zobrazí ten, kdo storno zrušil.
- Sledování se týká jen objednávek. Záznamy v kalendáři (záložky Ostatní záznamy a Všechny záznamy) se nesledují.
