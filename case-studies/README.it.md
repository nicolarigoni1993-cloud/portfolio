# Casi studio di ingegneria del software

[Portfolio](../README.it.md) · [English](README.md)

I casi studio distinguono evidenze visibili, funzionalità documentate e verifiche proposte. Non attribuiscono testimonianze, risparmi misurati, audit completati o prestazioni produttive senza evidenze.

## Sito web responsive

**I Rapaci di Eddy** · [Sito pubblico](https://irapacidieddy.com/)

**Problema:** presentare attività, contenuti visivi e informazioni di contatto attraverso un sito chiaro e navigabile.

**Soluzione:** sito multipagina HTML, CSS, JavaScript con layout responsive, navigazione, gallerie e sezioni informative.

**Evidenza:** il sito pubblico costituisce un risultato ispezionabile. Non si dichiara disponibilità del sorgente né un nuovo audit di compatibilità, accessibilità o prestazioni.

**Criteri di accettazione per la manutenzione:** navigazione funzionante su desktop e mobile; contenuti leggibili; media che non ostacolano la navigazione; percorsi di contatto chiari. Misurare i risultati prima di dichiarare miglioramenti prestazionali.

**Stack dichiarato** · Frontend — HTML, CSS, JavaScript. Sorgente non verificato.

**Percorso di prova** · Dalla pagina iniziale raggiungi la galleria, apri la sezione video e torna ai contatti. Ripeti su telefono. Registra eventuali blocchi di navigazione e media fuori schermo. Questa verifica è ancora da eseguire.

[Home](../site-home.png) · [Allevamento](../site-breeding.png) · [Video](../site-video.png)

## Gestionale aziendale

**Gestionale Porto** · [Prova la demo](https://ninthslate.it/products.html#gestionale-porto)

Un responsabile deve coprire un turno dalle 14:00 alle 18:00. Guardare soltanto l’orario può portare ad assegnare il lavoro a una squadra senza abilitazione. La demo controlla sia la copertura dell’intervallo sia la qualifica e spiega il motivo di ogni rifiuto.

**Stack dichiarato del gestionale** · Frontend — HTML, CSS, JavaScript · Backend — Python, FastAPI, Jinja2 · Dati — JSON.

**Prova** · Seleziona le tre squadre in sequenza. Solo B soddisfa entrambi i requisiti.

**Risultati osservati il 1 gennaio 2027** · Demo IT/EN con dati fittizi.

- [A · Scopertura dalle 16:00 alle 18:00](images/porto-a.jpg)
- [C · Orario corretto, abilitazione mancante](images/porto-c.jpg)
- [B · Turno coperto per tutte le quattro ore](images/porto-b.jpg)

**Da verificare nell’app privata** · Conflitti fra turni, permessi e salvataggio delle assegnazioni.

## Applicazione di produttività

**Remember** · [Prova la demo](https://ninthslate.it/products.html#remember)

Un appuntamento poco dopo mezzanotte può richiedere un avviso la sera precedente. La demo sottrae l’anticipo e indica il giorno dell’avviso per evitare ambiguità.

**Stack verificato nel repository dell’app** · Frontend — React, TypeScript · Build — Vite · Backend e dati — Supabase · Mobile — Capacitor.

**Prova** · Mantieni 30 minuti di anticipo e cambia l’ora della riunione da 09:30 a 00:15.

**Risultati osservati il 1 gennaio 2027** · Demo IT/EN con dati fittizi.

- [09:30 → 09:00 dello stesso giorno](images/remember-day.jpg)
- [00:15 → 23:45 del giorno precedente](images/remember-night.jpg)

**Da verificare nell’app privata** · Notifiche su dispositivo, cambio dell’ora legale e isolamento degli account. La demo non invia notifiche.

