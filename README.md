# Calcolatore preventivo / Quote price calculator

Calcolatore gratuito, single-file (HTML + JS, nessuna dipendenza) per il prezzo di un preventivo: ore, costo orario interno, materiali, imprevisti, **margine sul prezzo** e IVA.

**Usalo online:** https://savaeyon-coder.github.io/calcolatore.html

Free, dependency-free single-file quote calculator (hours, internal hourly cost, materials, contingency, margin on price, VAT). Runs entirely in the browser; no data is sent anywhere.

## Formula
- costo = (ore × costo orario + materiali) × (1 + imprevisti)
- prezzo netto = costo ÷ (1 − margine)
- totale = prezzo netto × (1 + IVA)

Nota: un margine del 25% sul prezzo equivale a un ricarico del 33,3% sul costo. Strumento indicativo, non consulenza fiscale.

## Uso locale
Scarica `index.html` e aprilo nel browser.

## Altro
Guide gratuite e il modello Excel DP-003 (preventivi + tracker commesse): https://savaeyon-coder.github.io/

Licenza MIT.
