# Migrer un serveur physique vers une machine virtuelle (P2V)

> **Jean-Pierre Gallego Santillan** · Apprenti informaticien CFC (1re année) · Octobre 2026

**Mots-clés :** `P2V` `Disk2vhd` `StarWind V2V Converter` `VMware Workstation` `Pilotes` `PowerShell` `Windows`

> [!NOTE]
> **En bref** : une entreprise veut garder un vieux serveur de fichiers en le virtualisant. J'ai simulé le serveur physique avec une VM (sans VMware Tools, carte réseau Intel classique, disque NVMe), relevé toute sa configuration avec un script, capturé le disque à chaud avec Disk2vhd, converti l'image avec StarWind V2V, puis redémarré le serveur dans une nouvelle VM avec un matériel différent. **Le serveur a gardé son nom, ses comptes, ses partages et son adresse IP.**

## Ce que ce projet montre

- **Préparer une migration** : inventaire scripté de la configuration avant et après, pour comparer objectivement.
- **Capturer et convertir** un disque système (image Disk2vhd → disque VMware) en gardant le même firmware (UEFI).
- **Gérer le changement de matériel** : nouveau contrôleur disque, carte réseau absente après la migration, installation des VMware Tools, adresse IP à reconfigurer, carte « fantôme ».
- **Réparer une chaîne de snapshots** cassée (identifiants CID dans les descripteurs VMware).
- **Documenter les risques** d'une vraie migration P2V : écran bleu, licence OEM, logiciel lié au matériel, source et cible allumées en même temps.

## Avant / après

| Élément | Avant (serveur « physique ») | Après (VM migrée) |
| --- | --- | --- |
| Nom, système, comptes, partages | SRV-PHYS01, Windows 10 Pro | Identiques |
| Contrôleur disque | NVMe | SATA |
| Carte réseau | Intel 82574L (1 Gbps) | vmxnet3 (10 Gbps) |
| Adresse IP | 192.168.128.10/24 | Perdue, puis rétablie à l'identique |
| Copie d'un fichier de 500 Mo | 14,3 s | 1,1 s |

Le gain de vitesse est surtout dû à la carte réseau paravirtualisée. C'est une seule mesure entre deux VM sur le même PC, donc à nuancer.

## Outils

VMware Workstation Pro 17.5 · Disk2vhd (Sysinternals) · StarWind V2V Converter · PowerShell · Gestion des disques · Gestionnaire de périphériques

## Rapport complet

Toutes les étapes, les problèmes rencontrés et leurs solutions, le tableau des risques : **[voir le rapport complet sur HackMD](https://hackmd.io/@jpgallego/HyGXttSszg)**

---

[← Retour à mes projets](../README.md)
