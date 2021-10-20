# Bevezetés
A feladat egy olyan online áruház készítése, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszernek két nagy egységből kell felépülnie, egy szerverből és egy kliensből. A két egység közti kommunikáció HTTPS protokollon keresztül, REST API-val fog megvalósulni. A szervert (backendet) **ASP.NET Core 3.1**-ben valósítjuk meg, mely képes használni a külön komponensként elkészítendő C++ CAFF parser-t. A kliens elkészítéséhez **Angular 12**-t (HTML, CSS, TypeScript) kívánunk használni, hiszen ezzel a technológiával ma már minden platform lefedhető. Készíthető belőle klasszikus webalkalmazás/weboldal, de asztali- vagy mobil alkalmazássá is csomagolható a PWA, Cordova, Electron, Ionic technológiák ismeretével.

# Követelmények
## Funkcionális követelmények

A legfőbb funkcionális követelmények a feladat leírásában megjelennek, azonban érdemes ezeket néhány helyen pontosítani és kiegészíteni az egyértelműség kedvéért. A teljes követelménylista az alábbi.

### Szöveges leírás

* A rendszerben legyen három jogosultsági szint: felhasználó, bejelentkezett felhasználó és adminisztrátor

* A felhasználóknak tudniuk kell regisztrálni teljes nevük, email címük, egy általuk választott egyedi felhasználónév és egy jelszó megadásával
* A felhasználóknak tudniuk kell belépni email címük és jelszavuk megadásával ha korábban már regisztráltak fiókot maguknak

* A bejelentkezett felhasználóknak tudniuk kell mindent amit a felhasználók tudnak
* A bejelentkezett  felhasználóknak tudniuk kell a CAFF fájlokat böngészni
* A bejelentkezett felhasználóknak tudniuk kell CAFF fájlt feltölteni, melyhez cimkéket is rendelhet, ami alapján kereshető a CAFF fájl
* A bejelentkezett felhasználóknak tudniuk kell az általuk feltötött CAFF fájl cimkéit bővíteni (hozzáadás) és ritkítani (törlés)
* A bejelentkezett felhasználóknak tudniuk kell az általuk feltötött CAFF fájlt törölni
* A bejelentkezett felhasználóknak tudniuk kell CAFF fájlt letölteni
* A bejelentkezett felhasználóknak tudniuk kell CAFF fájlt keresni cimkék alapján
* A bejelentkezett felhasználóknak tudniuk kell CAFF fájlhoz megjegyzést hozzáfűzni
* A bejelentkezett  felhasználóknak tudniuk kell egy CAFF fájlhoz korábban hozzáfűzött megjegyzésüket törölni

* Az adminisztrátoroknak tudniuk kell mindent amit a bejelentekzett felhasználók tudnak
* Az adminisztrátoroknak tudniuk kell a bármelyik bejelentekzett felhasználó által feltöltött CAFF fájl cimkéit bővíteni (hozzáadás) és ritkítani (törlés)
* Az adminisztrátoroknak tudniuk kell a bármelyik bejelentekzett felhasználó által feltöltött CAFF fájlt törölni
* Az adminisztrátoroknak tudniuk kell a bármelyik bejelentekzett felhasználó megjegyzését törölni

