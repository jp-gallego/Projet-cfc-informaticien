# Comparatif d'hyperviseurs pour un client : Proxmox, Hyper-V, VMware ou VirtualBox ?

> **Jean-Pierre Gallego Santillan** · Apprenti informaticien CFC (1re année) · Octobre 2026

**Mots-clés :** `Virtualisation` `Proxmox VE` `Hyper-V` `VMware` `VirtualBox` `Mesures de performance` `Licences` `Recommandation client`

> [!NOTE]
> **En bref** : une PME de 30 personnes (2 serveurs, 8 VM, budget serré, un seul technicien) hésite entre quatre hyperviseurs. J'ai défini des critères pondérés, testé VirtualBox et VMware Workstation sur la même VM Windows 10, mesuré les écarts (disque, processeur, démarrage, snapshots), comparé les coûts de licence sur 3 ans, puis fait une recommandation argumentée au client : **Proxmox VE en cluster, avec Hyper-V en plan B.**

## Ce que ce projet montre

- **Partir du besoin du client** : budget, compétences internes, haute disponibilité, sauvegardes.
- **Comparer avec des critères pondérés** (coût 30 %, administration 20 %, performances 20 %, écosystème 15 %, fonctions serveur 15 %) plutôt qu'à l'intuition.
- **Mesurer plutôt que deviner** : `winsat` répété 3 fois, temps relevés dans les journaux `VBox.log` et `vmware.log`.
- **Chiffrer les licences** : abonnements Proxmox, Windows Server 2025 par cœur, minimum de 72 cœurs chez VMware depuis Broadcom.
- **Être honnête avec le client** : points de vigilance de la solution recommandée (formation Linux, 3e vote pour le cluster, licences Windows des VM).

## Quelques résultats mesurés

| Mesure | VirtualBox 7.2 | VMware Workstation 17.5 |
| --- | ---: | ---: |
| Démarrage moyen de Windows | ≈ 56 s | 28 s |
| Écriture séquentielle (disque) | 231 Mo/s | 1 812 Mo/s |
| VM figée pendant un snapshot à chaud | 9,7 s | 0,5 s |
| Gels pendant les tests | 3 | 0 |

Conclusion des tests : un hyperviseur de type 2 reste un outil de poste de travail. Pour les serveurs du client, il faut un type 1.

## Grille finale (scénario du client)

| Proxmox VE | VMware vSphere | Hyper-V | VirtualBox |
| :---: | :---: | :---: | :---: |
| **4,15 / 5** | 3,80 / 5 | 3,70 / 5 | 2,65 / 5 |

## Outils

VirtualBox 7.2 · VMware Workstation Pro 17.5 · Windows 10 Pro · winsat · journaux VBox.log et vmware.log

## Rapport complet

Les critères, toutes les mesures, les coûts sur 3 ans et la recommandation détaillée : **[voir le rapport complet sur HackMD](https://hackmd.io/@jpgallego/rJRAm4Ioze)**

---

[← Retour à mes projets](../README.md)
