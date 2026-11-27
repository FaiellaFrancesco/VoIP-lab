# Lab VoIP — Guida completa alla struttura e al funzionamento

> Documento di riferimento del progetto *VoIP-lab*.
> Obiettivo: capire **esattamente** com'è fatto e perché funziona ogni pezzo —
> attacchi e difese — in modo da poterlo spiegare, difendere e riprodurre.

---

## Indice
1. [Obiettivo e tesi](#1-obiettivo-e-tesi)
2. [Quadro d'insieme (modello mentale)](#2-quadro-dinsieme-modello-mentale)
3. [Concetti Docker usati](#3-concetti-docker-usati)
4. [Mappa dei file del progetto](#4-mappa-dei-file-del-progetto)
5. [La rete](#5-la-rete)
6. [Il centralino Asterisk](#6-il-centralino-asterisk)
7. [Il telefono-vittima](#7-il-telefono-vittima)
8. [L'attaccante (attacco 1)](#8-lattaccante-attacco-1)
9. [Lo spoofer (attacco 2)](#9-lo-spoofer-attacco-2)
10. [Come funziona una chiamata](#10-come-funziona-una-chiamata)
11. [I due attacchi](#11-i-due-attacchi)
12. [Le difese e l'interruttore insecure/secure](#12-le-difese-e-linterruttore-insecuresecure)
13. [Confronto prima/dopo](#13-confronto-primadopo)
14. [Limiti e conclusioni](#14-limiti-e-conclusioni)
15. [Diario tecnico dei problemi risolti](#15-diario-tecnico-dei-problemi-risolti)
16. [Glossario](#16-glossario)
17. [Cheat sheet dei comandi](#17-cheat-sheet-dei-comandi)

---

## 1. Obiettivo e tesi

Il lab dimostra una tesi precisa: **i protocolli di base del VoIP (SIP e RTP) sono progettati per funzionare, non per essere sicuri.** Senza cifratura né autenticazione, un attaccante sulla stessa rete può:

- **ascoltare la conversazione** (*eavesdropping*, colpisce il flusso audio **RTP**);
- **falsificare l'identità del chiamante** (*caller ID spoofing*, colpisce la segnalazione **SIP**).

Il lab non si ferma agli attacchi: mostra anche le **difese** (autenticazione, SRTP, SIP/TLS) e le rende **commutabili con un solo flag**, per un confronto prima/dopo. Conclusione: non ci si affida ai soli protocolli iniziali, serve difesa consapevole e a più livelli.

Tutto gira dentro **Docker**, così l'intera rete telefonica è riproducibile con un comando.

---

## 2. Quadro d'insieme (modello mentale)

Immagina un **condominio**: il **corridoio** che collega gli appartamenti è la **rete bridge** di Docker (uno *switch* virtuale); gli **appartamenti** sono i container.

```
        Rete bridge Docker (172.20.0.0/24)  =  "lo switch"
  ┌──────────────────────────────────────────────────────────────┐
  │  ASTERISK        TELEFONO        ATTACCANTE       SPOOFER      │
  │  (centralino)    (vittima)       (intercetta)     (falsifica)  │
  │  172.20.0.10     172.20.0.20     172.20.0.66       172.20.0.99 │
  └──────────────────────────────────────────────────────────────┘
```

**Il concetto chiave:** ogni chiamata è fatta di **due flussi separati e indipendenti**.

| Flusso | Protocollo | Cosa trasporta | Attacco | Difesa |
|---|---|---|---|---|
| **Segnalazione** | **SIP** | "chi chiama chi", squilli, chiusura | Spoofing | Autenticazione + TLS |
| **Media** | **RTP** | l'audio vero e proprio | Intercettazione | SRTP |

---

## 3. Concetti Docker usati

| Concetto | Cos'è | Nel lab |
|---|---|---|
| **Immagine** | Lo "stampo" di una macchina col software già installato | Immagini per Asterisk, baresip, attaccante, spoofer |
| **Container** | Un'istanza in esecuzione di un'immagine | `voip-asterisk`, `voip-phone`, `voip-attacker`, `voip-spoofer` |
| **Dockerfile** | La "ricetta" per costruire un'immagine | Uno per ogni componente |
| **docker compose** | Un file che descrive tutti i container + la rete | `docker-compose.yml` |
| **Rete bridge** | Switch virtuale che collega i container | `voip_net`, sottorete `172.20.0.0/24` |
| **IP statico (IPAM)** | Indirizzo fisso per container | `.10 .20 .66 .99` |
| **Capability** | Permesso specifico dato a un container | `NET_ADMIN`, `NET_RAW` all'attaccante |
| **sysctl** | Parametro del kernel per quel container | `net.ipv4.ip_forward=1` sull'attaccante |
| **Volume** | Cartella condivisa container↔host | `./captures` per i `.pcap` |
| **Profilo** | Etichetta che decide se un servizio parte | `insecure` (attacchi) / `secure` (difese) |

> **I profili sono il cuore dell'interruttore difese.** I servizi con un `profiles:` partono solo se quel profilo è richiesto; quelli senza partono sempre. Così esistono due varianti di Asterisk e di telefono (una in chiaro, una sicura) con lo stesso nome/IP: ne parte una sola per volta, a seconda del profilo.

---

## 4. Mappa dei file del progetto

```
voip-lab/
├── docker-compose.yml          # orchestra i container + la rete (profili secure/insecure)
├── gen_secret.py               # genera secret.wav (8kHz mono, ~60s)
│
├── asterisk/                   # il CENTRALINO
│   ├── Dockerfile              #   Asterisk + genera il certificato TLS self-signed
│   ├── pjsip.insecure.conf     #   config in chiaro, con endpoint anonimo (profilo insecure)
│   ├── pjsip.secure.conf       #   config sicura: auth + SRTP + TLS (profilo secure)
│   ├── extensions.conf         #   il "dialplan" (estensione 500 = Echo)
│   └── secret.wav              #   (residuo del vecchio Playback; ora la 500 usa Echo)
│
├── phone/                      # il TELEFONO-VITTIMA (baresip)
│   ├── Dockerfile
│   ├── config                  #   audio/moduli di baresip (incl. srtp)
│   ├── accounts.insecure       #   account UDP in chiaro (profilo insecure)
│   ├── accounts.secure         #   account TLS sulla 5061 (profilo secure)
│   ├── accounts                #   account base cotto nell'immagine (sovrascritto dai profili)
│   └── secret.wav              #   l'audio noto (60s) che la vittima "dice"
│
├── attacker/                   # ATTACCO 1: intercettazione
│   └── Dockerfile              #   arpspoof (dsniff) + tcpdump
│
├── spoofer/                    # ATTACCO 2: spoofing
│   ├── Dockerfile              #   sipp
│   └── spoof.xml               #   scenario SIP con From: falsificato
│
├── notes/
│   ├── istruzioni.md           # comandi passo-passo per la demo
│   └── STRUTTURA_LAB.md        # questo documento
│
└── captures/                   # (creata automaticamente) i .pcap catturati
```

---

## 5. La rete

```yaml
networks:
  voip_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
```

Un bridge Linux **si comporta come uno switch**: impara i MAC e inoltra ogni pacchetto **solo** al destinatario giusto. Conseguenza fondamentale: l'attaccante **non vede** di default il traffico altrui — deve guadagnarsi quella visibilità con l'**ARP spoofing**. È ciò che rende il lab realistico e non un trucco.

---

## 6. Il centralino Asterisk

**Asterisk** è un PBX (centralino software). Fa da **Registrar** (registra i telefoni), **Proxy SIP** (instrada la segnalazione) e **relay del media**.

### Dockerfile
Parte da `ubuntu:24.04` (Debian ha **rimosso** il pacchetto asterisk), installa Asterisk + openssl, e **genera un certificato self-signed** per il TLS:
```dockerfile
RUN mkdir -p /etc/asterisk/keys \
 && openssl req -x509 -newkey rsa:2048 -nodes \
      -keyout /etc/asterisk/keys/asterisk.key \
      -out /etc/asterisk/keys/asterisk.crt \
      -days 3650 -subj "/CN=172.20.0.10"
```
Il `pjsip.conf` NON è copiato: viene **montato** dal compose (insecure o secure).

### pjsip — due varianti
- **`pjsip.insecure.conf`**: endpoint `6001`/`6002` autenticati, codec G.711, transport **UDP 5060 in chiaro**, e un endpoint speciale **`[anonymous]`** che accetta chiamate NON autenticate (la falla per l'attacco 2).
- **`pjsip.secure.conf`**: uguale ma **senza** `[anonymous]` (→ chiamate anonime rifiutate con 401), con **`media_encryption=sdes`** (→ SRTP obbligatorio sull'audio) e un **transport TLS su 5061** che usa il certificato (→ segnalazione cifrata).

### extensions.conf (il dialplan)
L'estensione chiave è la **`500`**: `Answer()` + **`Echo()`** rimanda indietro l'audio ricevuto. Vantaggi: nessun file audio richiesto lato Asterisk, e la chiamata **resta aperta** (tempo per catturare).

---

## 7. Il telefono-vittima

È **baresip**, un softphone da riga di comando, ideale **headless** (senza schermo/scheda audio) in un container.

### config (audio headless + SRTP)
- `audio_source aufile,/root/secret.wav` → il "microfono" riproduce il file audio noto (niente hardware; lavora a 8 kHz come G.711).
- `audio_player aufile,...` → "altoparlante" su file.
- `module srtp.so` → abilita il supporto SRTP.

### accounts — due varianti (montate dal profilo)
- **`accounts.insecure`**: `transport=udp` (porta 5060 in chiaro) + `mediaenc=srtp` (best-effort).
- **`accounts.secure`**: `transport=tls` sulla **porta 5061** + `mediaenc=srtp`.

Il `mediaenc=srtp` è **best-effort**: in insecure l'audio resta in chiaro (l'attacco funziona), in secure Asterisk impone SRTP (l'attacco fallisce). Un solo telefono, due comportamenti grazie ai due account.

> baresip non verifica il certificato del server (nessun CA file impostato), quindi accetta il self-signed: va bene in laboratorio.

---

## 8. L'attaccante (attacco 1)

Container con **`dsniff`** (fornisce `arpspoof`), **`tcpdump`**, `iproute2`, `ping`. Resta vivo in attesa (`sleep infinity`); si entra con `docker exec`.

Righe speciali nel compose:
- **`cap_add: NET_ADMIN, NET_RAW`** → permessi per forgiare pacchetti ARP e sniffare.
- **`sysctls: net.ipv4.ip_forward=1`** → inoltra i pacchetti intercettati, così la chiamata non si interrompe durante il MITM.
- **`volumes: ./captures:/captures`** → i `.pcap` escono sull'host.

---

## 9. Lo spoofer (attacco 2)

Container con **`sipp`** (generatore di traffico SIP). Lo scenario **`spoof.xml`** invia un `INVITE` con un `From:` falso:
```
From: "Assistenza Banca" <sip:800123456@banca.example>
```
Chiama l'estensione `500`. In modalità insecure l'endpoint `[anonymous]` lo accetta → identità falsificata accettata. È il meccanismo del **vishing**.

---

## 10. Come funziona una chiamata

1. **Registrazione**: il telefono manda `REGISTER` → Asterisk memorizza dove si trova (`Not in use`).
2. **Segnalazione SIP**: `INVITE` (con **SDP**: codec + porte) → `100 Trying` → `200 OK` → `ACK`.
3. **Media RTP**: parte l'audio G.711 (in SRTP se la difesa è attiva), in entrambe le direzioni.
4. **Chiusura**: `BYE`.

Nell'`INVITE` sono già visibili le due debolezze: il **`From:` non è verificato** (→ spoofing) e tutto è **in chiaro** (→ intercettazione) — finché non si attivano autenticazione, SRTP e TLS.

---

## 11. I due attacchi

**Attacco 1 — Intercettazione.** L'attaccante avvelena le tabelle ARP di vittima e Asterisk (MITM), cattura l'RTP con `tcpdump`, e in Wireshark `Telephony → RTP → Play Streams` **riascolta la telefonata**. Possibile perché l'RTP è in chiaro.

**Attacco 2 — Spoofing.** Lo spoofer (senza credenziali) invia un `INVITE` con `From:` falso; il centralino con endpoint anonimo lo accetta. Il `From:` falso è leggibile in chiaro (`Telephony → VoIP Calls`).

---

## 12. Le difese e l'interruttore insecure/secure

L'interruttore sono i **profili**: due comandi, zero modifiche a mano.
```bash
docker compose --profile insecure up --build   # attacchi funzionano
docker compose --profile secure   up --build   # attacchi falliscono
```

| Difesa | Dove | Cosa fa |
|---|---|---|
| **Autenticazione** | `pjsip.secure.conf` senza `[anonymous]` | chiamata anonima → `401 Unauthorized` |
| **SRTP** | `media_encryption=sdes` + `mediaenc=srtp` | audio cifrato → catturato = solo rumore |
| **SIP/TLS** | transport TLS 5061 + certificato + account `transport=tls` | segnalazione cifrata → `TLSv1.2`, illeggibile |

> **Perché servono sia SRTP sia TLS:** con SDES la chiave SRTP viaggia nell'SDP. Se il SIP fosse in chiaro, un attaccante leggerebbe la chiave e decifrerebbe l'audio. TLS protegge la chiave. I due lucchetti si completano.

---

## 13. Confronto prima/dopo

| Attacco | `insecure` | `secure` |
|---|---|---|
| Intercettazione audio (RTP) | audio riascoltabile | solo rumore (SRTP) |
| Lettura segnalazione (SIP) | `From:`, chiave in chiaro | `TLSv1.2` illeggibile |
| Caller ID spoofing | passa (`200 OK`) | bloccato (`401`) |

Stesso attacco, un solo flag di differenza, esito opposto.

---

## 14. Limiti e conclusioni

- Le difese proteggono **dentro la rete IP**: verso la **PSTN** la protezione si interrompe al gateway.
- SRTP richiede la **gestione delle chiavi** (MIKEY/ZRTP).
- L'autenticazione ferma l'**estraneo**, non un **insider** con credenziali valide che mente sul `From:` → per quello serve firmare l'identità (**STIR/SHAKEN**).

Conclusione: il VoIP non va messo in produzione senza una valutazione dei rischi e una strategia di difesa a più livelli.

---

## 15. Diario tecnico dei problemi risolti

| # | Sintomo | Causa | Soluzione |
|---|---|---|---|
| 1 | `asterisk has no installation candidate` | Debian bookworm ha rimosso il pacchetto | Base immagine → **Ubuntu 24.04** |
| 2 | `ausine: supports only 48kHz` → call chiusa | il tono sintetico va solo a 48 kHz, G.711 vuole 8 kHz | sorgente audio → **`aufile`** (WAV a 8 kHz) |
| 3 | `File secret does not exist` | percorso suoni diverso su Ubuntu | estensione 500 → **`Echo()`** (nessun file) |
| 4 | `terminated (duration: 3 secs)` | `aufile` arriva a fine file e baresip chiude | WAV allungato a **60 secondi** |
| 5 | `Conflict... name voip-asterisk in use` | il `down` semplice non rimuove il centralino del profilo | `down` con **entrambi i profili** + `--remove-orphans` |
| 6 | spoof passa anche senza difese attese | serviva una falla esplicita | endpoint **`[anonymous]`** (volutamente insicuro) |
| 7 | come provare SRTP con TLS attivo | la riga `a=crypto` è nascosta dal tunnel TLS | prova via **audio non ricostruibile** (non via SDP) |

---

## 16. Glossario

| Termine | Significato |
|---|---|
| **VoIP** | *Voice over IP* — voce su rete IP |
| **PSTN** | rete telefonica tradizionale (a circuito) |
| **PBX / IP PBX** | centralino (es. Asterisk) |
| **SIP** | *Session Initiation Protocol* — segnalazione |
| **RTP / SRTP** | trasporto audio / la sua versione cifrata |
| **SDP** | descrive la sessione (codec, porte, chiave SRTP) dentro SIP |
| **TLS / SIPS** | tunnel cifrato per la segnalazione |
| **AOR** | *Address Of Record* — dove è registrato un telefono |
| **INVITE / REGISTER / BYE** | messaggi SIP: avvia / registra / chiudi |
| **MAC / ARP** | indirizzo fisico di rete / protocollo IP→MAC |
| **ARP spoofing** | falsificare risposte ARP per dirottare il traffico |
| **MITM** | *Man-In-The-Middle* |
| **IP forwarding** | inoltrare pacchetti non destinati a sé (serve al MITM) |
| **SDES** | metodo che scambia le chiavi SRTP nell'SDP |
| **Capability / profilo** | permesso di un container / etichetta che decide se parte |

---

## 17. Cheat sheet dei comandi

```bash
# Avvio (scegli il profilo)
docker compose --profile insecure up --build     # attacchi
docker compose --profile secure   up --build     # difese

# Cambio profilo (pulizia necessaria)
docker compose --profile insecure --profile secure down --remove-orphans

# Verifiche
docker exec voip-asterisk asterisk -rx "pjsip show endpoints"
docker exec voip-asterisk asterisk -rx "pjsip show transports"
docker exec voip-asterisk asterisk -rx "pjsip show contacts"

# Guidare il telefono
docker attach voip-phone     # 500 + Invio; 'b' riaggancia; Ctrl-P Ctrl-Q stacca

# Attacco 2 (spoofing)
docker exec -it voip-spoofer sipp -sf /root/spoof.xml 172.20.0.10:5060 -m 1 -nostdin

# Nome del bridge (per catturare sull'host)
docker network inspect voip-lab_voip_net -f 'br-{{ printf "%.12s" .Id }}'
```
