# Njanga Digital — Plateforme de Social Commerce par Achat Groupé

## 0. En-tête

| | |
|---|---|
| **Titre du projet** | Pindo - Achat groupé viral inspiré du modèle Pinduoduo |
| **Auteur** | KAMDJO Félix Junior |
| **Établissement** | Ecole Polytechnique de Douala - Génie Logiciel (alternance, niveau 04) |
| **Date** | 01 juillet 2026 |
| **Version** | 0.1 - Document de cadrage, soumis pour validation |
| **Statut** | À valider par l'encadreur avant lancement du développement |

---

## 1. Présentation et contexte

L'e-commerce "à l'occidentale" (catalogue large, livraison individuelle, paiement par carte) peine à s'imposer au Cameroun : coûts logistiques élevés au kilomètre, défiance vis-à-vis du paiement en ligne, et habitude culturelle forte de l'achat en groupe ("le gros", "la tontine", "le partage de sac").

Le projet propose de partir de ce terreau culturel plutôt que de le combattre : au lieu d'importer un modèle Amazon, on s'inspire du modèle chinois **Pinduoduo** (achat groupé viral via partage social) et on l'adapte à une pratique déjà existante au Cameroun, le **njanga** (tontine), en l'appliquant à l'achat de produits de consommation courante au prix de gros.

Ce projet est réalisé dans le cadre de la formation Angular Tech Lab de l'Orange Digital Center (site d'Akwa, Douala). Il a pour objectif la conception d'un MVP (Minimum Viable Product) fonctionnel et testable, plutôt que le développement d'un produit final prêt à être déployé sur le marché.

## 2. Problème et objectifs

### 2.1 Problème

- Les ménages et petits restaurateurs camerounais paient les produits de première nécessité (riz, huile, poulet, etc.) au prix de détail, faute de pouvoir financer ou consommer un achat en gros seuls.
- Les plateformes e-commerce classiques ne résolvent ni le problème de confiance, ni celui du coût de livraison individuelle.
- Le "partage de sac" existe déjà socialement (familles, voisinage, groupes WhatsApp) mais reste informel, non outillé, sans garantie de paiement ni de logistique fiable.

### 2.2 Objectifs du MVP

- **Objectif principal** : valider qu'un groupe d'utilisateurs peut se former, payer et recevoir un produit acheté en gros via une plateforme numérique simple, sans que le porteur du projet ne détienne de stock.
- **Objectifs secondaires** :
  - Démontrer la viabilité du modèle "flux tendu" (commande au grossiste déclenchée uniquement après collecte complète des fonds).
  - Tester l'intégration Mobile Money via Orange Money comme verrou de validation de paiement.
  - Tester un réseau minimal de points relais de quartier comme alternative à la livraison individuelle.
  - Mesurer la viralité réelle (taux de partage WhatsApp, taux de complétion de groupe sous 24h).

### 2.3 Hors objectifs (pour ce MVP)

- Rentabilité ou industrialisation immédiate.
- Couverture nationale - un quartier ou une ville pilote suffit.
- Catalogue large - quelques produits suffisent à valider l'hypothèse.

## 3. Périmètre

### 3.1 Inclus dans le MVP

- Création d'un "groupe d'achat" (njanga) sur un produit catalogué.
- Génération d'un lien de partage unique par groupe.
- Paiement de la quote-part via Mobile Money (Orange Money).
- Minuteur de 24h avec annulation et remboursement automatique si le groupe n'est pas complet.
- Sélection d'un point relais parmi une liste prédéfinie.
- Notification de statut du groupe (en cours, complet, annulé, prêt pour retrait).
- Back-office minimal pour le porteur du projet (création produit, suivi des groupes, déclenchement de la commande au grossiste).

### 3.2 Exclu du MVP (pistes futures)

