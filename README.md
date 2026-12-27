<p align="center"><img src="immagini/icona.png" width="110" alt="Icona di WinDoc"></p>
<h1 align="center">WinDoc</h1>
<p align="center">Mostra cosa sta rallentando il tuo PC e ti aiuta a sistemarlo.<br>
Per Windows 10 e 11, in italiano e in inglese.</p>
<p align="center"><b><a href="../../releases/latest">Scarica l'ultima versione</a></b></p>

![La panoramica di WinDoc](immagini/panoramica.png)

*WinDoc is a dashboard for Windows 10 and 11: live sensors, in-game overlay, desktop widget, cleanup, repairs and drivers. Switch to English with the button at the top right.*

> Le immagini sono prese in modalità demo: nomi, file e numeri sono di esempio.

## Scarica

Dalla pagina [Releases](../../releases/latest):

| File | Per chi |
|---|---|
| `WinDoc-…-Setup.exe` | Installa WinDoc con tutto ciò che serve e crea le icone |
| `WinDoc-…-Portable.zip` | Si estrae e si apre `WinDoc.exe`, senza installare nulla |
| `SHA256SUMS.txt` | Le impronte, per controllare che i file siano arrivati integri |

Serve Windows 10 (1809 o successivo) o Windows 11 a 64 bit. .NET è già incluso.

**Avviso di SmartScreen.** I file non hanno una firma digitale a pagamento, quindi al primo avvio Windows può mostrare un avviso. Prima di aprirli puoi confrontare l'impronta in PowerShell:

```powershell
Get-FileHash .\WinDoc-*-Setup.exe
```

Il risultato deve essere uguale a quello scritto in `SHA256SUMS.txt`.

Questa pagina serve solo a scaricare WinDoc: il codice sorgente non è pubblicato.

## Cosa fa

### Capire come sta il PC

**Panoramica** mostra CPU, RAM, disco, watt e temperature in tempo reale, e spiega in parole semplici perché il PC è lento in quel momento. I riquadri si spostano, si ridimensionano e si aggiungono come vuoi. **Riepilogo** raccoglie BIOS, RAM, dischi, Windows e driver in una pagina, con cosa va aggiornato.

![Riepilogo](immagini/riepilogo.png)

**Potenza** disegna consumi e temperature nel tempo e segna quando la CPU rallenta. **Processi** mostra chi usa CPU e RAM, spiega che cosa sta facendo e permette di chiuderlo; i processi di sistema sono protetti.

| Potenza | Processi |
|---|---|
| ![Potenza](immagini/potenza.png) | ![Processi](immagini/processi.png) |

**Log** scrive ora per ora i rallentamenti, i valori anomali e quanto hanno lavorato le app. Il widget **Perché il PC è lento** lo dice direttamente sulla scrivania.

| Log | Widget Perché il PC è lento |
|---|---|
| ![Log](immagini/log.png) | ![Widget Perché il PC è lento](immagini/widget-lento.png) |

### Giocare

**Overlay** mette FPS, temperature e consumi sopra il gioco, con `Ctrl+Alt+O`. Mostra anche la risoluzione e il V-Sync scelti dal gioco.

![Overlay](immagini/overlay.png)

**Monitor** ha quadranti e grafici per tutti i sensori. **Widget** tiene i valori che scegli sulla scrivania.

| Monitor | Widget |
|---|---|
| ![Monitor](immagini/monitor.png) | ![Widget](immagini/widget.png) |

Puoi anche ricevere un avviso a comparsa quando CPU, GPU o un altro sensore superano una soglia.

### Liberare spazio e risorse

**Disco** trova i file più pesanti e quelli inutili: un clic li sposta nel Cestino e Annulla li rimette al loro posto. La mappa dello spazio mostra quanto occupa ogni cartella. Pulisce anche cache e file temporanei. **Avvio e servizi** mostra cosa parte da solo e permette di disattivarlo e riattivarlo.

| Disco | Avvio e servizi |
|---|---|
| ![Disco](immagini/disco.png) | ![Avvio e servizi](immagini/avvio-e-servizi.png) |

### Riparare e aggiornare

**Correzione** cerca i problemi del PC e del terminale senza toccare nulla, e corregge solo quando premi il pulsante. Tiene l'elenco di ciò che WinDoc ha cambiato e permette di rimettere molte modifiche com'erano. **Driver** confronta quelli di NVIDIA e AMD con l'ultima versione ufficiale e segnala le periferiche con problemi. Ci sono anche la misura della connessione, chi tiene sveglio il PC e il riavvio dell'audio.

