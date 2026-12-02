---
title: Come vengono conteggiati i download su Nuget
summary: Come mai quando aggiorno un versione di una libreria Nuget dopo un paio d'ore vedo già dei download?
date: "2026-10-20"
slug: conteggio-download-nuget
categories:
- developer
tags:
- nuget
- lessons-from-field
---

Su NuGet, il numero di download viene calcolato **conteggiando ogni singola richiesta di scaricamento** del file del pacchetto (`.nupkg`) ricevuta dai server, e viene aggiornato in modo aggregato.


### Come vengono registrati i download

Il contatore aumenta ogni volta che un client effettua una richiesta HTTP per scaricare un pacchetto.

Questo succede in diverse situazioni:
- Quando uno sviluppatore installa il pacchetto per la prima volta tramite Visual Studio, Visual Studio Code o la CLI (`dotnet add package` oppure `nuget install`).
- Durante il comando di ripristino (`dotnet restore` oppure `nuget restore`), inclusi i processi automatizzati nei sistemi di Continuous Integration / Continuous Deployment (CI/CD).
- Quando un utente scarica manualmente il file `.nupkg` direttamente dal sito web di [NuGet Gallery](https://www.nuget.org/).


### Come avviene l'aggiornamento dei dati

Per non sovraccaricare il database principale con una scrittura per ogni singolo download in tempo reale, NuGet adotta un meccanismo a code:
1. **Coda iniziale:** Ogni download viene registrato temporaneamente in una tabella-coda sul database.
2. **Aggiornamento periodico:** Ogni 5 minuti circa, un processo in background elabora e aggrega i dati della coda.
3. **Somma storica:** Il totale viene sommato al contatore storico sia della singola versione specifica sia del pacchetto complessivo (somma di tutte le versioni).

### Precisazioni importanti

• **Non è un conteggio di "utenti unici":** Se lo stesso sviluppatore (o lo stesso server CI/CD) scarica o ripristina lo stesso pacchetto 100 volte, il contatore sale di 100.
• **Dipendenze:** Se installi un pacchetto che a sua volta ha delle dipendenze, vengono conteggiati i download di tutti i pacchetti coinvolti nella catena di risoluzione.

### Riferimenti

- [NuGet Package Download Stats - .NET Blog](https://devblogs.microsoft.com/dotnet/nuget-stats/)
- [How to interpret nuget Download statistics / How to know how widely used my package is?](https://stackoverflow.com/questions/48810446/how-to-interpret-nuget-download-statistics-how-to-know-how-widely-used-my-pack)


ooOOoo