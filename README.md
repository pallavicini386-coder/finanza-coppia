# FinanzaCoppia PWA 💶

App mobile per la gestione delle spese di coppia, con sincronizzazione in tempo reale via Firebase.

---

## Configurazione Firebase (5 minuti)

### 1. Crea il progetto Firebase
1. Vai su [https://console.firebase.google.com](https://console.firebase.google.com)
2. Clicca **"Aggiungi progetto"**
3. Nome: `finanza-coppia` → continua → disabilita Google Analytics → crea

### 2. Aggiungi un'app Web
1. Nella home del progetto, clicca l'icona **`</>`** (Web)
2. Nome: `FinanzaCoppia` → clicca **"Registra app"**
3. Copia la configurazione che appare (il blocco `firebaseConfig`)

### 3. Incolla la config nell'app
Apri `index.html` e cerca questa sezione (circa riga 350):

```js
const firebaseConfig = {
  apiKey: "INSERISCI_LA_TUA_API_KEY",
  authDomain: "INSERISCI.firebaseapp.com",
  projectId: "INSERISCI_IL_TUO_PROJECT_ID",
  ...
};
```

Sostituisci tutto il blocco con quello copiato da Firebase.

### 4. Configura Firestore
1. Nel menu a sinistra di Firebase Console → **Firestore Database**
2. Clicca **"Crea database"**
3. Scegli **"Inizia in modalità test"** (per i primi 30 giorni)
4. Seleziona la regione `europe-west3 (Frankfurt)` → attiva

### 5. Crea l'indice (necessario per le query)
Quando apri l'app la prima volta, Firestore potrebbe mostrare un errore nella console del browser con un link diretto per creare l'indice. Cliccalo e conferma.

Oppure crealo manualmente:
- Firestore → Indici → Aggiungi indice
- Raccolta: `spese`
- Campi: `mese` (Crescente), `ts` (Decrescente)

---

## Pubblicazione (per usarla dal telefono)

### Opzione A — GitHub Pages (gratis, consigliata)
1. Crea un account su [github.com](https://github.com) se non ce l'hai
2. Crea un nuovo repository pubblico chiamato `finanza-coppia`
3. Carica tutti i file (index.html, manifest.json, sw.js)
4. Vai su Settings → Pages → Source: main branch → Save
5. L'app sarà disponibile su `https://tuonome.github.io/finanza-coppia`

### Opzione B — Firebase Hosting (gratis)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

---

## Uso dell'app

### Prima configurazione (su ogni telefono)
1. Apri l'URL dell'app nel browser
2. Scegli il tuo profilo (Giorgia o Giacomo)
3. Inserite lo **stesso codice famiglia** su entrambi i telefoni
   - es. `giorgia-giacomo-2026`
4. Cliccate "Inizia"

### Aggiungere alla schermata home
- **iPhone (Safari)**: tasto condividi → "Aggiungi a schermata Home"
- **Android (Chrome)**: menu → "Aggiungi a schermata Home"

### Flusso mensile
1. Ogni volta che fate una spesa → aprite l'app → `+`
2. A fine mese → schermata Esporta → Scarica CSV
3. Importate il CSV nel foglio SPESE del gestionale Excel/Google Sheets
4. Premete "Reset mese" per svuotare e ricominciare

---

## Struttura dati Firestore

```
famiglie/
  {codice-famiglia}/
    spese/
      {id-spesa}/
        - importo: number
        - categoria: string
        - descrizione: string
        - chi: "A" | "B"
        - tipo: "FAMIGLIA" | "COPPIA" | "PERSONALE"
        - data: string (YYYY-MM-DD)
        - mese: string (YYYY-MM)
        - ts: timestamp
        - inseritoDa: "A" | "B"
```

---

## Sicurezza (dopo i 30 giorni di test)

Nel pannello Firestore → Regole, sostituisci con:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /famiglie/{famiglia}/spese/{spesa} {
      allow read, write: if true;
    }
  }
}
```

Per una sicurezza maggiore, si può aggiungere l'autenticazione Firebase in un secondo momento.
