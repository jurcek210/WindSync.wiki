# 📘 API Dokumentacija

---

## 👤 Uporabniki (`/user`)

| Operacija     | Pot          | Tip    | Headers                | Opis                                    |
|---------------|--------------|--------|------------------------|-----------------------------------------|
| Register      | `/register`  | POST   | –                      | Registracija novega uporabnika          |
| Login         | `/login`     | POST   | –                      | Prijava uporabnika                       |
| Verify        | `/verify`    | GET    | –                      | Verifikacija prijavljenega uporabnika   |
| Get me        | `/me`        | GET    | `authorization: Bearer`| Pridobi podatke o trenutnem uporabniku  |
| Get all users | `/users`     | GET    | –                      | Pridobi seznam vseh uporabnikov         |
| Logout        | `/logout`    | POST   | `authorization: Bearer`| Odjava uporabnika                        |

---

## 🌪️ Vetrnice (`/windmills`)

| Operacija             | Pot                         | Tip     | Headers                | Opis                                                            |
|-----------------------|------------------------------|---------|------------------------|-----------------------------------------------------------------|
| List all              | `/`                          | GET     | –                      | Pridobi seznam vseh vetrnic                                    |
| Create                | `/`                          | POST    | `authorization: Bearer`| Ustvari novo vetrnico                                          |
| Get my windmills      | `/my`                        | GET     | `authorization: Bearer`| Pridobi vse vetrnice, ki pripadajo trenutnemu uporabniku       |
| Get nearby            | `/nearby`                    | GET     | –                      | Pridobi vetrnice v bližini glede na lokacijo                   |
| Delete by ID          | `/:id`                       | DELETE  | `authorization: Bearer`| Izbriši vetrnico z določenim ID-jem                             |
| Toggle status         | `/:id/toggle-status`         | PUT     | `authorization: Bearer`| Preklopi stanje vetrnice (npr. aktivno/neaktivno)              |

---

