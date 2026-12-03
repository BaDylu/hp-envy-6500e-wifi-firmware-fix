---
layout: default
lang: it
article: true
last_modified_at: 2026-12-03
title: "HP ENVY 6520e / 6500e: problemi Wi-Fi risolti con firmware USB e driver Windows 11"
description: "La mia HP ENVY 6520e non rilevava reti Wi-Fi. Ho ripristinato stampa e scansione con il driver HP Smart Universal Printing (USB Group 3) e aggiornamento firmware via USB."
permalink: /it.html
---
# HP ENVY 6520e / 6500e: problemi Wi-Fi risolti con firmware USB e driver Windows 11

[English](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/en.html) · [Polski](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/pl.html) · [Italiano](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/it.html)
GUIDA PRATICA  •  WINDOWS 11  •  6 PASSAGGI

La mia stampante non rilevava alcuna rete, perdeva la connessione e l’app HP non riusciva a configurarla. Dopo due giorni di tentativi, sono riuscito a stampare e scansionare via Wi-Fi senza modificare le impostazioni del router ASUS.

In breve: cavo USB → driver HP → aggiornamento firmware → Wi-Fi → aggiunta manuale sugli altri computer.

## 1. Ho individuato il problema

Ho stampato il rapporto del test Wi-Fi. La stampante rilevava 0 reti, anche se l’autotest Wi-Fi dava esito positivo. Scollegare l’alimentazione per circa un minuto ripristinava la connessione solo per poco. Il ripristino delle impostazioni e l’app HP non sono serviti.

![Errore di configurazione nell’app HP sul telefono.](images/figure-01.png)

*1. Errore di configurazione nell’app HP sul telefono.*

![Rapporto prima della soluzione: 0 reti Wi-Fi rilevate.](images/figure-02.png)

*2. Rapporto prima della soluzione: 0 reti Wi-Fi rilevate.*

Non sapevo ancora se la causa fosse l’hardware, il firmware o la compatibilità con il router.

PASSAGGIO 2 / 6

## 2. Ho collegato l’USB e scaricato i file

Mi servivano un PC con Windows 11 (x64), un normale cavo USB A–B per stampanti e l’accesso al sito ufficiale HP. Nella mia confezione non c’era il cavo USB.

1.  Ho collegato la stampante al PC e stampato una pagina di prova di Windows. La stampa funzionava su USB001, ma l’utility HP non rilevava il dispositivo.

2.  Sul sito HP ho selezionato il mio modello e Windows 11. Ho scaricato il pacchetto EasyStart offline e l’utility di aggiornamento firmware.

