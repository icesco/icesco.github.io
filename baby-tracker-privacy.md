---
layout: page
title: "Pannoli: Dati e privacy"
permalink: /pannoli/privacy/
exclude_from_nav: true
lang: it
alternate_url: /pannoli/en/privacy/
---

[Pannoli](/it/pannoli/) · [Assistenza](/pannoli/support/)

*Ultimo aggiornamento: 18 dicembre 2026*

Pannoli è un diario per adulti che si prendono cura di un bambino. Questa informativa descrive quali dati vengono trattati dall’app, dove vengono conservati e quali scelte hai a disposizione. Il riepilogo è disponibile anche nell’app, in **Impostazioni → Dati e privacy** e prima della creazione del primo diario.

## Sviluppatore e contatti

Pannoli è sviluppata da **Francesco Bianco**. Per assistenza, chiarimenti sulla privacy o richieste relative ai dati ricevuti dallo sviluppatore: [f.bianco.dev@gmail.com](mailto:f.bianco.dev@gmail.com). Francesco Bianco è titolare del trattamento delle comunicazioni di assistenza e degli eventuali dati che gli invii volontariamente; non riceve una copia automatica del tuo diario.

## Quali informazioni salva l’app

- **Profilo del bambino:** nome, data di nascita e scelta del sesso, usati per identificare il diario, personalizzare il saluto e presentare il contesto temporale. Puoi usare un soprannome e scegliere di non indicare il sesso.
- **Eventi:** data e ora, tipo di evento, quantità di latte, durata e lato della poppata, tipo o conservazione del latte, cambi di pannolino, colore delle feci se inserito, peso, medicine e vitamine somministrate, quantità annotate e note facoltative.
- **Medicine e promemoria:** nomi e quantità inseriti, cadenze, orari e date di inizio o fine. Questi dati restano associati al diario e seguono la sua eventuale condivisione iCloud. I promemoria programmati sono locali: il consenso e le richieste programmate restano su ciascun dispositivo.
- **Preferenze:** diario selezionato, filtri, tipi di evento visibili e suggerimenti già chiusi.
- **Condivisione:** identificativi tecnici del diario e dei record iCloud, ruolo e permessi dei partecipanti, autore e momento dell’ultimo aggiornamento. I nomi dei partecipanti disponibili tramite iCloud vengono mostrati per riconoscere le persone invitate e chi ha aggiornato un evento.

Queste informazioni servono a registrare e rileggere i ricordi, calcolare riepiloghi e grafici, mostrare widget ed esportare le date scelte. Inserisci solo le informazioni necessarie: note e misurazioni possono essere particolarmente delicate. L’app è un diario e non un dispositivo medico; non formula diagnosi o decisioni automatizzate sulla salute.

## Dove sono i dati

**Diario non condiviso.** I dati sono conservati nell’archivio locale dell’app sul dispositivo. Non occorre creare un account Pannoli. L’app non invia questi diari a un server dello sviluppatore. Le copie di sicurezza del dispositivo, se abilitate, sono gestite dal sistema e dalle tue impostazioni; un diario locale non equivale a una sincronizzazione automatica fra dispositivi.

**Diario in famiglia.** Se prepari un invito da **Impostazioni → iCloud e famiglia**, il profilo e gli eventi del diario vengono caricati nei servizi **Apple iCloud/CloudKit**, anche durante la preparazione dell’invito. I record del proprietario sono nel suo database privato e i partecipanti accedono tramite il database condiviso. La condivisione non è pubblica: accedono le persone invitate che accettano l’invito, secondo i permessi assegnati. L’app conserva una copia locale per consultare il diario anche offline.

Puoi scegliere accesso in sola lettura oppure lettura e scrittura. Il proprietario può modificare i permessi e revocare gli inviti attraverso i controlli di condivisione iCloud. Le persone con accesso in scrittura possono modificare ed eliminare gli eventi. La revoca dell’accesso non cancella a distanza PDF, screenshot o copie già scaricate.

