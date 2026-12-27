<p align="center"><img src="immagini/icona.png" width="110" alt="Icona di WinDoc"></p>
<h1 align="center">WinDoc</h1>
<p align="center"><b>Ti dice perché il PC è lento e ti aiuta a sistemarlo.</b><br>
Temperature, consumi, giochi, disco, driver e riparazioni in un solo programma.<br>
Per Windows 10 e 11, in italiano e in inglese.</p>
<p align="center"><b><a href="../../releases/latest">Scarica l'ultima versione</a></b></p>

![La panoramica di WinDoc: consumi, temperature e stato del PC](immagini/panoramica.png)

*WinDoc is a free dashboard for Windows 10 and 11 that explains why your PC is slow and helps you fix it: live sensors, in-game overlay, desktop widgets, disk cleanup, drivers and repairs. Switch to English with the button at the top right.*

> Le immagini sono prese in modalità demo: nomi, file e numeri sono di esempio.

**In questa pagina:** [In breve](#in-breve) · [Scarica](#scarica) · [Cosa fa, pagina per pagina](#cosa-fa-pagina-per-pagina) · [WinDoc Pro](#windoc-pro) · [Domande frequenti](#domande-frequenti) · [Privacy](#privacy)

## In breve

| Se vuoi… | WinDoc… |
|---|---|
| capire perché il PC è lento | lo spiega in parole semplici e dice quale app lo tiene occupato |
| controllare temperature e consumi | li mostra in tempo reale, anche sulla scrivania e vicino all'orologio |
| vedere gli FPS mentre giochi | li mette sopra il gioco, con risoluzione e V-Sync |
| liberare spazio | mostra cosa occupa il disco e sposta i file nel Cestino |
| sistemare Windows | cerca i problemi e li corregge solo quando premi il pulsante |
| avere driver aggiornati | li confronta con le ultime versioni ufficiali |
| togliere la pubblicità da Windows | la spegne con un interruttore, che puoi sempre riaccendere |

## Scarica

Dalla pagina [Releases](../../releases/latest):

| File | Per chi |
|---|---|
| `WinDoc-…-Setup.exe` | **Consigliato.** Installa WinDoc con tutto ciò che serve e crea le icone |
| `WinDoc-…-Portable.zip` | Si estrae e si apre `WinDoc.exe`, senza installare nulla |
| `SHA256SUMS.txt` | Le impronte, per controllare che i file siano arrivati integri |

Serve Windows 10 (1809 o successivo) o Windows 11 a 64 bit. .NET è già incluso.

## Cosa fa, pagina per pagina

### Panoramica

La prima pagina riassume tutto: consumo, temperature, CPU, RAM e disco. **Stato del PC** dice a parole se qualcosa lo sta rallentando. Con **Personalizza** sposti i riquadri, ne cambi la misura, li togli o ne aggiungi uno per ogni sensore.

![La Panoramica mentre si spostano i riquadri](immagini/panoramica-su-misura.png)

**Riepilogo** mette in una pagina scheda madre, BIOS, RAM, dischi, Windows e driver, e segna in giallo cosa conviene sistemare. Per esempio si accorge se la RAM va più piano di quanto potrebbe.

![Riepilogo: i componenti del PC e cosa va aggiornato](immagini/riepilogo.png)

### Prestazioni

- **Monitor:** quadranti e grafici per i sensori che scegli.
- **Processi:** chi usa CPU e RAM, e perché. Accanto ai nomi poco chiari c'è la spiegazione, come "Steam sta preparando gli shader di un gioco". I processi di sistema sono protetti.
- **Potenza:** watt e temperature nel tempo, con i momenti in cui la CPU ha rallentato.
- **Log:** un file di testo per ogni ora, per capire dopo cosa è successo. Resta sul PC e si può spegnere.

| Monitor | Processi |
|---|---|
| ![Monitor con quadranti e sensori](immagini/monitor.png) | ![Processi con CPU, RAM e spiegazione](immagini/processi.png) |
| **Potenza** | **Log** |
| ![Potenza: watt e temperature nel tempo](immagini/potenza.png) | ![Log di una sessione](immagini/log.png) |

### Gioco

**Overlay** mostra FPS, temperature e consumi sopra il gioco. Si accende e si spegne con `Ctrl+Alt+O`, e scegli tu dati, colori, dimensione e posizione. Riconosce da solo i giochi di Steam, Xbox, Epic, GOG, EA, Ubisoft e Riot.

![Overlay: anteprima e impostazioni](immagini/overlay.png)

**Partite**, con [WinDoc Pro](#windoc-pro), registra le prestazioni e ti dice com'è andata: se il gioco era fluido, che cosa lo frena e se una modifica ha migliorato le cose.

| Com'è andata la partita | Confronto tra due partite |
|---|---|
| ![Com'è andata la partita e storia dei giochi](immagini/com-e-andata.png) | ![Confronto tra due partite](immagini/confronto.png) |

### Aspetto

- **Widget:** i valori che scegli, sempre sulla scrivania, in tre stili.
- **Perché il PC è lento:** un secondo widget che lo dice a parole.
- **Illuminazione:** colori ed effetti delle luci RGB e giri delle ventole. Per le luci serve il programma gratuito [OpenRGB](https://openrgb.org).

| Widget | Perché il PC è lento |
|---|---|
| ![Widget sulla scrivania](immagini/widget.png) | ![Widget Perché il PC è lento](immagini/widget-lento.png) |

![Illuminazione: luci RGB e ventole](immagini/illuminazione.png)

### Disco

**Mappa dello spazio** disegna cosa occupa il disco: più è grande il riquadro, più spazio occupa. Un clic su una cartella la apre.

![Mappa dello spazio](immagini/disco.png)

Sotto trovi i file inutili e quelli più pesanti: un clic li sposta nel Cestino e **Annulla** li rimette al loro posto. **Pulizia** elimina cache e file temporanei.

| File inutili e pesanti | Pulizia |
|---|---|
| ![File inutili e file più pesanti](immagini/file-pesanti.png) | ![Pulizia di cache e temporanei](immagini/pulizia.png) |

### Manutenzione

- **Correzione:** cerca i problemi di Windows, del terminale, della rete e dei dischi. La ricerca guarda soltanto: WinDoc cambia qualcosa solo quando premi un pulsante. Ripara anche Windows con i suoi strumenti ufficiali.
- **Strumenti:** misura la connessione, dice chi tiene sveglio il PC e riavvia l'audio.
- **Cosa ha cambiato WinDoc:** l'elenco delle modifiche. Molte si rimettono com'erano con un pulsante.
- **Driver:** confronta quelli di NVIDIA e AMD con l'ultima versione ufficiale e mostra le periferiche con problemi.
- **Avvio e servizi:** cosa parte insieme a Windows, da spegnere e riaccendere. Segnala i servizi che si spacciano per Windows.

| Correzione | Strumenti e modifiche |
|---|---|
| ![Correzione: problemi trovati e riparazioni](immagini/correzione.png) | ![Strumenti ed elenco delle modifiche](immagini/strumenti.png) |
| **Driver** | **Avvio e servizi** |
| ![Driver installati e aggiornamenti](immagini/driver.png) | ![Avvio e servizi](immagini/avvio-e-servizi.png) |

### Windows

**Pubblicità** spegne annunci, consigli e invii di dati facoltativi. **Personalizza** cambia scrivania, barra delle applicazioni ed Esplora file, per esempio con il menu del tasto destro classico o le estensioni dei file visibili.

| Pubblicità | Personalizza |
|---|---|
| ![Pubblicità e privacy](immagini/pubblicita.png) | ![Personalizza Windows](immagini/personalizza.png) |

### E poi

- **Avvisi a comparsa** quando un valore supera la soglia che scegli, anche sopra i giochi.
- **Vicino all'orologio:** fino a quattro valori sempre visibili, anche con la finestra chiusa.
- **Modalità Turbo:** spegne il risparmio energetico, tiene il PC sveglio e chiude le app che scegli.

## WinDoc Pro

Quasi tutto è gratis. Pro è per chi gioca e misura le prestazioni: si prova gratis per 30 giorni, senza registrarsi, poi serve una chiave che si compra su [Ko-fi](https://ko-fi.com/s/41860c084b).

| Gratis | Pro |
|---|---|
| Panoramica, Riepilogo, Monitor, Processi, Potenza, Log | Registrazione delle prestazioni, con FPS medi, 1% e 0,1% più bassi e CSV |
| Correzione, Disco, Driver, Avvio e servizi | Registrazione automatica di ogni partita, confronto e storia di ogni gioco |
| Overlay, widget, luci, Pubblicità, Personalizza | Profili dell'overlay, anche collegati a un gioco |
| 2 avvisi a comparsa | Fino a 30 avvisi a comparsa |
| Modalità Turbo, da premere quando serve | Modalità gioco automatica, che poi rimette tutto com'era |

![Partite: modalità gioco e registrazioni](immagini/partite.png)

La chiave vale su un PC alla volta e si può spostare fino a 3 volte in 30 giorni. Con la chiave serve internet almeno una volta ogni 7 giorni.

## Domande frequenti

**Windows dice che ha protetto il PC. È normale?**
Sì. I file non hanno una firma digitale a pagamento, quindi al primo avvio SmartScreen può mostrare un avviso. Prima di aprirli puoi controllare l'impronta in PowerShell: deve essere uguale a quella in `SHA256SUMS.txt`.

```powershell
Get-FileHash .\WinDoc-*-Setup.exe
```

**Perché all'avvio chiede una conferma?**
Watt e temperatura della CPU e FPS dei giochi si leggono solo da amministratore, tramite il driver [PawnIO](https://pawnio.eu). Se rispondi No, WinDoc funziona senza quei dati.

**Non vedo l'overlay nel gioco.**
Si vede nei giochi in finestra o a schermo intero senza bordi, non in quelli a schermo intero esclusivo. Se il gioco non viene riconosciuto, aggiungilo dalla pagina Overlay.

**Può eliminare file importanti?**
I file che scegli in Disco vanno nel Cestino, quindi li puoi recuperare. Cache e temporanei invece si eliminano per sempre: controlla le voci prima di confermare.

**Aggiorna il BIOS o cambia la velocità delle ventole?**
No. Per il BIOS ASUS dice se c'è una versione nuova, per gli altri produttori apre il loro sito. Delle ventole mostra solo i giri.

**Come lo chiudo del tutto?**
Chiudendo la finestra WinDoc resta vicino all'orologio. Tasto destro sull'icona, Esci da WinDoc.

**Come lo aggiorno?**
In Impostazioni, Installazione, premi Cerca aggiornamenti. Le impostazioni restano.

**Dov'è il codice?**
Non è pubblicato: questa pagina serve solo a scaricare WinDoc.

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
