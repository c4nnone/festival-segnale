# Scheda dati — Segnale

## Dove si trovano e come si aggiornano i dati

Gli eventi e le sedi sono gestiti in un foglio Google pubblicato sul web in formato CSV. Chi aggiorna i dati modifica le schede `eventi` e `sedi` nel foglio; non deve modificare i file JSON né fare un commit nella repository.

I dati pubblicati sono leggibili da chiunque abbia i rispettivi indirizzi. Nel foglio vanno quindi inserite solo informazioni che possono essere rese pubbliche.

La pagina Programma legge i dati da questi due indirizzi:

- Eventi: `https://docs.google.com/spreadsheets/d/e/2PACX-1vSXo9jxVKDPpY83bgtni3WMnv2HPT0MssnyUSOL3xbRlkNvCPjUQ6v9wB7sxj53ESUXiWSeRHeZ-mC_/pub?gid=861830367&single=true&output=csv`
- Sedi: `https://docs.google.com/spreadsheets/d/e/2PACX-1vSXo9jxVKDPpY83bgtni3WMnv2HPT0MssnyUSOL3xbRlkNvCPjUQ6v9wB7sxj53ESUXiWSeRHeZ-mC_/pub?gid=602633517&single=true&output=csv`

I file JSON eventualmente presenti nella cartella `dati/` sono copie di riferimento: la pagina Programma non li legge.

## Entità e campi

### Evento

| Campo | Significato | Esempio |
|---|---|---|
| `id` | identificatore dell’evento | `1` |
| `titolo` | titolo dell’evento | `Lettere in movimento` |
| `data` | data in formato `AAAA-MM-GG` | `2026-06-12` |
| `orario` | orario in formato `HH:MM` | `10:00` |
| `categoria` | categoria dell’evento | `Incontro` |
| `descrizione` | descrizione dell’evento | `Un incontro su tipografia e comunicazione visiva.` |
| `immagine` | percorso dell’immagine nel sito | `assets/lettere-in-movimento.svg` |
| `immagine_alt` | testo alternativo dell’immagine | `Lettere geometriche disposte su una griglia` |
| `sede_id` | identificatore della sede dell’evento | `1` |

### Sede

| Campo | Significato | Esempio |
|---|---|---|
| `id` | identificatore della sede | `1` |
| `nome` | nome della sede | `Officina Nord — Sede centrale` |
| `indirizzo` | indirizzo della sede | `Corso Duca degli Abruzzi 24, Torino` |

## Chiavi e relazione

La chiave identificativa di ciascuna entità è `id`, univoco all’interno della rispettiva scheda. Una sede può ospitare più eventi; ogni evento fa riferimento alla sede tramite `sede_id`, che corrisponde al campo `id` della scheda `sedi`.

Il browser legge dal CSV tutti i valori come testo. Per questo il codice confronta `sede_id` e `id` come stringhe.

## Quantità e aggiornamento

Il foglio contiene sei eventi e tre sedi. Per aggiornare i dati si modificano le righe nelle schede `eventi` e `sedi` del foglio pubblicato. Le modifiche diventano disponibili sul sito dopo il successivo caricamento dei dati; possono servire alcuni minuti.

## Che cosa mostra la pagina

La pagina Programma legge gli eventi e le sedi dai rispettivi CSV. Per ogni evento mostra titolo, data, orario, categoria, descrizione, immagine e nome della sede. Se il `sede_id` di un evento non corrisponde a una sede, mostra `Sede da definire`.

## Schema Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita
    SEDE {
        string id PK
        string nome
        string indirizzo
    }
    EVENTO {
        string id PK
        string titolo
        string data
        string orario
        string categoria
        string descrizione
        string immagine
        string immagine\_alt
        string sede\_id FK
    }