# Monde et Dimensions

> Dernière mise à jour : <DATE>

## Résumé
Cette page détaille les règles de navigation et de construction par dimension.  
Overworld, Nether et End peuvent avoir des restrictions différentes.  
Lis-la avant de lancer un gros projet.

## Mini sommaire
- [Overworld](#overworld)
- [Nether](#nether)
- [End](#end)
- [Portails et restrictions](#portails-et-restrictions)
- [Règles de construction](#regles-de-construction)
- [Exemples concrets](#exemples-concrets)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Overworld
- Dimension principale : base, farms, commerces.
- Claims/protections : `<SYSTEME_CLAIMS>`.
- World border : `<WORLD_BORDER_OVERWORLD>`.

## Nether
- Accès via hub ou portail autorisé.
- Build dangereux à proximité de portails : interdit.
- Farms autorisées : `<REGLE_FARMS_NETHER>`.
- World border : `<WORLD_BORDER_NETHER>`.

## End
- Accès conditionné : `<CONDITION_ACCES_END>`.
- Reset End : `<FREQUENCE_RESET_END>`.
- Farms Enderman/structures : `<REGLE_FARMS_END>`.
- Dragon event : `<REGLE_DRAGON>`.

> ⚠️ Attention  
> Les resets de dimension peuvent supprimer constructions non protégées.

## Portails et restrictions
| Action | Statut |
|---|---|
| Créer portail perso Overworld->Nether | `<REGLE_PORTAIL_PERSO_NETHER>` |
| Créer portail vers End | `<REGLE_PORTAIL_END>` |
| Utiliser portail du spawn | Autorisé |
| Bloquer portail avec build/piège | Interdit |

## Règles de construction
- Distance minimale entre bases : `<DISTANCE_MIN_BASES>`.
- Structures laggantes interdites : `<LISTE_STRUCTURES_INTERDITES>`.
- Redstone intensive : `<REGLE_REDSTONE>`.
- Farms automatiques : `<REGLE_FARMS_AUTO>`.

> ✅ Astuce  
> Avant gros chantier, vérifie les limites de chunks et claims.

## Exemples concrets
**Exemple : comment aller au Nether depuis le spawn**  
1. Fais `/spawn`.  
2. Dirige-toi vers le hub dimensions.  
3. Entre dans le portail “Nether” ou fais `/warp nether`.

**Exemple : je veux construire une farm en End**  
1. Vérifie si l’End est reset régulièrement.  
2. Place la structure en zone autorisée.  
3. Évite les designs connus pour lag massif.

## FAQ rapide
**Q : Mon portail perso ne fonctionne pas.**  
R : Vérifie la règle `<REGLE_PORTAIL_PERSO_NETHER>`.

**Q : L’End a été reset, je fais quoi ?**  
R : Consulte [Changelog](Changelog.md) et demande compensation si prévue.

**Q : Je peux claim dans toutes les dimensions ?**  
R : Selon `<REGLE_CLAIMS_DIMENSIONS>`.

## Liens utiles
- [Spawn-et-Hubs](Spawn-et-Hubs.md)
- [Regles](Regles.md)
- [Depannage](Depannage.md)
