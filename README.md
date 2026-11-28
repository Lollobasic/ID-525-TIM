# General Mobile ID525TM — Guida pratica e problemi noti

Questa guida nasce dalla mia esperienza diretta con il **General Mobile ID525TM**, il modem 5G indoor distribuito da TIM per le offerte FWA 5G.

Ho raccolto qui le caratteristiche che ho potuto verificare, le prove effettuate e alcune configurazioni che possono tornare utili a chi utilizza questo dispositivo, soprattutto con SIM di operatori diversi da TIM.

Non è una documentazione ufficiale: alcune informazioni potrebbero cambiare in base alla versione del firmware.

---

## 1. Caratteristiche del dispositivo

Il modello commercializzato da TIM è identificato dalla sigla `ID525TM`.

**Caratteristiche principali:**

- **Rete mobile:** supporto 4G/LTE e 5G, con possibilità di utilizzare anche la modalità 5G SA.
- **Aggregazione delle bande:** durante i miei test ho osservato una connessione con due bande LTE e una 5G contemporaneamente (2CA + 5G). Il risultato dipende dalla rete dell'operatore e dalla copertura.
- **Wi-Fi:** dual-band Wi-Fi 7, con frequenze a 2,4 GHz e 5 GHz. Non dispone della banda a 6 GHz.
- **SIM:** uno slot Nano-SIM.
- **Ethernet:** due porte LAN da 1 Gbps.
- **USB:** una porta USB sul retro. Al momento, però, non ho trovato funzionalità o riferimenti a questa porta all'interno del firmware.
- **Antenne:** integrate all'interno del dispositivo.

L'interfaccia web è disponibile in due lingue: italiano e inglese.

---

## 2. Pannello di controllo e funzionalità

Al primo accesso, durante la configurazione iniziale, il modem richiede di modificare la password predefinita dell'interfaccia web.

Tra le impostazioni disponibili ho trovato:

- **Gestione SIM:** è possibile modificare il PIN della SIM dal percorso `Settings > Cellular`.
- **Roaming:** è possibile abilitare o disabilitare il roaming dati.
- **Modalità di rete:** si può scegliere tra `4G/5G` e `5G SA`.
- **Filtri di rete:** sono presenti MAC Address Filter, IP Address Filter e URL Filter.
- **Aggiornamento firmware:** il pannello prevede la possibilità di aggiornare il firmware del dispositivo.

Una mancanza che ho notato riguarda la configurazione dei DNS: non ho trovato una sezione che permetta di modificarli manualmente dal pannello di controllo.

Per quanto riguarda gli aggiornamenti firmware, è presente la relativa funzione nell'interfaccia, ma al momento non sono riuscito a trovare firmware disponibili pubblicamente o pacchetti di aggiornamento da scaricare.

---

## 3. Compatibilità con altri operatori

Ho effettuato test con SIM di diversi operatori e il modem si è dimostrato utilizzabile con SIM che non si appoggiano alla rete TIM. Sotto rete TIM potrebbe NON FUNZIONARE!

In caso di necessità è sufficiente configurare manualmente l'APN corretto dal pannello di controllo.

---

## 4. Wi-Fi: problemi con la rete a 5 GHz

Durante i miei test ho riscontrato alcuni problemi con la rete Wi-Fi a 5 GHz, soprattutto per quanto riguarda la compatibilità con determinati dispositivi.

Di fabbrica, il modem utilizza lo stesso SSID per le frequenze a 2,4 e 5 GHz. Questo può portare alcuni dispositivi a rimanere collegati alla 2,4 GHz anche quando si trovano vicino al modem.

Un altro aspetto riguarda la selezione automatica dei canali. Il modem può utilizzare canali DFS e una larghezza di banda fino a 160 MHz. Con alcune schede wireless, la rete a 5 GHz può non essere visibile oppure presentare problemi di connessione.

Non ho verificato il comportamento del sistema di rilevamento radar del modem, quindi non è possibile attribuire con certezza questi problemi alla gestione DFS.

Per questo motivo consiglio di provare un canale non DFS (36, 40, 44 o 48) e una larghezza di banda di 80 MHz. Nel mio caso questa configurazione ha migliorato la compatibilità con diversi dispositivi.

---

## 5. Separare le reti Wi-Fi a 2,4 e 5 GHz

