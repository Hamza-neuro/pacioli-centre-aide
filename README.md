# Pacioli Compta — Centre d'aide

Site statique du centre d'aide de **Pacioli Compta** (dossiers clients, dépôt de pièces,
journal comptable, lettrage, export des écritures), hébergé sur GitHub Pages.

**URL publique :** https://hamza-neuro.github.io/pacioli-centre-aide/

## Contenu

11 articles illustrés par des captures réelles de l'application :
prise en main, consommation du contrat, dossiers clients, dépôt de pièces,
saisie d'écriture, journal, plan comptable, lettrage & justificatifs, export,
paramètres du dossier et du cabinet.

Page unique (`index.html`) avec navigation latérale, captures dans `img/`.

Même gabarit que le centre d'aide Pacioli Entreprise.

## Version production

Le dossier [`prod/`](prod/) contient un second centre d'aide, **Pacioli Compta Prod**,
qui ne décrit que les écrans réellement disponibles en ligne — 10 sections, sans le lettrage.

**URL publique :** https://hamza-neuro.github.io/pacioli-centre-aide/prod/

Il est autonome : son propre `index.html` et ses propres captures dans `prod/img/`,
sur le même gabarit, avec le logo Neurocompta en tête de barre latérale.

### Convertisseur vers Sage

[`prod/convertisseur-sage.html`](prod/convertisseur-sage.html) convertit l'export Excel
des écritures Pacioli en fichier d'import Sage 100 Comptabilité, encodé en ANSI (Windows-1252) :

- **Format Sage (`.pnm`)**, par défaut : écritures Sage en positions fixes (138 caractères),
  importées par *Fichier → Importer → Format Sage*, sans format paramétrable.
- **Format paramétrable (`.txt`)** : `Journal;JJMMAA;;N° pièce;Compte;;Libellé;Débit;Crédit`,
  importé par *Fichier → Importer → Format paramétrable* avec un fichier `.ema`.

Le traitement se fait entièrement dans le navigateur (lecture du `.xlsx` en JavaScript,
sans bibliothèque externe) : aucun fichier n'est envoyé ni conservé, et la politique
de sécurité de la page (`connect-src 'none'`) bloque toute requête réseau depuis le script.

## Mettre à jour

Le contenu est écrit directement dans `index.html` : un `<article>` par sujet,
avec son entrée correspondante dans la barre latérale.

Les captures se prennent sur l'application à 1440 px de large, puis sont réduites
et converties en palette indexée — une capture d'interface compte peu de teintes,
ce qui divise le poids par trois sans perte visible.
