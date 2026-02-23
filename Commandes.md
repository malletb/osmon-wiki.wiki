# Commandes

> Dernière mise à jour : <DATE>

## Résumé
Toutes les commandes utiles réunies au même endroit.  
Certaines commandes peuvent être limitées selon ton grade ou ton métier.  
Les alias exacts peuvent varier selon plugins/mods serveur.

## Mini sommaire
- [Navigation](#navigation)
- [Homes et téléportation](#homes-et-teleportation)
- [Économie et commerce](#economie-et-commerce)
- [Social et utilitaires](#social-et-utilitaires)
- [Exemples concrets](#exemples-concrets)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Navigation
| Commande | Description |
|---|---|
| `/spawn` | Retour au spawn |
| `/warp <nom>` | Aller à une zone serveur |
| `/back` | Retour position précédente (si autorisé) |
| `/rtp` | Téléportation aléatoire (si activée) |

## Homes et téléportation
| Commande | Description |
|---|---|
| `/sethome <nom>` | Créer un home |
| `/home <nom>` | Aller au home |
| `/delhome <nom>` | Supprimer un home |
| `/tpa <joueur>` | Demander TP |
| `/tpaccept` | Accepter TP |
| `/tpdeny` | Refuser TP |

## Économie et commerce
| Commande | Description |
|---|---|
| `<COMMANDE_BALANCE>` | Voir son solde |
| `<COMMANDE_PAY>` | Payer un joueur |
| `<COMMANDE_AH_SELL>` | Mettre en vente |
| `<COMMANDE_AH_BUY>` | Acheter |
| `<COMMANDE_AH_LIST>` | Voir ses annonces |

## Social et utilitaires
| Commande | Description |
|---|---|
| `/msg <joueur> <texte>` | Message privé |
| `/r <texte>` | Répondre au dernier MP |
| `/ignore <joueur>` | Ignorer un joueur |
| `/rules` | Lire les règles |
| `/help` | Aide générale |

> 🧪 Info technique  
> Liste exacte active : `<COMMANDES_ACTIVES_SERVEUR>`.

## Exemples concrets
**Exemple : je veux aller au Nether depuis le spawn**  
`/spawn` puis `/warp nether` (si warp actif).

**Exemple : je veux vendre vite un item**  
Utilise `<COMMANDE_AH_SELL>` puis vérifie taxes dans [Economie](Economie.md).

## FAQ rapide
**Q : Une commande dit “unknown”.**  
R : Soit elle est désactivée, soit syntaxe incorrecte.

**Q : Combien de homes je peux poser ?**  
R : Selon `<LIMITES_HOMES_PAR_GRADE>`.

**Q : Pourquoi /back ne marche pas ?**  
R : Peut être désactivé en combat ou en dimension spéciale.

## Liens utiles
- [Spawn-et-Hubs](Spawn-et-Hubs.md)
- [Economie](Economie.md)
- [Depannage](Depannage.md)
