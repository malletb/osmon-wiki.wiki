# Shops et Echanges

> Dernière mise à jour : <DATE>

## Résumé
Ici tu apprends à acheter, vendre et échanger sans te faire avoir.  
La page couvre shop blocks, marché global, et bonnes pratiques anti-arnaque.  
Le commerce propre protège l’économie du serveur.

## Mini sommaire
- [Systèmes de vente](#systemes-de-vente)
- [Créer une offre](#creer-une-offre)
- [Sécurité anti-arnaque](#securite-anti-arnaque)
- [Commandes utiles](#commandes-utiles)
- [Exemples concrets](#exemples-concrets)
- [FAQ rapide](#faq-rapide)
- [Liens utiles](#liens-utiles)

## Systèmes de vente
- Shop block / chest shop : `<SYSTEME_SHOP_BLOCK>`.
- Marché global : `<SYSTEME_MARCHE_GLOBAL>`.
- Trade direct : `<COMMANDE_TRADE>` ou échange manuel.
- Hôtel des ventes : `<SYSTEME_AH>` (si actif).

## Créer une offre
1. Vérifie le prix moyen (`/market price <item>` ou équivalent).
2. Fixe un prix compétitif.
3. Vérifie taxes/frais.
4. Publie dans la bonne catégorie.
5. Indique quantité et qualité clairement.

| Type d’offre | Bon réflexe |
|---|---|
| Ressource brute | Vendre en lots standards |
| Item rare | Ajouter preuve (screen, stats) |
| Service | Définir délai + conditions |

## Sécurité anti-arnaque
- Toujours confirmer quantité et prix avant validation.
- Évite les échanges hors système sécurisé.
- Garde captures d’écran en cas de litige.
- Signale toute tentative d’arnaque dans `<CANAL_REPORT_TRADE>`.

> ⚠️ Attention  
> “Drop au sol puis je paye” = scénario à risque élevé.

## Commandes utiles
| Commande | Utilité |
|---|---|
| `<COMMANDE_AH_SELL>` | Mettre un item en vente |
| `<COMMANDE_AH_BUY>` | Acheter une offre |
| `<COMMANDE_AH_LIST>` | Voir tes annonces |
| `<COMMANDE_TRADE>` | Trade sécurisé entre joueurs |
| `<COMMANDE_PRIX>` | Vérifier prix repère |

## Exemples concrets
**Exemple : comment vendre un item**  
1. Ouvre le marché (`<COMMANDE_AH_SELL>`).  
2. Place l’item.  
3. Définit prix + durée.  
4. Confirme et vérifie l’annonce publiée.

**Exemple : échange sécurisé entre joueurs**  
1. Lance `<COMMANDE_TRADE> <joueur>`.  
2. Chaque joueur place ses items.  
3. Double validation avant confirmation finale.

> ✅ Astuce  
> Affiche un prix légèrement sous la moyenne pour vendre vite.

## FAQ rapide
**Q : Mon annonce a disparu.**  
R : Vérifie la durée, les logs marché et les taxes impayées.

**Q : Je peux annuler une vente ?**  
R : Oui selon `<REGLE_ANNULATION_VENTE>`.

**Q : Qui tranche les litiges ?**  
R : Staff commerce `<ROLE_STAFF_COMMERCE>`.

## Liens utiles
- [Economie](Economie.md)
- [Regles](Regles.md)
- [Contribuer](Contribuer.md)
