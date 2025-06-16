# Lastnosti dela spletne storitve WindSync

## Namen implementacije
Spletna storitev omogoča spletni strani dostop do podatkovne baze prek HTTP poizvedb. Namenjena je manipulaciji in pridobivanju podatkov, povezanih z vetrnicami in meritvami vetra.

### Ciljne skupine uporabnikov:
Ciljne skupine uporabnikov:
Podjetja, posamezniki in društva, ki jih zanima postavitev vetrnic in potrebujejo zanesljiv spletni dostop do podatkov o vetrovnosti, potencialni proizvodnji energije ter povračilu investicije.

## Opis rešitve
Spletna storitev preko GET, POST, PUT in DELETE zahtevkov omogoča manipulacijo podatkovne baze. Podprte so vse osnovne CRUD funkcionalnosti, dodatno pa:

## Funkcionalne zahtev
### Ključne funkcionalnosti
1. CRUD: Sposobnost ustvarjanja vnosov, pridobivanja vnosov, posodabljanja vnosov in brisanja vnosov.
2. Geoprostorske poizvedbe: Pridobivanje podatkov o meritvah znotraj kroga ali pravokotnika.
3. Avtentikacija: Prijava v sistem.
4. JWT žetoni: Podprti JWT žetoni za lažjo avtentikacijo.
5. Časovne poizvedbe: Pridobivanje meritev znotraj časovnega razpona.

## Podrobnejši opis implementacij ključnih lastnosti

### 1. Podatkovna baza
- Namen implementacije: Podatkovna baza, ki omogoča mongo shranjuje podatke.
- Način implementacije: Za podatkovno bazo smo uporabili storitev mongoDB atlas.

![image](https://github.com/user-attachments/assets/99dcacc3-19d7-4b5d-a803-2e42ec5f032f)

### 2. Ustvarjanje modelov
Geoprostorske poizvedbe (lokacijsko filtriranje),
- Namen implementacije: Ustvarjeni modeli za objekte, ki jih želimo shranjevati v podatkovno bazo.
- Način implementacije: Modeli so ustvarjeni z orodjem mongoose-gen.
![image](https://github.com/user-attachments/assets/3a3e31da-befe-4082-82b5-ae1836c67aed)
![image](https://github.com/user-attachments/assets/6f07e829-3faf-441c-8f40-a817c952f66c)


### 3. JWT avtentikacija za varen dostop
- Namen implementacije: Zagotavljanje varnosti in avtentikacije uporabnikov s pomočjo JSON Web Tokens (JWT), ki omogočajo preverjanje identitete uporabnikov brez potrebe po shranjevanju sejnjih podatkov na strežniku.
- Način implementacije: JWT tokens se generirajo pri prijavi uporabnika, se podpišejo s skrivnim ključem in se pošljejo nazaj uporabniku. Uporabnik jih nato pošilja s vsakim poizvedbam kot del Authorization header. Express middleware preverja veljavnost in avtentičnost tokena ter omogoča ali zavrača dostop do zaščitenih virov.

### 4. CRUD
- Namen implementacije: Omogočanje ustvarjanja vnosov, pridobivanja vnosov, posodabljanja vnosov in brisanja vnosov.
- Način implementacije: Express router preusmeri poizvedbe na željeno mesto in vrne http response s pomočjo mongoDB querijev.

### 5. Geoprostorske poizvedbe
- Namen implementacije: Zagotavljanje možnost pridobivanja informacij glede na lokacijo na zemljevidu, uporabno pri pridobivanju lokacij v bližini.
Poizvedbe uporabljajo MongoDB-jev geospatial index, kar omogoča hitro iskanje po lokaciji (npr. “vsi vnosi v radiju 10 km”).![image](https://github.com/user-attachments/assets/62c181c0-1712-4407-b61e-ffb90b209db2)

🔹 Funkcionalne zahteve
✅ Ključne funkcionalnosti:
CRUD: Ustvarjanje, pridobivanje, posodabljanje in brisanje podatkov.

Geoprostorske poizvedbe: Pridobivanje meritev znotraj določenega območja (krog ali pravokotnik).

Avtentikacija: Prijava uporabnikov v sistem.

JWT žetoni: Avtentikacija in avtorizacija s pomočjo JSON Web Tokens.

Časovne poizvedbe: Pridobivanje podatkov v izbranem časovnem intervalu.

🔹 Podrobnejši opis implementacije ključnih lastnosti
🔸 SPEED-2 – Podatkovna baza
Namen: Shranjevanje vseh podatkov (meritve, uporabniki, lokacije).

Način implementacije: Uporabljena je MongoDB Atlas, gostovana NoSQL baza.

🔸 SPEED-51 – Ustvarjanje modelov
Namen: Definiranje podatkovnih struktur (meritve, uporabniki, vetrnice).

Način implementacije: Modeli so ustvarjeni z uporabo mongoose-gen, kar omogoča enostavno validacijo in delo z MongoDB preko Mongoose knjižnice.

🔸 SPEED-3 – CRUD funkcionalnosti
Namen: Omogočanje osnovnega dostopa do podatkov (ustvarjanje, branje, posodabljanje, brisanje).

Način implementacije:

API uporablja Express Router, ki usmerja zahteve.

Operacije se izvajajo prek MongoDB poizvedb.

Vsaka operacija vrne ustrezen HTTP odgovor (status + vsebina).

🔸 SPEED-43 – JWT avtentikacija
Namen: Varno preverjanje identitete uporabnikov brez sej na strežniku.

Način implementacije:

Ob prijavi se generira JWT žeton, ki je podpisan s tajnim ključem.

Uporabnik žeton pošilja v Authorization headerju.

Middleware preveri veljavnost žetona in omogoči ali zavrne dostop.

🔸 SPEED-53, SPEED-54 – Geoprostorske poizvedbe
Namen: Pridobivanje podatkov glede na geografsko lokacijo (npr. meritve v bližini uporabnika).

Način implementacije:

Koordinate so shranjene v GeoJSON formatu.

