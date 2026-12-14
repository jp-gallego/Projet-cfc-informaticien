# Un labo de test isolé du réseau sous VMware Workstation

> **Jean-Pierre Gallego Santillan** · Apprenti informaticien CFC (1re année) · Octobre 2026

**Mots-clés :** `VMware Workstation` `LAN segment` `Isolation réseau` `PowerShell` `Pare-feu Windows` `pfSense`

> [!NOTE]
> **En bref** : un formateur veut un labo où les élèves peuvent tester des configurations risquées sans danger pour le réseau de l'école ni pour Internet. J'ai relié deux VM Windows par un LAN segment dédié, sans passerelle ni DNS, avec un adressage séparé. Les tests prouvent que les VM se voient entre elles, mais qu'elles n'atteignent ni Internet, ni le réseau physique, ni même le PC hôte.

![Schéma du labo isolé LAB-ISOLE](https://hackmd.io/_uploads/S1axQY7oGe.png)
*Le schéma du labo : les deux VM ne sont reliées qu'entre elles, aucun lien vers la box, Internet ou le PC hôte.*

## Ce que ce projet montre

- **Choisir le bon mode réseau** : Bridged, NAT, Host-only ou LAN segment, et pourquoi seul le LAN segment isole aussi le PC hôte.
- **Configurer en ligne de commande** : adresse IP fixe avec `New-NetIPAddress`, règle de pare-feu ICMP avec `netsh`.
- **Prouver l'isolement** par des tests qui doivent réussir (ping entre les VM) et des tests qui doivent échouer (Internet, DNS, box, PC hôte).
- **Sécuriser avant de toucher** : un snapshot sur chaque VM pour revenir à l'état d'origine.
- **Prévoir un accès contrôlé** : règles de filtrage d'une future VM passerelle pfSense (moindre privilège).

## Règles d'isolement

| Règle | Effet |
| --- | --- |
| Carte réseau sur le LAN segment LAB-ISOLE, une seule carte par VM | Aucune sortie cachée |
| Adressage 10.10.10.0/24, différent du réseau physique | Pas de chevauchement |
| Aucune passerelle, aucun DNS | Aucun paquet ne quitte le labo |
| Pare-feu : seul le ping entrant est ouvert | Tests possibles, rien d'autre |

## Outils

VMware Workstation Pro 17 · Windows 10 Pro · PowerShell · netsh

## Rapport complet

Toutes les étapes, les tests en captures d'écran et le plan de la VM passerelle : **[voir le rapport complet sur HackMD](https://hackmd.io/@jpgallego/HJQTGtQofg)**

---

[← Retour à mes projets](../README.md)
