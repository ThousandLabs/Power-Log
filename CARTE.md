# Carte du code — Power Log

À lire en premier. Tout est dans `index.html` (styles, textes, scripts) : chercher le repère avec `grep -n`, puis ne lire que ce passage.

Site : https://thousandlabs.github.io/Power-Log/ — Dépôt : https://github.com/ThousandLabs/Power-Log

| Sujet | Repère dans `index.html` |
|---|---|
| Couleurs, thème clair / sombre | `:root` et `[data-theme="dark"]` (début des styles) ; la refonte est à la fin des styles : `REFONTE` |
| Langues (français, anglais, wolof) | `const LANGS`, `function t`, dictionnaires `const I18N` (en bas du fichier) |
| Menu latéral et rubriques | `const VIEWS` (champ `d` : description affichée dans « Plus ») |
| Barre du bas | `function buildNav` |
| Menu « Plus », bouton « + » | actions `more` et `quick` |
| Accueil | `views.home` |
| Recharges, appareils, tranches | `views.recharges`, `views.appareils`, `views.tranches` |
| Outils | `views.calcul`, `views.verif`, `views.detective`, `views.veille`, `views.achat`, `views.partage` |
| Historique, semaine, rapport | `views.stats`, `views.semaine`, `views.rapport` |
| Réglages | `views.reglages` |
| Guide d'utilisation, lexique | `const GUIDE` (trois langues : `fr`, `en`, `wo`), `views.guide`, `views.lexique` |
| Graphiques | `function barChart` |
| Licence, essai gratuit 72 h | section « LICENCE », `renderLock` |
| Tous les clics | `const actions` |
| Mode hors ligne, version du cache | `sw.js` › `CACHE` |
| Brochure | `outils/brochure/brochure.html` (captures à côté), imprimée en PDF A4 vers `Power-Log-presentation.pdf` |
| Site de secours : adresses, clés reprises, transfert | `secours.js` › `CLES`, `LIC`, `TLSEC` ; page d'arrivée `secours.html` |
| Licence en ligne (réactivation par le code, un appareil à la fois, serveur Cloudflare `licences`) | `tl-licence.js` (identique dans les 5 applis web) ; branchement : `index.html` › `tlChk`, `TLC.sync`, `TLC.revoke` |

## À chaque changement visible

1. `sw.js` : changer le numéro dans `CACHE`. Sans cela, personne ne reçoit la mise à jour.
2. Guide : ajouter ou corriger l'entrée dans `const GUIDE`, en français et en anglais (le wolof est à faire relire).
3. Tout nouveau texte passe par `t('…')`, avec sa traduction anglaise dans `I18N.en`. Une phrase absente s'affiche en français.
4. Brochure : la refaire si une grande fonction ou un prix change.

## Pièges connus
- Licence en ligne : ne jamais changer le préfixe `TL-LIC/v1|` ni les noms d'appli (`scoreup`, `grandline`, `budget`, `nexus`, `power`) dans `tl-licence.js` : les licences déjà enregistrées seraient perdues. Le serveur ne reçoit qu'une empreinte du code et l'identifiant aléatoire de l'appareil.

- Ne jamais renommer les clés de stockage : les utilisateurs perdraient leurs données et leur licence.
- Les emojis restants dans le code sont remplacés à l'affichage par des icônes au trait : ne pas en ajouter de nouveaux.
- Texte venant de l'utilisateur : toujours `esc()`.
- Les applis Thousand Labs partagent le même domaine : ne toucher qu'aux caches `power-log-v`.

## Mise en ligne

GitHub Pages, branche principale, sans compilation. Auteur des enregistrements : Thousand Labs.

Copie de secours : https://thousandlabs.pages.dev/Power-Log/ (Cloudflare), refaite toute seule quelques minutes après chaque envoi sur `main` par le programme « miroir » du compte Cloudflare.
