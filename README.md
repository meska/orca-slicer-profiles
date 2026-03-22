# OrcaSlicer user/default Git repo

Repo Git locale direttamente nella cartella dei profili utente OrcaSlicer.

## Contenuto versionato

Questo repo tiene traccia solo della roba utile ai profili:
- `machine/` *(solo file `.info`)*
- `process/`
- `filament/`

## Contenuto escluso

Per evitare di buttare nel repo dati locali inutili:
- i `machine/*.json` **non** vengono tracciati
- cache, file temporanei e pattume macOS vengono ignorati

## Convenzione nomi profili

Per i profili di processo, i nomi dovrebbero essere leggibili e coerenti.
Formato consigliato:

`[Materiale] [Uso] [Layer] [Qualificatore opzionale]`

Esempi:
- `TPU Busti 0.20`
- `TPU Busti 0.20 Rigido`
- `TPU Teste 0.16`
- `TPU Figura Intera 0.20`

## Uso rapido

Dopo modifiche ai profili:

```bash
cd "/Users/meska/Library/Application Support/OrcaSlicer/user/default"
git diff
git add .
git commit -m "Tuning profili"
git push
```

