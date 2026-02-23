# Depannage

> Dernière mise à jour : <DATE>

## Résumé
Page de secours pour résoudre les problèmes les plus courants.  
Connexion, crash, conflits de mods, lags FPS et problèmes de chunks.  
Suis les étapes dans l’ordre pour éviter les faux diagnostics.

## Mini sommaire
- [Connexion impossible](#connexion-impossible)
- [Crashes au lancement](#crashes-au-lancement)
- [Performances et lag](#performances-et-lag)
- [Erreurs fréquentes](#erreurs-frequentes)
- [Procédure de ticket](#procedure-de-ticket)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Connexion impossible
Checklist :
1. Vérifie IP `<IP_SERVEUR>`.
2. Vérifie version `<VERSION>`.
3. Vérifie loader Fabric `<VERSION_FABRIC>`.
4. Vérifie le pack mods exact.
5. Redémarre launcher + PC.

Message courant :
- `Connection timed out` : serveur down ou réseau local.
- `Incompatible mod set` : mod manquant/en trop.
- `Failed to verify username` : souci session Mojang/Microsoft.

## Crashes au lancement
- Supprime `logs/latest.log` puis relance pour log propre.
- Vérifie la version Java `<VERSION_JAVA_RECOMMANDEE>`.
- Réinstalle le modpack proprement.
- Désactive shaders/resource packs lourds.
- Teste sans mods additionnels perso.

> ⚠️ Attention  
> N’ajoute pas de mods “optimisation” non validés par le serveur.

## Performances et lag
| Symptôme | Cause probable | Action |
|---|---|---|
| FPS faible | GPU saturé | Baisser graphismes/chunks |
| Freeze ponctuel | RAM/GC | Ajuster RAM (`<RAM_RECOMMANDEE>`) |
| Entités qui téléportent | Ping élevé | Vérifier réseau et distance serveur |
| Chunks lents | CPU/IO | Réduire simulation distance |

Réglages recommandés :
- Chunks : 8-10
- Simulation : 6-8
- Particules : Reduced
- Clouds : OFF si besoin

> ✅ Astuce  
> Ferme navigateur + overlays quand tu joues en moddé.

## Erreurs fréquentes
**Erreur : “OutOfMemoryError”**  
Action : augmente RAM allouée, mais reste dans une plage raisonnable.

**Erreur : “Mixin apply failed”**  
Action : conflit de mods, pack local incorrect.

**Erreur : écran noir après lancement**  
Action : met à jour drivers GPU + retire shaders.

**Erreur : chunks invisibles**  
Action : `F3+A`, puis reconnexion.

## Procédure de ticket
Envoie dans `<CANAL_SUPPORT>` :
1. Message d’erreur exact.
2. `latest.log`.
3. Capture d’écran.
4. Liste de modifications perso.
5. Heure du problème.

## FAQ rapide
**Q : Le serveur est en maintenance ?**  
R : Vérifie `<CANAL_STATUS_SERVEUR>`.

**Q : Je crash juste en entrant dans une zone.**  
R : Probable conflit textures/chunk, vide cache pack et reteste.

**Q : Le problème revient toujours.**  
R : Ouvre un ticket complet avec logs.

## Liens utiles
- [Infos-Techniques](Infos-Techniques.md)
- [FAQ](FAQ.md)
- [Contribuer](Contribuer.md)
