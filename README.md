# Mini Kids Planet — Prototype de démonstration

## 1. Objectif
Prototype web responsive d'une plateforme de gestion de stock et de ventes multi-boutiques pour Mini Kids Planet. Il permet de parcourir les principaux écrans depuis un ordinateur ou un téléphone, sans installation ni serveur.

## 2. Démarrage
1. Décompresser l'archive.
2. Ouvrir `index.html` dans un navigateur récent.
3. Choisir un profil de démonstration et saisir le mot de passe correspondant.

### Comptes de démonstration
| Profil | Mot de passe |
|---|---|
| Administration centrale | `ADMIN2026` |
| Vendeur 1 | `V1-2026` |
| Vendeur 2 | `V2-2026` |

Ces comptes sont uniquement des exemples. Ne pas utiliser ces mots de passe en production.

## 3. Fonctionnalités incluses dans le prototype
- Connexion simulée avec trois profils.
- Navigation distincte entre l'administration centrale et l'espace vendeur.
- Tableau de bord avec indicateurs calculés à partir des données de démonstration.
- Enregistrement d'arrivages (référence, date, fournisseur, produit, quantité).
- Catalogue produits (SKU, catégorie, prix en MAD, tailles, couleurs et stock).
- Affectation de quantités à une boutique.
- Création de boutiques de démonstration.
- Enregistrement de ventes par boutique et par canal (magasin / en ligne).
- Historique des ventes et synthèse simple par boutique.
- Interface responsive pour mobile et ordinateur.
- Persistance locale dans `localStorage` du navigateur.

## 4. Parcours métier cible
1. L'administration enregistre un arrivage fournisseur.
2. Les produits sont créés ou mis à jour dans le catalogue central.
3. L'administration attribue une quantité à une boutique vendeuse.
4. Le vendeur enregistre les ventes physiques ou en ligne.
5. Les stocks et les rapports doivent être recalculés de manière cohérente.
6. L'administration suit l'activité globale et compare les boutiques.

## 5. Points restant à faire avant une vraie mise en production

### Priorité 0 — Fiabilité fonctionnelle
- [ ] Définir le modèle de stock exact : stock central, stock attribué, stock réservé, stock vendu, retours et ajustements.
- [ ] Décrémenter automatiquement le stock disponible lors d'une vente et empêcher les ventes au-delà du stock.
- [ ] Empêcher qu'une affectation dépasse le stock central disponible.
- [ ] Définir les règles d'annulation, remboursement, retour et échange.
- [ ] Ajouter la gestion des variantes réelles (une ligne de stock par SKU / taille / couleur).
- [ ] Garantir la cohérence des totaux entre stock central, boutiques et ventes.

### Priorité 1 — Backend, comptes et sécurité
- [ ] Créer une API backend et une base de données centralisée.
- [ ] Remplacer la connexion simulée par une authentification sécurisée (hash des mots de passe, sessions, réinitialisation).
- [ ] Mettre en place les rôles et autorisations : administrateur, responsable boutique, vendeur.
- [ ] Isoler les données de chaque boutique côté serveur.
- [ ] Ajouter journal d'audit : utilisateur, date, opération, ancienne et nouvelle valeur.
- [ ] Ne jamais conserver de mots de passe ou secrets dans le code front-end.

### Priorité 2 — Vente en ligne et intégrations
- [ ] Créer la vitrine publique et les fiches produits consultables par les clients.
- [ ] Ajouter panier, commande, confirmation et suivi de commande.
- [ ] Intégrer une passerelle de paiement et gérer les notifications de paiement.
- [ ] Définir livraison, frais, zones desservies et suivi transporteur.
- [ ] Synchroniser les commandes web avec les stocks des boutiques.
- [ ] Prévoir l'import/export CSV ou Excel des produits, arrivages, stocks et ventes.

### Priorité 3 — Pilotage et qualité
- [ ] Ajouter filtres par période, boutique, canal, produit et statut.
- [ ] Produire des rapports journaliers et mensuels exportables.
- [ ] Ajouter alertes de stock faible et notifications d'opérations.
- [ ] Ajouter pagination, recherche et tri sur les grands tableaux.
- [ ] Écrire tests unitaires, tests API et tests de parcours utilisateur.
- [ ] Tester les règles de concurrence (deux ventes simultanées sur la dernière unité).
- [ ] Mettre en place sauvegardes, supervision, journalisation et procédure de restauration.

### Priorité 4 — Déploiement
- [ ] Choisir et configurer l'hébergement du front-end et du backend.
- [ ] Configurer le nom de domaine et HTTPS.
- [ ] Préparer environnements développement, test et production.
- [ ] Configurer CI/CD et stratégie de migration de base de données.
- [ ] Faire une recette métier avec de vraies données de test non sensibles.
- [ ] Définir support, maintenance, sauvegarde et politique de confidentialité.

## 6. Limites connues de cette archive
- Il s'agit d'un prototype front-end local, pas d'un système commercial complet.
- Les données sont stockées dans le navigateur courant : elles ne sont pas partagées entre utilisateurs, appareils ou boutiques.
- La connexion est simulée et ne constitue pas une sécurité réelle.
- Les actions d'arrivage, d'affectation et de vente illustrent le parcours mais ne réalisent pas encore une comptabilité de stock complète.
- Les valeurs d'exemple sont fictives.
- L'interface utilise une police distante facultative ; le fonctionnement de base reste accessible si elle ne charge pas.

## 7. Structure
- `index.html` : structure de l'application.
- `styles.css` : styles et responsive design.
- `app.js` : données fictives, navigation et interactions.
- `README.md` : description, comptes de démo et backlog restant.

## 8. Prochaine étape recommandée
Valider les règles métier de stock et de variantes avant de construire le backend. C'est le socle qui évitera les écarts entre les quantités reçues, attribuées, vendues et disponibles.
