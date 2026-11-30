# Project-Krypton

> **Fan-game communautaire, gratuit et non officiel**, inspiré de l'univers de Superman et développé avec **Unreal Engine 5.8**. Un jeu narratif et cinématique en monde ouvert : vole au-dessus de Metropolis, vis la double vie de Clark Kent et affronte Zod et Brainiac.

> [!IMPORTANT]
> **Avertissement — projet de fans non officiel.**
> Project-Krypton n'est ni affilié, ni approuvé, ni sponsorisé par DC Comics, Warner Bros. Discovery ou leurs partenaires.
> Superman, Clark Kent, Lois Lane, Lex Luthor, Zod, Brainiac, Jor-El, la Justice League, Batman, Wonder Woman, Flash, Aquaman, Metropolis, le Daily Planet, Krypton et tous les noms, personnages, logos et éléments associés sont des **marques et œuvres protégées appartenant à DC Comics**.
> Ce projet est **strictement non commercial** : il ne sera jamais vendu, ni monétisé (pas de publicité, de dons liés au jeu ni de microtransactions). En cas de demande des ayants droit, le contenu concerné sera retiré.

---

## Sommaire

- [L'histoire](#lhistoire)
- [Les personnages](#les-personnages)
- [Le gameplay](#le-gameplay)
- [Metropolis](#metropolis)
- [Technique](#technique)
- [Feuille de route](#feuille-de-route)
- [Installer le projet](#installer-le-projet)
- [Contribuer](#contribuer)
- [Licence](#licence)

---

## L'histoire

Six actes, un fil conducteur : **ce n'est pas la force de Superman qui sauve le monde, c'est sa dualité.** Kal-El *et* Clark Kent.

| Acte | Titre | Résumé |
|---|---|---|
| 1 | **L'Homme Ordinaire** | Clark Kent, journaliste au Daily Planet, enquête sur des contrats militaires douteux. Un attentat frappe Metropolis : première transformation, première apparition publique de Superman. Dans l'ombre, Lex Luthor tire les ficelles. |
| 2 | **L'Étranger parmi les Étoiles** | Un vaisseau kryptonien entre en orbite. Zod exige qu'on lui livre Kal-El. Premier boss : Superman est dominé, épargné… et accusé par Lex d'être une menace. |
| 3 | **Le Fils de Krypton** | Dans la Forteresse de Solitude, l'hologramme de Jor-El révèle le vrai plan de Zod — terraformer la Terre pour faire renaître Krypton — et l'ombre de Brainiac. Entraînement et maîtrise des pouvoirs. Lois disparaît. |
| 4 | **Le Compte à Rebours** | Double urgence : sauver Lois des griffes de Lex ou détruire les machines de terraformation. Le ciel vire au rouge. Un second vaisseau arrive : Brainiac et Zod travaillent ensemble. |
| 5 | **Des Ennemis Nécessaires** | La Justice League débarque. Chacun sa mission dans Metropolis. Superman révèle à Zod que Brainiac le manipule : alliance impossible. |
| 6 | **Seul contre Tous** | Brainiac retourne la Justice League. Superman doit neutraliser ses alliés sans les blesser, puis affronter Brainiac en trois phases. Zod se sacrifie. Lex est arrêté… avant de s'évader. |

**Épilogue :** sur le toit du Daily Planet, au coucher du soleil, Clark ouvre sa chemise et s'envole.

📖 **Le script complet** (actes, fiches personnages, missions, document technique) : [docs/SCRIPT.md](docs/SCRIPT.md)

## Les personnages

**Héros**
- **Clark Kent / Superman** — doute d'abord que le monde veuille de lui ; sa double identité devient sa vraie force.

**Antagonistes**
- **Lex Luthor** — manipulateur souriant, sauveur public de Metropolis, cerveau de toute la crise.
- **Zod** — général exilé, ennemi puis allié forcé ; meurt en héros de Krypton.
- **Brainiac** — intelligence collectionneuse de civilisations, froide et presque polie. Boss final.
- **Méchants secondaires** — Metallo, Parasite, Livewire (missions annexes).

**Alliés**
- **Lois Lane** — journaliste qui ne lâche rien ; c'est elle qui expose Lex.
- **Jor-El** — guide holographique de la Forteresse.
- **Jimmy Olsen**, **Perry White** — l'équipe du Daily Planet.
- **La Justice League** — Batman, Wonder Woman, Flash, Aquaman (jouables à l'Acte 5).

## Le gameplay

- **Deux façons de jouer** : missions **Clark** (enquête, dialogues, vision X discrète) et missions **Superman** (vol, sauvetages, combats).
- **Vol libre 3D** en monde ouvert, du sol jusqu'à l'orbite.
- **Combat libre sans combos** : le jeu lit le mouvement, le timing et la direction.
- **Esquive au ralenti** avec contre-attaques au bon timing.
- **Pouvoirs dosables** : laser oculaire (3 niveaux, surchauffe), souffle de glace, vision X, super-vitesse.
- **Kryptonite** : affaiblissement progressif selon la distance.
- **Missions annexes** : 20 missions (combat, enquête, défis) avec récompenses en pouvoirs, réputation et lore.
- **Choix et conséquences** : ordre des interventions à l'Acte 4.

## Metropolis

Une ville vivante, avec cycle jour/nuit et météo :

1. **Centre financier** — Daily Planet, LexCorp Tower.
2. **Quartier Nord** — l'appartement de Clark, la vie de quartier.
3. **Quartier Ouest** — industriel et authentique.
4. **Zone industrielle Est** — l'empire de Lex, le complexe souterrain.
5. **Baie de Metropolis** — le pont, le port.
6. **Île Sud** — université, musée.
7. **Zone de combat Zod** — les cicatrices de l'Acte 2.

Plus : la **Forteresse de Solitude** (Arctique), l'**espace** et le **vaisseau de Brainiac**.

## Technique

| Domaine | Choix |
|---|---|
| Moteur | Unreal Engine **5.8** |
| Monde ouvert | World Partition (cellules 200 m × 200 m, streaming selon la vitesse) |
| Géométrie | Nanite |
| Éclairage | Lumen (Hardware RT si disponible, sinon Software) |
| Effets | Niagara |
| Animation | Motion Matching |
| IA | Behavior Trees / State Tree |
| Cinématiques | Sequencer, transitions gameplay ↔ cinématique sans coupure |
| Vol | Composant de mouvement dédié (au-delà du Character Movement standard) |

Le projet démarre en **Blueprint** sur la base du modèle *Third Person* d'Unreal.

**Configuration conseillée pour contribuer :** GPU RTX 2080 / RX 6700 XT minimum, 32 Go de RAM, SSD.

## Feuille de route

- [x] Script et Game Design Document
- [x] Dépôt GitHub, Git LFS, documentation
- [ ] **Phase 1 — Prototype** : vol et combat de base, direction artistique
- [ ] **Phase 2 — Alpha** : Metropolis jouable, vol + combat complets, actes 1 à 3
- [ ] **Phase 3 — Beta** : tous les actes, Justice League, missions annexes
- [ ] **Phase 4 — Finition** : optimisation, cinématiques, musique

Les tâches ouvertes sont dans les [Issues](https://github.com/bobjeager/Project-Krypton/issues).

## Installer le projet

**Prérequis**

| Outil | Version | Lien |
|---|---|---|
| Unreal Engine | **5.8** (Epic Games Launcher) | https://www.unrealengine.com |
| Git | 2.40 ou plus | https://git-scm.com |
| Git LFS | 3.x | https://git-lfs.com |

**Récupération**

```
git lfs install
git clone https://github.com/bobjeager/Project-Krypton.git
```

Ouvre ensuite `Krypton.uproject` (double-clic). La première ouverture est longue : Unreal compile les shaders.

> [!WARNING]
> N'utilise pas « Download ZIP » : les fichiers `.uasset` stockés avec Git LFS seraient vides.

**Structure**

```
Krypton/
├── Config/            Réglages du projet (.ini)
├── Content/           Assets Unreal (.uasset, .umap) → Git LFS
│   └── Krypton/       Les ajouts de la communauté
├── Krypton.uproject
├── README.md
├── CONTRIBUTING.md
├── LICENSE            (MIT — code)
└── LICENSE-ASSETS.md  (CC BY 4.0 — créations originales)
```

## Contribuer

Programmeurs, artistes 3D, animateurs, sound designers, level designers : toutes les contributions sont les bienvenues.
Lis d'abord **[CONTRIBUTING.md](CONTRIBUTING.md)** : branches, Pull Requests, règles propres aux fichiers Unreal et ressources autorisées.

## Licence

- **Code, Blueprints et configuration** : [MIT](LICENSE).
- **Créations originales des contributeurs** (modèles, textures, sons, musiques…) : [CC BY 4.0](LICENSE-ASSETS.md).
- **Ne sont PAS couverts** par ces licences : les personnages, noms, logos et l'univers de **DC Comics** (propriété de leurs ayants droit), ainsi que les contenus d'**Epic Games**. Ces licences ne donnent **aucun droit** sur eux. Voir [LICENSE-ASSETS.md](LICENSE-ASSETS.md).

Unreal Engine est un produit d'Epic Games, soumis au [contrat de licence Unreal Engine](https://www.unrealengine.com/eula).
