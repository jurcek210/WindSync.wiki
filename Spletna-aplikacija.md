# Lastnosti dela spletne aplikacije WindSync

## Namen implementacije
Spletna aplikacija WindSync je namenjena uporabnikom, ki želijo analizirati smiselnost postavitve vetrnic na določenih lokacijah v Sloveniji. Aplikacija omogoča informirane odločitve glede potencialne energetske proizvodnje, povračila investicije in lokalnih vetrovnih pogojev.
### Ciljne skupine uporabnikov:
- Posamezniki, ki razmišljajo o lastni investiciji v vetrno energijo.

- Podjetja in organizacije, ki iščejo trajnostne energetske rešitve.

- Društva in nevladne organizacije, ki se ukvarjajo z obnovljivimi viri energije.

## Opis rešitve

Aplikacija ponuja celostno rešitev za analizo vetrovnega potenciala na določenih koordinatah po Sloveniji. Uporabnikom omogoča:

- Prikaz letne povprečne hitrosti vetra za izbrano lokacijo.

- Oceno letne proizvodnje energije za različne tipe vetrnic.

- Izračun povračila investicije na podlagi vnesenih parametrov.

- Vizualizacijo postavljenih vetrnic in njihove učinkovitosti.

- Povezavo s podatki iz spletne storitve (API) za dinamičen prikaz rezultatov.

## Funkcionalne zahteve
- Prikaz vetrovnih podatkov: Na podlagi geo-lokacije se prikaže povprečna letna hitrost vetra.

- Simulacija proizvodnje: Izračun letne proizvodnje električne energije glede na izbrano vetrnico.

- Povračilo investicije: Prikaz povračila glede na stroške, subvencije in proizvodnjo.

- Zemljevid: Prikaz že postavljenih vetrnic ter simulacija novih.

- Povezava z API-jem: Vmesnik za pridobivanje podatkov iz baze (npr. vetrovni podatki, lokacije, meritve).


## Podrobnejši opis implementacij ključnih lastnosti 

### 1. Začetna stran WIN-19

**Lokacija:** `/`  

**Namen implementacije:**  
- Prikaz zemljevida Slovenije, ki omogoča uporabniku interakcijo z lokacijami za postavitev in pregled vetrnic.  

**Način implementacije:**  
- Na zemljevidu uporabnik z enim klikom izbere lokacijo, z dvema klikoma pa lahko postavi novo vetrnico in si ogleda graf za veter na izbrani točki. Ob kliku na obstoječo vetrnico se prikažejo podrobni podatki o njej.

### 2. Profil uporabnika WIN-19


**Lokacija:** `/profile`

**Namen implementacije:**  
- Uporabniku omogočiti pregled vseh njegovih postavljenih vetrnic ter spremljanje njihove proizvodnje energije in stanja povračila investicije.

**Način implementacije:**  
- Na strani je prikazan seznam vseh vetrnic uporabnika z informacijami o proizvedeni energiji in deležu že povrnjenih stroškov. Podatki se pridobivajo iz baze in se dinamično prikazujejo v pregledni tabeli ali karticah.

### 3. Zanimivosti WIN-19

**Lokacija:** `/zanimivosti`

**Namen implementacije:**  
- Uporabnikom predstaviti primerjave izkoriščanja vetrne energije med Slovenijo in drugimi državami, da se poudari potencial in možnosti razvoja.

**Način implementacije:**  
- Na strani so prikazani grafi, zemljevidi in druge vizualizacije, ki primerjajo delež in uporabo vetrne energije v Sloveniji z izbranimi državami. Podatki so pridobljeni iz zunanjih virov in predstavljeni na razumljiv način.

### 4. Wind mills WIN-19


**Lokacija:** `/windmills`

**Namen implementacije:**  
- Uporabnikom omogočiti podroben pregled posamezne vetrnice, njenih tehničnih podatkov, finančne analize povračila stroškov ter prikaz proizvodnje energije.

**Način implementacije:**  
- Na strani je prikazan tip vetrnice, ključni podatki o njej (npr. nazivna moč, lokacija), ocena, kdaj se bodo povrnili stroški investicije, ter graf proizvodnje energije za preteklo leto. Podatki se pridobivajo iz baze in so vizualno predstavljeni za lažje razumevanje.
