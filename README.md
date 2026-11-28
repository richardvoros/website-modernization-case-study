# Üzleti igényektől az élesítésig
## Amikor a kevesebb funkcionalitás jobban szolgálja az üzleti folyamatot

**Esettanulmány | Business Analysis · Process Improvement · IT-rendszerszervezés**  
Élesítés: 2026. november 28. | Üzleti hatás: mérés alatt

## 1. Kiindulási helyzet – AS-IS

A vállalkozás a termékei bemutatására WordPress-alapú webáruház-technológiát használt. Az értékesítés támogatására külön online rendelési felületet is bevezetett, amelyet a közösségi médiában népszerűsített.

A tulajdonosi tapasztalat alapján a külön rendelési felület nem eredményezett tényleges vásárlást. A vevők ehelyett visszatérő vásárlóként, közvetlen üzenetben vagy telefonon jelentkeztek. Az értékesítés alapja a személyes egyeztetés maradt.

**Az informatikai rendszer funkcionalitása meghaladta a tényleges üzleti folyamat igényeit.** A webáruház fenntartása helyett a működő kapcsolattartási csatornákat kellett támogatni.

Ez kvalitatív megállapítás, nem teljes körű konverzióanalitika. Konkrét pénzügyi és ügyféladatokat az esettanulmány nem közöl.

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

A táblázat utólagos kvalitatív összefoglaló, nem korábban számszerűsített pontozás. A statikus HTML/CSS/JavaScript megoldás mellett döntöttem. A kompromisszum: nincs CMS-szerkesztő, így a tartalmi változtatások fájlszerkesztést és verziókezelést igényelnek. Nem kellett új fizetős szolgáltatást bevezetni.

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

A követelményeket iteratív fejlesztés, tulajdonosi visszajelzések és ismételt auditok alapján pontosítottam a V24-es éles változatig.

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

## 6. Minőségbiztosítás és migráció

A történeti Search Console-export 35 URL-jét besoroltuk: 12 meglévő oldal, 15 célzott átirányítás, 7 megszűnt tartalom, 1 külön kezelendő dokumentum. Az átirányítások célja a releváns tartalom elérése, nem minden régi URL automatikus főoldalra irányítása.

Elkülönített tesztkörnyezetben ellenőriztük a mobilnézetet, a kalkulációt, a kapcsolatfelvételt és a külső térkép hozzájárulás-kezelését. Az átállást teljes mentés, archívum-integritás ellenőrzése és visszaállítási terv előzte meg. A teljes adatbázis-visszaállítás próbája nem történt meg.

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
| Éles változat | V24, 2026. november 28. |
| Bemutatott mézfajták | 5 |
| Webhelytérkép URL-jei | 15 |
| Történeti SEO URL-leltár | 35 besorolt URL |
| Éles HTTP-mintatesztek | 200 főoldal, 2 célzott 301, 1 szándékos 410 |
| Search Console | Sitemap beküldve, főoldal indexelése kérelmezve |
| Új fizetős szolgáltatás | Nem került bevezetésre |

A 35 URL besorolása nem teljes körű éles HTTP-teszt. Az indexelési kérelem nem garantálja az indexelést. Az üzleti eredményesség még nem igazolt.

## 8. Utókövetés és mérési terv

7, 14 és 28 nappal az élesítés után tervezett ellenőrzések: keresési megjelenések, kattintások, CTR, átlagos pozíció, indexelési állapot és feltérképezési hibák. Üzleti szinten az érdeklődések, tényleges vásárlások és fenntartási ráfordítások összesített mérése indokolt. A korábbi tulajdonosi tapasztalat nem helyettesíti a hiteles analitikai bázist.

## 9. A megvalósított rendszer

**[vorosmez.hu – az éles weboldal megtekintése](https://vorosmez.hu/)**

A nyilvános esettanulmány nem tartalmaz ügyféladatokat, belső auditokat, üzemeltetési konfigurációkat, biztonsági mentéseket vagy hatósági dokumentumokat. A weboldal hivatkozása révén a vállalkozás azonosítható.

## Zárógondolat

**Nem egy modernebb webáruház létrehozása volt a cél, hanem annak felismerése, hogy az üzleti folyamatnak valójában nincs szüksége webáruházra. A fejlesztés értékét nem a hozzáadott funkciók száma, hanem az üzleti igényekhez való illeszkedés adja.**