- Livraison à domicile individualisée.
- Système de notation / réputation des utilisateurs.
- Catalogue multi-vendeurs (plusieurs grossistes en concurrence).
- Application native (le MVP peut rester en web app / PWA).
- Gestion de stock propre, financement de stock, assurance produit.
- Programme de fidélité, cashback, parrainage rémunéré.

## 4. Utilisateurs cibles (personas)

**Persona 1 - Maman Rose, 42 ans, mère de famille, quartier Ndogbong (Douala)**
Gère le budget du foyer, fait partie de 4-5 groupes WhatsApp (famille, église, voisinage). Achète déjà en commun de manière informelle. Sait utiliser MoMo mais se méfie des sites web inconnus.

**Persona 2 - Junior, 27 ans, restaurateur de quartier ("call-box" / petit resto), Yaoundé**
Achète régulièrement en gros (huile, poulet) mais doit avancer toute la trésorerie seul. Cherche à réduire son coût d'approvisionnement et accepte de jouer le rôle de "chef de groupe" s'il y gagne une remise.

**Persona 3 - Le boutiquier de quartier ("Massa"), point relais potentiel**
Tient déjà une boutique de proximité, dispose d'un espace de stockage minimal et d'une relation de confiance avec le voisinage. Peut accepter de réceptionner les colis contre une petite commission.

**Persona 4 (secondaire) - Le grossiste partenaire (marché Mfoundi / Sandaga)**
Fournisseur déjà identifié au marché de gros, livré en un seul lot par groupe validé. N'utilise pas forcément l'app directement - peut être géré via le back-office ou par téléphone dans une première phase.

## 5. Fonctionnalités priorisées (MoSCoW)

**Must have**
- Création et consultation d'un groupe d'achat
- Partage du lien de groupe (export vers WhatsApp)
- Paiement de la quote-part via Mobile Money
- Minuteur 24h + remboursement automatique en cas d'échec
- Sélection d'un point relais
- Back-office : créer un produit, suivre les groupes, marquer une commande "envoyée au grossiste"

**Should have**
- Notifications (SMS ou push) de changement de statut du groupe
- Historique des achats de l'utilisateur
- Indicateur visuel de progression du groupe (ex. "3/5 places prises")

**Could have**
- Page "groupes près de chez moi"
- Partage automatique pré-rempli (texte type pour WhatsApp)
- Statistiques simples pour le porteur de projet (taux de complétion, produits les plus demandés)

**Won't have (ce MVP)**
- Paiement par carte bancaire
- Application mobile native
- Système de notation des utilisateurs ou des points relais
- Catalogue multi-vendeurs

## 6. User stories

- En tant qu'**utilisateur**, je veux créer un groupe d'achat sur un produit afin de débloquer le prix de gros.
- En tant qu'**utilisateur**, je veux partager le lien de mon groupe sur WhatsApp afin de compléter rapidement les places restantes.
- En tant qu'**utilisateur**, je veux payer ma quote-part via Mobile Money afin de valider ma participation sans manipuler d'espèces.
- En tant qu'**utilisateur**, je veux être remboursé automatiquement si le groupe n'est pas complet sous 24h afin de ne pas perdre mon argent.
- En tant qu'**utilisateur**, je veux choisir un point relais proche de chez moi afin de récupérer ma commande facilement.
- En tant que **porteur de projet (admin)**, je veux voir en temps réel l'état de chaque groupe afin de savoir quand passer commande au grossiste.
- En tant que **porteur de projet (admin)**, je veux ajouter ou retirer un produit du catalogue afin d'ajuster l'offre selon la disponibilité au marché de gros.
- En tant que **point relais**, je veux être notifié de l'arrivée d'une commande afin de préparer la remise aux participants.

## 7. Arborescence et écrans

