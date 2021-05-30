## This translation is outdated, please navigate to the [English version](https://github.com/OpenXRay/xray-16/wiki/[EN]-How-to-install-and-play).
***
## Veuillez, s'il vous plait, lire attentivement le texte sur le système de nommage des versions:

## Système de nommage des versions
Les archives du moteur sont paquetées en utilisant un système spécial qui détermine le but et l'architecture de la version

Il y a six configurations différentes: Dx86, Dx64, Mx86, Mx64, Rx86, Rx64;

Elles sont nommées en utilisant le modèle **Y**x**ZZ**, où

* **Y** – désigne la configuration;
* **ZZ** – désigne l'architecture.

Il y a trois configurations possibles:

* _D – Débogage; Version spécial débogage prévue seulement pour les développeurs du moteur_
* M – Mixte; Version de débogage du jeu prévue pour les modders. _(Inclut des fonctionnalités avancées pour déboguer le processus du jeu)_
* **R – Release; Version du moteur prévue pour les joueurs.** _(C'est très probablement ce qu'il vous faut)_

Et deux architectures:
* x86 – version 32-bit 
* x64 – version 64-bit 

**Les archives du jeu standard sont nommées `OpenXRay.YxZZ.7z` et sont prévues pour les joueurs** _(C'est très probablement ce qu'il vous faut)_

_Les archives avec les symboles de débogage sont nommées `Symbols.YxZZ` (Nécessaire pour les développeurs seulement)_

## Releases
**Les versions stables et les versions sélectionnées sont contenues dans la page des [Releases](https://github.com/OpenXRay/xray-16/releases).**

_Vous pouvez récupérer la dernière version des modifications les plus récentes sur [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16). (Utilisez-les seulement si nécessaire)_

## Installation
**Vérifiez que vous avez bien installé Microsoft Visual C++ 2019 Redistributable** (x86 ou x64 suivant la version que vous avez sélectionné)
1. Téléchargez l'archive que vous voulez
1. Supprimez votre dossier `bin` original(faites une sauvegarde avant de le supprimer)
1. Extrayez l'archive au dossier racine du jeu
1. Démarrez le jeu en utilisant le launcher de base `Stalker-COP.exe`
   * Si vous rencontrez des problèmes avec OpenAL installez-le en utilisant `oalinst.exe`