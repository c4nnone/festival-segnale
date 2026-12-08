# Scheda dati — Segnale

## Dove si trovano e come si aggiornano i dati

Gli eventi e le sedi sono conservati in due tabelle del database Supabase: `eventi` e `sedi`. La pagina Programma legge i dati da entrambe le tabelle; la pagina Info e luoghi usa le sedi per creare la galleria e le schede, e gli eventi per indicare che cosa ospita ciascuna sede.

Chi aggiorna i dati interviene dal pannello di Supabase. Non deve modificare i file del sito né fare un commit nella repository.

Le tabelle sono configurate per consentire al sito di leggere i dati, ma non di inserirli, modificarli o cancellarli. Le regole RLS consentono la lettura; il permesso `SELECT` abilita la lettura tramite l’API. Nel sito è usata la publishable key: la secret key non deve essere inserita nel codice né nella repository.

## Entità e campi

### Evento — tabella `eventi`

| Campo | Tipo | Significato | Esempio |
|---|---|---|---|
| `id` | `int8` | identificatore univoco dell’evento; chiave primaria | `1` |
| `titolo` | `text` | titolo dell’evento | `Lettere in movimento` |
| `data` | `text` | data in formato `AAAA-MM-GG` | `2026-06-12` |
| `orario` | `text` | orario in formato `HH:MM` | `10:00` |
| `categoria` | `text` | categoria dell’evento | `Incontro` |
| `descrizione` | `text` | descrizione dell’evento | `Un incontro su tipografia e comunicazione visiva.` |
| `immagine` | `text` | percorso dell’immagine nel sito | `assets/lettere-in-movimento.svg` |
| `immagine_alt` | `text` | testo alternativo dell’immagine | `Lettere geometriche disposte su una griglia` |
| `sede_id` | `int8` | identificatore della sede che ospita l’evento; chiave esterna | `1` |

### Sede — tabella `sedi`

| Campo | Tipo | Significato | Esempio |
|---|---|---|---|
| `id` | `int8` | identificatore univoco della sede; chiave primaria | `1` |
| `nome` | `text` | nome della sede nel festival | `Officina Nord — Sede centrale` |
| `indirizzo` | `text` | indirizzo della sede | `Corso Duca degli Abruzzi 24, Torino` |
| `luogo` | `text` | luogo o zona in cui si trova la sede | `Torino` |
| `immagine` | `text` | percorso o indirizzo della fotografia della sede | `assets/officina-nord.jpg` |
| `immagine_alt` | `text` | testo alternativo della fotografia | `Ingresso della sede` |
| `latitudine` | `float8` | latitudine della sede, usata dalla mappa facoltativa | `45.0703` |
| `longitudine` | `float8` | longitudine della sede, usata dalla mappa facoltativa | `7.6869` |

## Chiavi e relazione

`id` è la chiave primaria di entrambe le tabelle. In `eventi`, `sede_id` è una chiave esterna che fa riferimento a `sedi.id`. Questo vincolo impedisce di associare un evento a una sede inesistente.

Una sede può ospitare zero o più eventi; ogni evento è associato a una sede tramite `sede_id`.

## Quantità e aggiornamento

Al momento dell’importazione, il database contiene sei eventi e tre sedi. Per aggiornare i dati si modificano le righe nelle tabelle `eventi` e `sedi` dal pannello di Supabase. Le modifiche vengono lette dal sito al successivo caricamento dei dati.

## Che cosa mostra il sito

La pagina Programma mostra titolo, data, orario, categoria, descrizione, immagine e nome della sede per ciascun evento. Se la sede non è disponibile, mostra `Sede da definire`.

La pagina Info e luoghi crea dai dati la galleria delle sedi e le relative schede. Le schede mostrano luogo, nome, indirizzo e gli eventi ospitati; se una sede non ospita eventi, viene mostrato un messaggio. La mappa uMap rimane invariata. Latitudine e longitudine sono disponibili per la mappa facoltativa realizzata con Leaflet.

## Schema Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita
    SEDE {
        int8 id PK
        text nome
        text indirizzo
        text luogo
        text immagine
        text immagine\_alt
        float8 latitudine
        float8 longitudine
    }
    EVENTO {
        int8 id PK
        text titolo
        text data
        text orario
        text categoria
        text descrizione
        text immagine
        text immagine\_alt
        int8 sede\_id FK
    }