```
Accueil
 ├─ Catalogue produits
 │   └─ Fiche produit
 │       ├─ Créer un groupe d'achat
 │       └─ Rejoindre un groupe existant (via lien)
 ├─ Mon groupe d'achat
 │   ├─ Statut / compte à rebours
 │   ├─ Liste des participants (anonymisée)
 │   ├─ Paiement (redirection OM)
 │   └─ Choix du point relais
 ├─ Mes achats (historique)
 ├─ Compte
 │   ├─ Profil / numéro de téléphone
 │   └─ Notifications
 └─ Back-office (admin uniquement)
     ├─ Gestion produits
     ├─ Suivi des groupes
     └─ Gestion points relais
```

## 8. Modèle de données (simplifié)

- **Utilisateur** : id, nom, téléphone, rôle (client / admin / relais)
- **Produit** : id, nom, description, prix unitaire détail, prix de gros, quantité par lot, nombre de places requises par groupe
- **GroupeAchat** : id, produit_id, créateur_id, statut (en cours / complet / annulé / livré), date_création, date_limite (créé + 24h), point_relais_id
- **Participation** : id, groupe_id, utilisateur_id, statut_paiement (en attente / payé / remboursé), montant
- **PointRelais** : id, nom, quartier, ville, contact, capacité
- **Transaction** : id, participation_id, opérateur (MTN/Orange), référence, statut, montant, date

