# Lastnosti dela namizne aplikacije WindSync

## Namen implementacije
Namizna aplikacija omogoča uporabnikom in administratorjem interaktivno delo z vetrnicami v Sloveniji. Uporabniki lahko pregledajo in analizirajo podatke o vetrnicah, medtem ko administratorji upravljajo z vetrnicami, podatki in generirajo naključne vetrnice.

## Ciljne skupine uporabnikov
- Posamezniki in podjetja, ki želijo analizirati potencial postavitve vetrnic.  
- Administratorji, ki upravljajo in vzdržujejo podatkovno bazo ter generirajo naključne podatke o vetrnicah.

## Funkcionalnosti aplikacije
- Prijava uporabnika  
- Pregled vseh postavljenih vetrnic z informacijami o proizvedeni energiji in povračilu stroškov  
- Generiranje naključnih vetrnic po Sloveniji  
- Podrobimo lahko tudi podatke s pomočjo Scraperja 
- Dodajanje vetrnic
- Dodajanje uporabnika

## Podrobnejši opis implementacij ključnih lastnosti 

### 1. Začetna stran WIN-19
- Tukaj lahko izberemo uporabnika ter lahko tudi urejamo njegove podatke. 
![image](https://github.com/user-attachments/assets/b53554ca-352f-4ebd-886e-792d6de23e64)

### 2. Pregled vseh postavljenih vetrnic WIN-19
- V zavihku Windmills lahko uporabnik vidi vse postavljene vetrnice.
- Katere lahko tudi administrator ureja.

![image](https://github.com/user-attachments/assets/fcd72970-1e89-4a56-83d1-230b8ef04d51)

### 3. Generiranje naključnih vetrnic. WIN-5
- V zavitku Generator lahko uporabnik generira vetrnice.
- Določi lahko razpon hitrosti vetra 
- Določi lahko koliko vetrnice želi psotaviti.
- Lahko izbere center lokaciji in nato radius okoli katere točke se bodo postavljale.
- Način implementacije: Generiranje meritev z generatorjem naključnih števil in generiranje lokacije z generatorjem v razponu

![image](https://github.com/user-attachments/assets/8bdccaba-a693-4d32-a30a-337024c3a5f9)

### 4. Scraper WIN-5
- V zavitku Scraper. 
- Uporabnik lahko izbere državo, iz katere želi pridobiti podatke.
- Prikazani so podatki o vetrnicah, vključno z:
  - Imenom vetrnice
  - Močjo (v kW)
  - Statusom (aktivna/neaktivna)
- Podatki so prikazani v karticah in se lahko uporabijo za nadaljnjo analizo ali dodajanje v bazo.

![image](https://github.com/user-attachments/assets/143a9664-1aed-4b24-9fcc-d6cb618971ad)

### 5. Dodajanje vetrnic WIN-19
- V zavitku Add windmill.
- Uporabnik vnese naslednje podatke o vetrnici:
  - Ime vetrnice
  - Geografska širina (latitude)
  - Geografska dolžina (longitude)
  - Hitrost vetra (v m/s)
  - Tip vetrnice
![image](https://github.com/user-attachments/assets/57c4d63f-2da9-4fba-ad24-5d05fa40ef0f)


### 6. Dodajanje uporabnika WIN-19
- V zavitku Add user.
- Uporabnik vnese naslednje podatke o novem uporabniku:
  - Ime
  - E-poštni naslov
  - Geslo
![image](https://github.com/user-attachments/assets/3ad16131-c018-4962-b1f7-ed24472105ce)

