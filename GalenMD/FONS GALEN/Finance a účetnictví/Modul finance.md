---
title: "Modul finance"
version: 4
updated_at: 2026-12-11
source: https://stapro-galen.atlassian.net/wiki/spaces/fg/pages/50167847
---

# Modul finance

V modulu Finance lze z pozice Správce vést celkovou správu pokladen a finančních toků.

## **Pokladna**

Je možné provádět pokladní uzávěrku k určenému datu, tisk pokladní knihy, zadat nový příjem či výdej z pokladny.

![image-20250619-073004.png](<../../../pages/FONS GALEN/Finance a účetnictví/Modul finance/assets/image-20250619-073004.png>)

### **Pokladní doklady**

V sekci Pokladní doklady lze filtrovat a tisknout zavedené pokladní doklady. Horní část okna zobrazuje jednotlivé doklady a po označení požadovaného řádku s pokladním dokladem se v dolní části okna zobrazuje obsah dokladu, tedy položky na dokladu uvedené.

![image-20250619-073032.png](<../../../pages/FONS GALEN/Finance a účetnictví/Modul finance/assets/image-20250619-073032.png>)

### **Faktury**

Oddíl faktury je strukturován stejně jako oddíl Pokladny. Lze filtrovat Faktury dle různých kritérií, které uživatel zadá do filtru. Poté lze vyhledané faktury prohlížet či tisknout.

### **Pohledávky**

V oddíle pohledávky najdeme všechny vystavené doklady, které nejsou ještě zaplacené. Pohledávky lze v na tomto místě také jednotlivě nebo hromadně zaplatit.

**Storno pokladního dokladu**
Pokladní doklad nelze přepsat ani smazat, opravuje se stornem. Při stornu (tlačítko **Stornovat** v seznamu pokladních dokladů) se původní doklad převede do stavu **Stornován** a systém automaticky vytvoří **nový záporný doklad** na stejnou částku s aktuálním datem a časem. Ve sloupci **Stornovaný dokl.** je u něj uvedeno číslo původního dokladu.

- Platí pro všechny pokladny (s EET i bez EET) a pro příjmové i výdajové doklady.
- Storno je vždy celé a každý doklad lze stornovat jen jednou.
- U příjmového dokladu se vytvoří i záporné závazky, takže se vyrovná dluh pacienta. Faktura uhrazená stornovaným dokladem se vrátí do stavu Pořízená (sama se nestornuje).
- Původní doklad zůstává ve stavu pokladny ve svém období, záporný doklad se započte ke dni storna. Uzavřené období se tak stornem nezmění.
- Je-li pokladna uzavřena uzávěrkou až do aktuálního okamžiku, storno není možné.
- Na EET pokladně se záporný doklad odešle do EET, pokud byl do EET odeslán i původní doklad (viz stránka EET 2.0).
