# Üzleti igényektől az élesítésig
## Amikor a kevesebb funkcionalitás jobban szolgálja az üzleti folyamatot

**Esettanulmány | Business Analysis · Process Improvement · IT-rendszerszervezés**  
Élesítés: 2026. november 28. | Üzleti hatás: mérés alatt

> **Szakmai folytatás – 2026. december 11.**  
> [Az élesítéstől a folyamatos fejlesztésig – adatvezérelt SEO, minőségbiztosítás és üzleti kockázatkezelés (HU / EN)](SEO_UPDATE_2026-12-11.md)
>
> Az élesítést követő audit, célzott hibajavítás és mérési keretrendszer bemutatása.

## 1. Kiindulási helyzet – AS-IS

A vállalkozás a termékei bemutatására WordPress-alapú webáruház-technológiát használt. Az értékesítés támogatására külön online rendelési felületet is bevezetett, amelyet a közösségi médiában népszerűsített.

A tulajdonosi tapasztalat alapján a külön rendelési felület nem eredményezett tényleges vásárlást. A vevők ehelyett visszatérő vásárlóként, közvetlen üzenetben vagy telefonon jelentkeztek. Az értékesítés alapja a személyes egyeztetés maradt.

**Az informatikai rendszer funkcionalitása meghaladta a tényleges üzleti folyamat igényeit.** A webáruház fenntartása helyett a működő kapcsolattartási csatornákat kellett támogatni.

A következtetés a tényleges értékesítési tapasztalatokon és a vásárlói szokások megfigyelésén alapul. Konkrét pénzügyi és ügyféladatokat az esettanulmány nem közöl.

## 2. Célállapot – TO-BE

A cél nem egy másik webshop létrehozása, hanem egy könnyen használható, fenntartható, a tényleges vásárlói magatartást támogató weboldal kialakítása volt.

```mermaid
flowchart TB
 subgraph ASIS["AS-IS – korábbi rendszer"]
 A["Webáruház-alapú termékbemutatás"] --> B["Külön rendelési felület"]
 S["Közösségi média"] --> B
 B --> C["Nem eredményezett vásárlást"]
 D["Visszatérő vásárlók"] --> F["Személyes egyeztetés és értékesítés"]
 E["Üzenet / telefon"] --> F
 end
 subgraph TOBE["TO-BE – újratervezett rendszer"]
 G["Termékbemutatás és árkalkuláció"] --> H["Telefon"]
 G --> I["Üzenet"]
 G --> J["E-mail"]
 H --> K["Személyes egyeztetés és értékesítés"]
 I --> K
 J --> K
 end
```

A folyamatábra a megfigyelt korábbi működést és a tervezett új ügyfélutat különíti el. Az új oldal üzleti hatását még mérni kell.

## 3. Döntés-előkészítés

| Szempont | Webshop | Egyszerűsített CMS | Statikus oldal |
|---|---|---|---|
| Közvetlen kapcsolatfelvétel | Megoldható | Megoldható | Megoldható |
| Nem szükséges webshop-funkciók | Megmaradhatnak | Kivezethetők | Elhagyhatók |
| Üzemeltetési összetettség | Magasabb | Közepes | Alacsonyabb |
| Tartalommódosítás | Adminisztrációs felület | Adminisztrációs felület | HTML-szerkesztés |
| Adatbázis-függőség | Van | Van | Nincs az új weboldal futtatásához |

A táblázat a három technológiai megoldást hasonlítja össze az üzleti és üzemeltetési szempontok alapján.

**A technológiai döntés:** A statikus HTML/CSS/JavaScript megoldás mellett döntöttem.

**Előnyei:**

- Költséghatékony üzemeltetés, új fizetős szolgáltatás bevezetése nélkül.
- Kevesebb karbantartási és rendszerfrissítési feladat.
- Egyszerűbb informatikai architektúra.
- A weboldal adatbázis és szerveroldali alkalmazás nélkül működik, így csökken a potenciális támadási felület.

