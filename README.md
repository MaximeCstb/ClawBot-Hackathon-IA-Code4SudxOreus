<div align="center">

# 🦾 ClawBot

### Dites-lui quoi faire. En français. Il s'occupe du reste.

**🏆 Lauréat de l'Agentic Robotics Challenge, sujet iQANTO, 1er sur trois équipes<br>Hackathon IA Code4Sud × Oreus 2026**

*Un agent IA qui pilote un bras robotique SO-101 à partir d'une simple phrase :<br>il observe, planifie, agit, vérifie son travail… et demande quand il a un doute.*

[![Vidéo](https://img.shields.io/badge/🎬_Vidéo-1_min_43-e34c26?style=for-the-badge)](#-clawbot-en-vidéo)
[![Doc technique](https://img.shields.io/badge/📘_Doc-technique-1f6feb?style=for-the-badge)](code/clawbot/README.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Oreus](https://img.shields.io/badge/LLM-Oreus-8A2BE2)
![Licence MIT](https://img.shields.io/badge/licence-MIT-lightgrey)

<img src="captures/clawbot-accueil.jpg" alt="Interface ClawBot : la conversation à gauche, les caméras de la sandbox à droite" width="90%">

</div>

---

## 🏆 Projet lauréat du hackathon

**ClawBot a remporté l'Agentic Robotics Challenge**, le sujet porté par iQANTO au Hackathon IA Code4Sud × Oreus.
Le défi : mettre un agent IA aux commandes d'un bras robotique. Un jury, un seul lauréat par sujet.

<div align="center">

| 🥇 **1er sur 3** | ⏱️ **3 jours** | 👥 **28 étudiants** | 📍 **Marseille** |
|:---:|:---:|:---:|:---:|
| équipes en lice<br>sur le sujet iQANTO | pour tout construire,<br>du premier prototype à la démo | répartis en 6 équipes<br>et 2 sujets | L'Épopée,<br>16-18 décembre 2026 |

<img src="captures/code4sud-laureat.jpg" alt="Page d'accueil du site du hackathon : ClawBot, équipe 06, y est affiché comme projet lauréat de l'Agentic Robotics Challenge" width="85%">
<br><em>ClawBot affiché comme projet lauréat sur le site officiel du hackathon.</em>

</div>

### 💬 Les retours du jury

> « Clairement très fort, bravo. Le fine-tuning était mieux que le contexte pour la suite. »

> « Top : les slides dynamiques, présentation très jolie. L'idée originale et efficace de faire un tutoriel. »

<sub>Retours anonymes transmis à l'équipe après son passage.</sub>

---

> **À savoir.** Pendant le hackathon, ClawBot pilotait la simulation en ligne d'iQANTO, qui reproduit son bras SO-101.
> Cet accès est fermé depuis.

## ✨ En chiffres

<div align="center">

| 🎯 **180 / 180** | 🛡️ **0** | 📍 **0** | 🧪 **395** |
|:---:|:---:|:---:|:---:|
| conversations réussies<br>en simulation, arbitre indépendant | succès annoncé à tort | position de cube ou de plateau<br>écrite en dur | tests automatisés, tous verts<br>(264 pytest + 131 interface) |

</div>

---

## 🤔 Pourquoi ClawBot ?

Un robot industriel exécute une séquence programmée : parfait quand la scène est connue, fragile dès qu'elle change.
ClawBot inverse la logique : **on lui donne un objectif, il trouve seul comment l'atteindre.**

| | Robot programmé classique | **ClawBot** |
|---|---|---|
| Comment on lui parle | Code, positions, trajectoires | Une phrase en français courant |
| Si la scène change | Il faut reprogrammer | Il re-perçoit et re-planifie |
| Consigne floue | Il exécute quand même | **Il pose une question** |
| Fin de tâche | « J'ai fini » | **Il vérifie** et le prouve, règle par règle |
| Ce qu'il pense | Boîte noire | Raisonnement expliqué en direct |

---

## 🎬 Une mission, du début à la fin

> **Vous :** « Range la zone de travail et vérifie le résultat. »

| ❓ Il doute, il demande | 🗺️ Il annonce son plan | ✅ Il contrôle et conclut |
|:---:|:---:|:---:|
| ![](captures/clawbot-question.jpg) | ![](captures/clawbot-plan.jpg) | ![](captures/clawbot-controle.jpg) |
| Un cube n'a pas de plateau : plutôt que de deviner, l'agent pose la question. | La réponse complète la consigne ; l'agent détaille chaque geste avant de bouger. | Caméra de pince avant chaque dépôt, puis contrôle final de toute la scène. |

Dans le champ de saisie, ↑ et ↓ rappellent les consignes déjà envoyées, comme dans un terminal : la consigne
rappelée se modifie avant d'être renvoyée avec Entrée, et ↓ après la plus récente rend le texte en cours de saisie.
L'historique (50 consignes, sans doublon ni texte ressemblant à une clé) est gardé par le navigateur.
Au survol d'une réponse de ClawBot (toujours visible sur écran tactile), une ligne discrète donne l'heure de la
réponse, les tokens Oreus réellement consommés (entrée et sortie), puis le coût en euros et l'énergie en Wh,
signalés comme estimations et calculés comme dans le panneau Statistiques. Sans usage rapporté par Oreus, la ligne
affiche « non disponible ».

### 👁️ Ce que voit le robot (essai sur la simulation en ligne d'iQANTO)

> **Vous :** « Dépose le grand cube jaune sur le plateau de droite. »

| Perception | Saisie | Vérification |
|:---:|:---:|:---:|
| ![](captures/s2-perception-avant.jpg) | ![](captures/s2-camera-pince.jpg) | ![](captures/s2-controle-final.jpg) |
| Cubes et plateaux identifiés par couleur et taille | 60 % de jaune entre les mâchoires, pince à 25° : **le cube est tenu** | Le bon cube au bon endroit, **les autres n'ont pas bougé** |

---

## 🎥 ClawBot en vidéo

### 🦾 La démonstration (1 min 43, en accéléré)

ClawBot range toute la zone de travail, sur la simulation en ligne d'iQANTO.

https://github.com/user-attachments/assets/6725628f-85ed-4340-94d3-f236141dec16

### 👋 La présentation (1 min 13)

L'histoire du projet en 7 écrans, affichée à la première visite.

https://github.com/user-attachments/assets/4453038b-c02d-40d6-a8e0-4229b91eb5b3

### 🧭 Le tutoriel (2 min 47)

La visite guidée de l'interface en 19 étapes, filmée en simulation locale (`serve --dry-run`).

https://github.com/user-attachments/assets/f9ae8eff-a51c-4301-9d16-0f5eb2ade103

<sub>Vidéos sans son. Fichiers à télécharger : [démonstration](ClawBot_Demo_Range_tout.mp4), [présentation](videos/clawbot-presentation.mp4), [tutoriel](videos/clawbot-tutoriel.mp4).</sub>

---

## ⚙️ Comment ça marche

```mermaid
flowchart LR
    A["💬 Consigne<br>en français"] --> B["🧠 Compréhension<br>agent Oreus"]
    B -->|ambigu ?| Q["❓ Question<br>à l'utilisateur"]
    Q --> B
    B --> C["👁️ Perception<br>OpenCV, couleur + profondeur"]
    C --> D["🗺️ Plan<br>ordre des gestes, dépôts"]
    D --> E["🦾 Action<br>cinématique inverse + API REST"]
    E --> F{"✅ Vérification<br>pince, scène, règles"}
    F -->|écart| C
    F -->|ok| G["📣 Verdict expliqué"]
```

- **Comprendre** — un agent Oreus traduit la phrase en objectif structuré (règles de tri, exceptions, synonymes), avec un analyseur par règles en secours.
- **Voir** — la caméra du dessus localise cubes et plateaux ; rien n'est codé en dur, la scène peut changer librement.
- **Agir** — les mouvements sont calculés par cinématique inverse et envoyés au bras par son API REST.
- **Vérifier** — caméra de pince après la saisie et avant de lâcher, nouvelle perception après chaque dépôt, contrôle final règle par règle.

---

## 🚀 Démarrage rapide

```bash
cd code
python -m clawbot serve --dry-run       # interface sur http://127.0.0.1:8100, scène simulée
python -m clawbot serve                 # même interface, simulation d'iQANTO (accès fermé depuis le hackathon)
python -m clawbot dry-run --bench 30    # mesure la justesse de l'agent sur 30 scènes aléatoires
docker compose up -d --build            # déploiement
```

<details>
<summary>📂 <b>Structure du dépôt</b></summary>

```
code/
  clawbot/   l'agent qui pilote la sandbox (compréhension, perception, plan, gestes, serveur)
  ui/        interface React (conversation + caméras, Vite)
  agent/     premier prototype : agent en cinq couches
  sim/       simulateur local qui réplique l'API de la sandbox
  tests/     tests automatisés (pytest)
captures/    captures d'écran
Jay/documents/architecture.md   architecture détaillée
```

</details>

<details>
<summary>🧪 <b>Le premier prototype</b> (agent + simulateur, avant l'accès à la sandbox)</summary>

Avant d'avoir accès à la simulation d'iQANTO, nous avons construit un simulateur qui réplique l'API iQANTO (mêmes chemins, mêmes
payloads) et un premier agent en cinq couches : perception, monde symbolique, planification, exécution, vérification.
Passer de notre simulateur à celui d'iQANTO se limite à changer `base_url`. Voir `code/agent`, `code/sim` et
[`Jay/documents/architecture.md`](Jay/documents/architecture.md).

</details>

---

## 👥 L'équipe

Équipe 06 du **Hackathon IA Code4Sud × Oreus** — L'Épopée, Marseille, 16-18 décembre 2026,
avec HPE et AMD, soutenu par Bpifrance.

**Nicolas Audibert** · **Maxime Coustabeau** · **Imane El Halimi** · **Jules Liegeois** — Epitech & Simplon Sud

<div align="center">

<sub>Licence MIT · fait en 3 jours, avec beaucoup de cubes 🟥🟦🟨</sub>

</div>
