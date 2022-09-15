# Struct - Struktúrák
A C++ hasonlóan a C-hez, tartalmaz struktúrákat. Előnyük, hogy összetartozó adatokat, változókat egy helyre tömöríti; **egységbe zárja**
## Jellemzői
* Adattárolásra használjuk
* Alapértelmezetten minden tagja nyilvános
* Jellemzően nincs tagfüggvénye, de lehet
* Nincs konstruktor, sem destruktor
## Példa a használatra
### Autók
A probléma: járművek jellemzőivel szeretnénk dolgozni. Számos adatot kell tárolnunk, például: rendszám, szín, teljesítmény, kerekek száma, stb...
A megoldás: Struktúra, amely tagjai egyesével tárolják a különböző típusú adatokat 
Kód:
```
struct Autó
{
	string rendszám;
	unsigned short rgbSzín[3];
	int teljesítmény;
	bool benzines;
};
```

Hozzáférés:

```	
void main()
{
	Autó próba;
	próba.benzines = true;
}
```