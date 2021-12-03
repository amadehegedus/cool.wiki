# Natív parser CAFF fájlokhoz
Az alkalmazás CAFF fájlokat olvas be és legenerálja az egyes animációs képkockákat bitmapként, melyeket betesz ugyanabba a mappába ahol a CAFF volt.

## Build folyamat
A natív parser mappájában hozzunk létre egy új mappát, pl. ```mkdir build```

Az új mappába belépés után (```cd build```), hozzuk létre a környezetet ```cmake ..```-el, ahol a paraméter a source fájlok helyére mutat, ami ebben az esetben a szülő mappa, azaz ..

Buildejük a projektet ```cmake --build .``` paranccsal.

## Futtatás
Lépjünk bele az automatikusan létrehozott Debug mappába

Futtassuk az alkalmazást úgy, hogy a paramétere a CAFF fájlra mutat, pl. ```NativeParser ../../1.caff```

A kimeneti bitmapek a CAFF file mellé fognak kerülni.

Az első példa fájlról készült bitmapek megtalálhatóak a source fájlok melett.

Persze nem kell ezeket a lépéseket elvégezni, ha a kész webes alkalmazást használjuk.

## Működése

Az alkalmazást alapvetően osztályok kompozíciójaként valósítottuk meg, az osztályok megfelelnek a fájl egyes egységeinek. Mindegyik típusnak van egy parseFromString függvénye, ami a kapott stringből képes kitölteni a saját adatait. Interfészeiken keresztül bemutatva:

Legnagyobb egység a Caff, ami CaffBlock-okat tartalmaz:
``` cpp
class Caff {
public:
	std::list<CaffBlock> blocks;
	std::list<CaffBlock>::iterator blocksIterator = blocks.begin();

	void ParseFromString(std::string caffString);

	void generateBitmapsForAllCiffs(std::string basePath, std::string originalFilename);
};
```

A CaffBlockok CaffBlockData osztályt tartalmaznak:
``` cpp
class CaffBlock {
public:
	uint8_t id;
	uint64_t length;
	CaffBlockData data;

	void parseFromString(std:: string caffBlockString);
};
```

A CaffBlockData tárolja mindhárom lehetséges típus tulajdonságait, de csak azok vannak kitöltve, amelyek az adott id-hoz tartoznak. Ha egy animációs blokkról van szó, tartalmaz egy Ciff osztályt:
``` cpp
class CaffBlockData {
public:
	// Header fields
	std::string magic;
	uint64_t headerSize;
	uint64_t numberOfAnimationBlocks;

	// Credit fields
	uint16_t creationYear;
	uint8_t creationMonth;
	uint8_t creationDay;
	uint8_t creationHour;
	uint8_t creationMinute;
	uint64_t creatorLength;
	std::string creator;

	// Animation fields
	uint64_t duration;
	Ciff ciff;

	void ParseFromString(std::string caffDataString, uint8_t type);
};
```

A Ciff pedig tárolja az adatokat és képes generálni bitmapet önmagából:
``` cpp
class Ciff {
public:
	std::string magic;
	uint64_t headerSize;
	uint64_t contentSize;
	uint64_t width;
	uint64_t height;
	std::string caption;
	std::list<std::string> tags;
	std::list<std::string>::iterator tagsIterator = tags.begin();
	std::list<uint8_t> pixels;
	std::list<uint8_t>::iterator pixelsIterator = pixels.begin();

	void ParseFromString(std::string ciffString);

	void splitAndStoreTags(std::string s, std::string del = " ");

	void generateAndStoreBitMap(std::string fileName) const;
};
```

A függvények segítségével használatkor csak be kell olvasni a fájlt stringbe és meghívni egy Caff objektumon a parse függvényt, majd a bitmap generáló függvényt.

Bitmap generálásakor a headert struktúrába szerveztük, majd még a pixelek előtt kiírtuk a fájlba:
``` cpp
struct BmpHeader {
	char bitmapSignatureBytes[2] = { 'B', 'M' };
	uint32_t sizeOfBitmapFile;
	uint32_t reservedBytes = 0;
	uint32_t pixelDataOffset = 54;
} bmpHeader;
bmpHeader.sizeOfBitmapFile = 54 + width * height * 3;
// + extra mezők

fout.write(bmpHeader.bitmapSignatureBytes, 2);
fout.write((char*)&bmpHeader.sizeOfBitmapFile, sizeof(uint32_t));
fout.write((char*)&bmpHeader.reservedBytes, sizeof(uint32_t));
fout.write((char*)&bmpHeader.pixelDataOffset, sizeof(uint32_t));
// + extra mezők kiírása
```

Végül a pixeleket írtuk ki a fájlba:
``` cpp
for (const auto& pixel : pixels)
{
	fout.write((char*)&pixel, 1);
}
```
## Tesztelés
### Valgrind
A Valgrind segítségével megvizsgáltuk, hogy a parser tartalmaz-e memóriaszivárgást. Szerencsére a tool nem talált problémát, a kimenete a következő képen látható.

![valgrind](https://github.com/amadehegedus/cool/blob/main/doc/img/valgrind.png)

### AFL
Az AFL-t használtuk azért, hogy megifgyelhessük az alkalmazásunk viselkedését különféle bemenetekre. Mivel az AFL alapbeállítás szerint maximum 1 Mb méretű bemeneteket engedélyez, ezért módosítanunk kellett a forráskódját. Megtaláltuk [GitHub](https://github.com/google/AFL)-on a forráskódját, módosítottuk a config.h fájlt, majd lefordítottuk azt.

![afl_header](https://github.com/amadehegedus/cool/blob/main/doc/img/afl_header.png)

Az általunk módosított AFL-t több mint 50 percen át futtattuk, ezidő alatt az alkalmazás egyszer sem omlott össze, viszont 12 timeout-ot produkált. Utóbbi véleményünk szerint betudható annak, hogy az AFL túl nagy bemenetet generált és nem várta ki azt, hogy a parser befejezze a futását, ezért ezt nem tekintettük hibának.

![afl](https://github.com/amadehegedus/cool/blob/main/doc/img/afl.png)