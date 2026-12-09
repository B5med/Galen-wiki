---
title: "eShop"
version: 5
updated_at: 2026-12-09
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/506527745
---

# eShop

## Nastavení přístupu do eShopu

Modul eShop se zobrazí jen uživateli, který má **roli Objednavatel** a zároveň má **povolený modul eShop**. Obojí si nastavujete sami ve FONS Galen. Udělá to uživatel s rolí *Administrátor*, který může přístup nastavit i sám sobě.

**Postup:**

1. Otevřete modul *Správa organizace*, záložku *Uživatelé*, a rozklikněte uživatele, který má objednávat.
2. V části *Role* zaškrtněte **Objednavatel**. Tuto roli lze kombinovat s dalšími rolemi, třeba Administrátor nebo Zdravotník.
3. Po zaškrtnutí role se v části *Moduly* objeví volba **eShop**. Zaškrtněte ji.
4. Zkontrolujte, že má uživatel vyplněný **e-mail** a **telefon**. Bez nich nejde roli Objednavatel uložit. Na e-mail přicházejí potvrzení objednávek a další informace z eShopu.
5. Uložte.
6. **Vypněte a znovu spusťte FONS Galen.** eShop pak najdete v modulu *Správce*.

![image-20260727-165318.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-165318.png>)
> [!info]
> Rolí Objednavatel můžete označit více uživatelů. Ve společnosti musí vždy zůstat alespoň jeden aktivní Objednavatel. Posledního Objednavatele proto nejde deaktivovat ani mu roli odebrat, dokud ji nepřiřadíte jinému aktivnímu uživateli.

> [!warning]
> Pokud se při otevření eShopu zobrazí hláška „Modul eShop není dostupný, protože chybí údaje potřebné pro fakturaci“, nejde o oprávnění uživatele. Kontaktujte svého obchodního zástupce.

## **K čemu eShop slouží**

eShop je nové místo přímo v prostředí FONS Galen, kde si jako objednavatel můžete sami vybrat a objednat doplňkové funkcionality systému – bez nutnosti kontaktovat obchodní zástupce nebo čekat na zpracování poptávky e-mailem. Cílem je Vám zjednodušit a zrychlit celý proces objednávání a nabídnout okamžitý přehled o tom, jaké funkcionality jsou ve FONS Galen k dispozici, včetně srozumitelné ceny, stručného popisu a odkazu na podrobný popis v Confluence FONS Galen.

## **Co v eShopu najdete**

- Přehled dostupných funkcionalit a doplňkových modulů k FONS Galen
- Stručný popis přínosu a fungování každé položky
- Cenu a možnost rovnou zadat objednávku
- Přehled Vašich dosavadních objednávek a jejich stavu
- Přehled vystavených faktur

## Stručný postup objednání

1. Na stránce *Přehled***zvolené funkcionality vložíte do košíku**.

> [!info]
> Doporučujeme všechny požadované funkcionality objednávat v rámci jedné souhrnné objednávky. Odeslání další objednávky je podmíněno vyfakturováním té předchozí, a proto bude možné další objednávku odeslat až v řádu dní.

![image-20260727-171640.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-171640.png>)
Přidání funkcionality do košíku indikuje počet zobrazený na ikoně košíku

![image-20260727-172409.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-172409.png>)
2. **V košíku uživatel zkontroluje**

![image-20260727-172523.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-172523.png>)
**(1)** Aktuální cena služby - přehled v současné chvíli hrazených služeb FONS Galen

**(2)** Závazně objednávám a žádám o aktivaci následujících služeb - přehled právě objednávaných služeb

- název funkcionality
- v případě, že se objednává na konkrétní pracoviště, tak pracoviště
- v počtu požadovaný počet pracovišť, uživatelů nebo zařízení

**(3)** Nová cena služby FONS Galen po objednání - přehled pravidelných platem po objednání, cena za aktivaci a v případě roční platby také poměrnou část úhrady za stávající rok

**(4)** Uživatel potvrdí, že se seznámil v podmínkami závazné objednávky.

**(5)**Stiskem tlačítka Závazně objednávám odesílá objednávku.

3. Další postup bude uveden **v e-mailu s potvrzením objednávky,**který přijde na e-mail objednatele ihned po odeslání objednávky. Mohou nastat dvě situace

- Objednaná funkcionalita byla odesláním objednávky ihned aktivována. V takovém případě je po restartu aplikace FONS Galen funkcionalita přístupná a uživatel postupuje tak, jak je uvedeno v dokumentaci dané funkcionality (dokumentace je přístupná v eShopu v části *Přehled)*. Funkcionalitu může začít ihned využívat.

![image-20260727-175830.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-175830.png>)
- Objednanou funkcionalitu je potřeba zprovoznit pracovníkem Stapro. Pracovník Stapro je o objednávce informován a spojí se s objednatelem, aby se domluvili na dalším postupu.

![image-20260727-175535.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20260727-175535.png>)
4. Stav své objednávky může uživatel sledovat v záložce Objednávky

## Úpravy od 1. 1. 2027

### Snížení počtu nebo zrušení funkcionality

Od 1. 1. 2027 můžete přímo v eShopu požádat o snížení počtu pracovišť, uživatelů nebo zařízení u aktivní funkcionality, případně o její zrušení. Žádost může podat pouze uživatel s rolí *Objednavatel*.

