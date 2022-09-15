# A tiszta kód
A tiszta kód egy szubjektív fogalom. Mindenki határozza meg magának, hogy mikor "tiszta" egy programkód, mert erre nincs egységes megegyezés. Részemről egyik fele a konzisztencia. Vagyis egy adott ember programozói stílusa folyamatos, a változók, függvények, osztályok nevei stílusban hasonlítanak, logikai menet egységes. Nem feltétlenül értelmes, hanem egységes; egységesen értelmetlen.
# A jó kód
Erre sincs tökéletes meghatározás, egy dologban azonban mindenki egyetért: működik. Vagyis nem számít mennyi idő alatt, nem számít mekkora memóriaterületen, ha a végeredmény megegyezik a valós, várt eredménnyel, akkor a program jól működik. Számomra akkor jó, amikor az előbb leírtak mellett a kód tiszta is.
# Ajánlásom
Én néhány egyszerű és könnyen követhető irányvonalat alkalmazok. Ezek ajánlások, de van néhány, amit kiemelnék, mert véleményem szerint ezek elengedhetetlenek nem csak a tiszta kód szempontjából, hanem általánosságban bármikor, amikor valaki programozni kezd. Ennek a célja, hogy a készítő számára is értelmezhető program legyen, készítése és fejlesztése ne legyen több idő, mint amekkora a feladat nehézsége. Továbbá az olvasási idő is legyen a minimumon tartva. Ezek a kiemeltek a következők:
* **Beszédes nevek**: a változók, függvények, osztályok neve ne `a`, `c_prt()`, `SR` legyen, helyette `nextPrime`, `CheckParity()`, `StreamReader` legyen
* A változók főnevek: `counting` helyett `counter`
* A függvények igék: `Vectors()` helyett `CalculateVectors()`
* Az osztályok folyamatos igenevek: `Calculating` helyett `Calculator`
* **Az osztály, függvény és a változó egyetlen cél érdekében létezik**. Ne legyen olyan, aminek a leírásában szerepel "és", "továbbá", "is", "vagy" és hasonló kötőszavak. _Például: A függvény a bemenetről beolvas öt értéket és kiszámolja a legnagyobbat". Kivétel, mikor az adatokat eltároljuk a memóriában: "A függvény a lemezről beolvas öt értéket és ebből tömböt hoz létre"_
* Minél kevesebb rövidítés. Néhány kivétel: pointer -> ptr, több nem jutott eszembe

***

A továbbiakban az én stílusom egy darabja következik:
* A main()-ben a többnyire program logikája van, a függvényekben a program aritmetikája
* Ciklusoknak saját változójuk van, aminek az értékét a ciklusmagból iránytok
* A függvényeknek háromnál több paraméterük csak nagyon szükséges esetben van. Egyébként a kért paramétereket osztályba, struktúrába kell tenni