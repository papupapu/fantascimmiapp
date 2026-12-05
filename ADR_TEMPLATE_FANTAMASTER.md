# ADR Template — Regolamento & Asta Fantascimmiapp (per Fantamaster)

> **Istruzioni**: Compila ogni sezione. Le risposte diventano direttamente **ADR-019 (Regolamento)** + **ADR-020 (Asta)** + **Schema Prisma v1**.
> Se una voce non è chiara, scrivi "DA DEFINIRE" — la discutiamo in call.

---

## 1. PUNTEGGIO (Scoring)

| Campo | Risposta | Note |
|-------|----------|------|
| **Sistema base** | [Gazzetta / Mantra / Custom → *allega tabella pesi*] | Se Custom: serve tabella `evento → punti` (gol, assist, ammonizione, rigore sbagliato, autogol, porta inviolata, ecc.) |
| **Ruoli ammessi** | [P/D/C/A / Mantra (Dd, Ds, E, W, C, T, A, Pc…) → *elenco completo*] | Mantra = molti più slot, validazione formazione complessa |
| **Moduli ammessi** | [es. 3-4-3, 4-4-2, 4-3-3 / libero / *elenco*] | Se "libero": serve validazione generica (min/max per ruolo) |
| **Capitano / Vice / Rigorista** | [Capitano ×2 / Capitano ×2 + Vice ×1.5 / Rigorista bonus / *altro*] | Moltiplicatori su punti partita |
| **Modificatori reparto** | [Modificatore difesa (Gazzetta) / Modificatore centrocampo/attacco / Nessuno / *quale*] | Richiede aggregazione voti per reparto prima del bonus |
| **Voto mancante / 6 politico / SV** | [6 politico / Media squadra / 0 / Configurabile per lega] | Policy `missingVotePolicy` |

---

## 2. ASTA (Auction)

