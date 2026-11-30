# Contribuer à Project-Krypton

Merci de vouloir participer ! Ce guide explique comment proposer une modification sans casser le travail des autres.

## 1. Avant de commencer

- Installe **Unreal Engine 5.8**, **Git** et **Git LFS** (voir le [README](README.md)).
- Lance une fois `git lfs install` sur ton ordinateur.
- Regarde les [Issues](https://github.com/bobjeager/Project-Krypton/issues) : quelqu'un travaille peut-être déjà sur la même chose.

## 2. Annonce ce que tu modifies (très important)

Les fichiers Unreal (`.uasset`, `.umap`) sont **binaires** : Git ne sait pas fusionner deux versions d'un même fichier. Si deux personnes modifient le même Blueprint ou le même niveau, l'un des deux travaux sera perdu.

**Règle :** avant de modifier un asset ou un niveau existant, ouvre une Issue (ou commente l'Issue existante) en indiquant les fichiers concernés. Préfère créer **de nouveaux assets** dans ton propre dossier plutôt que modifier les assets partagés.

## 3. Le parcours d'une contribution

1. **Fork** le dépôt sur GitHub (bouton « Fork »).
2. **Clone** ton fork :
   ```
   git clone https://github.com/TON-PSEUDO/Project-Krypton.git
   ```
3. **Crée une branche** depuis `main` :
   ```
   git switch -c feature/nom-court
   ```
4. Travaille dans Unreal, puis **enregistre** (File > Save All) et **ferme l'éditeur**.
5. **Commit** :
   ```
   git add .
   git commit -m "Ajoute le personnage Kara"
   ```
6. **Push** vers ton fork :
   ```
   git push -u origin feature/nom-court
   ```
7. Sur GitHub, ouvre une **Pull Request** vers `main` du dépôt principal.

## 4. Nommage des branches

| Préfixe | Usage | Exemple |
|---|---|---|
| `feature/` | Nouvelle fonctionnalité, personnage, niveau | `feature/niveau-desert` |
| `fix/` | Correction de bug | `fix/saut-bloque` |
| `art/` | Assets visuels ou sonores | `art/textures-armure` |
| `docs/` | Documentation | `docs/guide-niveaux` |

## 5. Organisation des assets

- Range tes ajouts dans `Content/Krypton/` (par exemple `Content/Krypton/Characters/MonPerso/`).
- Ne renomme ni ne déplace un asset partagé sans l'avoir annoncé : Unreal crée des « redirectors » qui cassent les autres branches.
- `Content/Developers/` est ignoré par Git : c'est ton brouillon personnel.

## 6. Règles pour une Pull Request

- Une Pull Request = **un seul sujet**.
- Le projet doit **s'ouvrir sans erreur** dans Unreal 5.8.
- Décris ce que tu as changé et ajoute une capture d'écran si c'est visuel.
- Pas de fichier de plus de 100 Mo par asset sans en discuter avant.

## 7. Ressources autorisées

Tu ne peux ajouter **que** des ressources que tu as le droit de partager :

- ✅ Tes propres créations.
- ✅ Des ressources sous licence libre compatible (CC0, CC BY…), avec leur auteur cité dans ta Pull Request.
- ❌ **Jamais** d'assets achetés ou téléchargés sur **Fab / Unreal Marketplace**, Sketchfab payant, etc. : leur licence interdit la redistribution publique.
- ❌ Pas de contenu **Quixel Megascans / MetaHuman exporté tel quel** : leur licence interdit de redistribuer les fichiers bruts publiquement.
- ❌ Pas de contenu extrait d'autres jeux, films ou bandes dessinées (modèles, sons, musiques de films, logos officiels).
- ❌ Ne reproduis pas de musique existante (Man of Steel, Superman 1978…) : la bande-son doit être **originale**.

> **Fan-game :** Project-Krypton utilise des personnages de DC Comics sans autorisation officielle. Le projet reste **gratuit et non commercial** : ne vends rien et ne monétise rien qui en est issu.

En envoyant une Pull Request, tu acceptes que ta contribution soit publiée sous la licence du projet (voir `LICENSE`).

## 8. Comportement

Sois respectueux et bienveillant. Les critiques portent sur le travail, jamais sur les personnes.
