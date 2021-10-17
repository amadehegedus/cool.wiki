# Bevezetés
A feladat egy olyan online áruház készítése, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszernek két nagy egységből kell felépülnie, egy szerverből és egy kliensből. A két egység közti kommunikáció HTTPS protokollon keresztül, REST API-val fog megvalósulni. A szervert (backendet) **ASP.NET Core 3.1**-ben valósítjuk meg, mely képes használni a külön komponensként elkészítendő C++ CAFF parser-t. A kliens elkészítéséhez **Angular 12**-t (HTML, CSS, TypeScript) kívánunk használni, hiszen ezzel a technológiával ma már minden platform lefedhető. Készíthető belőle klasszikus webalkalmazás/weboldal, de asztali- vagy mobil alkalmazássá is csomagolható a PWA, Cordova, Electron, Ionic technológiák ismeretével.

# Funkcionális követelmények

A legfőbb funkcionális követelmények a feladat leírásában megjelennek, azonban érdemes ezeket néhány helyen pontosítani és kiegészíteni az egyértelműség kedvéért. A teljes követelménylista az alábbi.

## Szöveges leírás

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

## UML Use Case Diagram
![usecase](https://github.com/amadehegedus/cool/blob/main/doc/img/usecase.jpg)

# Biztonsági követelmények és célok
