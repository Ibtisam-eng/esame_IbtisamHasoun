# Prenotazioni Sale Riunioni — Istruzioni di avvio

## Struttura del progetto
```
esame/
├── backend/
│   ├── database.php      ← connessione PDO al database
│   ├── sale.php          ← GET /sale.php
│   ├── prenotazioni.php  ← GET /prenotazioni.php (con JOIN)
│   └── crea.php          ← POST /crea.php
├── database/
│   └── schema.sql        ← crea DB, tabelle e dati di esempio
└── frontend/
    ├── index.html
    └── src/
        ├── main.tsx
        ├── App.tsx
        ├── api.ts
        ├── types.ts
        ├── index.css
        └── components/
            ├── FormPrenotazione.tsx
            └── ListaPrenotazioni.tsx
```

## 1. Database (MySQL)

Apri phpMyAdmin o il client MySQL e lancia:
```sql
SOURCE /percorso/esame/database/schema.sql;
```
Oppure incolla il contenuto del file direttamente nell'editor SQL.

## 2. Credenziali database

Modifica `backend/database.php` con le tue credenziali se diverse:
```php
$username = 'tecnicoweb@localhost';
$password = 'tsw-2026';
```

## 3. Backend PHP

Dalla cartella `backend/`, avvia il server integrato di PHP:
```bash
cd esame/backend
php -S localhost:8000
```

## 4. Frontend React

In un secondo terminale, dalla cartella `frontend/`:
```bash
cd esame/frontend
npm install
npm run dev
```

Apri il browser su `http://localhost:5173`

## Funzionalità implementate

- **Tabella `sale`**: id, nome, capienza, piano
- **Tabella `prenotazioni`**: collegata a `sale` tramite foreign key
- **GET /sale.php**: restituisce tutte le sale in JSON
- **GET /prenotazioni.php**: restituisce prenotazioni con JOIN (include `sala_nome`)
- **POST /crea.php**: inserisce una nuova prenotazione
- **Validazioni frontend**:
  1. Tutti i campi obbligatori (tasto Prenota disabilitato se form incompleto)
  2. Ora fine deve essere successiva all'ora inizio
  3. Controllo sovrapposizione: la sala non può essere già occupata in quella fascia oraria e data
