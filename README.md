# 1000Storie — Sito Web

Sito ufficiale del progetto **1000Storie**, un'iniziativa di teatro sociale a San Siro, Milano.

Progetto PSSD · Scuola del Design · Politecnico di Milano · A.Y. 2025/2026  
Alessia Menduni · Sofia Moncayo Salazar · Isadora Pacini · Greta Piccioli · Yatin Seth

---

## Come pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (es. `1000storie`)
2. Carica `index.html` e `README.md` nella root del repository
3. Vai su **Settings → Pages**
4. In **Source**, seleziona `main` branch e `/root`
5. Clicca **Save**

Il sito sarà disponibile all'indirizzo:
```
https://[tuo-username].github.io/1000storie/
```

---

## Struttura

Il sito è un file HTML unico auto-contenuto — tutte le immagini sono embedded come base64, non servono dipendenze esterne o server.

## Modificare i testi

Tutti i testi bilingui (IT/EN) sono gestiti tramite attributi `data-it` e `data-en` direttamente nell'HTML. Per modificare una frase:

```html
<p data-it="Testo in italiano" data-en="Text in English">Testo in italiano</p>
```

## Aggiungere storie

Le storie inviate tramite il form si salvano nel browser dell'utente (localStorage). Le tre storie di esempio (Amin, Fatou, Chen) sono hard-coded nel file JS all'interno dell'HTML.

---

## Spettacolo

**Casa è**  
27 Giugno 2026 · 16:00–17:30  
Spazio Teatro 89 · Via Fratelli Zoia 89, Milano  
Ingresso gratuito, prenotazione obbligatoria.
