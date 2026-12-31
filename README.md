<p align="center"><img src="immagini/icona.png" width="110" alt="Icona di PerfMedic"></p>
<h1 align="center">PerfMedic</h1>
<p align="center"><b>Ti dice perché il PC è lento e ti aiuta a sistemarlo.</b><br>
Temperature, consumi, giochi, disco, driver e riparazioni in un solo programma.<br>
Per Windows 10 e 11, in italiano e in inglese.</p>
<p align="center"><b><a href="../../releases/latest">Scarica l'ultima versione</a></b></p>

![La Panoramica di PerfMedic: consumi, temperature e stato del PC](immagini/panoramica.png)

*PerfMedic (formerly WinDoc) is a dashboard for Windows 10 and 11 that explains why your PC is slow and helps you fix it: live sensors, in-game overlay, disk cleanup and drivers for free; repairs, desktop widgets and game recording with PerfMedic Pro (30-day free trial). Switch to English with the button at the top right.*

> **PerfMedic è il nuovo nome di WinDoc**, dalla versione 3.14. Chiavi, prova e impostazioni [restano valide](#domande-frequenti).

> Le immagini sono prese in modalità demo: nomi, file e numeri sono di esempio.

**In questa pagina:** [In breve](#in-breve) · [Scarica e avvia](#scarica-e-avvia) · [Cosa fa, pagina per pagina](#cosa-fa-pagina-per-pagina) · [PerfMedic Pro](#perfmedic-pro) · [Domande frequenti](#domande-frequenti) · [Privacy](#privacy)

## In breve

| Se vuoi… | PerfMedic… | |
|---|---|---|
| capire perché il PC è lento | lo spiega in parole semplici e dice quale app lo tiene occupato | Gratis |
| controllare temperature e consumi | li mostra in tempo reale, con grafici e valori vicino all'orologio | Gratis |
| vedere gli FPS mentre giochi | li mette sopra il gioco, con risoluzione e V-Sync | Gratis |
| liberare spazio | disegna cosa occupa il disco e sposta i file nel Cestino | Gratis |
| avere driver aggiornati | li confronta con le ultime versioni ufficiali, insieme ai programmi dei produttori | Gratis |
| togliere la pubblicità da Windows | la spegne con un interruttore, che puoi sempre riaccendere | Gratis |
| riparare Windows | cerca i problemi e li corregge quando premi il pulsante | **Pro** |
| avere i valori sulla scrivania | li mostra in un widget, e un altro dice perché il PC è lento | **Pro** |
| sapere come va un gioco | registra la partita, trova cosa lo frena e confronta prima e dopo | **Pro** |

## Scarica e avvia

Dalla pagina [Releases](../../releases/latest) scarica uno dei due file. Il programma è lo stesso.

| File | Quando sceglierlo |
|---|---|
| `PerfMedic-…-Setup.exe` | Vuoi installarlo: crea le icone, aggiunge quello che manca e poi si aggiorna da solo quando glielo chiedi |
| `PerfMedic-…-Portable.zip` | Non vuoi installare niente: sta tutto in una cartella |

**Con l'installer:** apri `PerfMedic-…-Setup.exe`, conferma la richiesta di Windows e segui i passaggi. Se vuoi la temperatura della CPU, lascia la spunta sul driver gratuito [PawnIO](https://pawnio.eu).

**Con lo zip:** estrailo in una cartella tua, per esempio in Documenti, e apri `PerfMedic.exe`. Impostazioni e dati restano nella cartella `dati` accanto al programma. Se ti serve la temperatura della CPU, PerfMedic propone PawnIO con un pulsante.

**Requisiti:** Windows 10 (1809 o successivo) o Windows 11 a 64 bit. .NET è già incluso. Serve [WebView2](https://aka.ms/webview2), già presente su Windows 11 e su quasi tutti i Windows 10; se manca, l'installer lo aggiunge.

**Controllo del file:** l'impronta SHA-256 è scritta nella pagina di ogni versione. Con questo comando, dato nella cartella del download, deve uscire la stessa:

```powershell
Get-FileHash .\PerfMedic-*
```

## Cosa fa, pagina per pagina

### Panoramica

La prima pagina riassume tutto: consumo, temperature, CPU, RAM e disco. **Stato del PC** dice a parole se qualcosa lo sta rallentando: un'app che lavora troppo, la CPU limitata dal calore, la RAM piena. Con **Personalizza** sposti i riquadri, ne cambi la misura, li togli o ne aggiungi altri.

![La Panoramica mentre si spostano i riquadri](immagini/panoramica-su-misura.png)

**Riepilogo** mette in una pagina scheda madre, BIOS, RAM, dischi, Windows e driver, e segna in giallo cosa conviene sistemare. Per esempio si accorge se la RAM va più piano di quanto potrebbe o se per il BIOS c'è una versione nuova.

![Riepilogo: i componenti del PC e cosa va aggiornato](immagini/riepilogo.png)

### Prestazioni

- **Monitor:** quadranti e grafici per i sensori che scegli, con minimo, media e massimo. Da qui cambi anche il piano energetico e tieni sveglio il PC.
- **Processi:** chi usa CPU e RAM, e perché. Accanto ai nomi poco chiari c'è la spiegazione, come "Steam sta preparando gli shader di un gioco". I processi di sistema sono protetti: da qui non si possono chiudere.
- **Potenza:** watt e temperature di CPU e GPU nel tempo, per vedere se il PC rallenta quando si scalda.
- **Log:** un file di testo per ogni ora, con rallentamenti e valori anomali, per capire dopo cosa è successo. Resta sul PC e si può spegnere.

| Monitor | Processi |
|---|---|
| ![Monitor con quadranti e sensori](immagini/monitor.png) | ![Processi con CPU, RAM e spiegazione](immagini/processi.png) |
| **Potenza** | **Log** |
| ![Potenza: watt e temperature nel tempo](immagini/potenza.png) | ![L'elenco dei log, ora per ora](immagini/log.png) |

### Gioco

**Overlay** mostra FPS, temperature e consumi sopra il gioco. Si accende e si spegne con `Ctrl+Alt+O`. Scegli tu i dati, i colori, lo stile, la dimensione e la posizione. Riconosce da solo i giochi di Steam, Xbox, Epic, GOG, EA, Ubisoft e Riot, e puoi aggiungerne altri.

![Overlay: anteprima e impostazioni](immagini/overlay.png)

**Partite** `Pro` raccoglie quello che serve a chi vuole capire come gira un gioco:

- **Modalità gioco:** quando apri un gioco mette l'energia su Prestazioni, tiene sveglio il PC e, se vuoi, chiude le app che hai scelto. Quando esci, energia e sonno tornano com'erano.
- **Registrazione:** FPS medi, 1% e 0,1% più bassi, temperature e consumi, anche in automatico a ogni partita. Si avvia anche con `Ctrl+Alt+R`.
- **Com'è andata:** dice in parole semplici se il gioco era fluido e che cosa lo frena. È una stima, ricavata dai valori registrati.
- **Confronto e storia:** due partite una accanto all'altra, per esempio prima e dopo un driver, e l'andamento di ogni gioco nel tempo.

![Partite: modalità gioco e registrazioni](immagini/partite.png)

| Com'è andata la partita | Confronto tra due partite |
|---|---|
| ![Com'è andata la partita e storia dei giochi](immagini/com-e-andata.png) | ![Confronto tra due partite](immagini/confronto.png) |

### Aspetto

**Widget** `Pro` tiene i valori che scegli sempre sulla scrivania, a riquadri, in elenco o con i quadranti. Decidi ordine, colori, dimensione e trasparenza. Un secondo widget, **Perché il PC è lento**, spiega a parole cosa sta succedendo e si aggiorna ogni 10 secondi.

| Widget dei valori | Perché il PC è lento |
|---|---|
| ![Widget sulla scrivania](immagini/widget.png) | ![Widget Perché il PC è lento](immagini/widget-lento.png) |

**Illuminazione** cambia i colori e gli effetti delle luci RGB e mostra i giri delle ventole. Per le luci serve il programma gratuito [OpenRGB](https://openrgb.org).

![Illuminazione: luci RGB e ventole](immagini/illuminazione.png)

### Disco

**Mappa dello spazio** disegna cosa occupa il disco: più è grande il riquadro, più spazio occupa. Un clic su una cartella la apre. La mappa guarda soltanto, non elimina niente.

![Mappa dello spazio](immagini/disco.png)

Sotto trovi i file inutili, come vecchi programmi di installazione e scaricamenti interrotti, e quelli più pesanti. Un clic li sposta nel Cestino e **Annulla** li rimette al loro posto. **Pulizia** elimina cache e file temporanei, mostrando prima quanto spazio libera ogni voce.

| File inutili e pesanti | Pulizia |
|---|---|
| ![File inutili e file più pesanti](immagini/file-pesanti.png) | ![Pulizia di cache e temporanei](immagini/pulizia.png) |

### Manutenzione

**Correzione** `Pro` cerca i problemi di Windows, del terminale, della rete e dei dischi. La ricerca guarda soltanto: PerfMedic cambia qualcosa solo quando premi un pulsante.

- **Riparazioni di Windows:** file di sistema (DISM e SFC), errori del disco (CHKDSK), Windows Update, rete, cache DNS, Microsoft Store, icone ed Esplora file. Prima puoi creare un punto di ripristino.
- **Strumenti:** misura la connessione, dice chi tiene sveglio il PC e riavvia l'audio se non si sente più niente.
- **Cosa ha cambiato PerfMedic:** l'elenco delle modifiche fatte. Dove è possibile, **Rimetti com'era** le annulla. Questa parte è gratis.

| Problemi e riparazioni | Strumenti e modifiche |
|---|---|
| ![Correzione: problemi trovati e riparazioni](immagini/correzione.png) | ![Strumenti ed elenco delle modifiche](immagini/strumenti.png) |

**Driver** confronta quelli di NVIDIA e AMD con l'ultima versione ufficiale, cerca gli altri con Windows Update e mostra le periferiche con problemi. In un solo elenco trovi anche i programmi dei produttori, come Samsung Magician, Armoury Crate, MSI Center e NZXT CAM: dice se c'è una versione nuova, li apre con un clic e consiglia quelli adatti al tuo PC. Per le schede madri ASUS confronta rete, Wi-Fi, audio e Bluetooth; per gli SSD Samsung e Crucial il firmware. Se il confronto non è sicuro, non segnala niente. **Avvio e servizi** elenca cosa parte insieme a Windows, da spegnere e riaccendere, e segnala i servizi che hanno un nome da Windows ma non sono firmati da Microsoft.

| Driver | Avvio e servizi |
|---|---|
| ![Driver installati e aggiornamenti](immagini/driver.png) | ![Avvio e servizi](immagini/avvio-e-servizi.png) |

### Windows

**Pubblicità** spegne annunci, consigli e invii di dati facoltativi. **Personalizza** cambia scrivania, barra delle applicazioni ed Esplora file, per esempio con il menu del tasto destro classico o l'opzione Termina attività nella barra.

| Pubblicità | Personalizza |
|---|---|
| ![Pubblicità e privacy](immagini/pubblicita.png) | ![Personalizza Windows](immagini/personalizza.png) |

### E poi

- **Avvisi a comparsa** quando un valore supera la soglia che scegli, anche sopra i giochi.
- **Vicino all'orologio:** fino a quattro valori sempre visibili, anche con la finestra chiusa.
- **Modalità Turbo:** spegne il risparmio energetico, tiene il PC sveglio e chiude le app che scegli.

## PerfMedic Pro

Pro è per chi vuole riparare Windows da PerfMedic, tenere i valori sulla scrivania e misurare i giochi. Nell'app le pagine Pro hanno un'etichetta accanto al nome.

**Si prova gratis per 30 giorni, senza registrarsi:** in Impostazioni premi *Prova gratis 30 giorni*. Poi serve una chiave, che si compra su [Ko-fi](https://ko-fi.com/s/41860c084b) e si incolla nella stessa pagina.

| | Gratis | Pro |
|---|:---:|:---:|
| Panoramica, Riepilogo, Monitor, Processi, Potenza, Log | ✓ | ✓ |
| Overlay in gioco | ✓ | ✓ |
| Disco, Driver, Avvio e servizi | ✓ | ✓ |
| Illuminazione, Pubblicità, Personalizza, modalità Turbo | ✓ | ✓ |
| Annullare le modifiche fatte da PerfMedic | ✓ | ✓ |
| Avvisi a comparsa | 2 | 30 |
| **Correzione:** ricerca dei problemi, riparazioni e strumenti | | ✓ |
| **Widget** sulla scrivania, compreso Perché il PC è lento | | ✓ |
| **Partite:** modalità gioco, registrazione, confronto e storia | | ✓ |
| **Profili** dell'overlay, anche collegati a un gioco | | ✓ |

![Impostazioni: prova gratis, chiave di Pro e avvisi](immagini/impostazioni.png)

La chiave vale su un PC alla volta e si può spostare fino a 3 volte in 30 giorni. Con la chiave serve internet almeno una volta ogni 7 giorni. Finita la prova, le funzioni gratis continuano come prima e le impostazioni dei widget restano salvate.

## Domande frequenti

**Windows dice che ha protetto il PC. È normale?**
Sì. PerfMedic non ha una firma digitale a pagamento, quindi al primo avvio SmartScreen può mostrare un avviso. Prima di aprirlo puoi [controllare l'impronta](#scarica-e-avvia) del file.

**Perché all'avvio chiede una conferma?**
Watt e temperatura della CPU e FPS dei giochi si leggono solo da amministratore. Se rispondi No, PerfMedic funziona senza quei dati.

**Non vedo l'overlay nel gioco.**
Si vede nei giochi in finestra o a schermo intero senza bordi, non in quelli a schermo intero esclusivo. Se il gioco non viene riconosciuto, aggiungilo dalla pagina Overlay.

**Prima usavo widget e Correzione gratis. Cosa è cambiato?**
Dalla versione 3.13 fanno parte di Pro. Le impostazioni dei widget restano e tornano con la prova o con la chiave.

**Può eliminare file importanti?**
I file che scegli in Disco vanno nel Cestino, quindi li puoi recuperare. Cache e temporanei invece si eliminano per sempre: controlla le voci prima di confermare.

**Aggiorna il BIOS o cambia la velocità delle ventole?**
No. Per il BIOS ASUS dice se c'è una versione nuova, per gli altri produttori apre il loro sito. Delle ventole mostra solo i giri.

**Usavo WinDoc. Cosa devo fare?**
PerfMedic è lo stesso programma con un nome nuovo. Se WinDoc era installato, esci da WinDoc e apri `PerfMedic-…-Setup.exe`: lo sostituisce e tiene le impostazioni. Se usavi lo zip, estrai quello nuovo, esci da WinDoc e copia la sua cartella `dati` accanto a `PerfMedic.exe`: ritrovi impostazioni, prova e chiave. Le chiavi che cominciano con `WINDOC-PRO` valgono tutte.

**Come lo aggiorno?**
Se l'hai installato, in Impostazioni, Installazione premi Cerca aggiornamenti. Se usi lo zip, scarica quello nuovo, esci da PerfMedic ed estrai i file sopra quelli vecchi. Tieni la cartella `dati`: contiene le tue impostazioni.

**Come lo chiudo del tutto?**
Chiudendo la finestra PerfMedic resta vicino all'orologio. Tasto destro sull'icona, Esci da PerfMedic.

**Dov'è il codice?**
Non è pubblicato: questa pagina serve solo a scaricare PerfMedic. Scaricalo solo da qui.

## Privacy

PerfMedic non ha pubblicità né statistiche di utilizzo. Si collega a internet solo in questi casi:

- **Aggiornamenti:** a GitHub, quando premi il pulsante, o una volta al giorno se accendi l'avviso.
- **Driver e BIOS:** ai siti di NVIDIA, AMD e ASUS, a winget (il catalogo di Microsoft) e a Windows Update, quando premi Controlla aggiornamenti. A NVIDIA arrivano il modello della scheda video e la versione di Windows, ad ASUS il modello della scheda madre e se Windows è 10 o 11.
- **PawnIO:** quando premi Installa nel programma, tramite winget, lo strumento di Windows per scaricare i programmi.
- **WebView2:** se manca, l'installer lo scarica da Microsoft.
- **Misura della connessione:** ai server di Cloudflare, quando premi Misura. Scambia dati vuoti.
- **PerfMedic Pro:** solo se avvii la prova o inserisci una chiave, al server delle chiavi arrivano la chiave e un codice ricavato dalla scheda madre (un'impronta SHA-256). Il server li conserva con le date, per riconoscere il PC anche dopo aver reinstallato Windows. Non riceve nome o email.

Log ed errori restano sul PC. I log contengono i nomi delle app aperte, non i titoli delle finestre o i file.

## Componenti di terze parti

| Componente | Licenza |
|---|---|
| [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) 0.9.6 | MPL-2.0 |
| [.NET 10 e System.Management](https://github.com/dotnet) | MIT |
| [WebView2](https://aka.ms/webview2) | Microsoft |
| [PawnIO](https://github.com/namazso/PawnIO), incluso solo nell'installer, che lo propone | GPL-2.0 |

I marchi citati appartengono ai rispettivi proprietari. PerfMedic non è collegato a loro.