| Campo | Risposta | Note |
|-------|----------|------|
| **Tipologia asta** | [Manuale asincrona (busta chiusa) / Live real-time (WebSocket) / Ibrida] | **MVP = Manuale**. Live = fase 2 (WebSocket, concorrenza, timer). |
| **Budget iniziale** | [500 / altro / Configurabile per lega] | Campo `LeagueSettings.initialBudget` |
| **Slot rosa (min/max per ruolo)** | [es. P:3/3, D:6/8, C:6/8, A:4/6 / *tabella completa*] | Totale 25 + 7 panchina standard. Se personalizzabile per lega → `LeagueRosterRule` |
| **Offerta minima / Rilancio minimo** | [1 credito / % su base d'asta / Configurabile] | Parametro `AuctionSettings.minRaise` |
| **Timer (solo se Live)** | [Secondi base (es. 60) / Estensione su rilancio (es. +20s) / Ordine: casuale/per ruolo/per valore] | Solo se tipologia = Live |
| **Parametri zero / Giocatori protetti / Riserve** | [Sì → *regole* / No] | Flag `Player.auctionStatus` (es. `UNDER_21`, `PROTECTED`, `STANDARD`) |
| **Scambi / Mercato invernale / Asta riparazione** | [No (MVP) / Sì → *finestre date, budget residuo, regole*] | **MVP = No**. Fase 2: `TransferEngine` + `TransferWindow` |

---

## 3. STAGIONE & CLASSIFICA

| Campo | Risposta | Note |
|-------|----------|------|
| **Giornate / Calendario** | [38 fisse generate / Calendario Serie A reale (provider) / *altro*] | Se reale → dipende da provider dati (vedi §4) |
| **Classifica: criteri** | [Solo punti / Punti + Scontri diretti + Differenza reti / Playoff/Playout] | MVP = solo punti. Estensione: catena `TieBreakerRule` |
| **Coppe / Competizioni secondarie** | [No / Coppa lega (eliminazione diretta) / Champions/Europa per top / *formato*] | MVP = No. Richiede bracket + calendario parallelo |
| **Promozioni / Retrocessioni (multi-lega)** | [No / 1 su/giù / Playoff promozione / *regole*] | MVP = Lega singola. Serve `League.tier`, `League.parentLeague` |

---

## 4. DATI CALCIATORI & PROVIDER

| Campo | Risposta | Note |
|-------|----------|------|
| **Fonte anagrafica calciatori** | [CSV/Excel manuale (admin) / API Fantacalcio.it / Leghe Fantacalcio / Opta / StatsPerform / Misto] | **MVP = CSV manuale**. Se API → `PlayerSyncJob` + mapping ID esterno |
| **Fonte voti ufficiali** | [Inserimento manuale admin / Stessa API anagrafica / Scraping Gazzetta (rischio legale) / *altro*] | **MVP = Manual admin** + UI veloce. Timing: voti lunedì/martedì |
| **Aggiornamenti rosa reale (mercato, infortuni, squalifiche)** | [Manual admin / Sync automatico da API / Webhook] | Se sync auto → polling/webhook + versioning `Player.team`, `Player.status` |

---

## 5. PERMESSI & MULTI-TENANCY (Lega = Tenant)

| Campo | Risposta | Note |
|-------|----------|------|
| **Ruoli per lega** | [Admin (crea, gestisce asta, voti) / Presidente (rosa, formazione) / Solo utente (vede) / *altro*] | MVP = Admin + Presidente. Estensione: `Permission` bitmask |
| **Utente in più leghe** | [Sì (isolamento completo) / No (una lega per utente)] | **Sì** = standard. Impatta `LeagueScopedStore` (Zustand) + Prisma `where: { leagueId }` |
| **Inviti / Ingresso lega** | [Codice alfanumerico / Link invite + approvazione admin / *altro*] | MVP = Codice + auto-join |

---

## 6. CONFERMA MVP (Incluso / Escluso)

> Spunta ✅ ciò che confermi, ❌ ciò che vuoi escludere, 📝 ciò che vuoi aggiungere.

### Incluso (MVP target)
- [ ] Lega singola, ruoli base (P/D/C/A), modulo fisso
- [ ] Asta **manuale/asincrona** (offerte a busta, scadenza, assegnazione batch)
- [ ] Budget, min/max per ruolo, offerta minima
- [ ] Punteggio base + bonus/malus (uno hardcoded)
- [ ] Formazione per giornata, auto-sub base (per ruolo)
- [ ] Classifica solo punti
- [ ] Anagrafica calciatori da CSV admin
- [ ] Voti inserimento manuale admin
- [ ] Multi-lega per utente, ruoli Admin/Presidente

### Escluso (fase 2+)
- [ ] Mantra, moduli liberi, modificatori difesa
- [ ] Asta live WebSocket, timer, rilanci real-time
- [ ] Parametri zero, riserve, scambi, mercato invernale
- [ ] Engine regole parametrizzabile, captain/vice multipli
- [ ] Sub per voto, voti mancanti policy avanzate
- [ ] Scontri diretti, DR, playoff, coppe
- [ ] Sync API, webhook mercato reale
- [ ] Ingest automatico voti, 6 politico configurabile
- [ ] Permessi granulari, inviti link, approvazione

**Aggiunte/Modifiche tue:**
```
📝 _________________________________________________
📝 _________________________________________________
📝 _________________________________________________
```

---

## 7. DOMANDE "TRAPPOLA" (Risposta breve — vincoli architetturali)

| # | Domanda | Risposta (una riga) |
|---|---------|---------------------|
| **T1** | Le regole (punteggi, ruoli, budget) sono **uguali per tutte le leghe** o **personalizzabili per lega**? | [Uguali / Personalizzabili per lega] |
| **T2** | L'asta iniziale è **una sola per stagione** o **si rifà ogni anno** (reset rose completo)? | [Una sola / Reset annuale con `Season` entity] |
| **T3** | Gli scambi tra utenti (senza asta) sono **permessi sempre** o **solo in finestre**? | [Sempre / Solo finestre / No scambi (MVP)] |
| **T4** | Il calcolo punti è **istantaneo** (appena inserisci voti) o **batch notturno** (job cron)? | [Istantaneo / Batch notturno] |
| **T5** | Servono **statistiche storiche** (media voti anni passati, fantamedia carriera) per l'asta? | [Sì → `PlayerSeasonStats` / No → solo stagione corrente] |
| **T6** | L'app deve supportare **più campionati** (Serie A, Serie B, estero) o solo Serie A? | [Solo Serie A / Multi-campionato → `Competition` entity] |
| **T7** | Ci sono **premi monetari / entry fee / cassa lega** da gestire (pagamenti, Stripe, compliance)? | [Sì → `LeagueTreasury`, `Payment` / No (MVP)] |
| **T8** | Volete **notifiche push** (asta, formazioni, voti, scadenze) o solo in-app? | [Push + in-app / Solo in-app (MVP) / No notifiche] |

---

## 8. ALLEGATI (se applicabile)

- [ ] **Tabella punteggi Custom** (CSV/Excel/Markdown) — se Sistema = Custom
- [ ] **Tabella slot rosa per ruolo** — se diversa da standard
- [ ] **Elenco moduli ammessi** — se "libero"
- [ ] **Regole parametri zero / protetti** — se sì
- [ ] **Calendario Serie A 2025-26** (CSV/ICS) — se calendario reale

---

## 9. CONTATTI & TEMPISTICHE

| Campo | Valore |
|-------|--------|
| **Fantamaster (nome/contatto)** | |
| **Data compilazione** | |
| **Disponibilità per call chiarimenti** | [Giorni/orari] |
| **Scadenza per iniziare sviluppo** | [Data target] |

---

> **Dopo la compilazione**: manda il file (Markdown/PDF/Notion) al team dev. Lo trasformeremo in:
> 1. `ADR-019-regolamento.md` + `ADR-020-asta.md` (decisioni vincolanti)
> 2. `prisma/schema.prisma` v1 (entità, relazioni, enum, indici, RLS)
> 3. `docker-compose.yml` (Postgres + pgAdmin)
> 4. Prima migrazione `npx prisma migrate dev --name init`