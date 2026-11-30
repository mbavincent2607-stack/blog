# Blog de Martin Vincent

Carnet de bord d'un étudiant en BTS SIO : journal de stage daté, compétences
en trois colonnes (acquis / en cours / à pratiquer), fiches projets avec ce qui
a coincé, carnet de veille.

En ligne : https://mbavincent2607-stack.github.io/blog/

## Comment c'est fait

Aucun framework, aucun générateur, aucun build : quelques fichiers HTML, une
feuille de style, et c'est tout. Ce qui est poussé sur GitHub est exactement ce
qui s'affiche.

| Fichier | Rôle |
| --- | --- |
| `index.html` | carnet : journal daté, « en ce moment », contact |
| `competences.html` | trois colonnes : acquis, en cours, à pratiquer |
| `projets.html` | quatre fiches projets |
| `veille.html` | carnet de lecture |
| `style.css` | toute la mise en forme |
| `CV Martin VINCENT.pdf` | le CV téléchargeable |

## Modifier le site

Tout se fait dans le navigateur, sur GitHub :

1. ouvrir le fichier à corriger ;
2. cliquer sur le crayon (« Edit this file ») ;
3. écrire, puis « Commit changes ».

GitHub Pages republie le site dans la minute qui suit. Rien à installer.

## Ajouter une entrée

- **Journal** : dans `index.html`, copier un bloc `<article class="entry">` et
  changer la période, le lieu, le titre et le texte.
- **Veille** : dans `veille.html`, copier un bloc `<article class="fiche">` et
  changer le statut, le titre, le résumé, la ligne « Ce que j'en retiens » et le lien.

Les mises en page s'ajustent d'elles-mêmes : rien à calculer.
