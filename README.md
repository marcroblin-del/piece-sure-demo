# PIÈCE-SÛRE AI — Aperçu

Maquette interactive de l'assistant de vente de pièces automobiles **PIÈCE-SÛRE AI**.

> **NE PAS DEVINER → VÉRIFIER → DÉCIDER → TRACER**

## Ce que vous pouvez tester

- **Aperçu interactif** : [`apercu-assistant.html`](apercu-assistant.html) — saisissez un VIN, choisissez une famille de pièces, observez les 5 étapes du parcours avec leurs sources et horodatages.
- **Démonstration animée** : [`video-demo.html`](video-demo.html) — 3 minutes, avec voix off (cliquer sur « Activer la voix » au démarrage).

## Les 8 scénarios de démonstration

| Scénario | Ce qu'il montre |
|---|---|
| A — Vert complet | Les 5 étapes validées, dossier prêt |
| B — Orange | Délai fournisseur non renseigné |
| C — Bloqué | Critères discriminants manquants (TecDoc) |
| D — Bloqué | VIN invalide, aucun appel aval |
| E — Orange | Prix périmé (> 15 min) |
| F — Filet de sécurité | Bug injecté, rejeté par le validateur |
| G — Bloqué | Ambiguïté totale 7zap / vin-mcp |
| H — Bloqué | Divergence de code moteur |

## Ce que cet aperçu n'est pas

Les 4 outils (`decode_vehicle`, `catalog_lookup`, `check_stock`, `get_price_delay`) sont **simulés en JavaScript**. Aucun appel à 7zap, TecDoc ou InvenTree. Aucune clé API. Aucune donnée réelle.

L'aperçu démontre le **comportement** de l'assistant, pas sa couverture réelle. Pour tester le vrai système, il faut installer le serveur (voir documentation interne).

## Aucune donnée personnelle

Les VIN utilisés sont fictifs. Aucune donnée n'est envoyée à un serveur. Tout tourne dans le navigateur.
