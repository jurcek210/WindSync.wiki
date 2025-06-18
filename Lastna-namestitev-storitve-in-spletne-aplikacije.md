#  Implementacija sistema WindSync

##  Vzpostavitev virtualne naprave (VM)

Za razvoj in testiranje sistema WindSync smo uporabili **Microsoft Azure**, kjer smo ustvarili virtualni stroj z naslednjimi lastnostmi:

- Tip naprave: `Standard_B1s`
- Konfiguracija:
  - **1 vCPU**
  - **1 GiB RAM**
  - **Premium SSD LRS disk** velikosti **30 GiB**

> Po želji lahko uporabite tudi drugega ponudnika gostovanja.

###  Vizualni prikazi konfiguracije

- Osnovna konfiguracija 
![image](https://github.com/user-attachments/assets/f7d081d3-34b0-4589-bd3f-75336e93e828)


- Prikaz diska:
![image4](https://github.com/user-attachments/assets/b150ef96-6c68-4ffc-8fec-5df8be6be9c8)


- Pregled lastnosti 
![image](https://github.com/user-attachments/assets/e34eacf6-bf72-4f5a-8a04-6674fecbb46a)


---

##  Omogočanje povezave (Port Forwarding)

Za dostop do aplikacije iz brskalnika je treba omogočiti vhodna pravila:

### Kako omogočimo port forwarding v Azure:

1. Odpri svojo VM v Azure portalu.
2. V levem meniju izberi **"Networking"**.
3. Klikni **"Add inbound port rule"**.
4. Določi naslednje:
   - **Port:** `80` za HTTP ali `5173`, `3001` za aplikacijo
   - **Protocol:** `TCP`
   - **Action:** `Allow`
   - **Priority:** nizka številka = visoka prioriteta
   - **Name:** npr. `allow-http`, `allow-frontend`
![image3](https://github.com/user-attachments/assets/0acf8cb3-8144-4d8d-a480-84f0a0a2c4b0)



---

##  Namestitev Docker okolja na VM

Na virtualni napravi bomo za zagon WindSync aplikacije uporabili **Docker**.

### Namestitev Docker in Docker Compose
![image](https://github.com/user-attachments/assets/7e965ef7-c6ec-44a6-899f-dc5e126f4571)

```bash
# Namestitev osnovnih paketov
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

# Dodajanje GPG ključa za Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Dodajanje Docker repozitorija
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Posodobitev in namestitev Dockerja
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y

# Dodajanje uporabnika v Docker skupino
sudo usermod -aG docker $USER

# Namestitev Docker Compose
sudo apt install docker-compose -y
```

>  Po dodajanju uporabnika v Docker skupino se odjavite in ponovno prijavite.

---

## Docker konfiguracija

###  Dockerfile za **frontend** (npr. `frontend/Dockerfile`)

```Dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev"]
```

### Dockerfile za **backend** (npr. `backend/Dockerfile`)

```Dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["npm", "start"]
```

---

##  Docker Compose konfiguracija (npr. `docker-compose.yml`)

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=production

  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    environment:
      - NODE_ENV=development
```

>  Docker Compose poskrbi za avtomatski zagon in povezovanje storitev.

---

## Zagon sistema

Po kloniranju repozitorija in pripravi konfiguracije:

```bash
cd WindSync
docker-compose up --build
```

---

##  Kloniranje GitHub repozitorija


```bash
git clone https://github.com/jurcek210/WindSync.git
```


---

## ✅ Zaključek

Tako je sistem **WindSync** pripravljen za zagon na virtualnem strežniku z uporabo Dockera. Po potrebi lahko dodaš še HTTPS, reverse proxy, CI/CD ali spremljanje prek orodij kot so Nginx, Traefik, Watchtower ipd.

