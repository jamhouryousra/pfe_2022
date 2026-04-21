# Rapport de Projet de Fin d'Études — Yousra Jamhour

> **Image-to-Image Translation : Satellite Images to Maps**
> Master Sciences des Données & Big Data — ENSIAS, Rabat (2022)

[![Licence](https://img.shields.io/badge/licence-CC%20BY--NC--ND%204.0-lightgrey.svg)](LICENSE)
[![Format](https://img.shields.io/badge/format-PDF-red.svg)](Rapport_PFE_JAMHOUR_Yousra.pdf)
[![Statut](https://img.shields.io/badge/statut-publi%C3%A9-brightgreen.svg)]()

Ce dépôt héberge **le rapport complet de mon Projet de Fin d'Études (PFE)** soutenu à l'ENSIAS en 2022, dans le cadre de mon Master en Sciences des Données et Big Data.

---

## Sommaire

- [Résumé](#résumé)
- [Contributions](#contributions)
- [Technologies & outils](#technologies--outils)
- [Accéder au rapport](#accéder-au-rapport)
- [Citer ce travail](#citer-ce-travail)
- [Licence](#licence)
- [Contact](#contact)

---

## Résumé

Ce projet s'inscrit dans le domaine de la **traduction d'images** par apprentissage profond.
L'objectif : générer automatiquement une **carte routière** à partir d'une **image satellitaire**, et inversement.

Deux architectures de **GAN conditionnels** sont implémentées, entraînées et comparées :

1. **Pix2Pix** — approche supervisée sur paires d'images alignées.
2. **CycleGAN** — approche non supervisée sur images non appariées.

Le rapport détaille la problématique, l'état de l'art, la conception des réseaux (générateur U-Net, discriminateur PatchGAN, blocs résiduels ResNet), le protocole expérimental, les résultats qualitatifs et quantitatifs, ainsi que les limites et pistes d'amélioration.

## Contributions

- **Étude comparative** de deux approches génératives sur un même cas d'usage (satellite ↔ cartes).
- **Pipeline de données** : préparation, augmentation et normalisation des paires d'images.
- **Implémentation** de Pix2Pix et CycleGAN en TensorFlow, avec tuning des hyperparamètres.
- **Évaluation** qualitative (inspection visuelle) et quantitative.
- **Analyse critique** des forces et faiblesses de chaque modèle selon le contexte d'utilisation.

## Technologies & outils

| Domaine | Outils |
|---|---|
| Deep Learning | TensorFlow, Keras |
| Vision | OpenCV, augmentation de données |
| Architectures | GAN, Pix2Pix, CycleGAN, U-Net, PatchGAN, ResNet |
| Langage | Python 3 |
| Environnement | Jupyter Notebook, Google Colab |

## Accéder au rapport

Le rapport est disponible au format PDF :

📄 **[Rapport_PFE_JAMHOUR_Yousra.pdf](Rapport_PFE_JAMHOUR_Yousra.pdf)**

Vous pouvez également :

- Le **consulter directement** en cliquant sur le fichier depuis l'interface GitHub.
- Le **télécharger** via le bouton *Download* ou avec `git clone`.

```bash
git clone https://github.com/jamhouryousra/pfe_2022.git
```

🔗 **Dépôt officiel :** <https://github.com/jamhouryousra/pfe_2022>

## Citer ce travail

Si vous utilisez ce rapport comme référence dans vos travaux, merci d'utiliser la citation suivante :

```
Jamhour, Y. (2022). Image-to-Image Translation: Satellite Images to Maps.
Projet de Fin d'Études, Master Sciences des Données et Big Data,
École Nationale Supérieure d'Informatique et d'Analyse des Systèmes (ENSIAS),
Université Mohammed V, Rabat, Maroc.
```

Un fichier [`CITATION.cff`](CITATION.cff) est également fourni pour permettre à GitHub de générer automatiquement la citation dans plusieurs formats (BibTeX, APA…).

## Licence

Ce rapport est publié sous licence **Creative Commons Attribution — Pas d'Utilisation Commerciale — Pas de Modifications 4.0 International** (**CC BY-NC-ND 4.0**).

Vous êtes libres de :

- ✅ **Partager** le document, le copier et le redistribuer.

À condition de :

- 📚 **Citer l'autrice** (Yousra Jamhour) et indiquer les éventuelles modifications.
- 🚫 **Ne pas l'utiliser** à des fins commerciales.
- 🚫 **Ne pas distribuer** de versions modifiées du document.

Pour toute utilisation non couverte par cette licence (traduction, inclusion dans un ouvrage, usage pédagogique institutionnel étendu, etc.), merci de **me contacter directement**.

👉 Texte complet : [LICENSE](LICENSE)

## Contact

**Yousra Jamhour**
Ingénieure des données — Étudiante en Master 1 Data Engineer, Université de Corse Pascal Paoli (France)
Candidate au Master 2 Data / IA — rentrée 2026.

- 📧 Email : <jamhouryousra@gmail.com>
- 💼 LinkedIn : [linkedin.com/in/yousra-jamhour](https://www.linkedin.com/in/yousra-jamhour-b939b81a5/)

---

<p align="center">
  <sub>© 2022–2026 Yousra Jamhour. Document diffusé sous licence CC BY-NC-ND 4.0.</sub>
</p>
