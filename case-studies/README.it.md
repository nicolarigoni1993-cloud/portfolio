# Casi studio di ingegneria del software

[Portfolio](../README.it.md) · [English](README.md)

I casi studio distinguono evidenze visibili, funzionalità documentate e verifiche proposte. Non attribuiscono testimonianze, risparmi misurati, audit completati o prestazioni produttive senza evidenze.

## Sito web responsive

**I Rapaci di Eddy** · [Sito pubblico](https://irapacidieddy.com/)

**Problema:** presentare attività, contenuti visivi e informazioni di contatto attraverso un sito chiaro e navigabile.

**Soluzione:** sito multipagina HTML/CSS/JavaScript con layout responsive, navigazione, gallerie e sezioni informative.

**Evidenza:** il sito pubblico costituisce un risultato ispezionabile. Non si dichiara disponibilità del sorgente né un nuovo audit di compatibilità, accessibilità o prestazioni.

**Criteri di accettazione per la manutenzione:** navigazione funzionante su desktop e mobile; contenuti leggibili; media che non ostacolano la navigazione; percorsi di contatto chiari. Misurare i risultati prima di dichiarare miglioramenti prestazionali.

## Gestionale aziendale

**Problema:** unificare processi di pianificazione frammentati in un flusso via browser per turni, disponibilità, formazione e qualifiche.

**Soluzione:** backend Python/FastAPI, interfacce web renderizzate, dati strutturati, calendari, dashboard e moduli operativi.

**Evidenza:** progetto privato/interno. La descrizione non è una dimostrazione pubblica del funzionamento. Non vengono divulgati dati aziendali o personali.

**Flusso illustrativo (non una schermata):** selezionare una data → consultare disponibilità sintetiche → assegnare una risorsa immaginaria → validare → consultare il piano giornaliero.

**Piano di verifica:** creare dati fittizi isolati; provare inserimento/modifica/filtri, limiti del calendario e conflitti; controllare autorizzazioni e persistenza; registrare atteso e osservato. Nessun collegamento tra demo pubblica e dati reali.

## Applicazione di produttività

**Problema:** riunire promemoria, note, eventi, turni e finanza personale in una sola applicazione responsive.

**Soluzione:** React/TypeScript e Vite, funzioni di persistenza locale, componenti applicativi con Supabase e strato mobile Capacitor. Nell'implementazione privata sono presenti utilità di archiviazione per utente e moduli legati alle notifiche.

**Evidenza:** implementazione privata e funzionalità già documentate. Isolamento degli account in esecuzione, notifiche sui dispositivi e prontezza produttiva richiedono verifiche dedicate. Nessun dato personale mostrato.

**Flusso illustrativo (non una schermata):** inserire un evento immaginario → consultare il calendario → registrare un turno sintetico → verificare il riepilogo → controllare la persistenza.

**Piano di verifica:** provare creazione/modifica/eliminazione, date limite, totali, ricaricamento, isolamento account e layout mobile in ambiente separato. Screenshot esclusivamente con dati sintetici.

## Standard delle evidenze

Ogni futura demo pubblica deve impiegare dati inventati, essere isolata dalla produzione e non contenere credenziali, informazioni personali o asset privi di licenza. Distinguere i prototipi dai prodotti rilasciati e i test previsti da quelli realmente eseguiti. Il codice privato può rimanere riservato.