**Kompromisszum:** A tartalmi változtatások közvetlen fájlszerkesztést és tudatos verziókezelést igényelnek.

## 4. Követelményekből megvalósítás

| Üzleti követelmény | Megoldás | Ellenőrzési szempont |
|---|---|---|
| Működő ügyfélcsatornák támogatása | Telefon, e-mail, Messenger | Kapcsolatfelvétel, külső felhasználói próba |
| Egyszerű termékválasztás | Öt mézfajta, kiszerelések, egységárak | Tartalmi és mobilnézeti ellenőrzés |
| Ár- és mennyiségtervezés | Interaktív kalkulátor, részösszegek, PDF árlista | Számítási mintateszt, mobilos használat |
| Egyértelmű értékesítés | Szállítási és átvételi feltételek, nem kötelező érdeklődés | Szöveges felülvizsgálat |
| Adatvédelmi és egyéb előírások figyelembevétele | Tájékoztatók, termékinformációk, térkép-hozzájárulás | Tartalmi audit és hozzájárulási próba |
| Meglévő keresőforgalom megőrzése | URL-leltár, célzott átirányítás, sitemap | HTTP-mintateszt, Search Console |
| Ellenőrizhető átállás | Tesztkörnyezet, mentés, visszaállítási terv | Mentés-integritás, éles ellenőrzés |

### A fejlesztés folyamata

A fejlesztést nem egyszeri feladatként, hanem egymásra épülő, folyamatosan ellenőrzött lépések sorozataként valósítottam meg.

- **Követelmények meghatározása:** az üzleti igények, a vásárlói szokások és az üzemeltetési elvárások összegyűjtése.
- **Tervezés:** a weboldal szerkezetének, funkcióinak és felhasználói útvonalainak kialakítása.
- **Megvalósítás:** a funkciók fokozatos beépítése, a változtatások dokumentálása és verziókövetése.
- **Ellenőrzés:** az elkészült változatok funkcionális, tartalmi, technikai és adatvédelmi felülvizsgálata.
- **Folyamatos fejlesztés:** a feltárt hibák javítása, a szükségtelen funkciók eltávolítása és a felhasználói élmény javítása.
- **Élesítés:** a tesztelt megoldás bevezetése előre meghatározott átállási és visszaállítási terv alapján.

A fejlesztés több egymásra épülő változaton keresztül jutott el a V24-es éles kiadásig. Minden fejlesztési szakasz célja az volt, hogy a rendszer egyre pontosabban illeszkedjen a tényleges üzleti igényekhez.

### 4.1. Termékbemutatás és felhasználói élmény

![Az új főoldal asztali nézetben](fooldal.png)

*1. ábra – Az új főoldal: áttekinthető termékkínálat, közvetlen kapcsolatfelvétel és egységes arculat.*

![Részletes termékoldal](termekoldal.png)

*2. ábra – Termékoldal: termékinformációk, kiszerelésenkénti árak, egységárak és kapcsolatfelvételi lehetőségek.*

### 4.2. Az ügyféligény összeállításának támogatása

![Ár- és tömegkalkulátor kitöltött tesztpéldával](kalkulator.png)

*3. ábra – Interaktív kalkulátor: tételenkénti részösszegek, teljes nettó tömeg és tájékoztató végösszeg. A képen fiktív tesztadat szerepel; nem tényleges vásárlás. Az összeállított üzenet a személyes egyeztetést támogatja, nem automatikus rendelés.*

### 4.3. Mobilhasználat

<img src="mobilnezet.png" alt="Mobilnézet közvetlen kapcsolatfelvételi gombokkal" width="360">

*4. ábra – Mobilra optimalizált tartalom és folyamatosan elérhető hívás-, SMS- és Messenger-gombok.*

A képernyőképek az élesítéskori állapotot szemléltetik; az árak és a tartalmak később változhatnak.

## 5. Jogi, adatvédelmi és szabályozási követelmények

A fejlesztés során kiemelt figyelmet fordítottam a vonatkozó jogszabályi, adatvédelmi és fogyasztóvédelmi követelmények azonosítására és figyelembevételére. Ezek külön munkaterületet képeztek, a funkciók, adatáramlások és tartalmak tervezésének részeként.

