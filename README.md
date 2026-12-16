---
license: cc-by-4.0
language:
- fr
- en
pretty_name: Affordable watches - official specs, French list prices and real prices
tags:
- watches
- horology
- prices
- consumer
- france
- europe
size_categories:
- n<1K
configs:
- config_name: default
  data_files: watch-specs.csv
  default: true
- config_name: barometer
  data_files: watch-price-barometer-france.csv
- config_name: caracteristiques_fr
  data_files: caracteristiques-montres-fr.csv
  sep: ";"
- config_name: barometre_fr
  data_files: barometre-prix-montres-fr.csv
  sep: ";"
---

# Montres abordables : caractéristiques, prix publics et prix réels / Affordable watches

Caractéristiques relevées sur les **fiches officielles des marques** et **prix public** daté de **390 montres de 50 à
1 000 €** de 6 marques (Seiko, Casio, Citizen, Orient, LIP, Timex), export du 16 décembre 2026 ; et baromètre du
**prix public contre le meilleur prix du jour** chez les marchands suivis en France (hors Amazon). Les caractéristiques
valent dans tous les pays ; le prix public est celui de la marque en France. Le site compare aussi les prix en Espagne
et en Italie.

Specifications taken from the **brands' official product pages** and dated **list price** of **390 watches priced
€50 to €1,000** from 6 brands (Seiko, Casio, Citizen, Orient, LIP, Timex), export of 16 December 2026; plus a
**list price vs. best price of the day** barometer across the retailers tracked in France (Amazon excluded). Specs
apply in every country; the list price is the brand's French price. The site also compares prices in Spain and Italy.

- Source et mise à jour / Source and updates : [mywatchprices.com/presse/](https://mywatchprices.com/presse/)
- Méthode / Methodology : [mywatchprices.com/notre-methode/](https://mywatchprices.com/notre-methode/)
- Citation : MyWatchPrices (2026). Montres abordables : caractéristiques, prix publics et prix réels.
  https://mywatchprices.com/presse/ [ajouter le DOI Zenodo une fois publié]

## Fichiers / Files

| Fichier | Contenu | Format |
|---|---|---|
| `watch-specs.csv` | une ligne par montre (référence fabricant) / one row per reference | virgule, point décimal, en-têtes anglais |
| `caracteristiques-montres-fr.csv` | même fichier, identique au site / same file as on the site | point-virgule, virgule décimale |
| `watch-price-barometer-france.csv` | prix public contre meilleur prix du jour / list vs. best price | virgule, point décimal |
| `barometre-prix-montres-fr.csv` | même fichier, identique au site | point-virgule, virgule décimale |

## Quelques chiffres / Key figures (16/12/2026)

- Prix public médian / median list price : **379 €** pour une automatique (105 montres), **219 €** pour une quartz (102),
  **299 €** pour une solaire (31).
- Verre saphir / sapphire crystal : **33 %** des montres sous 300 €, **59 %** de 300 à 600 €, **89 %** au-delà.
- Diamètre médian du boîtier / median case diameter : **40 mm**.
- Baromètre : pour l'instant un seul marchand (Tempus) ; les chiffres décrivent sa politique de prix plus que le marché.
  For now a single retailer: figures describe its pricing rather than the market.

Ces médianes décrivent la sélection suivie (références parmi les plus vendues des marques), pas tout le marché.
Medians describe the tracked selection (best-selling references), not the whole market.

## Colonnes / Columns (`watch-specs.csv`)

| Column | Description |
|---|---|
| `brand`, `model`, `collection`, `reference`, `ean` | Marque, nom, collection, référence fabricant, code EAN / brand, name, collection, manufacturer reference, EAN barcode |
| `gender` | `men`, `women`, `unisex` (rayon annoncé par la marque / as listed by the brand) |
| `style` | `diver`, `dress`, `field`, `pilot`, `chronograph`, `sport`, `digital`, `casual` |
| `movement` | `automatic`, `manual`, `quartz`, `solar`, `mecaquartz` |
| `caliber`, `power_reserve_h` | Calibre et réserve de marche (heures) / caliber and power reserve (hours) |
| `case_diameter_mm`, `case_thickness_mm`, `lug_to_lug_mm`, `lug_width_mm` | Dimensions (mm) |
| `case_material` | `steel`, `titanium`, `resin`, `gold_plated` |
| `crystal` | `sapphire`, `mineral`, `hardlex` (verre minéral traité Seiko), `acrylic` |
| `water_resistance_m` | Étanchéité annoncée (mètres) / rated water resistance (metres) |
| `strap_material` | `steel`, `leather`, `rubber`, `resin`, `fabric`, `nato`, `mesh`, `titanium` |
| `dial_color` | Couleur du cadran, en français, telle que la marque la nomme / dial colour, in French, as named by the brand |
| `public_price_eur`, `public_price_checked_on` | Prix public TTC sur le site de la marque en France, et date du relevé / French list price incl. VAT and date checked |
| `specs_checked_on` | Date de vérification de la fiche / date the specs were checked |
| `page_url`, `source_url` | Fiche MyWatchPrices et fiche officielle de la marque / MyWatchPrices page and official brand page |

Baromètre (`watch-price-barometer-france.csv`) : `public_price_eur`, `best_price_eur` (meilleur prix du jour TTC hors
livraison, hors Amazon), `merchant`, `gap_pct` (écart au prix public en %, négatif = moins cher), `price_date`.

Une case vide signifie « inconnu » (la marque ne publie pas la valeur) : aucune valeur n'est devinée.
An empty cell means unknown (not published by the brand): no value is guessed.

## Limites / Limitations

Prix et caractéristiques peuvent changer ; vérifier la fiche de la marque avant achat. Les prix Amazon, affichés sur le
site, sont exclus (licence du Programme Partenaires). / Prices and specs may change; Amazon prices are excluded.

## Licence / License

[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Réutilisation libre en
citant la source : « MyWatchPrices, https://mywatchprices.com/presse/ ». / Free to reuse with attribution.
