---
title: "Poukaz FT"
version: 8
updated_at: 2026-12-15
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/61440018
---

# Poukaz FT

Na pracovišti s odborností 902 je možné využívat aparát pro práci s přijatými poukazy FT. Tento aparát umožní:

- Evidovat přijaté poukazy pro konkrétního pacienta.

- Využívat informace z tohoto poukazu pro vykazování poskytnuté péče.

- Vázat k tomuto poukazu informace o poskytnuté péči (výkony, zápisy, formuláře).

- Vytvářet na základě vazeb k poukazu zdravotnickou dokumentaci.

## **Základní evidence**

Seznam evidovaných poukazů FT se zobrazí pomocí tlačítka *Poukazy FT* v horní liště modulu *Ordinace*.

![image-20261020-121357.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20261020-121357.png>)
Pozn.: Pokud je pracoviště oprávněné vystavovat také Žádanky RDG – hledejte Poukazy FT pod ikonou Žádanky.

Ikona *Poukazy FT* v hlavním panelu modulu *Ordinace*je dostupná i bez výběru pacienta. Přehled obsahuje dvě záložky:

- **Pracoviště** – zobrazuje všechny poukazy FT evidované na pracovišti. Záložka je dostupná vždy.
- **Pacient** – zobrazuje poukazy vybraného pacienta. Záložka je aktivní až po výběru pacienta.

Okno s evidovanými poukazy obsahuje základní filtrace (v levé části) a seznam již evidovaných poukazů (v pravé části).

![image-20261214-153510.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20261214-153510.png>)

## **Vytváření poukazu**

Do vytvářeného poukazu se nakopírují základní identifikační údaje z kartotéky. Dále je nutné zadat několik povinných informací, které jsou ve formuláři označeny červenou hvězdičkou. Zejména se jedná o:

- **Šablona:** Výběr z uložených šablon. Po načtení šablony se textová pole poukazu přepíší hodnotami ze šablony a výkony se doplní na konec seznamu výkonů.
- **Č. poukazu:** automaticky přiděleno.
- **Přiřazen na prac.:** Pracoviště (odb. 902), na které je poukaz FT přiřazen a bude terapii realizovat.
- **Typ dokumentace:** Přednastaven na hodnotu Kurativa a lze jej změnit na PLS. Při volbě PLS se zobrazí doplňkové pole Zaměstnání, kde je potřeba vybrat z číselníku zaměstnání pacienta.
- **Počet návštěv:** návštěvy, během kterých mají být předepsané výkony realizovány, výchozí hodnotu si pracoviště nastaví přes*Nástroje - Specializ. moduly - Rehabilitace*
- **Vystaven:** Datum vystavení poukazu lékařem.
- **Evidováno k:** Datum, ke kterému pracoviště vykonávající rehabilitaci eviduje poukaz, důležité zejména pro dodržení maximálního počtu poukazů pro pacienta za rok a společnost (nastavuje správce společnosti v Správce - Správa organizace - Pracoviště - UI Konfigurace část Rehabilitace) a v případě PLS pro dodržení skartačních lhůt a správné evidence zaměstnavatele.
- **Zahájení terapie do:** Vypočítá se jako datum vystavení + *Výchozí doba do zahájení a* udává datum, do kterého musí být proveden a vykázán výkon na daný poukaz, výchozí počet dní si pracoviště v měsících nastaví přes*Nástroje - Specializ. moduly - Rehabilitace*

- **Platnost do:** Výchozí hodnota se vypočítá jako datum vystavení + *Výchozí platnost poukazu,*kterou si pracoviště v měsících nastaví přes*Nástroje - Specializ. moduly - Rehabilitace*
- **Identifikátor eŽádanky**: Vyplňuje se pouze v případě, že byl poukaz vystaven elektronicky (eŽádanka). Pole je nepovinné, má max. 36 znaků a lze jej upravit i po vykázání výkonů. Vyplněný identifikátor se předává zdravotní pojišťovně ve vyúčtování (na dokladu 06); doklady s identifikátorem se vykazují v samostatné dávce, viz kapitola *Změny vykazování od 1. 1. 2027* na stránce Vyúčtování.
- **Identifikace pacienta:** Údaje o pacientovi, které se automaticky načtou z jeho karty.

