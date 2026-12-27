# Mezokosmų eksperimentų duomenų bazė

Eglė Špogytė, Klaipėdos universitetas, 2026

## Tema
Mezokosmų eksperimentų duomenų ir rezultatų valdymo duomenų bazės projektavimas ir prototipas.

## Problema
Kopgalio laboratorijos mezokosmų sistema išsaugo tik temperatūrų matavimus. Informacija apie pačius eksperimentus (kada prasidėjo ir baigėsi, kurios talpos kontrolinės, kokie mėginiai paimti, kokios išvados) niekur nesaugoma.

## Tyrimo klausimas
Kaip sukurti duomenų bazę, kurioje kartu būtų saugomi sistemos matavimai ir visi eksperimento parametrai, kad prireikus eksperimentą būtų galima peržiūrėti, pakartoti ar palyginti su kitais?

## Duomenų šaltiniai
1. Trend Viewer eksportas – tikri temperatūrų matavimai, 6 talpa, 2016-04-20–26 (laboratorijos vidiniai duomenys, neviešinami).
2. Sintetiniai duomenys – sugeneruoti pagal tikro eksporto struktūrą: `data/sintetiniai_matavimai.csv`

## Projekto struktūra
- `data/` – duomenys
- `notebooks/` – Jupyter failai
- `scripts/` – Python kodas
- `figures/` – grafikai ir diagramos
- `reports/` – ataskaitos
