# Környezet és felépítés
A kliensoldal implementálását Angular 12-ben végeztük, mely az egyik legnépszerűbb komponens alapú framework webalkalmazások készítéséhez. Az Angular egyik legnagyobb előnye, hogy kötött fájlstruktúrát használ, ami miatt nagyon könnyű fejlesztőként bekapcsolódni egy már futó projektbe, hiszen mindegyik azonos (vagy nagyon hasonló) módon néz ki. A kliensoldal struktúrája az alábbi.
* Az `api` mappában a backend [Cool.API](//github.com/amadehegedus/cool/tree/main/src/Cool.API) rétege által biztosított interfészek, valamint az azokra épülő kliensoldali service-ek vannak.
* A `services` mappában a kliensoldali szolgáltatások kaptak helyet. Ilyen például a UserManagementService és a RoleGuardService. Előbbi a kliensoldalon történő felhasználókezelésért felel (pl. token dekódolás, kijelentkezés), utóbbi pedig az Angular Router funkcionalitását egészíti úgy, hogy az aktuálisan bejelentkezett User csak a számára releváns részleteket lássa.
* Az `interceptors` mappában az Interceptor pattern-t megvalósító TokenInterceptor kapott helyet, melynek a feladata, hogy a kliensoldali tárból a tokent kivegye és minden HTTP híváshoz hozzáfűzze.
* A `components` mappában a kliensoldali komponensek vannak, melyek a felasználói felületért felelnek. Minden komponens a következő három fájlból áll: szkript (.ts), dokumentum (.html) és stíluslap (.css/.scss/.saas). A komponensek újrafelhasználhatók, egymásba ágyazhatók, ami csökkenti a duplikáció valószínűségét és javítja a karbantarthatóságot.

# A Frontend és Backend szinkronitása
Mivel a backend és frontend fejlesztése párhuzamosan történt, ezért fontosnak tartottuk azt, hogy a backend legkülsőbb interfészének változását könnyedén át tudjuk emelni a frontendbe. A gyakorlatban ez a DataTransferObject-ek megosztását jelentette, mely nem egy triviális folyamat, hiszen a backend C#-ban íródott, a frontend viszont TypeScript-ben. A megoldást az [OpenAPI](https://github.com/OAI/OpenAPI-Specification) használata jelentette, melyet a [Swagger](https://swagger.io/) által tudtunk használni. Amikor a backendben valamelyik endpoint interfésze megváltozott, akkor elég volt kiadni a következő paracsot: `nswag run /runtime:NetCore31`, mely a szerveroldali API-ból kliensoldali modelleket és service-eket generált.

# Angular Component-ek
* MenuComponent: A képernyő tetején lévő navbar, biztosítja a felhasználóknak a kényelmes navigációt
* CaffCardComponent: Egy CAFF fájl adatait megjelenítő komponens. Látható rajta egy preview, a feltöltő, a feltöltés dátuma, valamint különféle vezérlő gombok a letöltéshez, megjegyzés írásához, stb.
* CaffHolderComponent: Több CaffCardComponent-et összefogó és azokat reszponzív módon megjelenítő komponens
* CaffModalComponent: A CAFF-ok kezelését lehetővé tevő felugró ablak skeleton-ja. Pl. megjegyzések, törlés, címkék kezelése
* LoginComponent: A bejelentkeztető komponens, melyen a sikeres bejelentkezés után a szervertől kapott token-t a lokális tárba helyezi
* RegistrationComponent: A regisztráció folyamatát biztosító komponens
* BrowserComponent: A CAFF fájlok böngészését lehetővé tevő komponens. Tartalmaz egy keresőmezőt és egy CaffHolderComponent-et
* UploaderComponent: A CAFF fájlok feltöltését végző komponens.
* ProfileComponent: A bejelentkezett felhasználó által feltöltött CAFF fájlokat megjelenítő komponens. A BrowserComponent-hez hasonlóan ez is keresőmezőt és CaffHolder-t tartalmaz, de itt a felhasználó a saját CAFF fájljait tudja menedzselni is (törlés, címkék módosítása, stb.)

# Statikus analízis
## Sonar Qube
Az alábbi képen látható, hogy sikerült a kliensoldali forráskódot megfelelő formájúra hozni, amiben a SonarQube sem talál semmiféle hibát. A Swagger által generált fájlt azonban a kliensoldali statikus analízisből kizártuk, hiszen arra semmiféle ráhatásunk nincs. Ha a benne megtalált problémákat, code smell-eket nincs értelme javítani, hiszen a következő generáláskor a változtatásaink úgyis elvesznek. A Security Hotspots csoportban a SonarQube jelezte, hogy a JavaScript-ben lévő pszeudorandom generátor nem valódi véletlenszám generátor, azonban nálunk ez nem jelentett biztonsági szempontból problémát, hiszen az csupán salt-ot generál a jelszavakhoz.
![sonar_frontend_image](https://github.com/amadehegedus/cool/blob/main/doc/img/sonar_final.png)
### Aktivitás (Issues)
![sonar_frontend_image](https://github.com/amadehegedus/cool/blob/main/doc/img/frontend_sonar_activity_issues.png)
### Aktivitás (Duplications)
![sonar_frontend_image](https://github.com/amadehegedus/cool/blob/main/doc/img/frontend_sonar_activity_duplications.png)
## npm adudit és snyk
A kliensoldali dependenciák vizsgálata során az npm audit és a snyk tool-ok sem találtak ismert sebezhetőségeket.
![sonar_frontend_image](https://github.com/amadehegedus/cool/blob/main/doc/img/npm_audit_and_snyk.png)