- **Požadovaná adresa poskytování péče:**Vyplňuje se v případě, že se jedná o domácí péči, jinak je možné ponechat prázdné.

- **Předepisující lékař:** Informace o předepisujícím lékaři (zejména IČP a odbornost) - výběr z číselníku.

- **Diagnóza:** Hlavní diagnóza, pro kterou je fyzioterapie předepsána, výběr z číselníku diagnóz. Je možné doplnit i další diagnózy.
- **Náhrady:** Údaje o nárocích pacienta spojených s poskytováním péče (např. doprava). Vyplňují se pouze v případě, že se na poukaz vztahují.
- **Stav vyžadující FT:** Popis zdravotního stavu pacienta, který fyzioterapii vyžaduje (např. funkční omezení, bolest, stav po úrazu nebo operaci). Výška pole se přizpůsobí délce textu.
- **Účel, kterého má být dosaženo:** cíl terapie, kterého má fyzioterapeut dosáhnout (např. obnovení hybnosti, zmírnění bolesti, zlepšení stability). Výška pole se přizpůsobí délce textu.
- **Poznámka:** Doplňující informace pro realizující pracoviště. K poznámce je možné připojit přílohu.
- **Seznam požadovaných výkonů:** tabulka výkonů, které má pracoviště v rámci terapie provést. U každého výkonu se zadává kód výkonu, předepsaný počet a případné upřesnění. Ve sloupci *Počet k vykázání* se ve výchozím stavu zobrazuje předepsaný počet, vůči kterému Galen kontroluje počet vykázaných výkonů. Text v poli *Upřesnění* se zalamuje, takže je vždy vidět celý. Pod tabulkou je nápověda k přidání dalšího výkonu a přehled skupin výkonů.

![image-20250701-084420.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084420.png>)
U některých polí (např. adresa, předepisující lékař, …) je možné využít informace z navázaných objektů. K tomu slouží ikona černého trojúhelníku vedle příslušného pole.

![image-20261214-153712.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20261214-153712.png>)

## **Šablony FT poukazu**

Opakovaně používané hodnoty FT poukazu (např. diagnózu, výkony a jejich počty) je možné uložit jako šablonu a při vystavování dalšího poukazu ji jednoduše načíst.

### **Založení šablony v modulu Nástroje**

Šablony se spravují v modulu *Nástroje → Šablony → FT poukazy*. V levé části okna je seznam šablon s filtrem, v pravé části detail vybrané šablony. Novou šablonu založíte tlačítkem *Nová* a vyplníte stejné údaje jako na FT poukazu.

![AdobeExpressPhotos_6d688ed1c73f4581a37bdffc34c879e4_CopyEdited-20261215-080158.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/AdobeExpressPhotos_6d688ed1c73f4581a37bdffc34c879e4_CopyEdited-20261215-080158.png>)
Šablona se ukládá automaticky při jejím opuštění. Pokud šablona obsahuje chybu, Galen se zeptá, zda chcete změny zahodit, nebo pokračovat v úpravách.

**Rozsah šablony** určuje, kdo ji uvidí a může použít:

- **Uživatelský** – šablona je dostupná pouze uživateli, který ji vytvořil.
- **Pracoviště** – šablona je dostupná všem uživatelům daného pracoviště.
- **Společnost** – šablona je dostupná všem pracovištím společnosti.
- **Recepce** – šablona je dostupná při vystavování FT poukazu z recepce.

### **Použití šablony na FT poukazu**

