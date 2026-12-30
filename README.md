# Montiva

**Donne ta vidéo, elle ressort coupée.** Montiva enlève les blancs et les répétitions, puis exporte. C'est tout ce qu'il fait.

### [⬇ Télécharger Montiva pour Windows](https://github.com/nassim-just-grizzyRL/autocut-public/raw/main/Montiva-Installer.exe)

Version 2.0 · Gratuit · Windows 64 bits

![Le cut montage : le texte barré est coupé](images/cut-montage.png)

## Deux façons de couper

**Cut classique** enlève les blancs, et si tu veux les bruits de clavier, les chocs et la toux. C'est prêt en quelques secondes. Tu règles la durée des blancs, la marge autour de la voix et le volume.

**Cut montage** : une IA lit tout ce que tu dis et coupe comme un monteur :

- les blancs, avec une pause plus courte au milieu d'une phrase qu'à la fin
- les « euh » et les bégaiements
- les phrases ratées que tu recommences
- les « attends, je la refais »
- les idées que tu répètes **avec d'autres mots** : « la chaîne est complètement rouillée », puis « il y a de la rouille partout »

Quand l'IA n'est pas sûre, elle ne coupe pas : elle te montre le passage, à toi de décider.

## Tu gardes la main

- Le texte barré est coupé. Un clic dessus, et il revient.
- Sélectionne des mots pour les couper toi-même.
- Clique une zone rouge sur la ligne de temps pour la garder.
- Ta vidéo d'origine n'est jamais modifiée.

![Le cut classique](images/cut-classique.png)

## Choisir ton IA

Elle ne sert qu'au cut montage. Tu la choisis à l'installation et tu peux en changer quand tu veux.

| | Prix | Internet | Pour qui |
|---|---|---|---|
| **Sur ton PC** | Gratuit | Seulement pour la télécharger | Ceux qui veulent tout garder chez eux |
| **Avec ta clé API** (Claude, ChatGPT, Gemini, Mistral, OpenRouter…) | Payé par ton compte API | Oui | Les petits PC, ou ceux qui ont déjà une clé |
| **Sans IA** | Gratuit | Non | Le cut montage trouve alors seulement les répétitions mot pour mot |

Pour l'IA sur ton PC, Montiva regarde ta machine et te conseille un modèle, de 1,8 à 9 Go. Sans carte graphique, elle est plus lente : compte plusieurs minutes pour une longue vidéo.

L'IA lit ce qui est dit, elle ne regarde pas les images. Elle peut se tromper : vérifie avant d'exporter.

## Installer

1. [Télécharge l'installeur](https://github.com/nassim-just-grizzyRL/autocut-public/raw/main/Montiva-Installer.exe) et ouvre-le.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l'installeur n'est pas signé. Clique « Informations complémentaires », puis « Exécuter quand même ».
3. Choisis ton IA, et c'est prêt.

**Il faut** Windows 10 ou 11 en 64 bits et environ 250 Mo libres, plus la place de tes vidéos. Le premier cut montage télécharge 490 Mo pour reconnaître la voix, puis marche sans internet. L'export utilise ta carte graphique NVIDIA si tu en as une.

**Tu avais une version d'avant ?** Celle-ci la remplace et ne fait plus que couper : les anciens projets de montage ne s'ouvrent plus. Ils restent sur ton PC tant que tu ne cliques pas « Les effacer ».

## Vie privée

Tes vidéos restent sur ton PC, sans compte à créer. Avec une clé API, l'IA choisie reçoit seulement le texte de ce qui est dit. Ta clé est chiffrée sur ton PC.

## Un problème ?

Décris ce qui s'est passé dans l'onglet [Issues](https://github.com/nassim-just-grizzyRL/autocut-public/issues).

Logiciels libres utilisés : voir [LICENCES.txt](LICENCES.txt).
