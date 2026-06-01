# Consignes de l'autopilote — MonIndemnisation

Dossier : `/Users/antoninlopinto/BrainA/mon-indemnisation`
Le site aide les assurés à calculer et défendre leur indemnisation après un sinistre habitation.

## Mission (1 page/jour)
1. `git pull --rebase`.
2. Prends le 1er item non coché de `_autopilot/queue.md`.
3. Vérifie les chiffres sur source officielle (service-public, France Assureurs) avant d'écrire. Jamais de chiffre inventé ; en cas de doute, fourchette + renvoi à la source.
4. Construis la page sur le modèle de `mal-rembourse-degat-des-eaux.html` (format limpide) :
   - `<nav>` à 4 liens identique, `styles.css?v=1`, canonical + Open Graph + favicon, pied de page de confiance.
   - Encadré `.tldr` "L'essentiel" en haut, chiffres clés `.kf` si pertinent, étapes `.steps` ou listes, FAQ.
   - Quand c'est un litige (mal remboursé, contester…) : un bloc CTA vers `contre-expertise-assurance.html`.
   - Données structurées BreadcrumbList (+ FAQPage si FAQ).
   - Disclaimer "estimation indicative, votre contrat fait foi".
5. Ajoute un lien vers la page dans la grille "Vos guides" de `index.html` + dans `sitemap.xml`.
6. Coche l'item, puis `git add -A && git commit && git push`.

## Sécurité
- Que de l'ajout. Une page/jour. Ne casse jamais le calculateur de `index.html`.
- Jamais de push forcé ; si échec : `git pull --rebase` puis réessaie (max 3).

## Monétisation (plus tard, quand trafic)
Filon principal = leads "contre-expertise / expert d'assuré" (partenariat apporteur d'affaires, lead à forte valeur). Complément : affiliation assurance habitation (Assurland/Awin) + AdSense. À brancher quand le trafic arrive.
