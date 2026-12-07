<div align="center">
    <a href="https://github.com/picsou83/compta.libremen.com">
        <img width="100" height="100" src="https://user-images.githubusercontent.com/34648108/190251291-28a32777-ad26-4362-8a75-eb41a94c7be3.png">
    </a> 
    <br>
    <br>
    <p>
    <a href="https://github.com/picsou83/compta.libremen.com/stargazers">
      <img src="https://img.shields.io/github/stars/picsou83/compta.libremen.com?style=social" alt="Stars">
    </a>
    <a href="https://github.com/picsou83/compta.libremen.com/issues">
      <img src="https://img.shields.io/github/issues/picsou83/compta.libremen.com?color=orange" alt="Issues">
    </a>
    <a href="https://hub.docker.com/r/picsou83/compta-libremen-com">
      <img src="https://img.shields.io/docker/pulls/picsou83/compta-libremen-com?label=Docker%20pulls" alt="Docker pulls">
    </a>
    <a href="https://github.com/picsou83/compta.libremen.com/releases">
      <img src="https://img.shields.io/github/v/release/picsou83/compta.libremen.com?color=brightgreen" alt="Latest release">
    </a>
    <a href="https://github.com/picsou83/compta.libremen.com/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/Licence-CeCILL--C-blue" alt="Licence CeCILL-C">
    </a>
    </p>
      <h1>compta.libremen.com</h1>
  </div> 

 **compta.libremen.com** est un logiciel libre et gratuit de **comptabilité en partie double**, conçu pour simplifier la saisie et le suivi des écritures comptables. 
Fiable, rapide et intuitif, il permet de gérer toute la comptabilité générale sans dépendre d’un service propriétaire.

🧩 Basé sur le projet original de [Vincent Veyron](https://compta.libremen.com/), ce fork indépendant apporte des **améliorations et modules inédits**, avec un **déploiement prêt à l’emploi via Docker** (_Debian + Apache + mod_perl + PostgreSQL_).

🔗 **Essai immédiat du logiciel** (username: **superadmin** password: **admin**) :  [en cliquant ici](http://141.145.216.88/base/)
> 🔄 *Note : Il s'agit d'un environnement de démonstration public "bac à sable". Les données peuvent être modifiées par les visiteurs et l'instance est réinitialisée périodiquement.*

---

## 🌍 Fonctionnalités clés

| Catégorie | Fonctionnalités |
| :--- | :--- |
| 📘 **Comptabilité Générale** | Journal général, plan comptable, grand livre, balance, **lettrage automatique**, export **FEC** |
| 🧮 **Comptabilité Analytique** | Gestion des sections analytiques, balance analytique (export CSV) et grands livres analytiques |
| 📊 **Analyse & Clôture** | Module Bilan / Liasse (formules personnalisées), détection d’anomalies, verrouillage complet des exercices clôturés |
| ⚡ **Saisie & Productivité** | Saisie rapide & scénarios personnalisés, écritures récurrentes, automatisations périodiques, mémo, check-lists & notes |
| 📥 **Imports & OCR** | Import **FEC / CSV** par lots (prévisualisation & historique réversible), **OCR** bancaire, OFX et relevés **CTO Saxo** |
| 📁 **GED (Documents)** | Upload multiple, tags, édition PDF (fusion, rotation, découpe), archivage et liaison aux écritures |
| 💼 **Gestion des Frais** | Notes de frais et barèmes kilométriques (génération d’écritures + impression PDF) |
| 💰 **Finances & Patrimoine** | **Immobilisations & amortissements**, gestion des **emprunts** (échéanciers & événements), intérêts CCA |
| 🏠 **Gestion Immobilière** | Gestion des baux, logements, locataires et génération des quittances |
| ✉️ **Outils intégrés** | Envoi d’e-mails avec modèles, impressions PDF, **export/import complet de société** (`.tar.gz`) |
| 🐳 **Déploiement** | Docker prêt à l’emploi pour Linux / Windows (WSL) / Cloud |

> ⚠️ Ce projet **n’est pas affilié** au logiciel original.  
> Certaines nouveautés du projet officiel peuvent **ne pas être incluses** ici.

---

## 📚 [Wiki et documentation](https://github.com/picsou83/compta.libremen.com/wiki/Home) 

Le Wiki vous fournit toutes les informations nécessaires pour être opérationnel!.

- **Installation**
  - ☁️ [Cloud — Installation gratuite](https://github.com/picsou83/compta.libremen.com/wiki/Cloud-installation-gratuite)
  - 🐧 [Linux — Installation via Hub Docker](https://github.com/picsou83/compta.libremen.com/wiki/Linux-installation-Hub-Docker)
  - 🧱 [Linux — Installation via Dockerfile](https://github.com/picsou83/compta.libremen.com/wiki/Linux-installation-Dockerfile)
  - ⚙️ [Linux — Installation manuelle](https://github.com/picsou83/compta.libremen.com/wiki/Linux-installation-manuelle)
  - 🪟 [Windows — Installation via WSL](https://github.com/picsou83/compta.libremen.com/wiki/Windows-installation-WSL)
- **Mise à jour**
  - 🔄️ [Linux — Mise à jour de l’image Docker](https://github.com/picsou83/compta.libremen.com/wiki/Linux-Maj-Docker)
  - 🔄️ [Linux — Mise à jour manuelle](https://github.com/picsou83/compta.libremen.com/wiki/Linux-Maj-manuelle)
  - 🔄️ [Windows — Mise à jour via WSL](https://github.com/picsou83/compta.libremen.com/wiki/Windows-Maj-WSL)
  - 🔄️ [Windows — Mise à jour manuelle](https://github.com/picsou83/compta.libremen.com/wiki/Windows-Maj-manuelle)
- **Configuration et ressources**
  - ⚙️ [Configuration](https://github.com/picsou83/compta.libremen.com/wiki/Home)
  - 📝 [Identifiants & Tips](https://github.com/picsou83/compta.libremen.com/wiki/Identifiants-&-Tips)
  - 🖼️ [Screenshots](https://github.com/picsou83/compta.libremen.com/wiki/Screenshot)
  - 🗺️ [Roadmap](https://github.com/picsou83/compta.libremen.com/wiki/Roadmap)

---

## 💬 Aide et support

- 💡 Questions générales : [Discussions](https://github.com/picsou83/compta.libremen.com/discussions)  
- 🐛 Signalement de bugs : [Issues](https://github.com/picsou83/compta.libremen.com/issues)  

---

## ⚖️ Licence

Ce logiciel est une **version modifiée** du projet libre initialement développé par Vincent Veyron.  
Distribué sous la **licence [CeCILL-C](http://www.cecill.info)**.

> ⚠️ En accord avec la licence CeCILL-C, le logiciel est fourni sans garantie.  
> L’utilisateur assume les risques liés à son utilisation.  
> Ni l’auteur initial, ni le modificateur ne peuvent être tenus responsables de dommages directs ou indirects.


