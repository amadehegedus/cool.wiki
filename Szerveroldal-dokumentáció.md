# Környezet és felépítés

Az alkalmazás szerveroldala **ASP.NET Core 3.1**-en alapul, amely egy REST API interfészt biztosít, ezen keresztül tud a klienssel kommunikálni. Az alkalmazás az adatokat egy MSSQL adatbázisban tárolja, az objektum-reláció leképezéshez Entity Framework Core-t használunk.
A szerveroldal a következő rétegekből épül fel:
* A [Cool.API](//github.com/amadehegedus/cool/tree/main/src/Cool.API) interfészt biztosít, kezeli a HTTP kéréseket
* A [Cool.BLL](//github.com/amadehegedus/cool/tree/main/src/Cool.BLL) réteg az üzleti logikát valósítja meg
* A [Cool.DAL](//github.com/amadehegedus/cool/tree/main/src/Cool.DAL) felel az adatbázis eléréséért, itt találhatóak az adatbázisba kerülő entitások
* A [Cool.Common](//github.com/amadehegedus/cool/tree/main/src/Cool.Common)-ban találhatóak a definiált kivételek, szerepkörök és DTO-k

# Végpontok
Az egyes funkcionális követelmények kielégítésére a szerver a következő végpontokat valósítja meg:
*  `POST api/Account/Register` Egy felhasználó regisztrálása
*  `GET api/Account/GetSaltForUser` Egy felhasználóhoz tartó salt lekérése
*  `POST api/Account/Login` Egy felhasználó bejelentkezése
*  `GET api/Caff/GetAllCaffs` Visszaadja összes tárolt CAFF fájlt a generált előnézettel együtt
*  `GET api/Caff/GetOwnCaffs` Visszaadja a bejelentkezett felhasználó által korábban feltöltött CAFF fájlt
*  `GET api/Caff/GetCaffsByTag` Visszaadja az összes megfelelő címkével rendelkező CAFF fájlt
*  `POST api/Caff/UploadCaff` Feltölt a felhasználó egy CAFF fájlt, amelynek az adatait elmenti az alkalmazás, és legenerálja az előképet
*  `GET api/Caff/DownloadCaff` Az adott Id-val rendelkező CAFF fájl letöltése
*  `DELETE api/Caff/DeleteCaff` Az adott Id-val rendelkező CAFF fájl törlése az adatbázisból az előnézettel együtt
*  `POST api/Caff/AddTag` Egy címke hozzáadása egy CAFF fájlhoz
*  `DELETE api/Caff/DeleteTag` Egy címke törlése a CAFF fájlról
*  `POST api/Caff/AddComment` Egy hozzászólás fűzése egy CAFF fájlhoz
*  `DELETE api/Caff/DeleteComment` Egy hozzászólás törlése a CAFF fájlról

# Biztonsági mechanizmusok
* **Autentikáció:** Regisztrációkor a kliens hashelt jelszót küld a szerver felé, amit az a felhasználó adataival együtt eltárol. Sikeres bejelentkezés esetén egy jwt tokent kap vissza a felhasználó, amit ezután minden kérésben elküld a szervernek. A tokenek csak egy határozott ideig érvényesek, így védekezünk az ellen, ha esetleg támadók megszereznék azt. 
*  **Autorizáció:** Adminisztrátor és Bejelentkezett Felhasználó szerepeket definiáltunk. A szerverhez érkezett kérések tokenjéből kinyerhető a felhasználó szerepe, így az alkalmazás könnyen ellenőrizni tudja, hogy a felhasználó jogosult-e az adott funkció használatához.
* **Adatbáziskezelés:** Az adatbázist SQL utasítások helyett az Entity Framework Core segítségével érjük el, így elkerüljük az SQL injection támadásokat.
* **Naplózás:** Az alkalmazást érő esetleges támadások beazonosítása és a teljesítmény monitorozása céljából naplózzuk az alaklmazás különböző eseményeit.

# Statikus analízis
## SonarQube
### Javítások előtti állapot
![Javítások előtti kép](https://github.com/amadehegedus/cool/blob/main/doc/img/sonarqube_before.png)

Ahogy a képen látszik, sok minden rendben volt a forráskóddal. A Sonar észrevett 13 db code smell-t, melyek többsége valós volt, például kikommentezett kód, illetve voltak nem használt változók, ugyanakkor maradt 5 db code smell, amiknek nem volt értelme (false positive). Például az exception osztályaink valósítsanak meg egy interfészt, vagy egy interfészből származó metódus aszinkron, de nem kellett benne await-et használnunk, ezért warningot jelzett.

### Javítások utáni állapot
![Javítások utáni kép](https://github.com/amadehegedus/cool/blob/main/doc/img/SonarQube_After.png)

# Tesztelés
## Unit tesztek
A megvalósított unit tesztek a [Cool.Test](//github.com/amadehegedus/cool/tree/main/src/Cool.Test) projektben találhatóak. Eredményük a következő ábrán látható.
![Javítások utáni kép](https://github.com/amadehegedus/cool/blob/main/doc/img/unittests_result.PNG)

## Integrációs tesztek
Az integrációs teszteket [Postman](https://www.postman.com/)-ben készítettük el. Az ezekhez tartozó importálható fájl a [BackendIntegrationTests](//github.com/amadehegedus/cool/tree/main/src/BackendIntegrationTests) mappában található, az eredménye pedig az alábbi képen látható.

![Integration Tests](https://github.com/amadehegedus/cool/blob/main/doc/img/backend_integration_tests.png)