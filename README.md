# VoIP-lab

Un piccolo laboratorio per **rompere** e poi **difendere** le comunicazioni VoIP. In pratica ricostruisco un'intera reticella telefonica dentro Docker — un centralino, un telefono-vittima e due container per gli attacchi (uno che intercetta, uno che falsifica l'identità) — per far vedere dal vivo cosa succede quando SIP e RTP viaggiano senza protezioni, e poi come le difese li neutralizzano.

> - Comandi pronti per la demo: **[notes/istruzioni.md](notes/istruzioni.md)**
> - Spiegazione dettagliata di ogni pezzo: **[notes/STRUTTURA_LAB.md](notes/STRUTTURA_LAB.md)**

## 1. Obiettivo

L'idea di fondo: i protocolli base del VoIP (**SIP** e **RTP**) sono nati per *funzionare*, non per essere *sicuri*. Senza cifratura, chi si trova sulla stessa rete può:

1. **Ascoltare la conversazione** (intercettazione / *eavesdropping*) — colpisce il flusso audio **RTP**.
2. **Falsificare l'identità del chiamante** (*caller ID spoofing*) — colpisce la segnalazione **SIP**.

Morale: serve difesa vera (SRTP, SIP/TLS, autenticazione). Il lab dimostra entrambi gli attacchi **e** le rispettive difese, commutabili con un solo flag.

## 2. Mappa dei file del progetto

```
voip-lab/
├── docker-compose.yml          # orchestra i container + la rete (profili secure/insecure)
├── gen_secret.py               # genera secret.wav (8kHz mono, ~60s)
│
├── asterisk/                   # il CENTRALINO
│   ├── Dockerfile              #   immagine Asterisk + genera il certificato TLS self-signed
│   ├── pjsip.insecure.conf     #   config in chiaro, con endpoint anonimo (profilo insecure)
│   ├── pjsip.secure.conf       #   config sicura: auth + SRTP + TLS (profilo secure)
│   ├── extensions.conf         #   il "dialplan": cosa fa un numero quando lo chiami
│   └── secret.wav              #   (residuo del vecchio Playback; ora la 500 usa Echo)
│
├── phone/                      # il TELEFONO-VITTIMA
│   ├── Dockerfile              #   immagine baresip
│   ├── config                  #   audio/moduli di baresip (incl. srtp)
│   ├── accounts.insecure       #   account UDP in chiaro (profilo insecure)
│   ├── accounts.secure         #   account TLS sulla 5061 (profilo secure)
│   └── secret.wav              #   l'audio noto (60s) che la vittima "dice"
│
├── attacker/                   # l'ATTACCANTE (attacco 1: intercettazione)
│   └── Dockerfile              #   immagine con arpspoof + tcpdump
│
├── spoofer/                    # il CHIAMANTE MALEVOLO (attacco 2: spoofing)
│   ├── Dockerfile              #   immagine con sipp
│   └── spoof.xml               #   scenario SIP con From: falsificato
│
├── notes/                      # documentazione
│   ├── istruzioni.md           #   comandi passo-passo per la dimostrazione
│   └── STRUTTURA_LAB.md        #   spiegazione dettagliata dell'architettura
│
└── captures/                   # (creata automaticamente) i .pcap catturati
```

## 3. Requisiti

- **Docker** e **Docker Compose v2** su un host **Linux** (serve per l'ARP spoofing di basso livello).
- **Wireshark** sull'host, per ricostruire l'audio e leggere i messaggi SIP dai `.pcap`.

## 4. Avvio rapido

Il lab ha due modalità, scelte con i **profili** di Docker Compose:

```bash
# Modalità INSICURA (gli attacchi funzionano)
docker compose --profile insecure up --build

# Modalità SICURA (difese attive: gli attacchi falliscono)
docker compose --profile secure up --build
```

> Passa **sempre** un profilo (senza, il centralino non parte).
> Quando **cambi** profilo, prima pulisci i container di entrambi:
> ```bash
> docker compose --profile insecure --profile secure down --remove-orphans
> ```

Controlla che il telefono sia registrato:
```bash
docker exec voip-asterisk asterisk -rx "pjsip show endpoints"
```
`6001` deve risultare `Not in use` (= registrato).

Prova una chiamata con audio:
```bash
docker attach voip-phone     # digita 500 + Invio; 'b' per riagganciare
                             # Ctrl-P poi Ctrl-Q per staccarti senza spegnere
```

## 5. Componenti

| Container | IP | Ruolo |
|---|---|---|
| `voip-asterisk` | 172.20.0.10 | Centralino (PBX): registra i telefoni e instrada SIP/RTP |
| `voip-phone` | 172.20.0.20 | Telefono-vittima (baresip), estensione 6001 |
| `voip-attacker` | 172.20.0.66 | Attacco 1 — intercettazione: arpspoof (ARP poisoning) + tcpdump |
| `voip-spoofer` | 172.20.0.99 | Attacco 2 — spoofing: sipp che invia un INVITE con identità falsa |

`voip-asterisk` e `voip-phone` esistono in **due varianti** (una per profilo, stesso nome e IP): il profilo decide quale parte. `voip-attacker` e `voip-spoofer` girano sempre. Tutti i telefoni sono forzati sul codec **G.711**, così Wireshark ricostruisce l'audio nativamente.

## 6. Gli attacchi in breve

**Attacco 1 — Intercettazione (eavesdropping)**
L'attaccante fa ARP spoofing per mettersi in mezzo (MITM), cattura l'RTP con tcpdump e ricostruisce l'audio in Wireshark. Poiché l'RTP è in chiaro, la conversazione si riascolta.

**Attacco 2 — Caller ID Spoofing (Scenario A)**
Un container esterno **senza credenziali** invia un INVITE con `From: "Assistenza Banca"`. Il centralino, configurato per accettare chiamate anonime, lo instrada. Il `From:` falso è leggibile in chiaro. È il meccanismo del *vishing*.

## 7. Le difese in breve

| Attacco | Difesa | Cosa cambia in modalità `secure` |
|---|---|---|
| Spoofing (att. 2) | **Autenticazione** (niente endpoint anonimo) | la chiamata anonima riceve `401 Unauthorized` |
| Intercettazione audio (att. 1) | **SRTP** (`media_encryption=sdes`) | l'audio catturato è cifrato: solo rumore |
| Lettura segnalazione (att. 1) | **SIP/TLS** (transport su 5061 + certificato) | i messaggi SIP sono illeggibili (`TLSv1.2`) |

Dettaglio interessante: con SRTP la chiave di cifratura viaggia nell'SDP; se il SIP fosse in chiaro, un attaccante potrebbe leggerla. Ecco perché serve **anche** TLS.

## 8. Stato del progetto

- [x] Infrastruttura Docker (centralino + vittima + attaccanti) funzionante
- [x] Chiamata con audio noto stabile (~60s)
- [x] Attacco 1: ARP spoofing + cattura + ricostruzione audio in Wireshark
- [x] Attacco 2: caller ID spoofing con INVITE falsificato
- [x] Contromisure (autenticazione, SRTP, SIP/TLS) con confronto prima/dopo

## 9. Nota sulla sicurezza

Le password SIP e il certificato di questo repository sono **materiale usa-e-getta a scopo didattico**. In un sistema vero le credenziali andrebbero fuori dal codice (es. in un `.env` non versionato) e il certificato firmato da una CA fidata. Stessa cosa per l'endpoint anonimo in `pjsip.insecure.conf`: è **volutamente** insicuro, serve a dimostrare l'attacco 2.
