# 🌪️ API Dokumentacija – Vetrnice

---

## ⚙️ Vetrnice

| Operacija             | Pot                            | Tip     | Headers                    | Opis                                                                 |
|-----------------------|----------------------------------|---------|----------------------------|----------------------------------------------------------------------|
| Create                | `/turbine`                      | POST    | `authorization: Bearer`   | Dodaj novo vetrnico na zemljevid                                    |
| Get All               | `/turbine`                      | GET     | `authorization: Bearer`   | Pridobi vse vetrnice, ki pripadajo prijavljenemu uporabniku         |
| Get by ID             | `/turbine/:id`                  | GET     | `authorization: Bearer`   | Pridobi podatke o točno določeni vetrnici                           |
| Update                | `/turbine/:id`                  | PUT     | `authorization: Bearer`   | Posodobi podatke o vetrnici                                         |
| Delete                | `/turbine/:id`                  | DELETE  | `authorization: Bearer`   | Izbriši vetrnico                                                    |

---

## 📈 Donosnost in analiza

| Operacija             | Pot                            | Tip     | Headers                    | Opis                                                                 |
|-----------------------|----------------------------------|---------|----------------------------|----------------------------------------------------------------------|
| Calculate ROI         | `/turbine/roi/:id`             | GET     | `authorization: Bearer`   | Izračun povrnitve investicije za določeno vetrnico                  |
| Profit summary        | `/turbine/summary/:userId`     | GET     | `authorization: Bearer`   | Skupna analiza zaslužka, investicije in časa povrnitve za uporabnika|
| Graph data            | `/turbine/graph/:id`           | GET     | `authorization: Bearer`   | Pridobi podatke za prikaz grafa proizvodnje in prihodkov            |

---

## 👤 Uporabniški profil

| Operacija             | Pot                            | Tip     | Headers                    | Opis                                                                 |
|-----------------------|----------------------------------|---------|----------------------------|----------------------------------------------------------------------|
| Profile               | `/user/profile/:id`            | GET     | `authorization: Bearer`   | Pridobi vse vetrnice, skupni prihodek in stanje investicij          |
| Login                 | `/user/login`                  | POST    | /                          | Prijava uporabnika                                                  |
| Register              | `/user/register`               | POST    | /                          | Registracija novega uporabnika                                      |
| Logout                | `/user/logout`                 | GET     | `authorization: Bearer`   | Odjava uporabnika in uničenje JWT                                   |

---

## 📍 Interakcija z zemljevidom

| Operacija             | Pot                            | Tip     | Headers                    | Opis                                                                 |
|-----------------------|----------------------------------|---------|----------------------------|----------------------------------------------------------------------|
| Add by map click      | `/turbine/map-click`           | POST    | `authorization: Bearer`   | Dodaj vetrnico z dvojnim klikom na zemljevid                         |
| Get turbines in area  | `/turbine/area/:lat1/:lon1/:lat2/:lon2` | GET | `authorization: Bearer`   | Pridobi vetrnice v določenem območju (pravokotnik)                  |

---

