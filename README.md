# 7 e Mezzo Card Counter

Web app pubblica per contare un mazzo italiano da 40 carte. Un solo tavolo globale, aggiornato in tempo reale con Cloud Firestore.

## Requisiti Firebase

Nel progetto Firebase `e-mezzo`:
1. Authentication → Sign-in method → abilita **Anonymous**.
2. Crea Cloud Firestore.
3. Pubblica le regole incluse in `firestore.rules`.

## Deploy manuale (Windows PowerShell)

Dalla cartella del repository:

```powershell
npm install -g firebase-tools
firebase login
firebase projects:list
firebase deploy --only hosting,firestore:rules
```

Il progetto Firebase predefinito è `e-mezzo` (file `.firebaserc`).

## Deploy automatico con GitHub Actions

Dopo il primo push del codice, esegui dalla cartella del repository:

```powershell
firebase init hosting:github
```

Seleziona `AntoMMA/7-e-mezzo` e segui la procedura: Firebase CLI configura il secret GitHub e i workflow. Non caricare mai chiavi JSON di service account nel repository.

## Nota sul tavolo pubblico

Il tavolo è intenzionalmente condiviso: chiunque apra il sito e completi l'accesso anonimo può registrare carte, annullare l'ultima operazione e azzerare il mazzo per tutti. Non inserire dati personali. Le regole limitano i campi e la dimensione dello stato, ma non distinguono i partecipanti autorizzati: questo è coerente con il requisito di un tavolo aperto a chiunque.