Per evitare che i dispositivi rimangano collegati alla frequenza sbagliata, consiglio di separare i due SSID.

### 5.1 Accesso al pannello

Apri il browser e collegati all'indirizzo:

`http://192.168.224.1`

Se non funziona, verifica l'indirizzo del gateway della tua rete locale.

Accedi al pannello amministrativo e apri **Wi-Fi Settings**.

### 5.2 Disattivare MLO

Nella sezione **Wi-Fi Home Settings**, disattiva **Multi-Link Operation (MLO)**.

Nel firmware che ho provato, questa impostazione deve essere disattivata per poter gestire separatamente i nomi delle reti a 2,4 e 5 GHz.

### 5.3 Configurare la rete a 5 GHz

Apri **Wi-Fi Radio Settings** e modifica:

- **Wi-Fi Radio:** `5G`
- **Wi-Fi Channel:** `36`, `40`, `44` oppure `48`
- **Wi-Fi Bandwidth:** `80MHz`

### 5.4 Modificare il nome della rete

Nella sezione **Wi-Fi SSID Settings**:

1. Imposta **Interface** su `5G_Main`.
2. Modifica il campo **SSID**, aggiungendo ad esempio `_5G` al nome esistente.
3. Puoi mantenere la stessa password utilizzata per la rete a 2,4 GHz.

Esempio:

- `Casa` — 2,4 GHz
- `Casa_5G` — 5 GHz

### 5.5 Salvare le modifiche

Premi **Save** e attendi che la rete Wi-Fi torni disponibile.

A questo punto potrai scegliere manualmente a quale rete collegare i tuoi dispositivi.

---

## 6. Come migliorare la ricezione del 5G

Il posizionamento del modem può influire sensibilmente sulle prestazioni della connessione, soprattutto perché le antenne sono integrate e non è prevista una normale connessione per antenne esterne.

### Posizionamento

Alcuni accorgimenti utili:

- Posiziona il modem vicino a una finestra.
- Prova diverse finestre e orientamenti, anche a pochi metri di distanza.
- Evita di collocarlo dietro mobili, pareti particolarmente spesse o oggetti metallici.
- Non considerare necessariamente la finestra più vicina come quella con la ricezione migliore: dipende dalla posizione della BTS e dagli ostacoli presenti.

### Interpretare i valori del segnale

Nella sezione **Cellular Status** puoi controllare i parametri della connessione mobile.

I principali valori da osservare sono:

| Parametro  | Significato                                |
| ---------- | ------------------------------------------ |
| RSRP       | Potenza del segnale ricevuto               |
| RSRQ       | Qualità del segnale                        |
| SINR / SNR | Rapporto tra segnale e interferenze/rumore |
| PCI        | Identificativo fisico della cella          |
| Band       | Banda di frequenza utilizzata              |

Per quanto riguarda l'RSRP, valori meno negativi indicano generalmente una ricezione migliore.

Indicativamente:

- **RSRP superiore a -90 dBm:** segnale molto buono.
- **Da -90 a -105 dBm:** segnale buono.
- **Da -105 a -115 dBm:** segnale debole.
- **Inferiore a -115 dBm:** segnale molto debole.

Per il SINR, valori superiori a 10 dB sono generalmente un buon punto di partenza, mentre valori più alti indicano condizioni radio migliori.

Questi valori sono soltanto indicativi: la qualità effettiva della connessione dipende anche dalla congestione della cella, dalle bande utilizzate e dalle condizioni della rete.

---

## 7. VoIP

Nel pannello del modem è presente anche una sezione dedicata alla configurazione **VoIP**.

Permette di accedere ai parametri relativi alla telefonia, ma la configurazione e l'effettivo funzionamento dipendono dai dati forniti dall'operatore e dalla compatibilità del servizio.

La sezione merita un approfondimento separato, soprattutto per chi vuole utilizzare il modem anche per la gestione della telefonia.

---

## 8. Contributi

Questa guida è frutto dei miei test e delle prove che ho effettuato direttamente sul dispositivo. Non pretendo che sia completa o priva di errori.

Se avete riscontrato comportamenti diversi, avete informazioni più precise o volete aggiungere qualcosa, sentitevi liberi di correggermi e contribuire alla guida. Ogni dettaglio in più è ben accetto!

---

*Progetto indipendente, non affiliato a TIM o General Mobile.*
