# Mission Arc de Triomphe

Escape game PWA (hors ligne) pour une classe de 3ème CDSG, à jouer **sur place** à l'Arc de Triomphe.

- 6 missions (origines, sculptures, Soldat inconnu, République et citoyenneté, Paris, **intérieur de l'Arc**) + Livre d'or final
- 5 espaces délimités (A place/tunnel, B parvis/piliers, C sous la voûte, D intérieur, E terrasse bonus) avec plan
- Pas de géolocalisation. Chaque défi d'observation a un « Où chercher » et un document de secours (−4 pts) ; réglage « espace fermé » = documents sans pénalité
- Fiche imprimable / PDF (espace enseignant) : documents seuls (élèves) ou documents + réponses (enseignant)
- Page d'exposition numérique générée par chaque équipe (PNG) + fichier équipe (.json) pour l'enseignant
- Espace enseignant : corrigé complet, import des fichiers équipes, réglages (code par défaut : **7413**, à changer)

## Déploiement sur la Forge
Déposer les fichiers à la racine du dépôt (index.html, sw.js, manifest.webmanifest, icons/, .gitlab-ci.yml).
La CI copie ces fichiers dans `public/` et publie via GitLab Pages.

Ouvrir l'application **une fois en ligne** sur chaque appareil pour qu'elle se charge hors ligne.

Application créée par Benoît Darlon avec l'aide de l'IA - benoit.darlon@ac-bordeaux.fr