*(Schéma indicatif - à affiner en base relationnelle, ex. PostgreSQL, avec contraintes d'intégrité sur les statuts.)*

## 9. Parcours utilisateur principal

1. Maman Rose ouvre l'app, trouve "Sac de riz 50kg - prix de gros, 5 places".
2. Elle crée un groupe, paie sa quote-part via MoMo.
3. Elle reçoit un lien unique et le partage dans son groupe WhatsApp familial.
4. Les places se remplissent une à une (notification de progression).
5. À 5/5 participants payés, le groupe passe en statut "complet" → commande transmise au grossiste via le back-office.
6. Le produit est livré en un seul lot au point relais choisi.
7. Chaque participant est notifié et vient récupérer sa part.
8. *(Cas d'échec)* : si à 24h le groupe n'est qu'à 3/5, le statut passe à "annulé" et chaque participant est remboursé automatiquement.

## 10. Spécifications techniques

- **Type d'application** : Web app responsive / PWA (pas de natif pour le MVP), accessible aussi bien sur smartphone bas de gamme que desktop pour le back-office.
- **Frontend** : Angular (et PWA si possible) vu le cadre de la formation.
- **Backend** : architecture en services séparés (catalogue, groupes/paiement, notifications) ou monolithe modulaire selon le temps disponible - à trancher en fonction de la contrainte de délai du MVP.
- **Base de données** : PostgreSQL (relationnel, cohérent avec les contraintes fortes sur les statuts de paiement/groupe).
- **Paiement** : intégration Orange Money (sandbox dans un premier temps).
- **Partage** : génération de lien profond + bouton de partage natif vers WhatsApp (`wa.me` / Web Share API), pas d'intégration WhatsApp Business API dans le MVP.
- **Notifications** : SMS via fournisseur local ou notifications push web, selon coût et disponibilité.
- **Hébergement** : environnement de démonstration (ex. conteneurisation Docker, déploiement simple sur VPS ou service cloud accessible depuis le Cameroun).

## 11. Exigences non fonctionnelles

- **Performance** : temps de réponse acceptable sur connexion mobile 3G/4G moyenne.
- **Fiabilité du paiement** : aucune perte de transaction - chaque paiement OM doit être tracé et réconcilié avec la participation correspondante.
- **Sécurité** : protection des données personnelles (numéro de téléphone), pas de stockage de données bancaires sensibles côté plateforme.
- **Disponibilité** : suffisante pour une phase pilote (pas d'exigence de haute disponibilité 24/7 à ce stade).
- **Accessibilité** : interface utilisable par des profils peu familiers du numérique (Persona Maman Rose) - parcours court, peu de texte, icônes claires.
- **Scalabilité** : non prioritaire pour le MVP, mais l'architecture ne doit pas interdire une montée en charge future.

## 12. Identité visuelle (UI)

- **Ton** : convivial, communautaire, rassurant - éviter un univers visuel "startup froide", privilégier une ambiance chaleureuse de marché et de partage.
- **Palette** : couleurs vives et chaleureuses (orange, vert, jaune), en écho aux marchés locaux, sans tomber dans le cliché du drapeau national.
- **Iconographie** : symboles de groupe, de panier partagé, de compte à rebours — visuellement explicites même pour un utilisateur peu lettré numériquement.
- **Langue** : français, avec vocabulaire local assumé ("njanga", "le gros") plutôt que termes e-commerce génériques.

*(Section à enrichir avec des maquettes une fois le périmètre validé - non bloquante pour la validation du cadrage.)*

## 13. Planning et jalons

| Jalon | Contenu | Échéance indicative |
|---|---|---|
| J0 | Validation du présent cadrage par l'encadreur | À définir |
| J1 | Modélisation des données + maquettes basse fidélité | +2 semaines |
| J2 | Développement back-office (gestion produit, suivi groupe) | +4 semaines |
| J3 | Développement parcours utilisateur (création/rejoindre groupe) | +6 semaines |
| J4 | Intégration paiement Mobile Money (sandbox) | +8 semaines |
| J5 | Tests pilotes avec un groupe réel restreint | +9 semaines |
| J6 | Bilan, ajustements, soutenance | +10-12 semaines |

*(À recalibrer selon le les retouts de l'encadreur)*

## 14. Livrables attendus

- Présent document de cadrage validé.
- Code source du MVP (back-office + parcours utilisateur).
- Documentation technique (architecture, modèle de données, guide d'installation).
- Jeu de données de démonstration (produits fictifs, groupes simulés).
- Rapport de test pilote (même limité à un groupe réel ou simulé).
- Support de soutenance.

## 15. Critères de réussite

- Un utilisateur peut créer un groupe, le partager, et au moins 3 autres personnes peuvent le rejoindre et payer en simulation/sandbox.
- Le mécanisme d'annulation/remboursement à 24h fonctionne correctement.
- Le back-office permet de suivre l'état de tous les groupes sans intervention manuelle en base de données.
- Le parcours est compréhensible sans explication par un utilisateur non technique (test informel avec 2-3 personnes).

## 16. Risques et plan B

| Risque | Impact | Plan B |
|---|---|---|
| Intégration OM complexe ou inaccessible en sandbox | Bloque le paiement réel | Simuler le paiement (mock) pour la démonstration, documenter l'intégration réelle comme travail futur |
| Aucun groupe ne se complète naturellement en test | Pas de validation d'usage réel | Recruter manuellement un groupe pilote (famille, camarades) pour le test |
| Manque de temps face au planning académique/alternance | Périmètre non tenu | Prioriser strictement le "Must have" du MoSCoW, repousser tout "Could have" |
| Aucun point relais réel disponible pour test | Parcours logistique non validable en conditions réelles | Simuler le point relais avec un lieu fictif ou un camarade jouant le rôle |
| Confusion entre rôle de plateforme et rôle de vendeur (responsabilité légale/financière) | Risque de mauvaise compréhension du modèle économique | Clarifier explicitement dans le document que le porteur joue un rôle d'intermédiaire technique, sans détention de stock ni d'argent au-delà de la collecte transitoire |

## 17. Annexes

- Glossaire :
  - **Njanga** : tontine traditionnelle camerounaise, ici détournée vers l'achat groupé.
  - **Flux tendu** : commande au fournisseur déclenchée uniquement après collecte complète des fonds, sans stock intermédiaire.
  - **Point relais** : lieu de proximité (boutique, domicile) servant de point de retrait collectif.
- Références : modèle Pinduoduo (Chine), pratiques locales d'achat groupé ("partage de sac", "le gros" au marché de gros).