[Pagina ufficiale dei driver HP ENVY 6500e](https://support.hp.com/it-it/drivers/hp-envy-6500e-all-in-one-printer-series/2101795617)

![Download HP: pacchetto offline e firmware (2/12/2026).](images/figure-03.png)

*3. Download HP: pacchetto offline e firmware (2/12/2026).*

### I file che ho utilizzato

Driver offline: EasyStart 61.0.1959 (29/04/2024, 324,5 MB).

Firmware: 6.22.5.30 (20/11/2026, 114,6 MB). File: Envy_6500_6500e_DJPIA_6500_6.22.5.30.exe.

3.  Ho chiuso l’utility, scollegato l’USB, installato il pacchetto offline, ricollegato il cavo secondo le indicazioni dell’installatore e riavviato il PC.

Installare il pacchetto HP non è bastato. Windows utilizzava ancora Microsoft IPP Class Driver e l’utility non rilevava la stampante.

PASSAGGIO 3 / 6  •  DECISIVO

## 3. Ho cambiato manualmente il driver

Non ho dovuto rimuovere la stampante né usare PowerShell. Ho cambiato il driver direttamente nelle proprietà della stampante.

1.  Impostazioni di Windows → Bluetooth e dispositivi → Stampanti e scanner → HP ENVY 6500e series → Proprietà stampante.

2.  Nella scheda Avanzate ho aperto l’elenco Driver e selezionato HP Smart Universal Printing (USB Group 3). Ho premuto Applica e OK.

![Elenco driver: ho scelto quello HP per USB, non quello della vecchia ENVY 6000.](images/figure-04.png)

*4. Elenco driver: ho scelto quello HP per USB, non quello della vecchia ENVY 6000.*

3.  Ho stampato una pagina di prova. Confermava il driver HP, la versione 4.1.1.2878 e il funzionamento sulla porta USB001.

![Dettaglio della pagina di prova dopo il cambio manuale del driver.](images/figure-05.png)

*5. Dettaglio della pagina di prova dopo il cambio manuale del driver.*

Se il driver corretto non è nell’elenco, installo prima il pacchetto HP per il mio modello. Non scelgo un driver a caso di un’altra stampante.

PASSAGGIO 4 / 6

## 4. Ho aggiornato il firmware via USB

1.  Ho chiuso l’app HP e avviato l’utility scaricata come amministratore. Dopo il cambio del driver ha finalmente rilevato la stampante su USB001.

![L’utility ha riconosciuto il modello e letto la vecchia versione del firmware.](images/figure-06.png)

*6. L’utility ha riconosciuto il modello e letto la vecchia versione del firmware.*

2.  Ho selezionato solo la mia stampante. Alla richiesta di autenticazione (password personalizzata), ho inserito il PIN dell’etichetta fisica della stampante. Non è la password Wi-Fi né quella dell’account HP.

3.  Ho premuto Aggiorna. Non ho scollegato l’alimentazione o l’USB, non ho chiuso l’utility e ho evitato la sospensione del PC.

![Messaggio HP di aggiornamento completato con successo.](images/figure-07.png)

*7. Messaggio HP di aggiornamento completato con successo.*

4.  Dopo l’aggiornamento e il riavvio della stampante, ho chiuso l’utility, scollegato l’USB e verificato la nuova versione del firmware.

Prima: 6.22.4.100-202512022241. Dopo: 6.22.5.30-202608211129. Scelgo il pacchetto aggiornato per il mio modello dal sito ufficiale HP, non da siti di download a caso.

PASSAGGIO 5 / 6

## 5. Ho verificato il Wi-Fi dopo l’aggiornamento

Dopo il riavvio la stampante si è riconnessa alla rete 5 GHz-2 memorizzata. Non ho modificato le impostazioni ASUS né sono passato a 2,4 GHz.

![Rapporto dopo l’aggiornamento: nuovo firmware, connessione e 35 reti rilevate.](images/figure-08.png)

*8. Rapporto dopo l’aggiornamento: nuovo firmware, connessione e 35 reti rilevate.*

### Cosa ho verificato nei rapporti e nei test

- 35 reti rilevate anziché 0; Wi-Fi e Internet connessi.

- La stampante ha ricevuto un indirizzo IP dal router e utilizzava il canale 100 (5 GHz).

- L’app HP ha terminato la diagnosi senza rilevare problemi. Stampa e scansione dal PC funzionavano senza cavo.

- Ho aggiunto la stampante nell’app HP sul mio Samsung e stampato un rapporto.

![App HP dopo la soluzione: “Diagnosi completata. Nessun problema rilevato”.](images/figure-09.png)

*9. App HP dopo la soluzione: “Diagnosi completata. Nessun problema rilevato”.*

Nota: il rapporto indicava ancora un controllo automatico degli aggiornamenti firmware non riuscito. Ciò non impediva la stampa; la stabilità a lungo termine non era ancora confermata.

PASSAGGIO 6 / 6  •  IMPORTANTE PER OGNI PC

## 6. Ho aggiunto la stampante sugli altri dispositivi

Un’altra sorpresa: anche con la stampante già in rete, sugli altri PC l’app HP segnalava la mancanza dei driver. Ho dovuto aggiungerli manualmente. Il funzionamento su un PC non installa i driver sugli altri.

### Come procedo su ogni altro PC

1.  Collego il PC alla stessa rete locale. Non ripristino il Wi-Fi della stampante e non aggiorno di nuovo il firmware.

2.  Scarico e installo i driver HP corretti se l’app segnala che mancano. Scelgo la connessione di rete, non USB.

3.  In Windows 11 apro Impostazioni → Bluetooth e dispositivi → Stampanti e scanner → Aggiungi dispositivo. Seleziono la HP ENVY 6500e rilevata.

4.  Se non compare, scelgo l’aggiunta manuale e inserisco l’indirizzo IP attuale dal rapporto di rete. Se necessario, scelgo un driver di rete compatibile; USB Group 3 è servito per l’aggiornamento via cavo.

5.  Stampo una pagina di prova e verifico la scansione nell’app HP. Posso rimuovere la vecchia voce USB solo dopo aver verificato il funzionamento in rete.

![Windows 11: dove aggiungere un dispositivo. Schermata del PC usato per la riparazione, non di un altro PC.](images/figure-10.png)

*10. Windows 11: dove aggiungere un dispositivo. Schermata del PC usato per la riparazione, non di un altro PC.*

**Aggiornamento (2 dicembre 2026, ore 21:39):** Ho installato la stampante su un secondo PC e ho verificato che funziona. È un ulteriore test di installazione riuscito; la stabilità della connessione a lungo termine resta da verificare.

### La mia conclusione

L’aggiornamento firmware ha ripristinato le funzioni di rete del mio esemplare. Non dimostra che tutti i casi simili abbiano la stessa causa. Se la stampante continuasse a perdere la connessione dopo l’aggiornamento, valuterei il reso o la garanzia anziché ulteriori ripristini.

### La mia valutazione dell’approccio HP

Sul sito HP non ho trovato una guida completa: dal guasto Wi-Fi all’assegnazione del driver, fino all’aggiornamento e alla configurazione di rete. HP consiglia l’aggiornamento via USB in caso di problemi, ma nella mia confezione mancava il cavo. Ho dubbi anche sulla qualità del firmware di fabbrica: solo l’aggiornamento ha ripristinato le funzioni di rete. Mi aspetto software affidabile, una procedura di ripristino chiara e il cavo necessario.

### Fonti e limiti

[HP — aggiornamento del firmware (anche via USB)](https://support.hp.com/ca-en/document/ish_1776648-1643972-16)

[Microsoft — aggiungere una stampante in Windows](https://support.microsoft.com/en-us/windows/hardware/printer/add-or-install-a-printer-in-windows)

[Microsoft — installare i driver della stampante](https://support.microsoft.com/en-us/windows/hardware/printer/download-and-install-the-latest-printer-drivers)

Schermate della mia diagnosi dell’1–2/12/2026, ritagliate e con dati identificativi oscurati in modo permanente. L’interfaccia originale è in polacco. Per gli altri PC descrivo la procedura consigliata; non dispongo di schermate separate.
