# Todeight

App Android per **task** e **ricorrenze** (abitudini), con widget per la schermata Home.

Questo repository contiene solo gli **APK firmati** delle versioni pubblicate (sezione [Releases](../../releases)): da qui l'app scarica i propri aggiornamenti.

**Ultima versione:** [Releases › Latest](../../releases/latest)

---

## Funzioni principali

- **Task**: categorie (pillole in alto), sottotask, scadenza con orario, filtro Tutti / Oggi / Futuro / Senza data, sezione "Completati" in fondo.
- **Ricorrenze**: in certi giorni della settimana, ogni X giorni, ogni mese o ogni anno, con categorie proprie, serie e statistiche (costanza, "Da recuperare").
- **Promemoria**: notifica all'orario del task o della ricorrenza; opzione "Promemoria fisso sullo schermo" (resta visibile finché non lo tocchi).
- **Widget**: Lista task, Ricorrenze di oggi, Task e ricorrenze, Settimana (7 giorni con agenda ed eventi del calendario) e Aggiunta rapida. Ogni widget può mostrare tutte le categorie o una sola.
- **Stili**: 5 look pronti (Classico, Vetro, Minimal, AMOLED, Dinamico) che impostano app e widget con un tocco, poi rifinibili in **Grafica App** e **Grafica Widget**, con anteprima prima di applicare.
- **Sincronizzazione** (facoltativa): invio di task e ricorrenze a **Google Tasks** e/o a calendari locali del telefono (utile con Samsung Calendar).
- **Backup**: esportazione e importazione in un file.
- **Privacy**: blocco con impronta/volto, contenuto nascosto nelle notifiche quando il blocco è attivo.
- **Impostazioni** divise per categorie, con ricerca.
- Lingua: italiano (inglese se il telefono è in inglese).

## Requisiti

- Android **8.0** o successivo.

## Installazione (la prima volta)

1. Apri [l'ultima versione](../../releases/latest) dal telefono e scarica il file `Todeight-vN.apk`.
2. Aprilo: Android chiederà di consentire l'installazione di app dal browser / file manager ("Installa app sconosciute"). Consentila.
3. Tocca **Installa**.

## Aggiornamenti

Non serve tornare qui: l'app controlla da sola le nuove versioni (al massimo ogni 12 ore) e le propone con un avviso. Puoi anche controllare a mano da **Impostazioni › Aggiornamenti**.

Sicurezza degli aggiornamenti:
- l'APK viene scaricato solo da GitHub (HTTPS);
- l'app ne verifica l'impronta **SHA-256** con quella scritta nelle note della release;
- Android installa l'aggiornamento solo se è firmato con la stessa chiave dell'app già installata.

La prima volta Android chiede di consentire a Todeight di installare app: serve solo per gli aggiornamenti.

### Verificare un APK a mano

Ogni release riporta nelle note la riga `sha256: …`. Per controllarla:

- Windows (PowerShell): `Get-FileHash .\Todeight-v7.apk -Algorithm SHA256`
- Linux / macOS: `sha256sum Todeight-v7.apk`

## Permessi e perché servono

| Permesso | A cosa serve |
|---|---|
| Notifiche | mostrare i promemoria |
| Sveglie e promemoria (sveglie esatte) | far arrivare i promemoria all'orario preciso |
| Promemoria a schermo intero | il "promemoria fisso sullo schermo" (facoltativo) |
| Calendario | widget Settimana (eventi del telefono) e calendari "Todeight" per Samsung Calendar |
| Installa app | installare gli aggiornamenti |
| Account Google | solo se attivi la sincronizzazione con Google Tasks |
| Impronta / volto | solo se attivi il blocco dell'app |

## Privacy

I dati restano sul telefono. L'app non ha pubblicità né statistiche di utilizzo. Escono dal telefono solo:
- i task e le ricorrenze che scegli di inviare a **Google Tasks** (se attivi la sincronizzazione);
- la richiesta a GitHub per controllare e scaricare gli aggiornamenti.

Il backup automatico di Android è disattivato: usa **Impostazioni › Backup** per esportare i dati.

## Problemi comuni

- **I promemoria arrivano in ritardo o non arrivano**: controlla in Impostazioni di Android › App › Todeight che le **Notifiche** siano attive e che **Sveglie e promemoria** sia consentito. Su alcuni telefoni conviene anche togliere l'app dall'ottimizzazione della batteria.
- **"App non installata" durante un aggiornamento**: succede se l'app installata è una versione di prova con firma diversa. Esporta il backup, disinstalla, installa l'APK da qui e reimporta il backup.
- **Il widget con sfondo trasparente non sfoca lo sfondo giusto**: da Android 13 l'app non può leggere lo sfondo; scegli l'immagine in **Impostazioni › Grafica Widget › Sfondo**.

## Versioni

### 1.6.0 (v7)
- Il repository si chiama ora **Todeight** (prima `todeight-releases`).
- **Chi ha la 1.5.0 o precedenti** deve installare la 1.6.0 a mano una volta (scarica l'APK da [Releases](../../releases/latest) e aprilo): i dati restano. Da qui in poi gli aggiornamenti tornano automatici.

### 1.5.0 (v6)
- Nuova pagina **Stili**: 5 look pronti (Classico, Vetro, Minimal, AMOLED, Dinamico) che impostano app e widget con un tocco.
- **Grafica App**: tema, colori, carattere, vetro e dimensioni in una pagina con anteprima dell'app.
- **Grafica Widget**: divisa in Sfondo, Forma e spazi, Contenuto, con anteprima del widget.
- Le modifiche si provano in anteprima e si salvano con "Applica".
- La ricerca nelle impostazioni porta direttamente alle nuove pagine.

### 1.4.0 (v5)
- Impostazioni riorganizzate per categorie.
- Ricerca nelle impostazioni: tocca un risultato e l'app ti porta alla voce evidenziandola.

### 1.3.0 (v4)
- Promemoria: l'avviso resta finché non lo tocchi o lo scorri (telefono sbloccato) e si espande per leggere tutto.
- Task completati in una sezione a parte in fondo.
- Nuovo filtro nella pagina Task: Tutti, Oggi, Futuro, Senza data.
- Editor task: pillole Oggi, Domani e calendario per la data.

### 1.2.0 (v3)
- Versione di prova degli aggiornamenti automatici.

### 1.1.0 (v2)
- Aggiornamenti automatici dall'app (Impostazioni › Aggiornamenti).
- Notifiche delle ricorrenze corrette.
- Modifica delle categorie direttamente da Task e Ricorrenze.
- Widget: sfocatura legata all'opacità e interruttore per le pillole delle categorie.
