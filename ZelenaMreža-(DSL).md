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
![image](https://github.com/user-attachments/assets/3275fdcf-c08a-4e23-94df-2e9ebd11c750)

### Box WIN-15
nariše škatlo, kjer sta podani točki nasprotnega kota.
```
box(point, point);

```
![image](https://github.com/user-attachments/assets/bbcc1690-3c22-46ef-bae1-ce2701ea8195)

### Circle WIN-15
nariše krog s središčem v point in premerom.
```
circle(point, radius);

```
![image](https://github.com/user-attachments/assets/ca94b95a-523f-441b-9f59-ca7ea1f0c942)

### Marker WIN-15
nariše eno točko kateri lahko dodamo različne lastnosti.
```
marker(point)(color=red, label="dela", value=2)
```
![image](https://github.com/user-attachments/assets/889344a5-de77-45df-a55d-550589af9c5f)

### Area WIN-15
vrne skupno površino izbranih blokov.
```
let površina = area(baterija, vetrnica)
```
![image](https://github.com/user-attachments/assets/ab50babf-56fd-4277-af7d-d39dfb56e550)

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
![image](https://github.com/user-attachments/assets/b9c8d1d0-b2e7-4778-94f9-bca294f8dc8d)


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
![image](https://github.com/user-attachments/assets/91ebf905-a0ae-47d6-beba-588167ac6bcb)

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

## BNF za ZelenoMrežo
```
EXPR ::= KONSTRUKTOR
ADDITIVE::= MULTIPLICATIVE 'ADDITIVE
'ADDITIVE ::= + MULTIPLICATIVE 'ADDITIVE
          | - MULTIPLICATIVE 'ADDITIVE
          | ε

MULTIPLICATIVE::= UNARY  'MULTIPLICATIVE
'MULTIPLICATIVE ::= * UNARY MULTIPLICATIVE
                | / UNARY MULTIPLICATIVE
                | ε
UNARY ::= + PRIMARY
        | - PRIMARY
        | PRIMARY

AREAARGS ::= ENTITY AREAARGS2
AREAARGS2 ::= , ENTITY AREAARGS2
AREAARGS2 ::= ε
GET::=( string )
	
PRIMARY ::= real
          | variable2
          | boolean
          | get GET
          | count ( string )
          | area ( AREAARGS )
TOČKA::= (ADDITIVE,ADDITIVE)
SET::= (string , SETVALUE)
SETVALUE ::= string | ADDITIVE

PROPERTIES ::= PROPERTY | PROPERTY  ,  PROPERTIES

PROPERTY ::= color = COLOR
           | label = string
           | value = PRIMARY

ENTITY ::= string | variable

COLOR ::= red
        | green
        | blue
        | yellow
        | black
        | white
        | gray
        | purple
        | orange
        | pink
        | brown
        | cyan
        | magenta
        | rgb ( REAL , REAL , REAL )



ASSIGNMENT ::=  variable = 'ASSIGNMENT    

REASSIGNMENT ::= = 'REASSIGNMENT   

'ASSIGNMENT ::= Točka TOČKA
              | ADDITIVE
              | BLOK
              | string

'REASSIGNMENT ::= Točka TOČKA
                | ADDITIVE
                | BLOK
                | string
KONSTRUKTORJI::= KONSTRUKTORNASLEDNJI KONSTRUKTORJI
KONSTRUKTORJI::= ε

KONSTRUKTORNASLEDNJI::= KONSTRUKTOR :

KONSTRUKTOR::= zelenaMreža string { BLOKI }
KONSTRUKTOR::= let ASSIGNMENT

BLOKI::= BLOKNASLEDNJI BLOKI
BLOKI::= ε
BLOKNASLDENJI::= BLOK:

BLOK ::= kabel string { KABELBODY }
       | proizvajalciEnergije string { UKAZI }
       | baterija string { UKAZI }
       | senzorji { UKAZI }
       | SET
       | let ASSIGNMENT

KABELBODY ::= UKAZI
            | KABELLINES
KABELLINES ::= KABELLINE KABELLINES
             | ε
KABELLINE ::= KABELSEGMENTS ;
KABELSEGMENTS ::= TOČKA KABELCONT
KABELCONT ::= -- BEND TOČKA KABELCONT
            | -- TOČKA KABELCONT
            | ε

BEND ::= krivulja PRIMARY

UKAZI::= UKAZNASLEDNJI UKAZI
UKAZI::= ε
UKAZNASLEDNJI::= UKAZ:


UKAZ ::= krivulja( TOČKA, TOČKA, PRIMARY )
       | črta( TOČKA, TOČKA )
       | box( TOČKA, TOČKA )
       | krog( TOČKA, PRIMARY )
       | marker TOČKA
       | marker ( TOČKA , PROPERTIES )
       | let ASSIGNMENT
       | SET
       | connect( ENTITY, ENTITY )



```

## Izračun za First in Follow
```
FIRST(UKAZ)= {krivulja, črta, box, krog, marker, let, SET, connect}
FOLLOW(UKAZ)={ krivulja, črta, box, krog, marker, let, SET, connect}

FIRST(UKAZI)= {krivulja, črta, box, krog, marker, let, SET, connect}
FOLLOW(UKAZI)={  }  }

FIRST(UKAZNASLEDNJI)= {krivulja, črta, box, krog, marker, let, SET, connect}
FOLLOW(UKAZNASLEDNJI)={ krivulja, črta, box, krog, marker, let, SET, connect}

FIRST(KABELBODY)= {krivulja, črta, box, krog, marker, let, SET, connect, ( }
FOLLOW(KABELBODY)={ } }

FIRST(KABELLINES)= {  ( , ε  }
FOLLOW(KABELLINES)={  }  }

FIRST(KABELLINE)= { ( }
FOLLOW(KABELLINE)={ ( , }  }
FIRST(KABELSEGMENTS)={ ( }
FOLLOW(KABELSEGMENTS)={ ; }

FIRST(KABELCONT)={--, ε}
FOLLOW(KABELCONT)={ ; }
FIRST(BEND)={krivulja}
FOLLOW(BEND)={ (  }
FIRST(BLOK)={kabel, proizvajalciEnergije, baterija, senzorji, ( , let}
FOLLOW(BLOK)={ : , $ }
FIRST(BLOKI)= ={kabel, proizvajalciEnergije, baterija, senzorji, ( , let, ε }
FOLLOW(BLOKI)={ } }

FIRST(BLOKNASLEDNJI)= ={kabel, proizvajalciEnergije, baterija, senzorji, ( , let}
FOLLOW(BLOKNASLEDNJI)={ kabel, proizvajalciEnergije, baterija, senzorji, ( , let, }  }

FIRST(KONSTRUKTORJI)= {zelenaMreža, let, ε }
FOLLOW(KONSTRUKTORJI)={ $   }

FIRST(KONSTRUKTORNASLEDNJI)= {zelenaMreža, let}
FOLLOW(KONSTRUKTORNASLEDNJI)={ zelenaMreža, let, $}

FIRST(KONSTRUKTOR)={zelenaMreža, let}
FOLLOW(KONSTRUKTOR)= { zelenaMreža, let}

FIRST(ASSIGNMENT)={variable}
FOLLOW(ASSIGNMENT)={ zelenaMreža, let, : , $  }

FIRST(REASSIGNMENT)={ = }
FOLLOW(REASSIGNMENT)={ $}

FIRST('ASSIGNMENT)={ Točka, +, -, real, variable2, boolean, get, count, area, kabel, proizvajalciEnergije, baterija, senzorji, SET, string }
FOLLOW('ASSIGNMENT)={$ } 

FIRST('REASSIGNMENT)={ Točka, +, -, real, variable2, boolean, get, count, area, kabel, proizvajalciEnergije, baterija, senzorji, SET,, string}
FOLLOW('REASSIGNMENT)={ $}

FIRST(TOČKA)={ (  }
FOLLOW(TOČKA)={$, -- , » , « , } , ; } 

FIRST(SET)= { ( }
FOLLOW(SET)= krivulja, črta, box, krog, marker, let, SET, connect,  : , $ }
FIRST(SETVALUE)={ string, +, -, real, variable2, boolean, get, count, area }
FOLLOW(SETVALUE)={ ) }

FIRST(PROPERTIES) ={ color, label, value }
FOLLOW(PROPERTIES)={  ) }

FIRST(PROPERTY)={ color, label, value }
FOLLOW(PROPERTY)={ ) , »,« }

FIRST(ENTITY)={ string, variable }
FOLLOW(ENTITY)={ »,« , ) , » , »  ,  }

FIRST(COLOR)={ red, green, blue, yellow, black, white, gray, purple, orange, pink, brown, cyn, mangenta, rgb }
FOLLOW(COLOR)={ ) , »,« }

FIRST(EXPR)={ zelenaMreža, let}
FOLLOW(EXPR)={ $ }

FIRST(ADDITIVE)= { +, -, real, variable2, boolean, get, count, area } 
FOLLOW(ADDITIVE)={$, »,« , ) }

FIRST('ADDITIVE)={ +, - , ε }
FOLLOW('ADDITIVE)={ $, »,« , ) }

FIRST(MULTIPLICATIVE)= { +, -, real, variable2, boolean, get, count, area } 
FOLLOW(MULTIPLICATIVE)= { +, -, real, variable2, boolean, get, count, area, $, $, »,« , ) }
FIRST('MULTIPLICATIVE)={ *, /, ε }
FOLLOW('MULTIPLICATIVE)={ $ }

FIRST(UNARY)={ +, -, real, variable2, boolean, get, count, area }
FOLLOW(UNARY)= { +, -, real, variable2, boolean, get, count, area, *, /,  $, »,« , ) }

FIRST(AREAARGS)={ string, variable }
FOLLOW(AREAARGS)={ ) }
FIRST(AREAARGS2)={ »,«   , ε }
FOLLOW(AREAARGS2)={ ) }
FIRST(GET)={ ( }
FOLLOW(GET)={ ) , +, -, real, variable2, boolean, get, count, area, *, /,  $, »,« }  

FIRST(PRIMARY)={real, variable2, boolean, get, count, area }
FOLLOW(PRIMARY)={ ) , +, -, real, variable2, boolean, get, count, area, *, /,  $, »,« }	



```