Apple gestisce l’Account Apple, iCloud e la propria infrastruttura secondo la [politica privacy Apple](https://www.apple.com/legal/privacy/it/). L’app non gestisce le credenziali dell’Account Apple. I servizi Apple possono trattare dati in più paesi secondo i propri termini e le garanzie applicabili; questa informativa non promette una localizzazione esclusiva dei dati in Italia o nell’UE.

### Attività in diretta del sonno condiviso

Le build che supportano questa funzione offrono **Mostra il sonno in diretta** per ogni diario condiviso. L’opzione è inizialmente disattivata e puoi disattivarla in qualsiasi momento sul tuo dispositivo. Per avviare l’attività su un iPhone che ha attivato l’opzione, Pannoli usa un servizio ospitato da **Supabase**, nella regione Irlanda, e le notifiche push di Apple. Il dispositivo del proprietario trasmette al servizio i permessi tecnici dei partecipanti al diario. Il servizio usa una credenziale iCloud temporanea per verificare l’identità dell’account che lo contatta.

Il servizio registra i token push delle attività, gli identificativi tecnici di diario e sessione, gli identificativi di account e installazione sotto forma di hash, i permessi e l’ora di inizio del sonno. Usa questi dati per inviare le notifiche ai dispositivi autorizzati, riprovare eventuali consegne e gestire le revoche. La notifica di avvio è generica. L’iPhone ottiene da CloudKit i dati che servono per mostrare il timer. Nomi, note e altri eventi del diario restano nei rispettivi archivi dell’app e di iCloud.

Le registrazioni e i permessi nel servizio scadono dopo 30 giorni senza rinnovo. I dati della singola attività e delle consegne in coda scadono entro la finestra operativa del timer, normalmente entro otto ore dall’inizio. Il servizio rimuove periodicamente i dati scaduti. La disattivazione ritira la registrazione del dispositivo quando torna raggiungibile. [Informativa di Supabase](https://supabase.com/privacy).

### Notifiche degli eventi del diario condiviso

Per ogni diario condiviso puoi scegliere sul tuo iPhone quali notifiche ricevere quando un altro partecipante registra una poppata, un cambio di pannolino, un medicinale, l'inizio del sonno o il risveglio. Le opzioni sono inizialmente disattivate. Il tuo iPhone verifica gli eventi attraverso la sincronizzazione iCloud e richiede al servizio Supabase una notifica push Apple destinata al tuo dispositivo.

Il servizio usa il token push del dispositivo, gli identificativi tecnici del diario, dell'account e dell'installazione, l'identificativo dell'evento sotto forma di hash, la categoria, il momento di registrazione dell'evento e le preferenze di notifica. I dettagli della registrazione, come quantità di latte, durata della poppata o del sonno e dose del medicinale, vengono elaborati sul tuo iPhone a partire dagli eventi sincronizzati con iCloud. Questi dettagli non sono trasmessi a Supabase. L'app conserva il testo di anteprima in uno spazio locale protetto e temporaneo, escluso dal backup, per consentire all'estensione iOS di completare la notifica. Se il dettaglio non è disponibile, l'avviso resta generico. Puoi controllare la visibilità delle anteprime nelle impostazioni di notifica di iOS.

Le registrazioni seguono la scadenza di 30 giorni del dispositivo nel servizio. La coda di invio ha una finestra di massimo due minuti e accetta eventi registrati negli ultimi 15 minuti. I dati tecnici di consegna possono restare fino a un giorno per evitare notifiche duplicate. I contatori tecnici per limitare gli abusi vengono rimossi periodicamente dopo due giorni. I dettagli locali scadono entro circa 15 minuti e sono utilizzabili per completare l'avviso per un massimo di tre minuti dopo la richiesta di consegna. L'app li rimuove quando vengono usati o invalidati, oppure durante la pulizia delle voci scadute. Puoi disattivare ogni categoria separatamente.

## Widget, PDF e collegamenti esterni

I widget leggono una copia locale dei riepiloghi tramite lo spazio condiviso dell’app e dell’estensione. Possono rendere visibili informazioni a chi vede lo schermo: scegli dove aggiungerli e gestiscili dai controlli iOS.

L’esportazione PDF include gli eventi e le note delle date selezionate e viene generata sul dispositivo. Il file viene preparato nell’area temporanea dell’app per aprire il foglio di condivisione del sistema. Scegli tu a quale app, persona o cartella inviarlo. Il file e le copie salvate o ricevute sono poi gestiti dai relativi destinatari e servizi; eliminarli dal diario non li elimina altrove.

Le guide possono aprire fonti informative esterne. Informativa e assistenza sono pubblicate su questo sito, ospitato da **GitHub Pages**. Aprire un collegamento visita il sito relativo: il browser e il provider possono trattare dati tecnici, come indirizzo IP e informazioni della richiesta, secondo le proprie politiche. Il diario non viene allegato a questi collegamenti. Vedi anche la [privacy di GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Acquisto Plus

Pannoli Plus è un acquisto unico facoltativo, gestito da Apple tramite StoreKit. L’app verifica le transazioni e il diritto di accesso per attivare le funzioni Plus e ripristinare un acquisto. Lo sviluppatore non riceve i dati della carta o le credenziali di pagamento. La condivisione del diario non richiede Plus.

I grafici del peso vengono calcolati sul dispositivo e mostrano le misurazioni registrate nel diario. Non includono curve di riferimento o previsioni e non formulano valutazioni sulla crescita.

## Pubblicità, analisi e diagnostica

L’app non integra pubblicità, identificativi pubblicitari o SDK esterni di analisi dell’utilizzo. Non invia automaticamente il contenuto del diario a servizi AI e non vende i tuoi dati personali.

Apple può mettere a disposizione dello sviluppatore statistiche App Store e rapporti diagnostici secondo le impostazioni di condivisione del dispositivo. Se usi TestFlight, si applicano anche le modalità di raccolta di dati di test, diagnostica e feedback previste da Apple. Questi servizi non equivalgono all’invio automatico del diario; evita di includere informazioni riservate negli allegati di feedback.

## Conservazione e cancellazione

Gli eventi restano nel diario finché non li modifichi o elimini. Per un evento condiviso, la cancellazione viene propagata quando iCloud è raggiungibile. Per evitare che una vecchia copia offline ripristini un evento eliminato, possono restare segnaposto tecnici di sincronizzazione; la versione aggiornata rimuove il contenuto dell’evento dal segnaposto durante l’invio della cancellazione. I record di versioni precedenti possono mantenere informazioni fino alla cancellazione dell’intero diario condiviso.

Da **Impostazioni → Dati e privacy**:

- **Esporta il diario in PDF** consente di scegliere le date e salvare una copia leggibile.
- **Condivisione e permessi** apre la gestione degli inviti iCloud.
- **Elimina diario**, per un diario locale, rimuove il profilo, gli eventi e i relativi segnaposto da quel dispositivo.
- **Elimina diario**, per il proprietario di un diario condiviso, rimuove la zona CloudKit del diario e la copia locale. Le persone invitate perdono l’accesso al diario remoto. Occorre una connessione a iCloud; se l’operazione remota fallisce, la copia locale viene conservata per poter riprovare.
- **Lascia e rimuovi il diario**, per chi ha ricevuto un invito, termina la partecipazione e rimuove la copia locale. Il diario del proprietario e degli altri partecipanti rimane.

La cancellazione di un diario non riguarda gli altri diari dell’app. Copie già presenti su altri dispositivi, PDF, screenshot e backup non vengono cancellati a distanza. Gestiscili sui dispositivi o nei servizi che li conservano. La rimozione dell’app non garantisce la cancellazione dei dati iCloud, delle esportazioni o dei backup.

Le comunicazioni di assistenza restano conservate per il tempo necessario a rispondere e gestire la richiesta, fatti salvi eventuali obblighi legali. Per l’assistenza, il trattamento si fonda sulla gestione della richiesta e sull’erogazione del supporto; gli obblighi applicabili possono richiedere ulteriore conservazione. I diari sono gestiti tramite le funzioni richieste dall’utente e non sono archiviati dallo sviluppatore come un servizio di consultazione centralizzato.

## Scelte e diritti

Puoi correggere i dati nell’app, esportare i periodi che desideri, gestire gli inviti ed eliminare i diari con i comandi descritti. Per i dati che invii allo sviluppatore, nei casi previsti puoi chiedere accesso, rettifica, cancellazione, limitazione, portabilità e opposizione scrivendo all’indirizzo sopra indicato. Lo sviluppatore non può recuperare o cancellare a distanza il tuo archivio locale al posto tuo. Per i dati gestiti direttamente da Apple, usa anche i controlli dell’Account Apple e [Dati e privacy Apple](https://privacy.apple.com/).

Puoi rivolgerti al [Garante per la protezione dei dati personali](https://www.garanteprivacy.it/) o all’autorità competente del tuo paese. L’app è destinata ai genitori e agli adulti responsabili della cura del bambino, non all’uso autonomo da parte dei bambini.

Questa informativa viene aggiornata se cambiano le funzioni o il trattamento dei dati. Le funzioni descritte si riferiscono alla versione 1.0 di Pannoli; nelle versioni beta precedenti alcuni comandi possono non essere disponibili.