V okně FT poukazu je pole **Šablona**, ve kterém vyberete jednu z uložených šablon. Psaním do pole lze nabídku filtrovat. Po načtení šablony se textová pole poukazu přepíší hodnotami ze šablony. Výkony ze šablony se nepřepisují, ale doplní se na konec seznamu výkonů, takže již zadané výkony na poukazu zůstanou zachovány.

![image-20261215-080327.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20261215-080327.png>)

### **Uložení a aktualizace šablony přímo z poukazu**

Šablonu není nutné zakládat jen v modulu Nástroje. Vyplněný poukaz lze uložit jako šablonu tlačítkem **Uložit šablonu ▾**, které nabízí dvě volby:

- **Uložit jako novou šablonu…** – z aktuálně vyplněného poukazu vznikne nová šablona.
- **Aktualizovat šablonu** – hodnoty z poukazu přepíší šablonu, která byla na poukaz načtena.

## **Stav FT poukazu:**

Stav poukazu může editovat pouze pracoviště, na které je FT poukaz přiřazen.

### **Detail pole Stav**

![image-20250701-084516.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084516.png>)

### **Stavy**

- Nový: Na poukaz není navázána žádná objednávka, ani z něj není vykázán žádný výkon.

- Přijatý: Na poukaz je navázána alespoň jedna objednávka, ale není na něj navázán žádný výkon.

- Ve zpracování: Na FT poukaz je navázán alespoň jeden výkon.

- Zpracován: Tohoto stavu FT poukaz nabývá pouze po ruční změně.

- Neplatný: Tohoto stavu FT poukaz nabývá pouze po ruční změně.

## **Vykazování péče**

Evidované poukazy FT slouží jako „šablony“ pro zadávání výkonů v okně *Výkony*. Seznam těchto poukazů se zobrazuje v pravé části pod šablonami výkonů.

![image-20261020-122953.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20261020-122953.png>)
Kliknutím na příslušné tlačítko se zobrazí dialogové okno pro zadání provedených výkonů.

![image-20250701-084706.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084706.png>)
Zde je ve sloupci *Vykázat* nutné zadat počty výkonů, které mají být vykázány. Výkony, u kterých bude vykázán počet 0, nebudou následně přeneseny do editoru výkonů.

Dále je možné v části *Svázat záznamy* provázat zápisy v dekurzu z daného dne s daným poukazem. Je zde uveden náhled, a o tom, zda má být vazba vytvořena, rozhoduje škrtátko vedle tohoto náhledu.

Vykázání vybraných výkonů a vytvoření případné vazby mezi zápisem v dekurzu a poukazem se provede pomocí tlačítka *Vykázat výkony*.

(Poznámka: Pokud následně v okně *Výkony*uživatel klikne na tlačítko *Storno*, pak se výkony neuloží, ale vazba mezi záznamem dekurzu a poukazem již zůstane vytvořená.)

## **Podepisování FT poukazů**

*Obě pracoviště, žádající i pracoviště s odborností 902, mají možnost poukaz FT podepsat a následně archivovat.*

![image-20250701-084745.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084745.png>)
*Po kliknutí na ikonu EZD  a následně tlačítko Nová  lze zvolit poukaz, který má být podepsán.*

![image-20250701-084807.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084807.png>)
*Po jejím zobrazením je možné žádanku upravit/formátovat a po stisknutí tlačítka EZD, resp. ikony v levé části Přehledů poukazů FT, následně podepsat.*

![image-20250701-084829.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084829.png>)
![image-20250701-084843.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084843.png>)
Po kliknutí na Podepsat se dokument podepíše a je připraven na odeslání do archívu. Po kliknutí na Odejít dokument nebude podepsán.

## **Evidence dalších vazeb vůči poukazům FT**

### **Záznamy v dekurzu**

Vazbu záznamu v dekurzu na poukaz je možné provést také manuálně a to z okna dekurzu. V šedé liště u zápisu je nutné kliknout na odkaz *Zadat vazbu na poukaz FT*.