- **Adatvédelem és adatminimalizálás:** adatkezelési célok, adatkategóriák, kapcsolattartási csatornák, külső szolgáltatók és érintetti jogok áttekintése; a tájékoztató pontosítása. A szükségtelen regisztráció, kosár és online fizetési funkció elhagyása csökkenti a weboldalon közvetlenül kezelt adatok körét. Az e-mailes és üzenetküldési kapcsolattartás továbbra is adatkezeléssel jár.
- **Hozzájárulás kezelése:** külső térképszolgáltatás betöltésének szabályozása. Mintavételes hálózati próba elutasítás, elfogadás és visszavonás esetén.
- **Fogyasztói tájékoztatás:** az érdeklődés és a vásárlás elkülönítése, fizetési, átvételi, kiszállítási, panaszkezelési és elállási tájékoztatás felülvizsgálata. A szerződéskötés körülményeinek jogi értékelése külön ellenőrzési pont.
- **Élelmiszer-tájékoztatás:** a termékjellemzők, eredet és egészségre vonatkozó állítások felülvizsgálata; kifogásolható állítások eltávolítása. A fizikai címkék ellenőrzése külön munkaterület.
- **Ártranszparencia:** a kiszerelésenkénti árak és egységárak megjelenítése, kalkulátor és árlista összhangja.
- **Üzemeltetői átláthatóság:** impresszum, nyilvántartási információk és nyilvános hatósági kereső elérhetősége.
- **Információbiztonság:** biztonságos adatkapcsolat, védelmi intézkedések, elkülönített tesztelés és dokumentált változáskezelés.

A cél a követelmények tudatos kezelése és a kockázatok csökkentése volt. Egyes szolgáltatói és jogi kérdések további tisztázást igényelnek. Ez nem teljes körű jogi audit vagy megfelelőségi tanúsítás.

## 6. Minőségbiztosítás és a keresőben elért pozíciók megőrzése

A weboldal korszerűsítésének egyik kiemelt követelménye volt, hogy az új rendszer bevezetése során lehetőség szerint ne veszítsük el a Google keresőjében korábban elért pozíciókat és a meglévő keresőforgalmat.

Egy weboldal teljes technológiai átalakítása ugyanis nemcsak fejlesztési feladat, hanem üzleti kockázatot is jelenthet.

### A keresőoptimalizálási értékek megőrzése

Az átállás előkészítése során az alábbi feladatokat végeztem el:

- A Google Search Console korábbi adatainak elemzése.
- A keresőben korábban megjelent 35 weboldalcím összegyűjtése és egyenkénti besorolása.
- A régi és az új weboldal tartalmainak összehasonlítása.
- A megváltozott weboldalcímek célzott átirányítása a megfelelő új tartalmakra.
- A megszűnt termékoldalak szabályozott kivezetése.
- Az új weboldal keresőoptimalizálási beállításainak kialakítása.
- Az új webhelytérkép elkészítése és beküldése a Google részére.

A 35 korábbi weboldalcím besorolása: 12 meglévő oldal, 15 célzott átirányítás, 7 megszűnt tartalom és 1 külön kezelendő dokumentum.

### Minőségbiztosítás és tesztelés

Az új rendszer fejlesztése és ellenőrzése az éles weboldaltól elkülönített tesztkörnyezetben történt.

Az ellenőrzések kiterjedtek a mobilos megjelenésre, az árkalkulátor működésére, a kapcsolatfelvételi lehetőségekre, az adatvédelmi beállításokra és a weboldalak közötti átirányításokra.

A feltárt hibák javítása után ismételt ellenőrzések következtek.

### Ellenőrzött átállás az új rendszerre

Az élesítést teljes biztonsági mentés, a mentés sértetlenségének ellenőrzése és visszaállítási terv előzte meg.

A korábbi rendszer megőrzésével előkészítettük a visszaállítás lehetőségét. A teljes adatbázis-visszaállítás gyakorlati próbája azonban nem történt meg.

