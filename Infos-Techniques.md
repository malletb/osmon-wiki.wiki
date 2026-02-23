# Infos Techniques

> Dernière mise à jour : <DATE>

## Résumé
Cette page regroupe tout le nécessaire pour installer correctement le serveur moddé.  
Tu y trouves les versions exactes, la méthode d’installation et les réglages perf.  
Si ça plante, commence ici puis enchaîne avec [Depannage](Depannage.md).

## Mini sommaire
- [Configuration officielle](#configuration-officielle)
- [Installation rapide](#installation-rapide)
- [Performances conseillées](#performances-conseillees)
- [Compatibilité et conflits](#compatibilite-et-conflits)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Configuration officielle
| Élément | Valeur |
|---|---|
| Minecraft | `<VERSION>` |
| Loader | `Fabric <VERSION_FABRIC>` |
| Modpack | `<NOM_MODPACK> <VERSION_MODPACK>` |
| Java | `<VERSION_JAVA_RECOMMANDEE>` |
| IP serveur | `<IP_SERVEUR>` |

> 🧪 Info technique  
> Tout écart de version peut provoquer un refus de connexion ou un crash au lancement.

## Installation rapide
1. Installe Java `<VERSION_JAVA_RECOMMANDEE>`.
2. Installe le launcher `<LAUNCHER_RECOMMANDE>`.
3. Importe le modpack `<NOM_MODPACK>`.
4. Vérifie que Fabric est actif.
5. Ajoute l’IP `<IP_SERVEUR>`.
6. Lance une première fois en solo pour précharger les mods.
7. Rejoins le serveur.

## Performances conseillées
| Profil PC | RAM allouée | Distance chunks | Détails |
|---|---|---|---|
| Minimum | `<RAM_MIN>` | 6-8 | Particules réduites |
| Recommandé | `<RAM_RECOMMANDEE>` | 10-12 | Fluide pour la plupart des zones |
| Confort | `<RAM_CONFORT>` | 14+ | Pour events et exploration |

Réglages utiles :
- `Graphics` : Fast/Fancy selon ton GPU.
- `Simulation Distance` : 6-8 en cas de lag.
- `Entity shadows` : OFF si FPS instable.

> ⚠️ Attention  
> Trop de RAM peut aussi dégrader les performances (GC plus lourd).

## Compatibilité et conflits
- Mods client interdits : `<MODS_INTERDITS>`.
- Mods autorisés : `<MODS_AUTORISES>`.
- Shader packs : `<STATUS_SHADERPACKS>`.
- Resource packs lourds : à tester en local avant serveur.
- Mod inconnu : utilise `<MOD_X>` (à confirmer).

## FAQ rapide
**Q : CurseForge ou Prism Launcher ?**  
R : Les deux fonctionnent si la version et le loader matchent.

**Q : “Incompatible mod set” ?**  
R : Ton dossier `mods` ne correspond pas au pack serveur.

**Q : Je dois mettre Java 17 ou 21 ?**  
R : Utilise uniquement `<VERSION_JAVA_RECOMMANDEE>`.

## Liens utiles
- [Getting-Started](Getting-Started.md)
- [Depannage](Depannage.md)
- [Commandes](Commandes.md)
