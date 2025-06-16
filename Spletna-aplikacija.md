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

### Začetna stran  

**Lokacija:** `/`  

**Namen implementacije:**  
- Prikaz zemljevida Slovenije, ki omogoča uporabniku interakcijo z lokacijami za postavitev in pregled vetrnic.  

**Način implementacije:**  
- Na zemljevidu uporabnik z enim klikom izbere lokacijo, z dvema klikoma pa lahko postavi novo vetrnico in si ogleda graf za veter na izbrani točki. Ob kliku na obstoječo vetrnico se prikažejo podrobni podatki o njej.



