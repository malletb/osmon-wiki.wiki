# Changelog

> Dernière mise à jour : <DATE>

## Résumé
Cette page centralise l’historique des changements serveur.  
Utilise le template ci-dessous pour garder un suivi propre et lisible.  
Chaque mise à jour doit être datée et classée par impact joueur.

## Mini sommaire
- [Méthode de mise à jour](#methode-de-mise-a-jour)
- [Template de release](#template-de-release)
- [Exemple de changelog](#exemple-de-changelog)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Méthode de mise à jour
1. Créer une entrée datée (`YYYY-MM-DD`).
2. Classer : `Ajouts`, `Modifications`, `Corrections`, `Équilibrage`.
3. Mettre les impacts joueurs en premier.
4. Ajouter actions requises côté joueur.
5. Lier vers pages concernées.

> 🧪 Info technique  
> Conserver un format stable permet de comparer facilement les versions.

## Template de release
```md
## [<VERSION_SERVEUR>] - <YYYY-MM-DD>

### Ajouts
- ...

### Modifications
- ...

### Corrections
- ...

### Équilibrage
- ...

### Action requise côté joueur
- Redémarrer launcher / mettre à jour modpack : <OUI_NON>
- Vérifier commandes : <DETAILS>

### Pages wiki impactées
- [NomPage](NomPage.md)
```

## Exemple de changelog
## [0.6.3] - <YYYY-MM-DD>

### Ajouts
- Nouveau hub `<NOM_HUB_NOUVEAU>`.
- Event `<NOM_EVENT>`.

### Modifications
- Ajustement des prix `<NOM_MONNAIE>`.

### Corrections
- Fix bug TP dans `<ZONE_BUG>`.

### Équilibrage
- Taux drop `<TAUX_DROP_X>` ajusté.

### Action requise côté joueur
- Mettre à jour modpack `<VERSION_MODPACK>`.

### Pages wiki impactées
- [Economie](Economie.md)
- [Spawn-et-Hubs](Spawn-et-Hubs.md)
- [Commandes](Commandes.md)

## FAQ rapide
**Q : Où voir la dernière update ?**  
R : En haut de cette page + Discord `<CANAL_ANNONCES>`.

**Q : Qui peut modifier le changelog ?**  
R : `<ROLE_AUTORISE_CHALOG>`.

**Q : Les petites modifs sont notées ?**  
R : Oui, même les hotfix.

## Liens utiles
- [Home](Home.md)
- [Infos-Techniques](Infos-Techniques.md)
- [Contribuer](Contribuer.md)
