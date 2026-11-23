# MainOrder — Contesto progetto per Claude

## Stack
- **Backend**: Laravel 11, PHP 8.2+, MySQL, Sanctum (Bearer token), DomPDF
- **Frontend**: React 19, Vite 8, Bootstrap 5, React Router 7
- **Hosting**: SiteGround — timeout PHP **60s** (vincolo critico per chiamate API esterne)

## Deploy
- **Backend**: SSH git pull → `cd ~/mainorder/backend && git pull origin mainorder-2.0`
- **Frontend**: build locale `cd C:\develop\mainorder\frontend; npm run build` → FTP `frontend/dist/` in `public_html/`
- **Migration**: `php artisan migrate --force` solo se ci sono nuove migration
- **SSH**: `ssh -i C:\develop\mainorder\mainorderssh.pem -p 18765 u2519-pn6yuccwnuam@gnldm1090.siteground.biz`
- Il dist frontend **non è nel repo** — va caricato via FTP manualmente dopo ogni build
- PowerShell: usare `;` non `&&` per concatenare comandi

## Architettura
- SPA React → API REST Laravel su `/api/*`
- Auth Sanctum, token in localStorage
- Proxy backend per OSRM (calcolo km) e Nominatim (geocodifica) — evita CORS su Safari
- Rotte pubbliche: `carrier-update/{token}`, `proxy/osrm`, `proxy/nominatim`, `app-init`

## Ruoli utente
- `admin` — accesso completo incluso utenti, impostazioni, log, fatturazione
- `operatore` — come admin su ordini/clienti/trasportatori, no impostazioni/utenti/log
- `trasportatore` — solo propri ordini, aggiorna autista/targhe/conferma. Accesso anche via token link
- `cliente` — solo propri ordini in sola lettura

## WorkOrder — flusso stato
`in_attesa` → `confermato` → `in_transito` → `consegnato` → `fatturato` | `annullato`

- Alla conferma: assegnato numero progressivo annuale (es. `26-3750`), rimosso `numero_tmp`, inviata mail trasportatore
- `numero_tmp` formato: `TMP-{id}-{ddMM}`
- Colonne calcolate DB: `totale_cliente` = prezzo + supplemento, `totale_trasportatore` = costo + supplemento

## Clonazione ordine
Esclusi dalla copia: `numero_ordine`, `numero_tmp`, `status`, `nome_autista`, `targa_motrice`, `targa_rimorchio`, `rif_ddt`, documenti allegati.
`data_ordine` → sostituita con oggi. `annotazioni` e `annotazioni_mail` **incluse**.

## FattureInCloud (FiC) sync
- API v2 — `listClients()` restituisce meno dati di `getClient(id)`
- `default_vat` (aliquota IVA) disponibile **solo** in `getClient()`, non nella lista
- `ei_code` (SDI) nella lista può essere `"0000000"` → **escluso** dal confronto globale per evitare falsi positivi
- Confronto globale usa solo 5 campi: `ragione_sociale`, `partita_iva`, `codice_fiscale`, `email`, `telefono`
- Confronto usa `normalize()` che fa cast a float — gestisce "22.00" (MySQL decimal) vs "22" (PHP float)
- Import chunked dal frontend (10 alla volta) per rispettare timeout 60s SiteGround

## Tappe salvate (SavedStop)
- Salvate automaticamente ad ogni store/update ordine se `ragione_sociale` non è vuota
- Chiave unica: `(cliente_id, ragione_sociale)` — `updateOrCreate`
- Autocomplete nel form ordine: dropdown su focus/change del campo ragione_sociale della tappa
- `AddressAutocomplete` ha `useEffect` su prop `value` per sincronizzarsi quando si seleziona una tappa salvata

## PDF (DomPDF)
- Template: `backend/resources/views/pdf/work_order.blade.php`
- Font: DejaVu Sans (unico con supporto caratteri italiani in DomPDF)
- `OrderStop::getIndirizzoCompletoAttribute()` esclude `citta` se già contenuta nell'indirizzo geocodificato (evita "Cambiago MI Cambiago (MI)")
- Footer fisso con dati legali azienda da `Settings`

## Note critiche
- **Decimal MySQL**: i campi decimal tornano come stringa `"22.00"` in PHP — usare `normalize()` per confronti
- **SoftDeletes**: `Client` e `WorkOrder` usano soft delete — usare `withTrashed()` nei sync FiC
- **SavedStop index**: `GET /saved-stops?cliente_id=X` senza `q` restituisce tutte le tappe (no limit); con `q` restituisce max 10 (autocomplete)
- **Provincia**: max 5 caratteri in DB (gestisce sigle estere come "SMR", "SCV")

## Branch attivo
`mainorder-2.0`