**Postup:**

1. Na stránce *Přehled* rozbalte funkcionalitu a stiskněte tlačítko:

   - **Snížit počet** – u funkcionalit na pracoviště, uživatele nebo zařízení,
   - **Zrušit od dalšího období** – u funkcionalit za celou společnost.

![image-20261110-123925.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20261110-123925.png>)
![image-20261110-123822.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20261110-123822.png>)
2. Zadejte nový počet. U funkcionalit na pracoviště vyberte pracoviště, na kterých má funkcionalita skončit.
3. Datum účinnosti je předvyplněné na začátek dalšího fakturačního období. V dialogu je zobrazena i nová výše pravidelné platby.
4. Vyplňte **důvod změny** a žádost odešlete.

![image-20261110-124152.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20261110-124152.png>)
> [!info]
> Snížení počtu je žádost o změnu smluvních podmínek. Platí až po schválení obchodním zástupcem, nejdříve od začátku dalšího fakturačního období. Za již uhrazené období se platba nevrací.

**Po odeslání žádosti:**

- Přijde Vám e-mail s potvrzením přijetí žádosti.
- Po schválení Vám přijde e-mail s PDF „Změna pravidelné fakturace“, při zamítnutí e-mail s důvodem zamítnutí.
- Stav žádosti je vidět u funkcionality na stránce *Přehled*, např. „Žádost o snížení na 3× čeká na schválení“ nebo „Aktuálně 5×, od 1. 2. 2027 3×“.
- U jedné funkcionality může být rozpracovaná vždy jen jedna žádost.
- Funkcionalitu nelze zrušit, pokud ji vyžaduje jiná aktivní funkcionalita.

![image-20261110-124301.png](<../../../pages/FONS GALEN/Správce a nastavení/eShop/assets/image-20261110-124301.png>)
> [!warning]
> **Licence na uživatele a zařízení:** licence, které mají zůstat zachované, určí uživatel s rolí *Administrátor* tím, že ostatní licence odebere nejpozději den před datem účinnosti. **Pokud počet do té doby nesnížíte, bude se dál fakturovat původní počet a snížení se přesune na další fakturační období.**

### Automatické storno nevyfakturovaných objednávek

Objednávky, které nebudou předány k fakturaci do vystavení pravidelné faktury za další období, se automaticky stornují. Objednavateli přijde e-mail o stornu a objednávku je potřeba zadat znovu. Od 25. dne v měsíci na to upozorní košík hláškou:

> „Objednávky, které nebudou vyfakturovány do konce měsíce, budou při vystavení pravidelné faktury automaticky stornovány.“

Pokud odesíláte objednávku těsně před koncem měsíce, kontaktujte svého obchodního zástupce.

### Objednávky v lednu

U smluv s inflační doložkou se k 1. 1. přepočítávají ceny služeb. Do dokončení přepočtu nelze v eShopu odeslat novou objednávku a košík zobrazí hlášku:

> „Probíhá roční přepočet cen služeb. Objednávku bude možné odeslat po jeho dokončení.“

Dosud nevyfakturované objednávky se při přepočtu stornují. Objednavateli přijde e-mail s informací, že je potřeba objednávku zadat znovu.

## Často kladené dotazy

### V nabídce modulů nevidím modul eShop

Uživatel s rolí *Administrátor* musí danému uživateli přiřadit roli *Objednavatel* a povolit mu modul *eShop*. Po nastavení je potřeba FONS Galen vypnout a znovu spustit. Postup najdete v kapitole [[eShop|Nastavení přístupu do eShopu]].

### V eShopu nevidím v nabídce všechny funkcionality, o kterých ale vím, že jsou v nabídce.

Ano, ne všechny nadstandardní funkcionality, které FONS Galen nabízí, jsou v nabídce eShopu. V tuto chvíli se nabídka eShopu postupně doplňuje. I později však k této situaci může dojít. V takovém případě kontaktujte svého obchodního zástupce, který bude schopen nabídku pro vás připravit.

### Na jaký e-mail mi jako objednateli přijde potvrzení o odeslané objednávce?

Potvrzení o odeslané objednávce přijde objednateli na e-mail, který má zadaný v nastavení uživatele (Správa organizace - záložka Uživatelé - rozkliknout konkrétního uživatele).

### Nemohu odeslat objednávku

Objednávku je možné odeslat až ve chvíli, kdy byla předchozí objednávka vyfakturovaná. Doporučujeme proto všechny požadované funkcionality objednat v rámci jedné objednávky. V opačném případě je odeslání objednávky podmíněno vystavením faktury, které může trvat v řádu dní.

### Chci zrušit objednávku / část své objednávky

V případě, že si přejete zrušit celou objednávku, případně její část, je nutné kontaktovat svého obchodního zástupce, aby objednávku stornoval. Celou objednávku je nutné zrušit i v případě, kdy si přejete zrušit pouze část objednávky, a následně vytvořit objednávku novou.

### Mohu prostřednictvím eShopu funkcionalitu zrušit, nebo snížit počet pracovišť nebo uživatelů?

Ano, od 1. 1. 2027 – viz kapitola [[eShop|Snížení počtu nebo zrušení funkcionality]]. Do té doby kontaktujte svého obchodního zástupce.
