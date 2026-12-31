# Mon T4

Page web qui indique quand partir pour attraper un tramway T4 réellement suivi en direct.

- Prochains départs avec leur fiabilité : confirmé, en retard, théorique, douteux, supprimé, avec un logo par état.
- Seuls les trams qui desservent l'arrêt d'arrivée sont affichés.
- Actualisation chaque minute et à chaque ouverture, infos modifiées repérées en bleu, heure limite d'arrivée.
- Pages « Arrêt Bondy » et « Arrêt CsB » : tous les départs (T4, RER E, 623, 603) dans l'ordre chronologique, avec l'heure d'arrivée finale (Mairie ou CAT au choix, ou domicile) et le détail des étapes.
- Alerte quand une correspondance confirmée demande moins de 5 min d'attente.
- Jauge du créneau de départ, et correspondances RER E et bus 346 à Bondy sur les trajets retour.
- Depuis le CAT, comparaison entre la marche et le bus 623 pour rejoindre le T4 à la Mairie.
- Meilleur trajet recalculé à chaque actualisation, avec signalement des changements.
- Choix du T4 visé avant de partir : boutons du T4 précédent ou suivant, ou depuis la liste.
- « Je pars » (à pied ou en 623 depuis le CAT) : suivi par étapes validées, avec le choix du mode à chaque correspondance (à pied, RER E, 346, 623) et les départs en direct.
- Autre chemin pendant le suivi : RER E par Gagny (puis 623) ou Le Raincy (puis 603), à l'aller comme au retour, avec l'heure d'arrivée de chaque option.
- Page « Autre station » : tous les T4 d'une des 20 stations, par direction ou vers un arrêt choisi, avec recherche de la station la plus proche (position utilisée dans le téléphone seulement).
- À l'aller, heures d'arrivée prévues à la Mairie et au CAT.
- Bilan à l'arrivée : durée totale, anneau coloré par mode de transport, écart avec l'heure prévue et effet des mesures sur les prochaines prévisions.
- « Mes voyages » : historique et temps réels (médiane des 10 dernières mesures, ajustement progressif dès la première). Tout reste dans le navigateur.
- Fiabilité du T4 par heure et par jour, d'après les relevés gardés dans le navigateur (aucun historique public n'existe).
- Mode « Il pleut » (4 h) : privilégie les trajets avec moins de marche.
- Vers le CAT, comparaison entre la marche et le bus 623 depuis la Mairie.
- Infos trafic, itinéraires de secours sans le T4 (automatiques au-delà de 30 min d'attente), préparation d'un trajet futur.

## Utilisation

Ouvrir la page, puis coller une clé [PRIM](https://prim.iledefrance-mobilites.fr) (gratuite) dans Réglages.
La clé reste dans le navigateur : ne jamais l'écrire dans ce dépôt.

Tout le code est dans `index.html`, sans étape de compilation. Données : Île-de-France Mobilités.
