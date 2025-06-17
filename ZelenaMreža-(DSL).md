# ZelenaMreža
## Namen implementacije
 
## ZelenaMreža– Lasten jezik za prikaz energetskih objektov

**ZelenaMreža** je namenski programski jezik, razvit znotraj projekta *Zelena mreža*. Uporablja se za označevanje elektrarn in drugih energetskih objektov na zemljevidu z uporabo geo objektov. Jezik se prevaja v obliko **GeoJSON**, kar omogoča natančen in učinkovit prikaz vetrnic in drugih virov energije na interaktivnem zemljevidu.

### Ciljne skupine uporabnikov

- **Posamezniki**, ki želijo na zemljevidu prikazati lokacije in značilnosti elektrarn.
- **Razvijalci**, ki želijo integrirati prikaz energetskih objektov v svoje aplikacije preko enostavne skriptne sintakse.

### Kaj omogoča ZelenaMreža?

- **Preprosto sintakso**, razumljivo tudi za netehnične uporabnike.
- **Izris geo objektov**, kot so vetrnice, sončne elektrarne, hidroelektrarne ipd.
- **Dodajanje parametrov**, kot so moč elektrarne, status, tip in druge lastnosti izrisanim objektom.

### Namen uporabe v Zeleni mreži

DSLCity omogoča uporabnikom vizualizacijo razporeditve energetskih virov na ozemlju Slovenije, spremljanje njihovih značilnosti ter pomoč pri analizah in načrtovanju trajnostnih energetskih rešitev.

## Ključne besede WIN-13
- Kabel
- Proizvajalci enregije
- Senzorji
- Krivulja, črta, krog, box, marker, set, get, let

## Operatorji WIN-13
- +, -, *, /, =

## Podatkovni tipi WIN-13
String: "[a-zA-Z0-9_]*"
Real: [0-9]+.[0-9]*
Variable: [a-zA-Z]+[a-zA-Z0-9_]*
Boolean: true/false
Point: (real, real)
Area: (blok1,blok2...)
Count:(type)

## Struktura 

ZelenaMreža  je zgrajen iz konstruktov, blokov in ukazov, pri čemer je konstrukt najvišji nivo jezika, ki vsebuje bloke vsak blok pa vsebuje ukaze.

```

city “city_name” {
    Blocks...
};
```

## Ključne besede
### Konstrukti
### ZelenaMreža
je glavnih konstrukt jezika, ki ustvari GEOJson Feature-Collection, ker je lahko po GEOjson standardu Feature-Collection le en se lahko pojavi le enkrat.
```
zelenaMreza "name" {
          bloki...
}
```

### Bloki
### Kabel
je blok, ki lahko vsebuje enega ali več: line, bend.

### ProizvajalciEnergije
je blok, ki lahko vsebuje enega ali več: box, circle, marker.

### Senzor
je blok, ki lahko vsebuje enega ali več: marker

## Ukazi WIN-15
### Bend
nariše krivuljo med dvema točkama pod podanim kotom.
```
bend(point, point, angle);

```
### Line WIN-15
nariše črto med podanima točkama
```
line(point,point);
```
### Box WIN-15
nariše škatlo, kjer sta podani točki nasprotnega kota.
```
box(point, point);

```
### Circle WIN-15
nariše krog s središčem v point in premerom.
```
circle(point, radius);

```

### Marker WIN-15
nariše eno točko kateri lahko dodamo različne lastnosti.
```
marker(point)(color=..., label="", value=num)
```
### Area WIN-15
vrne skupno površino izbranih blokov.
```
let površina = area(baterija, vetrnica)
```

### Count WIN-15
vrne koliko je postavljenih teh elementov.
```
let stevilo = count(circle)
```

### Get WIN-15
pridobimo vrednost lastnosti konstruktorja ali bloka.
```
get(imeLastnosti)
```

### Set WIN-15
določimo ime in vrednost spremenlčjivke.
```
set("senzor.color", "green")
```

### ConectWIN-15
samodejno poveže dve točki ali bloka s črto ali krivuljo.
```
connect("blok1", "blok2")

```
### Sladkorček WIN-15
omogoča krajšo in bolj berljivo obliko ukazov.
- Primer brez sladkorčka
```
line((14.123),(13.123));
```
- Primer s sladkorčkom
```
(14.123)--(13.123);
```