| Correzione | Driver |
|---|---|
| ![Correzione](immagini/correzione.png) | ![Driver](immagini/driver.png) |

### Windows come lo vuoi

**Pubblicità** spegne annunci, suggerimenti e invii di dati facoltativi. **Personalizza** cambia scrivania, barra delle applicazioni ed Esplora file. **Illuminazione** cambia i colori RGB e mostra i giri delle ventole.

| Pubblicità | Personalizza |
|---|---|
| ![Pubblicità](immagini/pubblicita.png) | ![Personalizza](immagini/personalizza.png) |

![Illuminazione](immagini/illuminazione.png)

## WinDoc Pro

Quasi tutto è gratis. Pro è per chi gioca e misura le prestazioni: si prova gratis per 30 giorni, senza registrarsi, poi serve una chiave che si compra su [Ko-fi](https://ko-fi.com/s/41860c084b).

| Gratis | Pro |
|---|---|
| Panoramica, Riepilogo, Monitor, Processi, Potenza, Log | Registrazione delle prestazioni, con FPS medi, 1% e 0,1% più bassi e CSV |
| Correzione, Disco, Driver, Avvio e servizi | Registrazione automatica di ogni partita, confronto e storia di ogni gioco |
| Overlay, widget, luci, Pubblicità, Personalizza | Profili dell'overlay, anche collegati a un gioco |
| 2 avvisi a comparsa | Fino a 30 avvisi a comparsa |
| Modalità Turbo, da premere quando serve | Modalità gioco automatica, che poi rimette tutto com'era |

La chiave vale su un PC alla volta e si può spostare fino a 3 volte in 30 giorni. Con la chiave serve internet almeno una volta ogni 7 giorni.

## Da sapere

- **Conferma di Windows all'avvio:** watt e temperatura della CPU e FPS dei giochi si leggono solo da amministratore, tramite il driver [PawnIO](https://pawnio.eu). Se rispondi No, WinDoc funziona senza quei dati.
- **Overlay:** si vede nei giochi in finestra o a schermo intero senza bordi, non in quelli a schermo intero esclusivo.
- **Luci RGB:** serve [OpenRGB](https://openrgb.org), un programma libero separato. Si comandano solo i dispositivi che OpenRGB riconosce. WinDoc non cambia la velocità delle ventole.
- **BIOS:** WinDoc non lo installa mai. Per ASUS dice se c'è una versione nuova, per gli altri produttori apre il loro sito.
- **Pulizia:** i file scelti in Disco vanno nel Cestino, mentre cache e temporanei si eliminano per sempre. Controlla le voci prima di confermare.
- **Per uscire:** chiudendo la finestra WinDoc resta vicino all'orologio. Tasto destro sull'icona, Esci da WinDoc.

## Privacy

WinDoc non ha pubblicità né statistiche di utilizzo. Si collega a internet solo in questi casi:

- **Aggiornamenti:** a GitHub, quando premi il pulsante, o una volta al giorno se accendi l'avviso.
- **Driver e BIOS:** ai siti di NVIDIA, AMD e ASUS e a Windows Update, quando premi Controlla aggiornamenti. A NVIDIA arrivano il modello della scheda video e la versione di Windows, ad ASUS il modello della scheda madre.
- **Misura della connessione:** ai server di Cloudflare, quando premi Misura. Scambia dati vuoti.
- **WinDoc Pro:** solo se avvii la prova o inserisci una chiave, al server delle chiavi arrivano la chiave e un codice ricavato dalla scheda madre (un'impronta SHA-256). Il server li conserva con le date, per riconoscere il PC anche dopo aver reinstallato Windows. Non riceve nome o email.

Log ed errori restano sul PC. I log contengono i nomi delle app aperte, non i titoli delle finestre o i file.

## Componenti di terze parti

| Componente | Licenza |
|---|---|
| [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) 0.9.6 | MPL-2.0 |
| [.NET 10 e System.Management](https://github.com/dotnet) | MIT |
| [WebView2](https://aka.ms/webview2) | Microsoft |
| [PawnIO](https://github.com/namazso/PawnIO) 2.2.0, originale e solo nell'installer | GPL-2.0 |

I marchi citati appartengono ai rispettivi proprietari. WinDoc non è collegato a loro.