### UML Use Case Diagram
![usecase](https://github.com/amadehegedus/cool/blob/main/doc/img/usecase.jpg)

## Biztonsági követelmények és célok

A funkcionális követelmények ismeretében nagy vonalakban fel tudjuk vázolni a rendszert
és annak környezetét. Az Online áruházat nem azonosított felhasználók, azonosított (bejelentkezett) felhasználók és adminisztrátorok használják. A felőlük érkező kéréseket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel (ábrán szaggatott piros vonallal ábrázolva).

![environment](https://github.com/amadehegedus/cool/blob/main/doc/img/environment_of_system.jpg)

Az Online áruház biztonsági követelményei hat nagy kategóriába sorolhatók: CIA és AAA, melyekhez a követelmények az alábbiak.

### Confidentiality (Bizalmasság)

* A bejelentkezett felhasználók és adminisztrátorok csak saját személyes adataikat láthatják
* A bejelentkezett felhasználók és adminisztrátorok a CAFF fájlok böngészése közben láthatják az adott fájlt feltöltő személy felhasználónevét (de más személyes adatát nem)
* A bejelentkezett felhasználók és adminisztrátorok a CAFF fájlokhoz írt megjegyzések megtekintésekor láthatják a megjegyzés írójának felhasználónevét (de más személyes adatát nem)

### Integrity (Integritás)

* A felhasználók csak regisztrálni és bejelentkezni tudnak (így bejelentkezett felhasználóvá válhatnak)
* Csak a bejelentkezett felhasználók és adminisztrátorok képesek a CAFF fájlokat böngészni
* Csak a bejelentkezett felhasználók és adminisztrátorok képesek CAFF fájlokat letölteni
* Csak a bejelentkezett felhasználók és adminisztrátorok képesek CAFF fájlokat feltölteni
* A bejelentkezett felhasználók csak a saját maguk által feltöltött CAFF fájlokat cimkézhetik (hozzáadás és törlés)
* Az adminisztrátorok bármely CAFF fájlt cimkézhetik (hozzáadás és törlés)
* Csak a bejelentkezett felhasználók és adminisztrátorok képesek a CAFF fájlok közt keresni (cimkék alapján)
* Csak a bejelentkezett felhasználók és adminisztrátorok képesek bármely CAFF fájlhoz megjegyzést írni
* A bejelentkezett felhasználók csak a saját maguk által bármely CAFF fájlhoz írt megjegyzéseket törölhetik
* Az adminisztrátorok képesek bármely CAFF fájlhoz írt, bármely megjegyzést törölni
* A bejelentkezett felhasználók csak a saját maguk által feltöltött CAFF fájlt törölhetik
* Az adminisztrátorok bármely CAFF fájlt törölhetik
* A bejelentkezett felhasználók és adminisztrátorok csak saját személyes adataikat módosíthatják

### Availability (Elérhetőség)

* A felhasználók, bejelentkezett felhasználók és adminisztrátorok bármikor és bárhonnan elérhetik a jogosultsági szintjüknek megfelelő funkciókat (időtől és földrajzi helytől függetlenül)

### Authentication (Autentikáció)
* Bármely személy (felhasználó) regisztrálhat saját fiókot magának
* A regisztráció és bejelentkezés kivételével a rendszer minden funkciója csak bejelentkezés után érhető el

### Authorization (Autorizáció)
* Csak az adminisztrátor jogosultsággal rendelkezők törölhetik azokat a CAFF fájlokat, melyeket nem ők töltöttek fel
* Csak az adminisztrátor jogosultsággal rendelkezők törölhetnek vagy adhatnak hozzá cimkét azokhoz a CAFF fájlokat, melyeket nem ők töltöttek fel

### Auditing (Auditálás)
* A bejelentkezett felhasználók és az adminisztrátorok olyan tevékenységeit, melyek az adatbázis tartalmának megváltoztatásával járnak, naplózni kell.

# Threat assessment

## Assetek meghatározása
Fizikai assetekként, ha távoli kommunikációról lenne szó, szükség lenne szervert futtató számítógép(ek)re, adatbázis szerverre, kliens oldali szoftvert futtató gépre, viszont mivel nálunk egy gépről fog futni minden, a helyzet jelentősen egyszerűsödik, és az egyetlen fizikai asset az alkalmazást futtató számítógép lesz.

A use-case-ek alapján háromféle emberi assetet különböztetünk meg, olyan felhasználót, aki még nem jelentkezett be, bejelentkezett felhasználót és adminisztrátort.

A logikai assetek jobb átlátásához az alábbi ábrán látható a rendszer adatfolyam ábrája:

![Data flow diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/dataflow_diagram_threat.png)

Egy felhasználó, aki még nincs bejelentkezve, csak regisztráció és bejelentkezés műveleteket tud végrehajtani, ehhez szükség van egy autentikációs komponensre. Ehhez adatbázisban tároljuk a felhasználók adatait, ami egy logikai assetet jelent.\
Miután bejelentkezett, funkcionális követelmény a fájlokon műveletek végzése, viszont a felhasználó csak meghatározott fájlokon dolgozhat, illetve szerep alapú autorizációval az adminisztrátor láthat mindent, tehát szükség lesz egy hozzáférést ellenőrző komponensre is. Feltöltéskor a fájlokat adatbázisban tároljuk el, címkéket adhatunk hozzájuk, melyek tárolódnak velük. A felhasználó írhat megjegyzéseket is, melyeket hasonlóan, logikai assetként, adatbázisban tárolunk.

## Támadó modell kidolgozása
A támadó modellt a STRIDE elemeit egyesével vizsgálva dolgoztuk ki. Abuse case-eken keresztül az egyes elemek:
#### Megszemélyesítés (Spoofing)
* Egy bejelentkezett felhasználó egy másik felhasználó fájlját akarja módosítani, törölni, stb.
* Egy bejelentkezett felhasználó egy másik felhasználó fájljához akar címkét hozzáadni
* Bejelentkezési token birtokában egy harmadik fél bejelentkezési folyamat nélkül éri el egy felhasználó fájljait
<!-- end list -->
Természetesen megszemélyesítéshez több abuse case is létezik, de az integritás feltételekből ezek kiolvashatóak.
#### Hamisítás (Tampering)
* A támadó hamis adatokat küldhet a szervernek, ami bekerül az adatbázisba
* A támadó megváltoztatja a saját, vagy más felhasználó bejelentkezési tokenjét, ezzel módosítva az adatok elérhetőségét
#### Tevékenységek letagadása (Repudiation)
* Sikeres megszemélyesítést követően nincs bizonyíték arra, hogy megszemélyesítettek egy felhasználót
* Adminisztrátorok műveletei nincsenek követve
#### Információ szivárgás (Information disclosure)
* Egy felhasználó hozzájut egy másik felhasználó személyes adataihoz hibás API implementáció esetén, például egy fájl lekérésekor a kelleténél több adatot visszaküld a szerver
#### Szolgáltatás-megtagadás (Denial of service)
* A támadó rövid időn belül sok felhasználóval próbál belépni kliensoldalon
* A támadó sok szerver kéréssel túlterheli a rendszert.
#### Jogosultsági szint emelése (Elevation of privilege)
* A támadó megváltoztatja a saját, vagy más szerepét az adatbázisban, például SQL injection-nel

## Biztonsági követelmények
A felhasználók bejelentkezéséhez autentikációt kell megvalósítanunk, melyhez a jelszót hashelve és sózva tároljuk.\
Szerep alapú autorizáció szükséges a megszemélyesítési abuse case-ek kivédéséhez, két szerepünk lesz: bejelentkezett felhasználó és adminisztrátor, olyan felhasználóhoz, aki még nem jelentkezett be, nem kell szerepet rendelnünk, ez a default, szerep nélküli működés lesz.\
Adminisztrátorok mindenhez hozzáférnek, így hozzájuk nem kell külön vizsgálni autorizációs feltételeket.

## Biztonsági mechanizmusok
Autentikációhoz a jelszó már hashalve érkezik, a salt mellé lesz tárolva az adatbázisba. Sikeres bejelentkezés után egy jwt bearer tokent kap a felhasználó, mellyel autentikált módon tudja használni az alkalmazást.\
Autorizációhoz az ASP.Net beépített szerep alapú autorizációját használjuk.\
SQL injection kivédését az Entity Framework elvégzi nekünk.\
Letagadás elkerülése ellen minden felhasználói és adminisztrátori folyamatot naplózunk.\
Az API megírásakor szerepektől függően csak a szükséges adatokat adjuk ki.\
A token lehallgatása és későbbi hosszútávú használata ellen, és ezzel a kártékony hatás csökkentése érdekében limitáljuk a tokenek élettartamát.

# Architektúra tervek
## A rendszer struktúrája
![Komponens diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/component.drawio.png)
A rendszer több komponensből épül fel és összesen 11 interfészt nyújt a felhasználók számára:
* **Regisztráció:** Ezen az interfészen keresztül tudnak a felhasználók új felhasználói fiókot regisztrálni.
* **Bejelentkezés:** A felhasználók ezen az interfészen keresztül tudnak a létrehozott fiókba belépni.
* **CAFF böngészés:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül tudják a CAFF fájlokat böngészni.
* **CAFF keresés címke alapján:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül tudnak CAFF fájlt keresni címke alapján.
* **CAFF feltöltés:** Ezen az interfészen keresztül tudnak CAFF fájlokat feltölteni a bejelentkezett felhasználók és az adminisztrátorok.
* **CAFF letöltés:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül képesek CAFF fájlt letölteni.
* **CAFF törlés:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül képesek CAFF fájlt törölni.
* **Címke hozzáadása CAFF-hoz:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül tudják egy CAFF fájl címkéjét bővíteni.
* **Címke törlése CAFF-ról:** A bejelentkezett felhasználók és az adminisztrátorok ezen az interfészen keresztül tudják egy CAFF fájl címkéjét ritkítani.
* **Megjegyzés hozzáadása:** Ezen az interfészen keresztül tudnak a bejelentkezett felhasználók és az adminisztrátorok megjegyzést hozzáadni egy CAFF fájlhoz.
* **Megjegyzés törlése**: Ezen az interfészen keresztül tudnak a bejelentkezett felhasználók és az adminisztrátorok egy CAFF fájlhoz tartozó megjegyzést törölni. 

A felhasználói adatokat a felhasználói adatbázisban tároljuk, ezeknek az  adatoknak a kezelését a különálló Felhasználói adatkezelő komponens végzi. Ehhez hasonló módon a CAFF fájlokat és a megjegyzéseket is a saját adatbázisukban tároljuk és a CAFF fájlkezelő, illetve a Megjegyzés adatkezelő komponensek végzik ezek kezelését. A CAFF fájlokkal kapcsolatos műveleteknél a CAFF fájlkezelőnek szüksége van a felhasználó azonosítójára, így interfészt hozunk létre ennek átadására. Szintén szükségesek lehetnek számára a CAFF fájlokra vonatkozó megjegyzések, ezeket is egy interfészen keresztül kérdezheti le a Megjegyzés adatkezelőtől. A komponensek egyes tevékenységeket tilthatnak vagy engedélyezhetnek a szerepkörtől függően, így azt egy erre dedikált interfészen kérdezhetik le a Felhasználói adatkezelőtől. A megjegyzésekkel kapcsolatos műveletekhez szükséges lehet egy CAFF fájl azonosítója vagy annak tulajdonosa, ezeket egy-egy interfészen keresztül kérdezheti le a Megjegyzéskezelő komponens. Mindhárom adatkezelő komponens naplózza az elvégzett tevékenységeket, a bejegyzések pedig a Napló adatbázisban tárolódnak el.

A rendszer komponens diagramján az UMLsec segítségével jelenítettünk meg biztonsági követelményeket, ez látható a következő ábrán:
![Komponens diagram UMLsec kiterjesztéssel](https://github.com/amadehegedus/cool/blob/main/doc/img/component_umlsec.drawio.png)
A rendszer szempontjából kritikus fontosságú erőforrások az adatbázisok. A felhasználói jelszavaknak titkosnak kell lenniük, valamint a szerepköröket, a CAFF fájlokat, a megjegyzéseket és a naplóbejegyzéseket csak megfelelő jogosultsággal szabad módosítani. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

## Regisztráció
![Regisztráció szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/register_seq.drawio.png)

## Bejelentkezés
![Bejelentkezés szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/login_seq.drawio.png)

## CAFF böngészés
![Böngészés szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/get_seq.drawio.png)

## CAFF keresés címke alapján
![Keresés címke alapján szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/search_seq.drawio.png)

## CAFF feltöltés
![Feltöltés szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/upload_seq.drawio.png)

## CAFF letöltés
![Letöltés szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/download_seq.drawio.png)

## CAFF törlés
![Törlés szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/delete_seq.drawio.png)

## Címke hozzáadása CAFF-hoz
![Címke hozzáadás szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/add_tag_seq.drawio.png)

## Címke törlése CAFF-ról
![Címke törlése szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/delete_tag_seq.drawio.png)

## Megjegyzés hozzáadása
![Megjegyzés hozzáadása szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/add_comment_seq.drawio.png)

## Megjegyzés törlése
![Megjegyzés törlése szekvencia diagram](https://github.com/amadehegedus/cool/blob/main/doc/img/delete_comment_seq.drawio.png)

# Tesztelési terv

A szerveroldalt két jól elkülönülő egységre bonthatjuk tesztelési szempontból. Az egyik egység az ASP.NET WebAPI soultion, a másik pedig a C++ CAFF parser.

Az ASP.NET-es projekthez unit teszteket fogunk írni, melyekkel a működés helyességét ellenőrizzük. Ezekkel kívánjuk bizonyítani, hogy a rendszer az UML Use Case- és szekvenciadiagramokon leírtaknak megfelelően működik. Emellett statikus analízist is fogunk végezni a forráskódon a SonarQube segítségével. Ez az eszköz képes egyszerű bug-ok és biztonsági problémák feltárására, valamint a kód minőségének meghatározására is.

A natív parser memóriakezelés szempontjából igen kritikus része a rendszernek, ezért annak tesztelésére Valgrindot fogunk használni, ami egy dinamikus analízis eszköz. Ez képes detektálni a memóriakezeléssel és szálkezeléssel kapcsolatos hibákat egyaránt. A parser különféle véletlenszerű bemenetekre adott válaszát AFL-el (American fuzzy lop) fogjuk ellenőrizni, mely nagy számú random karaktersorozatok generálásával képes hibákat felfedni. Emellett pedig használni fogjuk itt is a SonarQube-ot.

Kliensoldalon a statikus analízisre, a kódminőség ellenőrzésére, valamint az esetleges bug-ok és biztonsági problémák feltárására szintén SonarQube-ot fogunk használni, hiszen ez az eszköz a TypeScript nyelvet is támogatja. Emellett az npm-audit és a snyk eszközök eredményét is megvizsgáljuk, hiszen ezek kifejezetten sebezhetőségekre figyelmeztetnek. A saját forráskódunk mellett a dependenciák sebezhetőségeit, biztonsági problémáit is felderíthetjük. A kliensoldali alkalmazás unit tesztelésére Jasmine-t és Karma-t fogunk használni.