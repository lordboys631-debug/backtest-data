# backtest-data

Ce dépôt public contient les données de marché historiques (fichiers OHLC
`.bin.gz`) et le calendrier économique officiel Phase 1.

## Calendrier économique officiel - Phase 1 USD + énergie

Fichier : `economic_calendar.csv.gz`

- Format : gzip, TSV UTF-8, 9 colonnes :
  `timestamp`, `currency`, `label`, `series`, `actual`, `previous`, `impact`,
  `approx`, `forecast`.
- `timestamp` : horodatage UTC en millisecondes.
- `currency` : `USD` uniquement en Phase 1.
- `forecast` : toujours vide ; le fichier ne contient aucune prévision.
- `approx` : `1` lorsque l'heure exacte n'est pas documentée par la source
  officielle (fallback documenté), `0` sinon.
- Période : du `2003-01-01` au `2026-12-31` (heure locale de Washington
  convertie en UTC).
- Volume : **5 124 événements** (5 125 lignes avec l'en-tête).
- Taille du gzip : 45 893 octets.
- SHA-256 du gzip :
  `a1ff6801c81fb55ec128f08fd184993ba62ecfe6722e6bb5bfc458a7e2bb703f`
- SHA-256 du TSV décompressé :
  `d7ecb29fb7e6090966bbf42dfd1509b945be8cc020087ea9588a14a1a02ec406`

Le fichier est généré par un outil privé non publié dans ce dépôt, à partir
des sources officielles et de leurs archives. L'ancien calendrier provenant
d'un flux tiers a été retiré de l'historique Git ; aucune de ses valeurs ni
aucune de ses prévisions n'est reprise.

### Séries

| Série | Libellé | Impact | Événements |
|---|---|---|---:|
| `PAYEMS` | Emploi non-agricole | HIGH | 287 |
| `UNRATE` | Taux de chômage | HIGH | 287 |
| `CPIAUCNS` | CPI | HIGH | 287 |
| `CPILFENS` | CPI Core | HIGH | 287 |
| `PPIFIS` | PPI | MEDIUM | 203 |
| `JTSJOL` | JOLTS | MEDIUM | 196 |
| `PCEPI` | PCE | HIGH | 286 |
| `PCEPILFE` | PCE Core | HIGH | 286 |
| `GDP` | GDP (nominal) | HIGH | 96 |
| `GDPC1` | GDP Réel | HIGH | 96 |
| `RETAIL` | Ventes au détail | HIGH | 288 |
| `DFEDTARU` | FOMC (cible des fonds fédéraux) | HIGH | 195 |
| `FOMC_MINUTES` | Minutes FOMC | MEDIUM | 191 |
| `WCESTUS1` | Crude Oil Inventories | LOW | 1 253 |
| `NW2_EPG0_SWO_R48_BCF` | Natural Gas Storage | LOW | 886 |

Total : **5 124** événements, tous en `USD`. 457 lignes portent `approx=1`.
La règle d'impact est une règle maison documentée, pas une donnée de marché.

### Sources officielles

- **BLS** (Bureau of Labor Statistics) : `PAYEMS`, `UNRATE`, `CPIAUCNS`,
  `CPILFENS`, `PPIFIS`, `JTSJOL`, communiqués officiels (dont les communiqués
  Employment Situation de novembre et décembre 2025 après arrêt administratif).
- **Bureau of Economic Analysis (BEA)** : `PCEPI`, `PCEPILFE`, `GDP`, `GDPC1`
  et leurs archives de communiqués/tableaux.
- **Federal Reserve Board** : décisions et minutes du FOMC (`DFEDTARU`,
  `FOMC_MINUTES`).
- **U.S. Census Bureau (MARTS)** : ventes au détail (`RETAIL`), tableaux
  ADV et PDF/archives officiels.
- **U.S. Energy Information Administration (EIA)** : stocks hebdomadaires de
  pétrole brut (`WCESTUS1`, WPSR) et de gaz naturel
  (`NW2_EPG0_SWO_R48_BCF`, WNGSR), y compris les calendriers et exceptions
  officielles de publication.
- **Federal Reserve Bank of Philadelphia** : estimations `First`, `Second`,
  `Third` utilisées pour les emplois non agricoles et le PIB.
- **FRED / ALFRED (Federal Reserve Bank of St. Louis)** : dates de publication
  historiques (options de vintages ALFRED) ; attribution : *Courtesy of the
  Federal Reserve Bank of St. Louis (FRED/ALFRED)*.
- Les phases suivantes prévoient l'ajout de devises et de données
  internationales ; l'attribution Eurostat et ONS est déjà affichée dans
  l'application.

### Méthode et règles principales

- Les dates de publication, heures officielles et faits publiés proviennent
  des sources ci-dessus. Aucune prévision n'est collectée ni calculée.
- **NFP / chômage** : `actual = First(t)` et `previous = Second(t-1)` pour
  l'emploi non agricole (série historique de la Fed de Philadelphie), avec les
  valeurs officielles des communiqués pour les publications décalées de 2025.
  Les dates ALFRED sont dédoublonnées par mois de référence (date la plus
  ancienne) ; octobre 2025 n'a pas de publication Employment Situation.
- **CPI / CPI Core** : variation annuelle (`y/y`) calculée à partir des
  niveaux officiels BLS courants. Pour octobre 2026, le BLS a indiqué
  officiellement ne pas pouvoir publier de variation sur 12 mois faute de
  données collectées en octobre 2025 ; `actual` reste donc vide et `previous`
  correspond au dernier `y/y` officiel disponible (septembre 2026).
- **PPI** : variation mensuelle (`m/m`) calculée depuis les niveaux officiels
  `PPIFIS` ; premier événement le 2010-01-20 (référence 2009-12). Les vintages
  ALFRED de janvier en double sont résolus par la date de publication la plus
  tardive.
- **JOLTS** : valeurs officielles en millions, arrondies à deux décimales ;
  dates ALFRED depuis le 2010-08-11 (référence 2010-06). Les retards de 2013
  sont mappés vers leurs mois de référence.
- **PCE / PCE Core** : estimations `actual` / `previous` telles que publiées
  par le BEA dans les communiqués et tableaux officiels (y compris les pages
  combinées et les narratifs récents) ; une seule ligne par série et par date.
- **PIB** : une estimation avancée/initiale par trimestre, avec `actual =
  First(q)` et `previous = Third(q-1)` (ou dernière estimation officielle
  antérieure) depuis les séries de la Fed de Philadelphie et les communiqués
  BEA. Les pages « Updated Estimate » ne créent pas d'événement séparé mais
  peuvent fournir le précédent officiel.
- **Ventes au détail** : `actual = C` (variation avancée `m/m`) et
  `previous = E` (variation préliminaire précédente révisée) de la ligne
  « Retail & food services, total » du Tableau 2 officiel ; les PDF scannés
  anciens sont remplacés par des valeurs vérifiées manuellement.
- **FOMC** : seules les décisions contenant une cible de taux sont émises pour
  `DFEDTARU` ; les déclarations non monétaires sont exclues. Les minutes
  `FOMC_MINUTES` sont datées de leur date de publication. Les heures non
  documentées utilisent un fallback 14:00 heure de l'Est avec `approx=1`.
- **Énergie EIA** : valeurs recalculées uniquement depuis les fichiers
  officiels `psw00.xlsx` (variation hebdomadaire des stocks de brut en
  millions de barils) et `ngshistory.xls` (variation hebdomadaire totale
  Lower 48 en Bcf). Les dates/heures normales sont normalisées (mercredi
  10:30 ET pour le brut, jeudi 10:30 ET pour le gaz) et les exceptions
  officielles publiées sont conservées. Les valeurs sont les séries courantes
  officielles, sujettes aux révisions historiques de l'EIA.

### Limites connues

- Les valeurs BLS/CPI/PPI/JOLTS sont les séries officielles courantes et non
  des vintages historiques : les premières estimations 2003-2012 ne sont pas
  garanties et les révisions historiques peuvent différer des valeurs publiées
  à l'époque. Les dates proviennent des caches officiels ALFRED/BLS collectés
  sans clé API FRED.
- CPI/Core octobre 2026 : `actual` vide, conformément à l'annonce officielle
  du BLS expliquée ci-dessus.
- PPI : les niveaux `PPIFIS` ne commencent qu'en 2009-11 ; le premier `m/m`
  calculable est 2009-12 et le premier événement est 2010-01-20.
- JOLTS : pas d'événement avant 2010-08-11 faute de dates ALFRED antérieures
  exploitables ; septembre 2025 n'a pas de publication autonome.
- Gaz naturel : les données officielles `ngshistory` commencent avec la
  semaine finissant le 2010-01-08 ; aucun événement gaz n'est émis avant
  2010.
- Stock brut 2003-2006 : aucune archive de calendrier détaillée n'était
  disponible ; les dates sont générées par la règle du mercredi 10:30 ET avec
  `approx=1`. Deux semaines manquantes du catalogue historique ont été
  complétées par la règle (avec `approx=1`).
- EIA : les valeurs officielles courantes peuvent différer des valeurs
  initialement publiées à cause des révisions ; les heures des jours décalés
  sont conservées quand elles sont documentées.
- Certains événements sans heure explicite dans la page officielle portent
  `approx=1` (fallback 8:30 ET pour PCE, 14:00 ET pour FOMC/minutes).

## Données de marché

Les fichiers OHLC historiques (`.bin.gz`) déjà présents dans ce dépôt sont
conservés tels quels. Ils ne font pas partie du calendrier Phase 1 et ne sont
pas modifiés par celui-ci.

## Licences et attribution

Voir `LICENSES.md`. En résumé : les données du calendrier proviennent de
sources officielles américaines et sont fournies avec attribution ; les
attributions FRED/ALFRED, Eurostat et ONS sont requises et visibles dans
l'application.
