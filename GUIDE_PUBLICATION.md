# Guide de publication du rapport PFE sur GitHub

Ce dossier contient **tous les fichiers prêts** à être uploadés dans votre dépôt public :

🔗 **<https://github.com/jamhouryousra/pfe_2022>**

## Fichiers inclus

| Fichier | Rôle |
|---|---|
| `LICENSE` | Licence Creative Commons BY-NC-ND 4.0 (adaptée aux mémoires académiques). |
| `README.md` | Description complète du rapport affichée sur la page d'accueil du dépôt. |
| `CITATION.cff` | Permet à GitHub de générer automatiquement la citation en BibTeX / APA. |
| `.gitattributes` | Configure les fins de ligne et les fichiers binaires. |

✅ **Le fichier `Rapport_PFE_JAMHOUR_Yousra.pdf` est déjà présent dans ce dossier** — il a été copié depuis la racine du portfolio et renommé proprement (sans les parenthèses, pour une URL propre sur GitHub).

## Option A — Via l'interface web GitHub (la plus simple, recommandée)

1. Allez sur votre dépôt : <https://github.com/jamhouryousra/pfe_2022>.
2. S'il est vide, cliquez sur **uploading an existing file** (lien sur la page d'accueil du dépôt).
   - S'il n'est pas vide, cliquez sur **Add file → Upload files**.
3. Ouvrez ce dossier `github-pfe-repo` sur votre PC et **glissez-déposez les 5 fichiers** dans la zone d'upload GitHub :
   - `LICENSE`
   - `README.md`
   - `CITATION.cff`
   - `.gitattributes`
   - `Rapport_PFE_JAMHOUR_Yousra.pdf`
4. Message de commit : `Publication du rapport PFE sous licence CC BY-NC-ND 4.0`.
5. Cliquez sur **Commit changes**.

C'est terminé : votre rapport est en ligne publiquement avec la licence.

## Option B — En ligne de commande (Git)

Ouvrez un terminal dans ce dossier `github-pfe-repo` :

```bash
# 1. Initialisez le dépôt local
git init
git add .
git commit -m "Publication du rapport PFE sous licence CC BY-NC-ND 4.0"
git branch -M main

# 2. Associez-le à votre dépôt distant
git remote add origin https://github.com/jamhouryousra/pfe_2022.git

# 3. Poussez (si le dépôt est vide, ajoutez --force la première fois si besoin)
git push -u origin main
```

> Si GitHub demande une authentification, utilisez un **Personal Access Token** (Settings → Developer settings → Tokens) comme mot de passe.

## Après publication

1. Votre dépôt sera accessible ici : <https://github.com/jamhouryousra/pfe_2022>.
2. Le lien est déjà intégré dans le portfolio (`index.html`, carte projet "PFE" section Projets).
3. **Épinglez le dépôt** sur votre profil GitHub : onglet *Customize your pins* sur votre page <https://github.com/jamhouryousra>.
4. **Partagez le lien** sur LinkedIn — post court : *"Je partage en open source mon rapport de Projet de Fin d'Études : image-to-image translation avec Pix2Pix et CycleGAN. Licence CC BY-NC-ND 4.0. 👉 https://github.com/jamhouryousra/pfe_2022"*.

## Pourquoi CC BY-NC-ND 4.0 plutôt que MIT ?

- **MIT** est conçu pour du **code** : il autorise explicitement les modifications et la réutilisation commerciale, ce qui est contre-productif pour un mémoire académique.
- **CC BY-NC-ND 4.0** est le standard pour les **travaux scientifiques et pédagogiques** :
  - **BY** → on vous cite à chaque usage (essentiel pour la visibilité académique).
  - **NC** → personne ne peut vendre votre rapport.
  - **ND** → personne ne peut publier une version modifiée en votre nom.

Vous conservez 100 % de vos droits d'autrice tout en rendant le document accessible à la communauté.

## Bonus : badge pour votre portfolio

Une fois le dépôt en ligne, ajoutez un badge cliquable dans la carte projet PFE du portfolio :

```html
<a href="https://github.com/jamhouryousra/pfe_2022"
   target="_blank" rel="noopener noreferrer" class="link-inline">
  ⭐ Voir le dépôt GitHub du rapport PFE
</a>
```

(Ce lien est déjà intégré dans `index.html`.)
