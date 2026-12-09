# AGENTS.md — Le grand livre des jeux de cartes

Livre personnel en français, sous forme d'EPUB : 183 fiches de jeux de cartes (règles, histoire,
stratégie, variantes, aide-mémoire, notes), lu sur une liseuse Kobo Aura (écran 6 pouces, noir et
blanc). Les sources sont en Markdown, et `build.py` les assemble avec pandoc.

## Non négociable

- **Règles justes** : ne jamais inventer un détail de règle. Un point incertain se formule
  prudemment (« selon les tables… ») ou se vérifie sur le web (`docs/RELECTURE.md`). Le livre
  sert à jouer à la table, sans autre source.
- **Pas d'emoji, de symboles exotiques ni d'étoiles** : les polices de la liseuse ne les ont pas.
- **Pas de titre `####`, pas de HTML, pas de lien externe, pas de tableau large** : l'écran est
  étroit et la table des matières s'arrête au niveau 2.

## 1. Organisation

| Dossier | Rôle |
| --- | --- |
| `src/` | Sources Markdown, `NN-slug-k.md`, concaténées dans l'ordre. `00*` = pages liminaires, `01`–`08` = chapitres de fiches, `90` = glossaire |
| `assets/` | Couverture SVG, feuille de style, métadonnées EPUB |
| `docs/` | `GABARIT.md` (rédaction d'une fiche, barèmes des notes), `RELECTURE.md` (vérification, aide-mémoire, liens) |
| `build.py` | Assemble le livre, ajoute les ancres et les liens, génère l'index et la couverture |
| `dist/` | EPUB et édition Markdown, **commités avec les sources** : régénérer avant chaque commit |
| `build/` | Fichiers intermédiaires, ignorés |

Une seule branche, `main`.

## 2. Workflow

- **Avant d'écrire ou de modifier une fiche** : lire `docs/GABARIT.md` (ordre des rubriques,
  barèmes Fun, Challenge, Prise en main, Rapidité, Rythme, Interaction).
- **Renvois** : écrire `[[Nom du jeu]]` ou `[[Nom du jeu|texte]]`. `build.py` les transforme en
  liens et signale ceux qui sont cassés.
- **Avant « terminé »**, dans l'ordre :
  ```bash
  python3 build.py           # doit afficher « 183 fiches de jeu, … 0 liens cassés » ; code de sortie 1 sinon
  epubcheck dist/*.epub      # doit afficher « 0 fatale / 0 erreur / 0 avertissement »
  ```
  Puis regarder le passage modifié dans `dist/Le-grand-livre-des-jeux-de-cartes.md`, ou dans
  l'EPUB pour une question de mise en page. Le rendu sur la liseuse ne peut pas être vu par
  l'agent : le signaler.
- **Fin** : le nombre de fiches figure dans le README. La couverture et l'index se mettent à
  jour seuls.

## 3. Commandes

```bash
python3 build.py           # construit dist/*.epub et dist/*.md (dépendances : pandoc, rsvg-convert)
epubcheck dist/*.epub      # contrôle de l'EPUB
```

`build.py` importé depuis Python crée un `__pycache__/` à la racine : le supprimer.

## 4. Règles du projet

- **Langue** : tout en français, sans écriture inclusive. Les noms commerciaux de jeux
  modernes sont autorisés.
- **Repères lus par l'index** : `build.py` analyse les lignes `- **Champ :** …` sous chaque
  titre `##`. Les champs Joueurs (« idéal : … »), Matériel (le paquet en tête) et les six notes
  en `N/5` doivent garder le format décrit dans `GABARIT.md`, sinon le jeu disparaît des index.
  Une fiche sans Joueurs ni Challenge n'est pas comptée comme un jeu.
- **Notes** : étalonnées sur l'ensemble du livre (Fun : environ 10 % de 5, 30 % de 4). Une
  nouvelle note se compare aux fiches voisines plutôt que de se juger isolément.
- **Gros chantiers** (relecture, notes, nouvelles fiches en série) : un agent par chapitre ou
  groupe de chapitres, avec `GABARIT.md` et `RELECTURE.md` comme consignes. Un agent qui note
  écrit un fichier de résultats, puis l'harmonisation et l'insertion se font en un seul
  passage, pour garder des barèmes cohérents d'un chapitre à l'autre.

## 5. Carte de la documentation

| Fichier | Quand le lire |
| --- | --- |
| `docs/GABARIT.md` | avant d'écrire ou de modifier une fiche |
| `docs/RELECTURE.md` | avant de relire un chapitre (vérification des règles, aide-mémoire, liens) |
| `README.md` | vue d'ensemble, ce que fait `build.py` |
