<div align="center">

<img src="docs/icon.svg" width="96" alt="">

# Posta for Android

Personal email on your own server, in a native Android app.

[![Latest release](https://img.shields.io/github/v/release/vinciraia99/posta-android?label=release&color=0a64f0)](https://github.com/vinciraia99/posta-android/releases/latest)
[![Build](https://img.shields.io/github/actions/workflow/status/vinciraia99/posta-android/app.yml?branch=main&label=build)](https://github.com/vinciraia99/posta-android/actions/workflows/app.yml)
![Android 10+](https://img.shields.io/badge/Android-10%2B-3ddc84)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-lightgrey)](LICENSE)

**English** · [Italiano](#posta-per-android)

<img src="docs/inbox.png" width="250" alt="Inbox divided into people, notifications and newsletters"> <img src="docs/message.png" width="250" alt="An open message"> <img src="docs/menu.png" width="250" alt="Side menu with categories and mailboxes">

<sub>The mail in the pictures is invented.</sub>

</div>

> [!IMPORTANT]
> **Development continues at [andrea1999-wq/posta-android](https://github.com/andrea1999-wq/posta-android).** I work on Posta there now: new versions, fixes and issues are in that repository. This one stays as it is, at version 1.30, and gets no more updates.

> [!NOTE]
> **This is a modified version of [andrea1999-wq/posta-android](https://github.com/andrea1999-wq/posta-android)**, the original app, by [andrea1999-wq](https://github.com/andrea1999-wq). All credit for the project goes there. This version is not endorsed by the original author.

## Install

You need a Posta server: the app does nothing without one. [**posta-webui**](https://github.com/vinciraia99/posta-webui) is the one it is made for; the [original](https://github.com/andrea1999-wq/posta-api) works too, with fewer features.

1. **[Download the APK](https://github.com/vinciraia99/posta-android/releases/latest)** and allow your browser to install apps.
2. Open it and type the address of your server.

If you have the original app, uninstall it first: the two are signed with different keys. From 1.9 the app updates itself from this page; earlier versions need the new APK installed by hand.

| The family | |
|---|---|
| [posta-webui](https://github.com/vinciraia99/posta-webui) | the server, with the web page |
| **posta-android** | this app |
| [posta-windows](https://github.com/vinciraia99/posta-windows) | the app for Windows and Linux |

## What it does

- **Private**: no address, account or key inside the app. Notifications come straight from your server, with no Google in between. Tracking pixels are blocked.
- **Fast search** with filters, in three languages, and the latest searches on every device; messages already opened are kept encrypted on the phone, so they open at once.
- **All mailboxes together**, with starred messages, subscriptions, scheduled send and undo.
- **Calendar** with reminders, invitations to answer, places to look up and events to drag.
- **Writing** with fonts, colours, tables and pictures to resize and move, and signatures of your own for each mailbox.
- **Even without the server**: a copy of the last days’ mail, encrypted on the phone. Export and import of a mailbox, and Italian certified mail (PEC).
- **Useful notifications**, grouped by mailbox: mark as read, archive, delete or copy a one-time code from there.
- **Safe**: virus and fraud check, fingerprint or face lock. A self-made certificate is accepted only after you compare its fingerprint.
- **Light**: entirely in Kotlin, about half a megabyte, without Gradle or third-party libraries. In English, German and Italian.

### Added in this version

- Settings in nine coloured sections, the same as on the web page, that slide from one to the next.
- Side menu, many themes, adjustable size of the whole interface, 0 to 5 preview lines, a back button that stays above the message while you scroll.
- Categories, automatic starring rules, and sent, drafts, spam and trash of all mailboxes together.
- Files too big for an email go to your own Google Drive or OneDrive, with a link in the message.
- Attachments: PDFs open as soon as they are downloaded (Office files, apps and archives if you want), all of them at once in a folder named after the message, in the folder of your choice. Electronic invoices are read in the app.
- `.eml` attachments read in the app, print and PDF, original message editable when replying.

Some of these need server features that the original server may not have: the app hides what your server doesn't support.

## Updates

When you open it, the app looks for a new version and asks before downloading it; **Settings → Check for updates** does it at any time. It installs only what is signed with this project's key.
Hold the button to take updates from another GitHub repo; for a private one, add a token that can only read that repo. The token stays on the phone and is sent only to GitHub.

## How the code is laid out

A folder for each component, with a README that says what every file does. No code file is over 500 lines: `android/tests/folders.py` checks it.

| Folder | What is inside |
|---|---|
| [`app/`](android/kotlin/it/posta/app/app/README.md) | What opens first, and what every screen has in common. |
| [`texts/`](android/kotlin/it/posta/app/texts/README.md) | Every sentence in Italian, English and German. The Italian one is the key used in the code. |
| [`appearance/`](android/kotlin/it/posta/app/appearance/README.md) | Colours, pieces of the screen and movements used everywhere. |
| [`core/`](android/kotlin/it/posta/app/core/README.md) | Talking to the server, and what the phone keeps. |
| [`signin/`](android/kotlin/it/posta/app/signin/README.md) | Getting into Posta, and into the app. |
| [`mailboxes/`](android/kotlin/it/posta/app/mailboxes/README.md) | The connected mailboxes. |
| [`list/`](android/kotlin/it/posta/app/list/README.md) | The rows of the messages, searching, and what is done to them. |
| [`reading/`](android/kotlin/it/posta/app/reading/README.md) | An open conversation. |
| [`writing/`](android/kotlin/it/posta/app/writing/README.md) | From the empty message to the one that has left. |
| [`signatures/`](android/kotlin/it/posta/app/signatures/README.md) | Signatures with pictures, colours and icons, for every mailbox or just one. |
| [`sorting/`](android/kotlin/it/posta/app/sorting/README.md) | Putting the mail in order. |
| [`calendar/`](android/kotlin/it/posta/app/calendar/README.md) | The calendar and the ones connected. |
| [`notices/`](android/kotlin/it/posta/app/notices/README.md) | Saying that mail has arrived, without Google’s services. |
| [`offline/`](android/kotlin/it/posta/app/offline/README.md) | A copy of the last days’ mail on the phone, encrypted, for when the server can’t be reached. |
| [`transfer/`](android/kotlin/it/posta/app/transfer/README.md) | The mail of a mailbox in a file, and back. |
| [`settings/`](android/kotlin/it/posta/app/settings/README.md) | The same sections as the web page and the PC app. |
| [`updates/`](android/kotlin/it/posta/app/updates/README.md) | New versions, from the GitHub releases. |

## Build it yourself

On Linux, with Node 22.13 or newer, `python3`, a JDK 21 (`JAVA_HOME`) and the Android SDK (`ANDROID_HOME`):

```sh
scripts/tools.sh           # finds or installs platform 36, build-tools 36 and Kotlin
android/tests/test.sh         # tests that don't need a phone
node scripts/android.mjs       # uscita/Posta-….apk
```

Without a key in `android/firma/` one is created: keep it safe, without it updates can't be installed over the old version.

On GitHub, [`app.yml`](.github/workflows/app.yml) does the same on every push to `main`. A fork needs its own keys, as repository settings:

| Name | Type | What it is |
|---|---|---|
| `ANDROID_P12`, `ANDROID_PASSWORD` | secrets | the app's signing keystore, in base64, and its password |
| `CHIAVE_AGGIORNAMENTI` | secret | the private update key, PEM (how to create it: top of [`scripts/notice.mjs`](scripts/notice.mjs)) |
| `CHIAVE_PUBBLICA` | variable | the public update key; without it the app never looks for updates |

To publish, put both files of the `apk` artifact, the APK and `ultima.txt`, in a release tagged `v<version>`.

## License and credits

[AGPL-3.0](LICENSE), like the original.

- [Posta](https://github.com/andrea1999-wq/posta-api) and [its Android app](https://github.com/andrea1999-wq/posta-android), by andrea1999-wq
- [Ratatoskr](https://github.com/magnuspihl/Ratatoskr), by Magnus Pihl, from which Posta derives

---

<div align="center">

# Posta per Android

La posta personale sul proprio server, in un'app Android nativa.

[English](#posta-for-android) · **Italiano**

</div>

> [!IMPORTANT]
> **Lo sviluppo continua su [andrea1999-wq/posta-android](https://github.com/andrea1999-wq/posta-android).** Ora lavoro a Posta lì: versioni nuove, correzioni e segnalazioni stanno in quella repo. Questa resta com'è, alla versione 1.30, e non riceve più aggiornamenti.

> [!NOTE]
> **Questa è una versione modificata di [andrea1999-wq/posta-android](https://github.com/andrea1999-wq/posta-android)**, l'app originale, di [andrea1999-wq](https://github.com/andrea1999-wq), a cui va il merito del progetto. Questa versione non è approvata dall'autore originale.

## Installarla

Serve un server Posta: senza, l'app non fa niente. Quello per cui è fatta è [**posta-webui**](https://github.com/vinciraia99/posta-webui); va bene anche l'[originale](https://github.com/andrea1999-wq/posta-api), con meno funzioni.

1. **[Scarica l'APK](https://github.com/vinciraia99/posta-android/releases/latest)** e permetti al browser di installare app.
2. Aprila e scrivi l'indirizzo del tuo server.

Se hai l'app originale va prima disinstallata: le due hanno firme diverse. Dalla 1.9 l'app si aggiorna da sola da questa pagina; dalle versioni precedenti l'APK nuovo si installa a mano.

| La famiglia | |
|---|---|
| [posta-webui](https://github.com/vinciraia99/posta-webui) | il server, con la pagina web |
| **posta-android** | questa app |
| [posta-windows](https://github.com/vinciraia99/posta-windows) | l'app per Windows e Linux |

## Che cosa fa

- **Privata**: dentro non ci sono indirizzi, account né chiavi. Gli avvisi arrivano direttamente dal tuo server, senza Google in mezzo. I pixel di tracciamento sono bloccati.
- **Ricerca veloce** con filtri, in tre lingue, e le ultime ricerche su ogni dispositivo; i messaggi già aperti restano cifrati sul telefono e si riaprono subito.
- **Tutte le caselle insieme**, con contrassegnate, iscrizioni, invio programmato e annullabile.
- **Calendario** con promemoria, inviti a cui rispondere, luoghi da cercare ed eventi da trascinare.
- **Scrivere** con caratteri, colori, tabelle e foto da ingrandire e spostare, e firme tue per ogni casella.
- **Anche senza server**: una copia della posta degli ultimi giorni, cifrata sul telefono. Esporta e importa una casella, e le PEC.
- **Avvisi utili**, raggruppati per casella: da lì si segna letto, si archivia, si elimina e si copiano i codici monouso.
- **Sicura**: controllo di virus e truffe, blocco con impronta o volto. Un certificato fatto in casa si accetta solo dopo averne confrontato l'impronta.
- **Leggera**: tutta in Kotlin, circa mezzo megabyte, senza Gradle né librerie di altri. In italiano, inglese e tedesco.

### Aggiunto in questa versione

- Impostazioni in nove sezioni colorate, le stesse della pagina web, che scorrono dall'una all'altra.
- Menu laterale, molti temi, dimensione regolabile di tutta l'interfaccia, da 0 a 5 righe di anteprima, il tasto indietro che resta sopra il messaggio mentre scorri.
- Categorie, regole che contrassegnano da sole, e inviati, bozze, spam e cestino di tutte le caselle insieme.
- I file troppo grandi per una mail vanno nel tuo Google Drive o OneDrive, con un link nel messaggio.
- Allegati: i PDF si aprono appena scaricati (se vuoi anche i file di Office, le app e gli archivi), tutti insieme in una cartella con l'oggetto della mail, nella cartella che scegli tu. Le fatture elettroniche si leggono nell'app.
- Allegati `.eml` da leggere nell'app, stampa e PDF, messaggio originale modificabile quando si risponde.

Alcune di queste cose richiedono funzioni che il server originale potrebbe non avere: l'app nasconde ciò che il tuo server non conosce.

## Aggiornamenti

Quando la apri, l'app guarda se c'è una versione nuova e chiede prima di scaricarla; con **Impostazioni → Cerca aggiornamenti** lo si fa quando si vuole. Installa solo ciò che è firmato con la chiave di questo progetto.
Tenendo premuto il pulsante si prendono gli aggiornamenti da un'altra repo di GitHub; se è privata si aggiunge un token che legga soltanto quella. Il token resta sul telefono e va solo a GitHub.

## Com’è ordinato il codice

Una cartella per ogni componente, con un README che dice che cosa fa ogni file. Nessun file di codice supera le 500 righe: lo controlla `android/tests/folders.py`.

| Cartella | Che cosa c’è dentro |
|---|---|
| [`app/`](android/kotlin/it/posta/app/app/README.md) | Quella che si apre per prima, e ciò che tutte le schermate hanno in comune. |
| [`texts/`](android/kotlin/it/posta/app/texts/README.md) | Ogni frase in italiano, inglese e tedesco. Quella italiana è la chiave usata nel codice. |
| [`appearance/`](android/kotlin/it/posta/app/appearance/README.md) | Colori, pezzi di schermata e movimenti usati ovunque. |
| [`core/`](android/kotlin/it/posta/app/core/README.md) | Il dialogo con il server, e ciò che il telefono conserva. |
| [`signin/`](android/kotlin/it/posta/app/signin/README.md) | Entrare in Posta, e nell’app. |
| [`mailboxes/`](android/kotlin/it/posta/app/mailboxes/README.md) | Le caselle collegate. |
| [`list/`](android/kotlin/it/posta/app/list/README.md) | Le righe dei messaggi, la ricerca e ciò che se ne fa. |
| [`reading/`](android/kotlin/it/posta/app/reading/README.md) | Una conversazione aperta. |
| [`writing/`](android/kotlin/it/posta/app/writing/README.md) | Dal messaggio vuoto a quello partito. |
| [`signatures/`](android/kotlin/it/posta/app/signatures/README.md) | Firme con foto, colori e icone, per tutte le caselle o per una. |
| [`sorting/`](android/kotlin/it/posta/app/sorting/README.md) | Mettere in ordine la posta. |
| [`calendar/`](android/kotlin/it/posta/app/calendar/README.md) | Il calendario e quelli collegati. |
| [`notices/`](android/kotlin/it/posta/app/notices/README.md) | Dire che è arrivata posta, senza i servizi di Google. |
| [`offline/`](android/kotlin/it/posta/app/offline/README.md) | Una copia della posta degli ultimi giorni sul telefono, cifrata, per quando il server non si raggiunge. |
| [`transfer/`](android/kotlin/it/posta/app/transfer/README.md) | La posta di una casella in un file, e viceversa. |
| [`settings/`](android/kotlin/it/posta/app/settings/README.md) | Le stesse sezioni della pagina web e dell’app per PC. |
| [`updates/`](android/kotlin/it/posta/app/updates/README.md) | Le versioni nuove, dalle release di GitHub. |

## Compilarla da sé

Su Linux, con Node 22.13 o più nuovo, `python3`, un JDK 21 (`JAVA_HOME`) e l'SDK di Android (`ANDROID_HOME`):

```sh
scripts/tools.sh           # trova o installa platform 36, build-tools 36 e Kotlin
android/tests/test.sh         # prove che non vogliono un telefono
node scripts/android.mjs       # uscita/Posta-….apk
```

Senza una chiave in `android/firma/` se ne crea una: va conservata, senza gli aggiornamenti non si installano sopra.

Su GitHub lo fa [`app.yml`](.github/workflows/app.yml) a ogni push su `main`. A una copia della repo servono chiavi proprie, nelle impostazioni:

| Nome | Tipo | Che cos'è |
|---|---|---|
| `ANDROID_P12`, `ANDROID_PASSWORD` | segreti | l'archivio con la firma dell'app, in base64, e la sua password |
| `CHIAVE_AGGIORNAMENTI` | segreto | la chiave privata degli aggiornamenti, PEM (come si crea: in cima a [`scripts/notice.mjs`](scripts/notice.mjs)) |
| `CHIAVE_PUBBLICA` | variabile | quella pubblica; senza, l'app non cerca aggiornamenti |

Per pubblicare si mettono i due file dell'artefatto `apk`, l'APK e `ultima.txt`, in una release con etichetta `v<versione>`.

## Licenza e riconoscimenti

[AGPL-3.0](LICENSE), come l'originale.

- [Posta](https://github.com/andrea1999-wq/posta-api) e [la sua app Android](https://github.com/andrea1999-wq/posta-android), di andrea1999-wq
- [Ratatoskr](https://github.com/magnuspihl/Ratatoskr), di Magnus Pihl, da cui Posta deriva
