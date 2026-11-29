# Sceau

[![Tests](https://github.com/AlexisRodenas/spell-sceau/actions/workflows/tests.yml/badge.svg)](https://github.com/AlexisRodenas/spell-sceau/actions/workflows/tests.yml)

**A graphic language that compiles tabletop RPG spells into readable seals · Un langage graphique qui compile les sorts de JDR en sceaux lisibles**

**[▶ Open the Sceau in your browser / Ouvrir le Sceau dans le navigateur](https://alexisrodenas.github.io/spell-sceau/)**

![Sceau](docs/sceau.png)

🇬🇧 [English](#english) · 🇫🇷 [Français](#français)

---

## English

The Sceau ("seal") turns the text of a spell into a figure: a generic encoder reads the rules, compiles them into a program of nested blocks, and a layout engine draws that program as an SVG seal. The seal can then be read back without the original text, and matched against every known spell. Everything runs in the browser, in vanilla JavaScript: open **`index.html`** (double-click), nothing to install. The interface is in French.

- **Left**: the spell list (search, filters by level and school) and "My spells".
- **Middle**: the seal of the chosen spell, a blank seal, or a seal being edited ("✎ Éditer", or click a part of the figure). A spell that leaves a choice has one seal per choice ("Versions" buttons).
- **Right**: what the seal says (read from the figure only), identification (which known spells have this seal, or the closest one), and the spell card to compare.

Custom spells can be pasted as text, edited block by block, saved in the browser and exported or imported as JSON. Seals export as SVG or PNG.

The full reading guide is in the app ("Guide & lexique") and in [LANGAGE.md](LANGAGE.md) (French).

### How it works

```
spell card (header + text)
      │  js/encoder.js     generic rules, no exception for any spell
      │  js/versions.js    one version per choice
      │  js/program.js     compiled into nested blocks (range, condition, timing…)
      ▼
spell program  ◄── built / changed by the block editor (js/editor.js)
      │                    │
      │ js/layout.js        │ js/describe.js
      ▼                    ▼
  SVG seal              reading in French
  (js/render.js)        js/match.js → identification
```

| Path | Role |
| --- | --- |
| `js/lexicon.js` | Vocabulary: each concept, its name and its glyph |
| `js/glyphs.js` | Glyph drawing, Cistercian digits, dice, themes |
| `js/model.js` | Field vocabulary and the encoder's intermediate model |
| `js/encoder.js`, `js/versions.js` | Spell text → tree, one version per choice (options, damage types, forms) |
| `js/program.js` | The program of a spell (blocks), compilation, signature, comparison |
| `js/layout.js`, `js/render.js` | Program → positions in disjoint disks, automatic scaling → SVG |
| `js/describe.js`, `js/match.js` | Tree → reading in French; likeness between two seals |
| `js/entities.js`, `data/statblocks.js` | Summoned creatures: stat block, challenge rating, plane of origin |
| `js/editor.js`, `js/guide.js`, `js/app.js` | Interface |
| `tools/` | Data build, audits and tests (Node.js and Python) |

### Data

`data/spells.js` holds the 316 spells of the **SRD 5.1** and **16 original test spells**, one per mechanic (`data/test_spells.json`). On the author's machine, a fuller list built from the books stays in `private/` and `data/*.full.js`, which are never published; the page loads them when they exist.

### Tools (optional)

```
python tools/build_data.py         # rebuild data/spells.js (SRD + test spells); with private/, data/spells.full.js too
python tools/vectorize_skins.py    # assets/skin-type/*.png → data/skins.js
node tools/test_spells.js [--read] # test spells: understood, no overlap, unique seal, stat block found
node tools/audit.js [--verbose]    # overlaps, duplicate seals, readability, on every spell
node tools/peek.js "Fireball"      # print the encoded tree (all versions)
node tools/sheet.js out.html "Fireball"   # sheet of seals
node tools/gallery.js out.html     # sheet of every glyph
```

`SCEAU_PUBLIC=1` runs the Node tools on the published data only. `tools/selftest.html` drives the app like a user: serve the folder (`python -m http.server`) and open `/tools/selftest.html`.

**Status (published data)**: 332 spells, 370 seals, 0 overlapping glyph (Cistercian and Arabic digits), 0 seal shared by two different spells, 16/16 test spells, 21/21 interaction tests.

---

## Français

Le Sceau transforme le texte d'un sort en figure : un encodeur générique lit les règles, les compile en un programme de blocs emboîtés, et un moteur de mise en page dessine ce programme en sceau SVG. Le sceau peut ensuite être relu sans le texte d'origine, et comparé à tous les sorts connus. Tout tourne dans le navigateur, en JavaScript natif : ouvrir **`index.html`** (double-clic), rien à installer.

- **Gauche** : la liste des sorts (recherche, filtres par niveau et par école) et « Mes sorts ».
- **Milieu** : le sceau du sort choisi, un sceau vierge, ou un sceau en cours d'édition (« ✎ Éditer », ou clic sur une partie de la figure). Un sort qui laisse un choix a un sceau par choix (boutons « Versions »).
- **Droite** : ce que dit le sceau (lu uniquement à partir de la figure), l'identification (quels sorts connus ont ce sceau, ou le plus proche), et la fiche du sort pour comparer.

Les sorts perso peuvent être collés en texte, modifiés bloc par bloc, enregistrés dans le navigateur, exportés ou importés en JSON. Les sceaux s'exportent en SVG ou PNG.

Le guide de lecture complet est dans l'app (bouton « Guide & lexique ») et dans [LANGAGE.md](LANGAGE.md).

### Fonctionnement

```
fiche du sort (en-tête + texte)
      │  js/encoder.js     règles génériques, aucune exception par sort
      │  js/versions.js    une version par choix
      │  js/program.js     compilation en blocs emboîtés (portée, condition, moment…)
      ▼
programme du sort  ◄── construit / modifié par l'éditeur de blocs (js/editor.js)
      │                    │
      │ js/layout.js        │ js/describe.js
      ▼                    ▼
  sceau SVG             lecture en français
  (js/render.js)        js/match.js → identification
```

| Chemin | Rôle |
| --- | --- |
| `js/lexicon.js` | Le vocabulaire : chaque concept, son nom, son glyphe |
| `js/glyphs.js` | Tracé des glyphes, chiffres cisterciens, dés, thèmes |
| `js/model.js` | Vocabulaire des champs et modèle intermédiaire de l'encodeur |
| `js/encoder.js`, `js/versions.js` | Texte du sort → arbre, une version par choix (options, types de dégâts, formes) |
| `js/program.js` | Le programme d'un sort (blocs), compilation, signature, comparaison |
| `js/layout.js`, `js/render.js` | Programme → positions dans des disques disjoints, réduction automatique → SVG |
| `js/describe.js`, `js/match.js` | Arbre → lecture en français ; ressemblance entre deux sceaux |
| `js/entities.js`, `data/statblocks.js` | Créatures invoquées : fiche, FP, plan d'origine |
| `js/editor.js`, `js/guide.js`, `js/app.js` | Interface |
| `tools/` | Construction des données, audits et tests (Node.js et Python) |

### Données

`data/spells.js` contient les 316 sorts du **SRD 5.1** et **16 sorts de test originaux**, un par mécanique (`data/test_spells.json`). Sur la machine de l'auteur, une liste plus complète tirée des livres reste dans `private/` et `data/*.full.js`, jamais publiés ; la page les charge s'ils existent.

### Outils (facultatifs)

```
python tools/build_data.py         # régénère data/spells.js (SRD + sorts de test) ; avec private/, aussi data/spells.full.js
python tools/vectorize_skins.py    # assets/skin-type/*.png → data/skins.js
node tools/test_spells.js [--read] # sorts de test : compris, sans chevauchement, sceau unique, fiche trouvée
node tools/audit.js [--verbose]    # chevauchements, sceaux en double, lisibilité, sur tous les sorts
node tools/peek.js "Fireball"      # affiche l'arbre encodé (toutes les versions)
node tools/sheet.js out.html "Fireball"   # planche de sceaux
node tools/gallery.js out.html     # planche de tous les glyphes
```

`SCEAU_PUBLIC=1` fait tourner les outils Node uniquement sur les données publiées. `tools/selftest.html` pilote l'application comme un utilisateur : servir le dossier (`python -m http.server`) et ouvrir `/tools/selftest.html`.

**État (données publiées)** : 332 sorts, 370 sceaux, 0 glyphe qui se chevauche (chiffres cisterciens et arabes), 0 sceau partagé par deux sorts différents, 16/16 sorts de test, 21/21 tests d'interaction.

---

## Background · Origine

The Sceau is a rewrite, as a compiler, of the ideas first explored in [Spell Signatures](https://github.com/AlexisRodenas/spell-signatures) (Python); [Star](https://github.com/AlexisRodenas/spell-star) reuses its compiler with another drawing style. · Le Sceau réécrit, sous forme de compilateur, les idées explorées d'abord dans [Spell Signatures](https://github.com/AlexisRodenas/spell-signatures) (Python) ; [Star](https://github.com/AlexisRodenas/spell-star) reprend son compilateur avec un autre style de dessin.

## License · Licence

Code and drawings: [MIT](LICENSE). Spells of the SRD 5.1 in `data/spells.js`: material from the System Reference Document 5.1 by Wizards of the Coast LLC, available at <https://dnd.wizards.com/resources/systems-reference-document>, under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode) · Sorts du SRD 5.1 : contenu de Wizards of the Coast LLC, sous licence CC-BY-4.0.
