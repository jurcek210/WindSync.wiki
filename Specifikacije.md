## 1. Uvod

### 1.1 Namen
Namen aplikacije WindSync je omogočiti uporabnikom enostavno postavljanje in analiziranje vetrnic na izbranih lokacijah z uporabo interaktivnega zemljevida. Aplikacija prikaže ocenjeno donosnost, čas povračila investicije ter omogoča primerjavo med različnimi lokacijami.

Uporabniki lahko ustvarjajo, urejajo in brišejo lastne vetrnice, ter spremljajo, koliko denarja so jim že ustvarile. Vključena je tudi možnost generiranja in zajema podatkov s spleta za simulacije in analize.

### 1.2 Namenjena publika in uporaba
Aplikacija je namenjena posameznikom, investitorjem in raziskovalcem, ki jih zanimajo obnovljivi viri energije, predvsem vetrna energija. Sistem omogoča hitro analizo potencialnih lokacij, kar pomaga pri odločanju za investicije.

---

## 2. Sistemske značilnosti in zahteve

### 2.1 Funkcionalne zahteve projekta

**Postavljanje vetrnic:**
- Interaktivni zemljevid z možnostjo postavljanja vetrnic z dvojnim klikom.
- Prikaz podatkov posamezne vetrnice s klikom (donosnost, čas povračila, lokacija itd.).
- Možnost brisanja ali urejanja posamezne vetrnice.

**Uporabniški profil:**
- Prijava, registracija, urejanje profila.
- Prikaz vseh lastnih vetrnic in skupni izračun skupnega zaslužka ter časa povračila investicij.

**Analiza donosnosti:**
- Vizualizacija preko grafov.
- Prikaz izračunanega dobička glede na vnesene parametre (moč vetra, moč vetrnice, stroški, itd.).

**Scraper:**
- Zajem podatkov o realnih vetrnicah po državah s spleta.
- Prikaz zajetih vetrnic na zemljevidu.

**Generator:**
- Uporabnik vnese število vetrnic, območje in razpon hitrosti vetra.
- Aplikacija generira vetrnice z naključnimi vrednostmi za simulacijo in analizo.

**Uporabniški vmesnik:**
- Grajen z React in React-Router-Dom.
- Zemljevid z Leaflet.
- Vizualno podprt z CSS, Tailwind in Flaticon ikonami.

---

### 2.2 Sistemske zahteve

**Strežnik:**  
- Backend: Node.js z Express.

**Baza podatkov:**  
- MongoDB (za vetrnice, uporabnike, rezultate, dogodke).

**Frontend:**  
- React, z dodatki: React-Leaflet, Axios, React-Router-Dom.

**Dodatne knjižnice:**  
- Leaflet za prikaz zemljevida.  
- Tailwind CSS za oblikovanje.  

**Namizna aplikacija:**  
- Jetpack Compose (Kotlin), za lokalne meritve ali administracijo.

**DSL ZElenaMreža :**  
- Lasten jezik za opisovanje elektrarn.  
- Pisano v Kotlinu, z LL(1) parserjem.

---

## 3. Ostale zahteve

### 3.1 Zunanje zahteve

- Potreben zunanji strežnik za hostanje aplikacije.
- Ločen strežnik za MongoDB Atlas bazo.
- Možnost uporabe JIRA ali drugega orodja za vodenje projekta.
- Dostop do javnih podatkovnih virov za vetrnice (za scraper).

---

### 3.2 Nefunkcionalne zahteve

**Zmogljivost:**  
- Podpora za najmanj 10 sočasnih uporabnikov brez težav.  
- Časi odziva za ključne operacije (branje, zapis, generacija) pod 5 sekund.

**Varnost:**  
- Preverjanje vnosov za preprečitev poškodb baze.  
- Brisanje in urejanje zaščiteno z avtorizacijo.

**Varovanje:**  
- Šifriranje gesel.  
- JWT avtentikacija.  

**Uporabnost:**  
- Intuitiven uporabniški vmesnik.  
- Dostopna pomoč preko Wiki.  
- Vse ključne funkcije dostopne z nekaj kliki.

---
