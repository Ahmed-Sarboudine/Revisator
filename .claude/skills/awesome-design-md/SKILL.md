---
name: awesome-design-md
description: Bibliothèque de 134 systèmes de design (DESIGN.md) relevés sur des sites connus (Notion, Linear, Stripe, Apple, Anthropic…) : couleurs, typo, espacements, composants. À utiliser quand l'utilisateur demande une page ou un composant « dans le style de <site> », ou cherche une référence de design précise.
---

# awesome-design-md

Source : github.com/VoltAgent/awesome-design-md (licence MIT, fichier LICENSE). Seuls les `DESIGN.md` ont été gardés.

## Utilisation

1. Liste les styles disponibles : `ls .claude/skills/awesome-design-md/designs/` (un fichier par site, ex. `notion.md`, `linear.app.md`).
2. Lis le fichier du site demandé. L'en-tête YAML donne les jetons (couleurs, typo, rayons, espacements) ; le texte décrit les composants et le ton.
3. Applique-le **uniquement à ce que l'utilisateur a demandé**. Revisator a déjà sa propre identité (variables CSS dans `css/style.css`) : n'impose pas le style d'une marque à tout le site sans demande explicite.
4. Ne reprends ni logo, ni nom, ni illustrations de la marque : seulement les principes (palette, échelle typo, espacements).