Az élesítést követően ellenőriztem az új weboldal elérhetőségét, a kiválasztott régi weboldalcímek átirányítását és a Google feltérképezéséhez szükséges beállításokat.

**A cél nem pusztán az új rendszer sikeres bevezetése volt, hanem a korábban felépített digitális értékek megőrzése és az átállásból eredő üzleti kockázatok minimalizálása.**

A fejlesztési folyamat fő lépései:

```mermaid
flowchart LR
 A["Helyzetelemzés"] --> B["Követelmények"]
 B --> C["Döntés és tervezés"]
 C --> D["Fejlesztés"]
 D --> E["Audit és teszt"]
 E -->|Javítás| D
 E --> F["Mentés és élesítés"]
 F --> G["Mérés és visszacsatolás"]
```

A fejlesztésben AI-támogatást alkalmaztam az elemzéshez, dokumentáláshoz és fejlesztéshez; a követelményeket, döntéseket és elfogadást tulajdonosi ellenőrzés irányította.

## 7. Eredmények

| Mutató | Igazolt állapot |
|---|---|
| Éles változat | V25, 2026. december 11. (eredeti élesítés: V24, november 28.) |
| Bemutatott mézfajták | 5 |
| Webhelytérkép URL-jei | 15 |
| Történeti SEO URL-leltár | 35 besorolt URL |
| Éles HTTP-mintatesztek | 200 főoldal, 2 célzott 301, 1 szándékos 410 |
| Search Console | Sitemap beküldve, főoldal indexelése kérelmezve |
| Új fizetős szolgáltatás | Nem került bevezetésre |

A 35 URL besorolása nem teljes körű éles HTTP-teszt. Az indexelési kérelem nem garantálja az indexelést. Az üzleti eredményesség még nem igazolt.

## 8. Utókövetés és eredményesség mérése

Az új rendszer élesítése önmagában még nem igazolja a fejlesztés üzleti eredményességét. Ezért előre meghatározott időpontokban ellenőrzöm a weboldal teljesítményét.

### Keresőoptimalizálási mutatók

- A Google keresőjében történő megjelenések száma.
- A keresőből érkező kattintások száma.
- Átkattintási arány (CTR).
- A keresési találatok között elfoglalt átlagos pozíció.
- Az indexelt oldalak száma és a feltérképezési hibák.

### Üzleti és üzemeltetési mutatók

- A weboldalhoz köthető érdeklődések száma.
- A kapcsolatfelvételi csatornák használata.
- Az érdeklődésekből létrejövő vásárlások.
- A weboldal fenntartási költségei.
- A karbantartásra fordított idő.

### Ellenőrzési ütemterv

| Időszak | Ellenőrzés célja |
|---|---|
| 7. nap | Technikai működés, indexelés és az első keresési adatok |
| 14. nap | A keresési teljesítmény változása, esetleges problémák azonosítása |
| 28. nap | Az első négy hét átfogó értékelése, üzleti és technikai következtetések |

A mérések célja annak megállapítása, hogy az egyszerűbb informatikai megoldás mennyire támogatja a tényleges üzleti folyamatokat.

Az eredmények alapján dönthető el, szükség van-e további beavatkozásra, vagy a kialakított rendszer változatlan formában fenntartható.

## 9. A megvalósított rendszer

**[vorosmez.hu – az éles weboldal megtekintése](https://vorosmez.hu/)**

A nyilvános esettanulmány nem tartalmaz ügyféladatokat, belső auditokat, üzemeltetési konfigurációkat, biztonsági mentéseket vagy hatósági dokumentumokat. A weboldal hivatkozása révén a vállalkozás azonosítható.

## Zárógondolat

> [!TIP]
> **Nem egy modernebb webáruház létrehozása volt a cél, hanem annak felismerése, hogy az üzleti folyamatnak valójában nincs szüksége webáruházra.**
>
> **A fejlesztés értékét nem a hozzáadott funkciók száma, hanem az üzleti igényekhez való illeszkedés adja.**
