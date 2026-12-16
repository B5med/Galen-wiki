---
title: "EET 2.0 – Elektronická evidence tržeb"
version: 13
updated_at: 2026-12-15
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/708935684
---

# EET 2.0 – Elektronická evidence tržeb

# Úvod

Od 1. 1. 2027 eviduje FONS Galen tržby v systému EET 2.0 Finanční správy, takže pro splnění zákonné povinnosti nepotřebujete samostatnou pokladnu. Příručka je určena lékařům, provozovatelům ambulancí a jejich personálu, kteří přijímají platby od pacientů ve FONS Galen.

# Co lze udělat do 31. 12. 2026

- Objednat službu EET v eShopu/kontaktovat ohledem služby svého obchodníka
- Zadat číslo evidenční jednotky na pracovišti
- Nahrát pokladní certifikát EET 2.0 (na společnost/podř. společnost nebo na pokladnu)
- Nastavit pokladnu EET (označení pokladny, platební terminál)
- Přijímat platby v EET pokladně – uloží se bez EET, nic se neodesílá (až od 1.1.2027)

> [!info]
> **Poznámka:** V prosinci 2026 si můžete zadat číslo evidenční jednotky a nahrát certifikát. Tlačítka **Odeslat**, **Odeslat EET** a **Zrušit EET** budou aktivní až od 1. 1. 2027 – od tohoto dne začne Galen na EET pokladnách automaticky odesílat tržby i storna. Evidují se jen platby přijaté od 1. 1. 2027.

# Co bude spuštěno od 1. 1. 2027

- Test komunikace EET (ověřovací režim, tržba nevzniká)
- Platby hotově a kartou se do EET odesílají automaticky
- Na dokladu se tiskne POK
- Faktury placené převodem nebo QR kódem v ordinaci lze odeslat tlačítkem Odeslat EET
- Storno evidovaného dokladu odešle zápornou tržbu
- Dodatečný zápis platby po výpadku

> [!info]
> **Leden 2027 je pilotní měsíc.** Tržby se evidují naostro, Finanční správa ale bude klást důraz na podporu a metodické poradenství. Plný ostrý provoz začne od února 2027.

# Co se do EET eviduje a co ne

O evidenci nerozhoduje forma platby, ale to, zda proběhla **na místě při osobním kontaktu** s pacientem (kontaktní platba). Platba „z domova“ se neeviduje.

![01_rozhodovaci_strom_kdy_a_jak_se_trzba_evi.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/01_rozhodovaci_strom_kdy_a_jak_se_trzba_evi.png>)
Platba, která není tržbou (např. vratná kauce), se zadá se zaškrtnutým „Platba proběhne mimo režim EET“.

| Situace | Eviduje se? | Jak v Galenu |
| --- | --- | --- |
| Platba hotově (dialog Platba) | Ano | Automaticky po uložení platby |
| Platba kartou na terminálu, vč. mobilu a hodinek (Apple Pay, Google Pay) | Ano | Automaticky; zadává se jako platba Kartou |
| Platba kartou, kterou sama eviduje platební terminál / aplikace banky | Ne v Galenu | Na pokladně zapnout „Platby kartou eviduje do EET jiné zařízení“ |
| Faktura hrazená hotově / kartou | Ano | Po potvrzení úhrady v dialogu Platba |
| Faktura zaplacená převodem nebo QR kódem **v ordinaci** | Ano | Tlačítko „Odeslat EET“ v seznamu faktur |
| Faktura zaplacená převodem nebo QR kódem **z domova** | Ne | Jen „Uhradit“ |
| Samotné vystavení faktury | Ne | – |
| Storno evidovaného dokladu (vrácení peněz) | Ano | Automaticky při stornu jako záporná tržba |
| Výdejový doklad (odvod hotovosti, nákup, výběr) | Ne | Nejde o tržbu |
| Platba, která není tržbou (např. vratná kauce) | Ne | Zaškrtnout „Platba proběhne mimo režim EET“ |
| Pokladna bez zaškrtnutého „Pokladna EET“ | Ne | – |

# Nákup služby EET v eShopu

Evidence tržeb je placená služba, kterou si objednáte prostřednictvím objednatele v eShopu FONS Galen **pro každou pokladnu zvlášť** (1 licence = 1 pokladna). EET tak můžete mít zapnuté jen na některých pokladnách.

