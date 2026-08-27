# koekoek-rapporten

Statische hosting voor de maandelijkse marketingupdates die Koekoek Creative naar klanten stuurt. Gepubliceerd via GitHub Pages.

## Structuur

```
<klant-slug>/<jaar>-<maand>/index.html   het deck
<klant-slug>/<jaar>-<maand>/*.pdf        dezelfde update als PDF
```

Elke map is één rapport. Eén HTML-bestand, alles ingebed (fonts, logo's), dus geen build-stap en geen externe requests.

## Een nieuw rapport publiceren

```bash
mkdir -p <klant-slug>/2026-09
cp <deck>.html <klant-slug>/2026-09/index.html
cp <deck>.pdf  <klant-slug>/2026-09/
git add . && git commit -m "Rapport <klant> september 2026" && git push
```

Live binnen een minuut op `https://jasperk1107.github.io/koekoek-rapporten/<klant-slug>/2026-09/`.

Gegenereerd met de `/maandrapport`-skill in de PPCOS-workspace.

## Zichtbaarheid

GitHub Pages is publiek leesbaar, ook vanaf een private repo. `robots.txt` blokkeert indexering, maar wie de URL heeft kan het rapport lezen. Zet er dus niets in dat niet bij de klant mag liggen.
