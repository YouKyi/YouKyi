<!-- Identité : youkyi-brand, identité 4. À garder aligné avec README.md. -->

<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
  <img src="assets/header.svg" alt="youkyi · Infogérance, infrastructure et sécurité" width="100%" />
</picture>

[English](README.md) · **Français**

# Alexandre Agasseau

Administrateur systèmes, réseaux & cyber indépendant · France, à distance

Ici, je publie les outils et les configurations que je construis autour de la PKI, des conteneurs et de l’auto-hébergement.

[Me contacter](mailto:contact+github@youkyi.fr) · [youkyi.fr](https://youkyi.fr) · [LinkedIn](https://www.linkedin.com/in/alexandreagasseau/) · [X](https://x.com/rc_youkyi)

## Projets

| Projet | Ce qu’il fait |
| :--- | :--- |
| [pki-toolbox](https://github.com/YouKyi/pki-toolbox) | Décode certificats, CSR, chaînes et CRL, convertit les formats et émet des certificats autosignés. Tout est lu dans le navigateur. [Ouvrir la démo](https://pki-toolbox.youkyi.net) |
| [X-to-Markdown](https://github.com/YouKyi/X-to-Markdown) | Extension Firefox qui exporte un fil X en Markdown, en local. |
| [pbs-backup](https://github.com/YouKyi/pbs-backup) | Scripts Bash qui envoient des sauvegardes chiffrées de machines Linux vers Proxmox Backup Server. |
| [authentik-css](https://github.com/YouKyi/authentik-css) | Thème CSS pour la page de connexion et la bibliothèque d’applications d’Authentik. |
| [docker-pelican](https://github.com/YouKyi/docker-pelican) | Déploiement de Pelican Panel avec Docker Compose, avec ou sans reverse proxy. |
| [traefik-archi](https://github.com/YouKyi/traefik-archi) | Schéma interactif d’une architecture Zero Trust construite sur Traefik. [Ouvrir le schéma](https://youkyi.github.io/traefik-archi/) |

## Contributions et articles

- **authentik** : le mapping de scope que les versions récentes d’Outline exigent pour accepter une connexion. [Lire la #23259](https://github.com/goauthentik/authentik/pull/23259)
- **qui** : un tableau de bord Grafana plus complet pour les instances qBittorrent. [Lire la #2803](https://github.com/autobrr/qui/pull/2803)
- **Data-Shield IPv4 Blocklist** : le guide pour charger la liste dans un pare-feu UniFi. [Lire la #34](https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist/pull/34)
- **IT-Connect** : [mes articles](https://www.it-connect.fr/author/alexandre-agasseau/)

## Outils

Ce avec quoi je travaille. Mon lab couvre la messagerie, l’identité, la sécurité et le réseau.

| Domaine | Outils |
| :--- | :--- |
| Systèmes et virtualisation | Debian, Ubuntu, Proxmox, TrueNAS |
| Conteneurs | Docker, Kubernetes |
| Automatisation | Ansible, Rudder, Renovate |
| Réseau et protection web | Traefik, Nginx, BunkerWeb, WireGuard, NetBird, UniFi |
| Identité et PKI | Authentik, step-ca, Vault |
| Détection | Wazuh, Splunk |
| Messagerie | Stalwart, Proton Mail, avec DKIM, DMARC, MTA-STS et DANE |
| Langages et données | Bash, Python, Go, PostgreSQL |

## Activité GitHub

<picture>
  <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg" />
  <img src="assets/stats.svg" alt="Activité GitHub de YouKyi : contributions, dépôts publics et langages, avec la date du relevé." width="100%" />
</picture>

<details>
<summary>Voir le calendrier des contributions animé</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/YouKyi/YouKyi/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/YouKyi/YouKyi/output/github-contribution-grid-snake.svg" />
  <img alt="Calendrier animé des contributions GitHub de YouKyi" src="https://raw.githubusercontent.com/YouKyi/YouKyi/output/github-contribution-grid-snake.svg" width="100%" />
</picture>

</details>

## M’écrire en chiffré

[Ma clé PGP](pgp/contact-pub.asc) est dans ce dépôt. Son empreinte se contrôle avant usage :

```console
$ gpg --show-keys --fingerprint contact-pub.asc
14E6 CB6A 7AC9 A2A7 7D99  66D7 2F57 5662 4680 8979
```
