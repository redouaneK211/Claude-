# SaaS finance de marché + M&A — architecture de réutilisation

Analyse faite sur les dépôts clonés et mesurés le 2026-11-23 (pas d'estimation : `wc -l` sur le code réel).

## Le constat principal

**Le classement par étoiles est le mauvais classement pour ce projet.**

Le dépôt le plus utile de la liste est `capital-studio` (22 ★), pas TradingAgents (123 557 ★).
C'est le seul qui contient un moteur de corporate finance complet — DCF, LBO, comps, synergies — et le
seul qui exporte en Excel avec les formules vivantes. En entretien M&A, un banquier ouvre le classeur et
regarde les formules : c'est exactement la pièce qui parle à ton jury.

## Le volume réel à lire

C'est le chiffre qui répond à « 3 mois minimum de code ». Tu ne l'écris pas, et le coeur
à comprendre pour pouvoir défendre le projet fait **~9 100 lignes** :

| Brique | Dépôt | Fichiers | Lignes |
|---|---|---|---|
| Comité d'investissement IA | TradingAgents | `graph/` + `researchers/` + `managers/` | **1 262** |
| Valorisation DCF | capital-studio | `dcf_calculator.py` | **3 354** |
| LBO (coeur, hors Excel) | capital-studio | `lbo_calculator`, `lbo_capital_structure`, `lbo_scenarios`, `lbo_attribution`, `lbo_sensitivity`, `lbo_return_context`, `lbo_defaults` | **2 781** |
| WACC / valeur intrinsèque | FinanceToolkit | `wacc_model`, `intrinsic_model`, `enterprise_model`, `damodaran_model` | **1 717** |

À côté, traité en boîte noire via l'API, sans lecture ligne à ligne :
`trading_comps.py` (1 273), les exporteurs Excel (2 776), les seed decks M&A (5 278),
l'intégralité d'edgartools et d'OpenBB.

## Détail par couche

### 1. Données — edgartools + OpenBB
- `edgartools` (2 871 ★, MIT) : dépôts SEC, 10-K, 8-K, XBRL, 13F. **Attention : le clone pèse 3,7 Go.**
  À installer en dépendance pip, surtout pas à vendorer dans ton repo.
- `OpenBB` (75 659 ★) : marché. **Licence Apache-2.0** — vérifié dans le fichier `LICENSE`.
  GitHub l'affiche « non classifiée » à cause d'une ligne de copyright placée avant le texte Apache ;
  c'est un faux positif du classifieur. Aucun blocage pour un SaaS commercial.
  Le dépôt vit maintenant sous `openbq-org/OpenBB`, plus sous `OpenBB-finance`.
- Bonus : TradingAgents embarque déjà `dataflows/vendors/sec_edgar.py` (270 lignes).
  Le pont marché ↔ SEC est déjà amorcé dans le code que tu reprends.

### 2. Valorisation — capital-studio + FinanceToolkit
Prendre capital-studio comme base (il fait le LBO, ce que FinanceToolkit ne fait pas) et
compléter avec FinanceToolkit pour le WACC et Damodaran, plus académiques et donc plus faciles
à justifier en entretien.

Fichiers à connaître par coeur, ce sont ceux sur lesquels on t'interrogera :
- `modeling/dcf_calculator.py` — 3 354 lignes
- `modeling/lbo_calculator.py` — 550 lignes
- `modeling/lbo_capital_structure.py` — 570 lignes (dette senior / mezzanine / sponsor equity)
- `financetoolkit/models/valuation/wacc_model.py` — 276 lignes

### 3. Comité d'investissement IA — TradingAgents
La brique la plus survendue en étoiles et la plus petite en code. Tout le paquet fait
**13 587 lignes**, et l'orchestration que tu réorientes vers le M&A en fait **1 262** :

- `graph/trading_graph.py` — 476 lignes (le graphe)
- `graph/setup.py` — 187 lignes (câblage des agents)
- `graph/conditional_logic.py` — 33 lignes (qui parle après qui)
- `agents/researchers/bull_researcher.py` — 65 lignes
- `agents/researchers/bear_researcher.py` — 67 lignes
- `agents/managers/research_manager.py` — 74 lignes

Le débat haussier / baissier que tu veux transformer en débat acquéreur / cible tient en
132 lignes à elles deux. C'est lisible en une soirée.

### 4. M&A — capital-studio/modeling/ma + due-diligence-agents
- `ma/cost_synergy.py`, `ma/viability.py` (333 l.), `ma/ad_engine.py` (354 l., relution/dilution)
- `due-diligence-agents` (139 ★, Apache-2.0) : agents de due diligence, red flags sourcés.
  79 255 lignes, mais une grosse part est une app desktop Tauri dont tu n'as pas besoin.
  N'en prendre que `src/dd_agents/`.

## Licences — vérifié, pas supposé

| Dépôt | Licence | SaaS hébergé |
|---|---|---|
| TradingAgents, due-diligence-agents | Apache-2.0 | OK, garder la mention des auteurs |
| OpenBB | Apache-2.0 | OK |
| Qlib, FinanceToolkit, edgartools, capital-studio | MIT | OK |
| NautilusTrader | LGPL-3.0 | OK en dépendance |
| Freqtrade | GPL-3.0 | **OK en SaaS hébergé** |

Précision qui change l'architecture : GPL et LGPL se déclenchent à la **distribution** du logiciel.
Un SaaS que tu héberges, où l'utilisateur tape sur ton API, n'est pas une distribution — donc pas
d'obligation de publier ton code. Ce qui mordrait serait de l'AGPL : il n'y en a aucune ici.
Rien dans cette stack ne t'oblige à ouvrir ton code.

## Hors périmètre pour l'instant

`Qlib` (50 515 ★) et `NautilusTrader` (31 755 ★) sont des moteurs de backtest. Utiles le jour où tu
feras vraiment du backtest de merger arbitrage, inutiles avant. `Freqtrade` est un bot crypto :
hors sujet pour du M&A.

## Ce que tu codes toi

C'est la partie qui t'appartient et celle qu'on jugera :
- le modèle de données unique entreprise / deal / titre coté ;
- la réorientation du graphe d'agents du trading vers le deal ;
- la cohérence DCF ↔ LBO ↔ mémo d'IC ;
- l'API et le front.
