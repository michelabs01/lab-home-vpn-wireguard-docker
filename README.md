# 🛡️ Lab Tecnico: Home VPN Self-Hosted con WireGuard e Docker

![OS](https://img.shields.io/badge/OS-Ubuntu_Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![VPN](https://img.shields.io/badge/Protocol-WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Security](https://img.shields.io/badge/Hardening-UFW_%26_Least_Privilege-2E7D32?style=for-the-badge)

Questo laboratorio pratico mostra come progettare, deployare e mettere in sicurezza una **Home VPN self-hosted** partendo da zero su **Ubuntu Linux** tramite **Docker** e **WireGuard (`wg-easy`)**.

L'obiettivo è fornire una guida tecnica replicabile, orientata alle **best practice di sicurezza** (isolamento dei segreti, principio del minimo privilegio sul firewall e cifratura moderna).

---

## 🎯 1. Scenario Reale: A Cosa Serve una Home VPN?

Molti utenti confondono le VPN commerciali (pensate per mascherare l'IP verso siti terzi) con una **VPN Self-Hosted domestica**. In un contesto reale, una Home VPN risolve due problemi critici:

1. **Accesso Remoto Sicuro alla Rete Domestica (Zero Port-Forwarding Esposto):** permette di raggiungere NAS, server multimediali, telecamere IP o istanze *Home Assistant* dall'esterno senza dover aprire decine di porte vulnerabili sul router di casa.
2. **Protezione su Wi-Fi Pubblici non Fidati:** quando si lavora da bar, hotel o aeroporti, tutto il traffico del dispositivo viene incapsulato in un tunnel crittografato verso la propria linea di casa, prevenendo intercettazioni (*Man-in-the-Middle*).

---

## 🏗️ 2. Architettura di Rete

```mermaid
flowchart LR
    C[📱 Client Remoto<br/>Laptop / Smartphone] == "🔒 Tunnel Crittografato<br/>WireGuard (UDP 51820)" ==> R[🌐 Router di Casa<br/>Port Forwarding UDP 51820]
    R --> FW[🧱 Firewall UFW<br/>Solo UDP 51820 Consentita]
    FW --> D[🐳 Container Docker<br/>wg-easy / WireGuard]
    D --> LAN[🏠 Rete Locale LAN<br/>NAS / Server / Domotica]
```

* **Piano Dati (`51820/udp`):** unica porta esposta verso Internet per il traffico VPN cifrato.
* **Piano di Gestione (`127.0.0.1:51821/tcp`):** la Web UI amministrativa è vincolata esclusivamente a `localhost` per evitare attacchi brute-force dall'esterno.

---

## ⚖️ 3. Vantaggi e Svantaggi (Self-Hosted vs Commerciale)

| ✅ Vantaggi della Home VPN Self-Hosted | ❌ Svantaggi e Limiti Operativi |
| :--- | :--- |
| **Controllo totale sui dati:** nessun provider esterno può loggare o analizzare il traffico. | **Dipendenza dalla banda in upload:** la velocità di navigazione remota è limitata dall'upload della linea di casa. |
| **Accesso diretto alla LAN:** permette di usare risorse interne come se si fosse fisicamente a casa. | **Gestione IP Dinamico:** se l'ISP cambia l'IP pubblico, serve configurare un servizio **DDNS** (es. DuckDNS). |
| **Zero costi ricorrenti:** completamente open-source e privo di abbonamenti mensili. | **Manutenzione a carico dell'utente:** aggiornamenti del container e monitoraggio sicurezza sono responsabilità dell'admin. |
| **Prestazioni e leggerezza:** WireGuard gira nel kernel Linux con overhead minimo (~4.000 righe di codice). | **Nessun cambio nazione:** l'IP di uscita resta sempre quello della propria abitazione. |

---

## 🛠️ 4. Prerequisiti

* Sistema operativo **Ubuntu Linux** (22.04 / 24.04 LTS)
* **Docker Engine** e **Docker Compose** installati
* Accesso amministrativo (`sudo`) per la configurazione del firewall **UFW**

---


## ⚡ Quick Start: Replica il Lab da Zero in 3 Minuti

Chiunque può clonare e avviare questo laboratorio su un host Ubuntu/Debian con Docker installato seguendo questi passaggi:

```bash
# 1. Clona il repository
git clone https://github.com/michelabs01/lab-home-vpn-wireguard-docker.git
cd lab-home-vpn-wireguard-docker

# 2. Genera l'hash bcrypt della tua password Admin (es. LabVpn2026!)
docker run --rm ghcr.io/wg-easy/wg-easy wgpw 'LabVpn2026!'

# 3. Crea il file .env e imposta il tuo IP locale/pubblico e l'hash
cp .env.example .env
# Nota tecnica: in Docker Compose raddoppia i simboli '' nell'hash (es. \$2a\[12\]...)
nano .env

# 4. Avvia il server VPN in background
docker compose up -d
```

### Come Verificare che il Tunnel Funzioni Davvero
1. **Accesso Web UI:** apri `http://127.0.0.1:51821` sul server (oppure usa `ssh -L 51821:127.0.0.1:51821 utente@ip-server` da remoto).
2. **Creazione Peer:** clicca su **+ New**, crea un client e scansiona il **QR Code** dall'app ufficiale **WireGuard** (Android/iOS/Desktop).
3. **Verifica Handshake Crittografico:** attiva il tunnel sul client, genera traffico web e controlla sul server con:
   ```bash
   docker exec -it wg-easy wg show
   ```
   Se compaiono `latest handshake` e i contatori `transfer: ... received / ... sent`, il tunnel cifrato è attivo e funzionante.

---

## 🚀 5. Guida Passo-Passo al Deploy

### Step 1: Clonare il repository
```bash
git clone https://github.com/michelabs01/lab-home-vpn-wireguard-docker.git
cd lab-home-vpn-wireguard-docker
```

### Step 2: Generare l'hash sicuro della password Admin
Per evitare di salvare password in chiaro nei file di configurazione, generiamo un hash **bcrypt** usando l'utility ufficiale `wgpw` direttamente tramite container effimero:
```bash
docker run --rm -it ghcr.io/wg-easy/wg-easy wgpw 'TuaPasswordSicura2026!'
```
*(Copia la stringa generata che inizia con `$2a$...` o `$2b$...`)*

### Step 3: Configurare le variabili d'ambiente (`.env`)
Crea il file `.env` partendo dal template (il file `.env` è già escluso da Git tramite `.gitignore`):
```bash
cp .env.example .env
nano .env
```
Inserisci il tuo IP pubblico (o dominio DDNS) in `WG_HOST` e l'hash appena generato in `PASSWORD_HASH`.

### Step 4: Avviare l'infrastruttura VPN con Docker Compose
```bash
docker compose up -d
```
Verifica che il container sia attivo e in salute:
```bash
docker ps
```

![Avvio Container Docker](assets/01-docker-up.png)
> *Figura 1: Verifica dello stato del container `wg-easy` attivo e delle porte mappate.*

---

## 🔒 6. Hardening & Sicurezza (UFW Firewall)

Applichiamo il **principio del minimo privilegio** configurando `ufw` su Ubuntu affinché accetti traffico esterno solo sulla porta UDP di WireGuard, bloccando qualsiasi tentativo di accesso diretto alla Web UI da reti esterne:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 51820/udp comment 'WireGuard VPN Tunnel'
sudo ufw enable
sudo ufw status verbose
```

![Configurazione Firewall UFW](assets/02-ufw-hardening.png)
> *Figura 2: Regole firewall UFW attive con esposizione limitata alla sola porta `51820/udp`.*

---

## 📱 7. Creazione del Client e Verifica del Tunnel

1. Apri il browser sul server Ubuntu e vai su `http://127.0.0.1:51821` (oppure accedi tramite tunnel SSH: `ssh -L 51821:127.0.0.1:51821 utente@ip-server`).
2. Effettua il login con la password scelta nello Step 2.
3. Clicca su **+ New Client**, assegna un nome (es. `Smartphone-Personale`) e scansiona il **QR Code** dall'app ufficiale **WireGuard** (iOS / Android).

![Dashboard Web UI WireGuard](assets/03-webui-peer.png)
> *Figura 3: Creazione del peer client tramite Web UI locale e generazione del profilo crittografico.*

### Verifica Crittografica dell'Handshake (CLI)
Sul server Ubuntu, ispezioniamo l'interfaccia di rete virtuale `wg0` dentro il container per verificare lo scambio delle chiavi e il traffico cifrato:

```bash
docker exec -it wg-easy wg show
```

![Verifica Handshake WireGuard](assets/04-handshake-verify.png)
> *Figura 4: Output di `wg show` che conferma l'avvenuto handshake crittografico, l'endpoint del client e i byte trasferiti nel tunnel.*

### Demo Rapida del Flusso Operativo
![Demo Flusso WireGuard](assets/05-demo-flow.gif)
> *Figura 5: Dimostrazione end-to-end della creazione di un peer e dell'attivazione del tunnel VPN.*

---

## 🧹 8. Pulizia e Smontaggio del Lab

Per arrestare e rimuovere il container al termine dei test:
```bash
docker compose down
```
*(Per rimuovere anche le chiavi e le configurazioni generate, eliminare la cartella `./config`)*