> [!info]
> **Důležité:** Před nákupem služby musí být v Galenu již založeny konkrétní pokladny, na které chcete službu EET aktivovat. V eShopu se služba vždy přiřazuje k existující pokladně.

# Příprava mimo Galen (DIS+ na MOJE daně)

Číslo evidenční jednotky a pokladní certifikát si vždy vyřizujete sami u Finanční správy; Galen je nevygeneruje. Portál DIS+ je pro EET 2.0 k dispozici od 1. 11. 2026.

1. **Přihlaste se do DIS+** na [mojedane.gov.cz](https://mojedane.gov.cz) (bankovní identita, eObčanka, datová schránka nebo údaje od FS).
2. **Oznámte evidenční jednotky** – agenda Elektronická evidence tržeb, záložka „Evidenční jednotky“ → Založit. Typicky jedna jednotka na ordinaci / ambulanci. Každá jednotka dostane **číslo evidenční jednotky**. Tento krok musí předcházet vydání certifikátu.
3. **Vygenerujte pokladní certifikát** v aplikaci Správa pokladních certifikátů EET (CA EET). Získáte soubor **.p12** a heslo (8 znaků). Certifikát je zdarma, stáhněte ho do 30 dnů, platí 366 dní.
4. **Jen při pověření:** nastavte v DIS+ pověření, pokud za vás tržby odesílá jiný poplatník.

**Změny v průběhu roku:**

- **Otevíráte novou ordinaci:** do 15 dnů ji oznamte v DIS+ jako evidenční jednotku a přidělené číslo zadejte v Galenu u pracoviště.
- **Mění se údaje o ordinaci:** změnu nahlaste v DIS+ do 15 dnů.
- **Certifikát vypršel, byl zneplatněn nebo jste ztratili heslo:** vygenerujte v DIS+ nový a nahrajte ho do Galenu.

# Nastavení v Galenu

Nastavení provádí uživatel s přístupem do režimu Správce ve čtyřech krocích: číslo jednotky, certifikát, pokladna a test komunikace.

Nastavení EET je dostupné až po zakoupení a aktivaci služby EET v eShopu pro danou pokladnu (viz kapitola Nákup služby EET v eShopu). Volba „Pokladna EET“ se na pokladně zaškrtne automaticky podle zakoupené služby.

## Krok 1: Kontrola DIČ společnosti/podřízené společnosti

**Režim Správce → Správa organizace → Struktura → Společnost**

1. Otevřete nastavení společnosti nebo podřízené společnosti
2. Zkontrolujte, za máte správně vyplněné DIČ (ve tvaru CZ+IČO nebo CZ+rodné číslo, s číslem DIČ žádáte o certifikát).

## Krok 2: Pokladní certifikát

Certifikát (.p12+heslo) lze nastavit na třech úrovních – na společnosti, na podřízené společnosti a na pokladně. Pro každou pokladnu se certifikát vybírá v tomto pořadí:

- Pokladna – pokud má pokladna nastaven vlastní certifikát, použije se vždy ten.
- Podřízená společnost – pokud pokladna vlastní certifikát nemá a její pracoviště patří pod podřízenou společnost, která má certifikát nastaven, použije se certifikát podřízené společnosti.
- Společnost – v ostatních případech se použije certifikát společnosti.

1. U zvoleného místa klikněte u řádku Certifikát na **Nastavit**.
2. Vyberte soubor .p12 a zadejte heslo.
3. Zkontrolujte zobrazené **EIČ z certifikátu** a **Platnost do**.

![03_dialog_pokladna_nahrany_certifikat_eic_a.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/03_dialog_pokladna_nahrany_certifikat_eic_a.png>)
**Automaticky obnovovat certifikát** – když je zaškrtnuto, Galen před koncem platnosti certifikátu sám zajistí u CA EET nový a uloží ho. Nemusíte tak každý rok certifikát ručně obnovovat v DIS+ a nahrávat do Galenu.

Galen při nahrání ověří heslo, platnost a vydavatele. Jiný soubor než pokladní certifikát EET 2.0 odmítne a upozorní na něj.

## Krok 3: Pokladna EET

**Režim Správce → Správa organizace → Agendy → záložka Pokladny → dialog Pokladna**

1. Checkbox **Pokladna EET**řídí ji eShop: je-li pro tuto pokladnu zakoupena služba EET, je zaškrtnutá a pokladnu lze pro EET nastavit. Po zrušení licence se volba odškrtne a nastavení EET na pokladně se zruší.
2. Zkontrolujte, že je pokladna přiřazená ke správnému **Pracovišti** (odtud se bere číslo jednotky).
3. Vyplňte **Označení pokladny** – v rámci evidenční jednotky musí být jedinečné.
4. Vyplňte **Číslo evidenční jednotky**
5. Pokud certifikát nemáte na společnosti, nahrajte ho zde (Certifikát → Nastavit).
6. **Platební terminál:** volbu **Platby kartou eviduje do EET jiné zařízení** zaškrtněte jen tehdy, pokud váš terminál nebo pokladní aplikace banky sám odesílá tržby do EET 2.0. Jinak by se platba kartou zaevidovala dvakrát. Hotovost Galen eviduje vždy.
7. V části **Kontrola údajů** zkontrolujte náhledy: Ev. jednotka (z pracoviště), EIČ a EIČ pověřeného (ze společnosti), EIČ certifikátu, Označení certifikátu, Platnost do.

![image-20261215-081238.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/image-20261215-081238.png>)

## Společná pokladna – centrální příjem plateb (recepce)

Pokud platby za více pracovišť přijímá jedno místo, typicky recepce, můžete pro ně používat **jednu společnou EET pokladnu**. Galen pokladnu vnímá jako fyzickou pokladnu, která se nachází na konkrétním pracovišti nebo na recepci.

**Kdy to dává smysl:** všechna pracoviště jsou na stejném místě (jedna adresa) a pacienti platí na společné recepci.

**Nastavení:**

1. **Pracoviště recepce** –  EET pokladna **musí**být přiřazena pracovišti. Z něj Galen přebírá číslo evidenční jednotky a poplatníka (DIČ), pod kterým se tržba eviduje. Pokladnu proto přiřaďte pracovišti, které je na místě recepce. Je potřeba pro ni vytvořit samostatné pracoviště např. „Recepce“.

   Všechna pracoviště, za která recepce přijímá platby, musí patřit stejnému poplatníkovi (stejné DIČ).
2. **Číslo evidenční jednotky** – pokladny tohoto pracoviště „Recepce“ zadejte číslo evidenční jednotky místa, kde je recepce. Pracoviště na stejné adrese ve společnosti mohou sdílet číslo evidenční jednotky. Tržby přijaté na recepci se evidují pod číslem recepce, u ostatních pracovišť proto číslo zadávat nemusíte.
3. **Právo přístupu** – na pokladně zaškrtněte všechny uživatele, kteří na recepci přijímají platby.

**Příjem plateb:** recepce pracuje v modulu Recepce bez zvoleného pracoviště. V tomto režimu vidí všechny pokladny, ke kterým má právo přístupu, a přijímá platby za pacienty všech pracovišť. V dialogu Platba zvolí společnou EET pokladnu recepce. Tržba se do EET odešle pod číslem evidenční jednotky recepce.

> [!warning]
> **Upozornění:** Uživatel přihlášený na konkrétním pracovišti (např. Interna) vidí jen pokladny přiřazené tomuto pracovišti. Pokud má ambulance přijímat platby sama, potřebuje vlastní pokladnu.

## Krok 4: Test komunikace EET

V dialogu Pokladna klikněte na **Test komunikace EET**. Galen odešle zprávu v ověřovacím režimu – tržba nevzniká.

- **Úspěch** = nastavení je v pořádku. Galen zobrazí i případná varování.
- **Chyba** = zkontrolujte znění chyby a upravte nastavení.

**Poznámka:** Test komunikace EET bude zprovozněn od 1. 1. 2027. Do té doby produkční systém Finanční správy na ověřovací zprávy neodpovídá a test skončí hláškou „Systém EET neodpověděl v časovém limitu 5s“. Nejde o chybu nastavení.

# Běžná práce: příjem platby

Platbu hotově nebo kartou přijímáte stejně jako dříve – buď při platbě položek, nebo při úhradě faktury. V obou případech se otevře dialog Platba a Galen tržbu do EET odešle sám hned po potvrzení.

**Jak otevřít dialog Platba:**

- **Platba položek:** Ordinace → Pacient → Stav účtu → vyberte položky, za které pacient platí → **Platba**.
- **Úhrada faktury hotově nebo kartou:** Ordinace → Pacient → Stav účtu → část Faktury → u faktury **Uhradit**.

**V dialogu Platba:**

1. Zvolte **Pokladnu** (EET pokladnu) a **Typ platby**: Hotově nebo Kartou.
2. Zkontrolujte **Celkem**. Zobrazí se text „Platba proběhne v režimu EET“.
3. Potvrďte **OK**. Vznikne pokladní doklad a tržba se odešle do EET.
4. Po přijetí odpovědi se k dokladu uloží kód **POK**.

![05_dialog_platba_s_textem_platba_probehne_v.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/05_dialog_platba_s_textem_platba_probehne_v.png>)
- **Datum a čas platby** se vyplní automaticky aktuálním datem a časem. Při dodatečné evidenci platby je možné je změnit (viz kapitola Výpadky a chyby).
- **Karta s terminálem, který eviduje sám:** místo textu o režimu EET se zobrazí „Platbu kartou eviduje do EET terminál“ a Galen tuto tržbu neodesílá.
- **Platba mimo režim EET:** zaškrtněte „Platba proběhne mimo režim EET“ jen u plateb, které nejsou kontaktní nebo nejsou tržbou (např. vratná kauce).
- Pokud služba EET právě neodpovídá, doklad se přesto uloží ve stavu **Čeká** a Galen ho odešle sám později.

## Tisk pokladního dokladu

Povinnost vydat účtenku je pozastavena; doklad se tiskne podle nastavení pokladny.

## Kontrola odeslání dokladu

Stav odeslání konkrétního dokladu zkontrolujete v seznamu Příjmové doklady ve sloupci **Stav odeslání EET**. Po najetí myší na stav **Odesláno** se zobrazí ověřovací kód **POK**, který zasílá Finanční správa jako potvrzení přijetí tržby.

![06_prijmove_doklady_sloupec_stav_odeslani_e.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/06_prijmove_doklady_sloupec_stav_odeslani_e.png>)

# Storno a vrácení peněz

Peníze pacientovi vracíte vždy **stornem původního dokladu**, Galen pak do EET automaticky odešle zápornou tržbu.

Pokladní doklad nelze přepsat. Každá oprava se dělá stornem, historie tak zůstává zachována.

- **Špatná položka nebo částka:** stornovat doklad a vystavit nový, správný. Do EET jde záporná a nová tržba.
- **Pacient chce peníze zpět:** stornovat doklad a vrátit peníze stejným způsobem, jakým platil. Do EET jde záporná tržba.
- **Pacient vrací jen část:** stornovat celý doklad a vystavit nový na položky, které pacient platí. Do EET jde záporná a nová tržba.

Do EET se odesílá jen storno dokladu, jehož originál byl také odeslán do EET. Storno se odesílá s aktuálním datem a časem, ne s časem původní platby. To odpovídá pravidlům Finanční správy.

1. V seznamu pokladních dokladů vyberte doklad a zvolte **Stornovat**.
2. Vznikne nový doklad se zápornou částkou s aktuálním datem a časem a odešle se do EET.
3. U karty vraťte peníze na kartu na platebním terminálu.

![07_stornovany_doklad_a_zaporny_doklad_se_st.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/07_stornovany_doklad_a_zaporny_doklad_se_st.png>)
V seznamu Příjmové doklady má původní doklad stav **Stornován**. Nový záporný doklad má ve sloupci **Stornovaný dokl.** číslo původního dokladu a ve sloupci Stav odeslání EET stav Odesláno. Storno je vždy celé, částečné storno neexistuje.

## Storno faktury

- **Faktura uhrazená hotově nebo kartou:** fakturu ve stavu Uhrazená nelze stornovat. Vrácení peněz řešte stornem pokladního dokladu, kterým byla uhrazena – do EET se odešle záporná tržba.

# Faktura zaplacená převodem nebo QR kódem v ordinaci

Když pacient zaplatí fakturu převodem nebo QR kódem přímo v ordinaci, evidujete tržbu tlačítkem **Odeslat EET**; pokladní doklad nevzniká a sumy pokladny se nemění.

**Ordinace → Pacient → Stav účtu → část Faktury**

## Odeslat EET

1. Vyberte fakturu s úhradou Bankovním převodem a po jejím výběru v sekci Faktury klikněte na **Odeslat EET** (aktivní hned po vystavení faktury).

![08_seznam_faktur_s_tlacitky_odeslat_eet_a_z.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/08_seznam_faktur_s_tlacitky_odeslat_eet_a_z.png>)
2. Potvrďte dotaz „Pacient zaplatil převodem na místě v ordinaci – odeslat tržbu do EET?“.
3. Vyberte **pokladnu** (nabízejí se jen EET pokladny, ke kterým máte právo přístupu).
4. Zkontrolujte **datum a čas platby** – vyplní se automaticky aktuálním datem a časem. Pokud pacient platil dříve, zadejte skutečný čas platby.

![09_dialog_odeslat_eet_vyber_pokladny_a_datu.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/09_dialog_odeslat_eet_vyber_pokladny_a_datu.png>)
5. Tržba se odešle na celou částku faktury. Stav faktury se nemění.
6. Po připsání peněz na účet klikněte jako dříve na **Uhradit**. Do EET se už nic neposílá.

## Zrušit EET

Při nesprávné evidenci platby (např. pokud pacient tvrdil, že zaplatil na místě, ale peníze nepřišly), klikněte na **Zrušit EET** a potvrďte. Odešle se záporná tržba přes stejnou pokladnu. **Faktura se nestornuje** a zůstává neuhrazená.

![10_seznam_faktur_tlacitko_zrusit_eet.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/10_seznam_faktur_tlacitko_zrusit_eet.png>)

## *Příklady situací v ambulanci (faktura na 1 000 Kč)*

1. ***Pacient zaplatí z domova:** po připsání peněz jen Uhradit. Do EET se nic neodesílá.*
2. ***Pacient zaplatí QR kódem v ordinaci:** stiskněte Odeslat EET, po připsání peněz Uhradit. V EET je 1 000 Kč, faktura je uhrazená.*
3. ***Platba, kterou pacient provedl v ordinaci, nebyla při kontrole připsána na účet:** po Odeslat EET stiskněte Zrušit EET. V EET je celkem 0 Kč (odešle se záporná tržba), faktura zůstává neuhrazená.*

   - *Pokud pak pacient zaplatí z domova: jen Uhradit, v EET zůstává 0 Kč.*
   - *Pokud pak pacient zaplatí znovu v ordinaci: znovu Odeslat EET a po připsání Uhradit. V EET je 1 000 Kč.*

## Kdy jsou tlačítka aktivní

- **Odeslat EET:** faktura je neuhrazená a tržba ještě nebyla odeslána nebo byla zrušena.
- **Zrušit EET:** tržba je odeslána a faktura je neuhrazená.
- Po úhradě faktury jsou obě tlačítka neaktivní.

Stav tržby vidíte v seznamu faktur ve sloupci Stav odeslání EET: Neodesláno / Odesláno / Čeká / Chyba / Zrušeno.

## Storno faktury s úhradou převodem

- **Tržba byla odeslána tlačítkem Odeslat EET:** při stornu se Galen zeptá „K faktuře je v EET evidovaná tržba. Odeslat zápornou tržbu?“. **Ano** = odešle se záporná tržba. **Ne** = tržba zůstane v EET evidovaná.
- **Tržba nebyla odeslána:** storno proběhne jako dříve, do EET se nic neodesílá.

# Výpadky a chyby

Při výpadku nemusíte provoz ukončit: když nefunguje služba EET, Galen tržby dopošle sám; když nefunguje Galen, platby si můžete přes Galen odeslat na FS dodatečně.

Finanční správa má pravidelné servisní okno ve čtvrtek 20:00–6:00; tržby v té době počkají ve stavu Čeká, poté je Galen automaticky odešle znovu.

## Dodatečný zápis platby (Galen nebyl dostupný)

1. Během výpadku si každou platbu evidujte: **datum a čas, částku, pacienta, způsob (hotově / kartou / QR na místě s číslem faktury)**.
2. Jakmile Galen znovu funguje, zapište do něj každou poznamenanou platbu samostatně. Udělejte to ještě před uzávěrkou pokladny:

   - **hotově / kartou:** dialog Platba → přepište datum a čas na skutečný čas platby → Galen zobrazí upozornění, že se platba zapisuje zpětně → do pole **Důvod dodatečného zápisu** napište důvod (např. „výpadek internetu 2. 11. 8:30–10:45“);
   - ![11_dialog_platba_se_zpetnym_datem_a_polem_d.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/11_dialog_platba_se_zpetnym_datem_a_polem_d.png>)
      **QR / převod na místě:** u faktury Odeslat EET → přepište datum a čas na skutečný čas platby → do pole **Důvod dodatečného zápisu** napište důvod (faktura ještě nesmí být uhrazená).
   - ![12_dialog_odeslat_eet_se_zpetnym_datem_a_po.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/12_dialog_odeslat_eet_se_zpetnym_datem_a_po.png>)
3. Při delším výpadku si uschovejte doklad o poruše (např. potvrzení poskytovatele internetu nebo dodavatele elektřiny).

- Pole Důvod dodatečného zápisu se zobrazí, když zadáte čas platby zpětně. Není povinné, ale doporučujeme ho vyplnit – slouží jako podklad pro případnou kontrolu Finanční správy. Do EET se neodesílá.
- Datum nesmí být v budoucnosti ani v již uzavřeném dni (po uzávěrce pokladny).
- Platí jen pro EET pokladnu; pokladna bez EET funguje beze změny.

## Stavy odeslání

- **Odesláno** – tržba přijata, doklad má POK.
- **Čeká** – Galen tržbu automaticky odesílá znovu a znovu, dokud se odeslání nepodaří.
- **Chyba** – Finanční správa tržbu odmítla (důvod je v Logu EET). Opravte nastavení a v seznamu Příjmové doklady klikněte na Odeslat.

# Přehledy a kontrola

## Log EET

**Komunikace → Log → záložka EET**

![13_komunikace_log_eet.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/13_komunikace_log_eet.png>)

## Dostupnost služby EET

Dostupnost služby EET ověříte přes ikonu zeměkoule → dialog Stav připojení → záložka **Test komunikace** → u řádku **Finanční správa (EET 2.0)** klikněte na **Ověřit**. Při úspěchu se zobrazí „Test komunikace proběhl úspěšně“. Pokud služba dostupná není, tržby teď nelze odeslat a Galen je dopošle později. Ověření bude zprovozněno od 1. 1. 2027.

![14_zemekoule_stav_pripojeni_test_komunikace.png](<../../../pages/FONS GALEN/Finance a účetnictví/EET 2.0 – Elektronická evidence tržeb/assets/14_zemekoule_stav_pripojeni_test_komunikace.png>)
> [!info]
> **Poznámka:** Přehled tržeb, které eviduje Finanční správa, najdete v DIS+ v části Evidence tržeb.

# Každoroční obnova certifikátu

Pokladní certifikát platí 366 dní a Galen ho obnovuje automaticky: 21 dní před koncem platnosti sám vyřídí nový certifikát u CA EET a uloží ho, takže evidence tržeb pokračuje bez přerušení. Automatickou obnovu zajišťuje volba **Automaticky obnovovat certifikát**, která je ve výchozím stavu zapnutá; při nastavování certifikátu ji můžete odškrtnout.

Pokud automatickou obnovu vypnete, Galen vás 30 dní před koncem platnosti upozorní (barevně u platnosti certifikátu, po expiraci červeně) a certifikát obnovíte ručně:

1. V DIS+ vygenerujte nový pokladní certifikát (.p12 + heslo).
2. V Galenu ho nahrajte na stejné místo jako původní (Společnost / Podřízená společnost / Pokladna → Certifikát → Nastavit).
3. Spusťte Test komunikace EET.

# Kontakty

- Oficiální web EET: [eet.gov.cz](https://eet.gov.cz)
- Infolinka Finanční správy: 953 109 109, epodpora@fs.gov.cz
- MOJE daně / DIS+: [mojedane.gov.cz](https://mojedane.gov.cz)
- Helpdesk FONS Galen – pomoc s nastavením pokladny či dodatečným zápisem plateb.
