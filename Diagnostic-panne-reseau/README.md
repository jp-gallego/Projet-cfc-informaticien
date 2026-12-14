# Diagnostic d'une panne réseau avec le modèle OSI

> **Jean-Pierre Gallego Santillan** · Apprenti informaticien CFC (1re année) · Octobre 2026

**Mots-clés :** `Dépannage` `Modèle OSI` `GNS3` `Cisco IOS` `DNS` `ping` `traceroute` `Fiche d'intervention`

> [!NOTE]
> **En bref** : un utilisateur appelle : « Je n'accède plus au réseau. » Sur une maquette GNS3 (2 postes, un switch, un routeur Cisco qui fait aussi serveur DNS), j'ai cherché la panne couche par couche, en partant du câble. Cause trouvée : le câble du poste avait été débranché. Après la réparation, j'ai validé tout le réseau (voisin, passerelle, serveur distant, nom DNS) et rédigé une fiche d'intervention comme pour un vrai ticket.

![Pings de PC1 pendant la panne et après la résolution](https://hackmd.io/_uploads/S1jFRT2jGx.png)
*En haut, pendant la panne : rien ne répond. En bas, après le rebranchement du câble : 5 réponses sur 5.*

## Ce que ce projet montre

- **Une méthode de diagnostic** : de la couche 1 (le câble) vers la couche 7 (le DNS), un seul changement à la fois, un test après chaque modification.
- **Lire les messages d'erreur** : « not reachable » ne veut pas dire la même chose que « Destination host unreachable » envoyé par le routeur. C'est ce qui m'a aussi permis de trouver une faute de frappe dans ma propre configuration.
- **Configurer un routeur Cisco** comme passerelle et petit serveur DNS (`ip dns server`, `ip host`).
- **Documenter une intervention** : fiche avec symptôme, priorité, cause racine, action corrective et état final.
- **Donner des recommandations** pour éviter que la panne revienne (étiquetage, rangement des câbles, documentation à jour).

## Résultat des tests

| Test depuis PC1 | Pendant la panne | Après la réparation |
| --- | --- | --- |
| Ping du voisin PC2 | Échec | OK |
| Ping de la passerelle R1 | Échec | OK |
| Trace vers le serveur distant | Non testé | OK |
| Ping par nom (`www.entreprise.lan`) | Non testé | OK, nom résolu |

## Outils

GNS3 2.2.61 · routeur Cisco · switch Ethernet GNS3 · postes VPCS

## Rapport complet

La fiche d'intervention, le raisonnement couche par couche et toutes les captures : **[voir le rapport complet sur HackMD](https://hackmd.io/@jpgallego/BJOIRT3ozx)**

---

[← Retour à mes projets](../README.md)
