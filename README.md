# AdminCorps — Administration système et automatisation DevOps

Projet réalisé dans le cadre de ma formation en administration des systèmes DevOps.

L'objectif est de centraliser l'administration de trois serveurs Linux avec Ansible, d'automatiser le déploiement des services et de sécuriser les accès et les secrets applicatifs.

## Environnement technique

- Ubuntu Server
- Ansible et Ansible Vault
- Python, Jinja2 et YAML
- SSH
- Nginx, Cron et Rsyslog
- Git

## Architecture

L'infrastructure cible est composée d'un Control Node et de trois Managed Nodes. Les opérations d'administration sont réalisées à distance via SSH.

```mermaid
flowchart TD
    A[Control Node - Ansible / Python / Jinja2]
    A -->|SSH| B[Node 1 - Ubuntu]
    A -->|SSH| C[Node 2 - Ubuntu]
    A -->|SSH| D[Node 3 - Ubuntu]
```

Chaque serveur doit disposer de Nginx pour le service web, de Cron pour la planification des tâches et de Rsyslog pour la journalisation système.

## Organisation du projet

```text
admincorps/
├── templates/
│   └── playbook.yml.j2
├── output/
│   └── playbook.yml
├── vault/
├── ansible.cfg
├── inventory.ini
├── generate.py
├── variables.yml
├── services.yml
├── users.yml
├── repertoire.yml
└── README.md
```

Les playbooks permettent de gérer les services, les utilisateurs et les ressources du système de fichiers. Les variables sont séparées des templates afin de faciliter la modification des configurations.

## Installation

Depuis le Control Node :

```bash
git clone https://github.com/zaaine/admincorps.git
cd admincorps
sudo apt update
sudo apt install ansible python3 python3-venv git -y
python3 -m venv .venv
source .venv/bin/activate
pip install jinja2 pyyaml
```

Adapter le fichier `inventory.ini` aux adresses IP et aux comptes SSH des machines distantes. Une authentification par clé SSH doit être configurée au préalable.

Vérifier la connexion aux serveurs :

```bash
ansible all -i inventory.ini -m ping
```

## Génération des playbooks

Le script `generate.py` récupère les paramètres du fichier `variables.yml` et les transmet au template Jinja2 pour produire un playbook Ansible.

```text
variables.yml + template Jinja2
              |
          generate.py
              |
      output/playbook.yml
              |
           Ansible
```

Cette méthode permet de modifier les paramètres du déploiement sans intervenir directement sur le fichier YAML généré.

```bash
python3 generate.py
```

## Déploiement

```bash
# Vérifier la syntaxe
ansible-playbook -i inventory.ini output/playbook.yml --syntax-check

# Vérifier les hôtes ciblés
ansible-playbook -i inventory.ini output/playbook.yml --list-hosts

# Simuler le déploiement
ansible-playbook -i inventory.ini output/playbook.yml --check -K

# Exécuter le playbook
ansible-playbook -i inventory.ini output/playbook.yml -K
```

## Sécurité

Le volet sécurité du TP porte sur la séparation des comptes d'administration et de service, la gestion des groupes et des permissions Linux ainsi que le chiffrement des secrets avec Ansible Vault.

Le principe du moindre privilège est utilisé comme référence pour définir les droits d'accès. Les mots de passe Vault et les clés privées SSH ne doivent pas être versionnés. Les tâches manipulant des secrets doivent empêcher leur affichage avec `no_log: true`.

Le cahier des charges prévoit également une rotation du secret applicatif de `node2`, sans modification des secrets des autres serveurs.

## Tests et idempotence

Vérification de l'état des services et de la configuration Nginx :

```bash
ansible all -i inventory.ini -m command -a "systemctl is-active nginx cron rsyslog"
ansible all -i inventory.ini -b -K -m command -a "nginx -t"
```

L'objectif est de pouvoir relancer les playbooks sans modification inutile de l'infrastructure. Sur un environnement stabilisé, une seconde exécution doit tendre vers `changed=0`, `failed=0` et `unreachable=0`.

Le TP prévoit aussi l'utilisation de handlers pour recharger Nginx uniquement après une modification validée de sa configuration.

## État du projet

Le générateur utilise actuellement des données YAML. Le passage à JSON et la génération de deux playbooks font partie des exigences du cahier des charges. La validation complète des handlers, de Vault et de la rotation des secrets reste à confirmer par des tests sur les machines.

## Auteur

Aziz — Développement Full Stack et administration des systèmes DevOps.

- GitHub : https://github.com/zaaine
- Portfolio : https://portfolio.zaaine.com
