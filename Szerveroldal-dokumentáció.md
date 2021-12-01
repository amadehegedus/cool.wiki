Az alkalmazás szerveroldala **ASP.NET Core 3.1**-en alapul, amely egy REST API interfészt biztosít, ezen keresztül tud a klienssel kommunikálni. Az alkalmazás az adatokat egy MSSQL adatbázisban tárolja, az objektum-reláció leképezéshez Enity Framework Core-t használunk.

## Végpontok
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