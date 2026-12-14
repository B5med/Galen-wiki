---
title: "Stav účtu"
version: 6
updated_at: 2026-12-14
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/48431127
---

# Stav účtu

## **Pořízení pokladního dokladu / faktury**

FONS Galen umožňuje mj. také vystavení pokladního dokladu či faktury pacientovi. K vystavení těchto dokumentů slouží následující postup:

1. Vybrat a označit pacienta v kartotéce, popř rozkliknout kartu pacienta
2. Zvolit záložku Stav účtu (na dolní liště vpravo)
3. Na záložce Stav účtu, vybrat z předvoleného Sortimentu

Tlačítko Platba - výběr umožňuje zadat platbu vybraných položek sortimentu. Tlačítko Platba - vše umožňuje zadat platbu všech položek sortimentu v seznamu vlevo. Stejně je tomu u tlačítek Faktura - výběr a Faktura - vše. V pravém sloupci vidíme položky, které již byly zaplaceny. Po zadání platby se zobrazí okno pro doplnění platebních či fakturačních údajů. Po kliknutí na tlačítko Zaplatit se objeví náhled tisku s možností vytisknout doklad o zaplacení. Doklady o zaplacení lze také vytisknout zpětně po označení příslušné položky v pravém sloupci zaplacených dokladů a následné volbě Tisk v pravé části horní lišty.

**Sortiment** má již nadefinované prohlídky, očkování, výkony atd. Nadefinovat položky lze v roli správce viz popis modulu Nadstandardní péče.

![image-20250618-082850.png](<../../../pages/FONS GALEN/Karta pacienta a zdravotní dokumentace/Stav účtu/assets/image-20250618-082850.png>)
Pro názornost zde vidíte ukázku Příjmového pokladního dokladu a Faktury.

![image-20250618-082915.png](<../../../pages/FONS GALEN/Karta pacienta a zdravotní dokumentace/Stav účtu/assets/image-20250618-082915.png>)
![image-20261214-125559.png](<../../../pages/FONS GALEN/Karta pacienta a zdravotní dokumentace/Stav účtu/assets/image-20261214-125559.png>)

## **Způsoby platby**

Pacient může zaplatit hotově, platební kartou nebo QR kódem přes svou bankovní aplikaci.

### Platba kartou

Platbu kartou není potřeba zvlášť povolovat. Uživatel musí mít k pokladně právo přístupu, jinak zůstanou tlačítka pro platbu neaktivní.

1. Pacient zaplatí na platebním terminálu ordinace (kartou, mobilem nebo hodinkami).
2. Na záložce Stav účtu označte položky a klikněte na **Platba - výběr** (nebo **Platba - vše**). Pokud pacient hradí vystavenou fakturu, klikněte u ní v části Faktury na **Uhradit**.
3. V okně platby zvolte **Pokladnu** a jako **Typ platby** vyberte **Kartou**.
4. Potvrďte. Vznikne pokladní doklad typu Příjem (kartou).

### Platba QR kódem

Platba QR kódem je bankovní převod, proto se řeší přes fakturu a pokladní doklad při ní nevzniká.

1. Na záložce Stav účtu vystavte fakturu tlačítkem **Faktura - výběr** (nebo **Faktura - vše**) se způsobem úhrady **Bankovním převodem**.
2. **QR kód pro platbu se zobrazí na tiskové předloze faktury.** Fakturu vytiskněte nebo ji pacientovi ukažte v náhledu tisku.
3. Pacient QR kód naskenuje v bankovní aplikaci a zaplatí.
4. Po připsání peněz na účet klikněte u faktury v části Faktury na **Uhradit**.