![image-20250701-084923.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084923.png>)

![image-20250701-084939.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-084939.png>)

Po kliknutí na tento odkaz se zobrazí dialog *Výběr poukazu FT*, kde uživatel vybere příslušný poukaz a po potvrzení je zápis v dekurzu s poukazem svázán.

Pokud je zapotřebí naopak vazbu mezi dekurzem a poukazem zrušit, je to možné provést kliknutím pravým tlačítkem na odkaz indikujícím navázaný poukaz.

![image-20250701-085002.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085002.png>)

### **Vyšetření**

Dalším objektem, který je možné vázat na poukaz FT jsou vyšetření. Zde je vazba doplňována vždy ručně pomocí odkazu *Zadat vazbu na poukaz FT* z detailu vyšetření.

![image-20250701-085026.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085026.png>)
Další postup je identický, jako u ručního navázání dekurzu na tento poukaz. Obdobně probíhá i případné odvázání vyšetření z tohoto poukazu.

### **Tvorba dokumentace**

**Zdravotní dokumentace FT**

V modulu *Zpráva* je možné vytvářet zprávy typu *Zdravotní dokumentace FT.*

![image-20250701-085106.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085106.png>)
Pomocí ikony *Nová* v horní liště se zobrazí dialog pro tvorbu zprávy.

![image-20250701-085122.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085122.png>)
Zde je nutné zvolit v položce *Typ zprávy* hodnotu *Zdravotní dokumentace FT* a vybrat správný poukaz. Po potvrzení pomocí tlačítka *Ok* je vygenerovaná zpráva z údajů vázaných k tomuto poukazu.

![image-20250701-085136.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085136.png>)
Vygenerovanou zprávu je možné dále ručně upravovat.

### **Prázdná hlavička**

V případě potřeby je možné vytvořit také zprávu typu *Prázdná hlavička*. Zde je vygenerována pouze samotná hlavička s definovanými údaji, samotný obsah musí uživatel dopsat kompletně sám.

![image-20250701-085209.png](<../../../pages/FONS GALEN/Žádanky, posudky a elektronická podání/Poukaz FT/assets/image-20250701-085209.png>)

## **Konfigurace**

Konfigurace se provádí v modulu *Nástroje*. V horní liště je nutné zvolit ikonu *Rehabilitační výkony* (vedle ikony *Těhotenské akce*).

Zde se zobrazuje tabulka s následujícími sloupci:

- Výkon

Slouží pro zadání kódu výkonu, jehož chování v rámci poukazu FT má být ovlivněno.

- Ruční změna

Jde o příznak, které umožňuje uživateli v rámci poukazu ručně nastavit jiný počet výkonu k vykázání, než jaký lékař předepsal.

- Výchozí násobek

Jedná se o celé číslo určující, jaký násobek předepsaného výkonu se má ve výchozím stavu nastavit jako počet k vykázání.

## **Poukaz FT a Sortiment z recepce**

Z role recepce v modulu Objednávání byly zpřístupněny dvě již používané funkcionality, a to konkrétně FT Poukazy a Sortiment. K oběma funkcionalitám je nutné mít na společnosti zaškrtnutý checkbox Poukaz FT, Sortiment. V horním modrém menu vznikla dvě nová tlačítka FT poukaz a Sortiment. V obou funkcionalitách je oproti stávajícím pouze nový mezikrok výběr pracoviště, jinak jsou funkcionality totožné jako byly doposud. Protože se u zákazníka platí veškerá vyšetření před jeho samotným absolvováním, neevidují tedy žádné pohledávky, vše je hrazeno v hotovosti, v modulu Sortiment tedy nemají spuštěné Faktury. Dají se opět samostatně spustit v checkboxu na společnosti. FT poukazy je možno editovat, či mazat pouze ve stavu nový a vystavený z Recepce. Mohou je vystavovat na všechny pracoviště.
