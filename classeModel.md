@startuml SIGIH_Diagramme_Global_Reduit

title SIGIH - Diagramme global de classes de conception (version 1 réduite)

skinparam classAttributeIconSize 0
skinparam packageStyle rectangle
hide empty members

' ============================================================
' M1 - ADMINISTRATION ET SECURITE
' ============================================================

package "M1 - Administration et securite" {

    enum Role {
        ADMINISTRATEUR
        DIRECTION_GERANT
        RESPONSABLE_PRODUCTION_STOCK
        COMMERCIAL_COMPTABLE
    }

    class Utilisateur {
        - id : UUID
        - identifiant : String
        - nom : String
        - prenom : String
        - email : String [0..1]
        - telephone : String [0..1]
        - mot_de_passe_hash : String
        - role : Role
        - actif : Boolean
        - changement_mdp_obligatoire : Boolean
        - date_creation : DateTime
        - date_derniere_connexion : DateTime [0..1]
        + verifierIdentifiants() : Boolean
        + changerMotDePasse() : void
        + activer() : void
        + desactiver() : void
    }

    class AuthentificationService {
        + authentifier() : Utilisateur
        + rafraichirSession() : void
        + deconnecter() : void
        + changerMotDePasse() : void
    }

    class GestionUtilisateurService {
        + creerUtilisateur() : Utilisateur
        + activerUtilisateur() : void
        + desactiverUtilisateur() : void
        + listerUtilisateurs() : List
    }

    class AutorisationService {
        + verifierPermission() : Boolean
        + filtrerChampsSelonRole() : void
    }
}

' ============================================================
' M2 - PRODUITS ET NOMENCLATURES
' ============================================================

package "M2 - Produits et nomenclatures" {

    class Modele {
        - id : UUID
        - reference : String
        - nom : String
        - description : String [0..1]
        - actif : Boolean
        - date_creation : DateTime
        - date_modification : DateTime
        + creer() : void
        + modifier() : void
        + activer() : void
        + desactiver() : void
        + estFabricable() : Boolean
    }

    class VarianteModele {
        - id : UUID
        - taille : String
        - couleur : String
        - reference_variante : String
        + creer() : void
        + modifier() : void
        + supprimer() : void
        + estUtilisee() : Boolean
    }

    class Nomenclature {
        - id : UUID
        - date_creation : DateTime
        - date_modification : DateTime
        + ajouterLigne() : void
        + modifierLigne() : void
        + supprimerLigne() : void
    }

    class LigneNomenclature {
        - id : UUID
        - quantite_necessaire : Decimal
        + modifierQuantite() : void
    }

    class GestionModeleService {
        + creerModele() : Modele
        + modifierModele() : void
        + activerModele() : void
        + desactiverModele() : void
        + consulterCatalogue() : List
    }

    class GestionVarianteService {
        + creerVariante() : VarianteModele
        + modifierVariante() : void
        + supprimerVariante() : void
    }

    class GestionNomenclatureService {
        + ajouterLigne() : LigneNomenclature
        + modifierLigne() : void
        + supprimerLigne() : void
        + consulterNomenclature() : Nomenclature
    }
}

' ============================================================
' M3 - GESTION DES STOCKS
' ============================================================

package "M3 - Gestion des stocks" {

    enum TypeArticle {
        MATIERE_PREMIERE
        PRODUIT_FINI
    }

    enum TypeMouvementStock {
        ENTREE_MANUELLE
        ENTREE_PRODUCTION
        SORTIE_PRODUCTION
        SORTIE_VENTE
        AJUSTEMENT_POSITIF
        AJUSTEMENT_NEGATIF
    }

    enum OrigineMouvement {
        ORDRE_FABRICATION
        COMMANDE_CLIENT
        MANUEL
    }

    class ArticleStock {
        - id : UUID
        - reference : String
        - designation : String
        - type_article : TypeArticle
        - unite_stock : String
        - quantite_en_stock : Decimal
        - seuil_alerte : Decimal
        - actif : Boolean
        - date_creation : DateTime
        + modifierSeuil() : void
        + activer() : void
        + desactiver() : void
        + estEnAlerte() : Boolean
    }

    class MouvementStock {
        - id : UUID
        - type_mouvement : TypeMouvementStock
        - quantite : Decimal
        - quantite_avant : Decimal
        - quantite_apres : Decimal
        - date_mouvement : DateTime
        - motif : String [0..1]
        - origine : OrigineMouvement
        - origine_id : UUID [0..1]
        - origine_reference : String [0..1]
    }

    class GestionArticleStockService {
        + creerArticle() : ArticleStock
        + modifierArticle() : void
        + activerArticle() : void
        + desactiverArticle() : void
    }

    class MouvementStockService {
        + enregistrerEntreeManuelle() : void
        + enregistrerAjustement() : void
        + enregistrerSortieProduction() : void
        + enregistrerEntreeProduction() : void
        + enregistrerSortieVente() : void
        + verifierStockSuffisant() : Boolean
    }

    class ConsultationStockService {
        + consulterStock() : List
        + consulterHistorique() : List
        + listerArticlesEnAlerte() : List
    }
}

' ============================================================
' M4 - PRODUCTION
' ============================================================

package "M4 - Production" {

    enum StatutOrdreFabrication {
        PLANIFIE
        EN_COURS
        TERMINE
        ANNULE
    }

    class OrdreFabrication {
        - id : UUID
        - reference : String
        - date_creation : DateTime
        - date_echeance : Date
        - statut : StatutOrdreFabrication
        - observation : String [0..1]
        - date_lancement : DateTime [0..1]
        - date_cloture : DateTime [0..1]
        + creer() : void
        + modifier() : void
        + lancer() : void
        + cloturer() : void
        + annuler() : void
    }

    class LigneOrdreFabrication {
        - id : UUID
        - quantite_prevue : Integer
        - quantite_produite : Integer [0..1]
        + modifierQuantitePrevue() : void
        + enregistrerQuantiteProduite() : void
    }

    class ConsommationMatiere {
        - id : UUID
        - quantite_prevue : Decimal
        - quantite_reelle : Decimal
        + declarerConsommation() : void
        + calculerEcart() : Decimal
        + calculerEcartPourcentage() : Decimal
    }

    class GestionOrdreFabricationService {
        + creerOrdre() : OrdreFabrication
        + modifierOrdre() : void
        + lancerOrdre() : void
        + cloturerOrdre() : void
        + annulerOrdre() : void
    }

    class CalculBesoinMatiereService {
        + calculerBesoins() : List
        + verifierDisponibilite() : Boolean
    }

    class GestionConsommationService {
        + declarerConsommation() : void
        + comparerPrevuReel() : List
    }
}

' ============================================================
' M5 - VENTES ET FACTURATION
' ============================================================

package "M5 - Ventes et facturation" {

    enum StatutCommandeClient {
        BROUILLON
        CONFIRMEE
        LIVREE
        ANNULEE
    }

    enum StatutFacture {
        EMISE
        PARTIELLEMENT_PAYEE
        PAYEE
        ANNULEE
    }

    enum ModePaiement {
        ESPECES
        VIREMENT
        CHEQUE
        MOBILE_MONEY
        AUTRE
    }

    enum StatutPaiement {
        ENREGISTRE
        ANNULE
    }

    class Client {
        - id : UUID
        - reference : String
        - nom : String
        - prenom : String [0..1]
        - raison_sociale : String [0..1]
        - telephone : String
        - email : String [0..1]
        - adresse : String
        - actif : Boolean
        - date_creation : DateTime
        + creer() : void
        + modifier() : void
        + activer() : void
        + desactiver() : void
    }

    class CommandeClient {
        - id : UUID
        - reference : String
        - date_commande : DateTime
        - date_livraison_prevue : Date
        - adresse_livraison : String
        - montant_total_ht : Montant
        - statut : StatutCommandeClient
        - observation : String [0..1]
        - date_livraison_reelle : Date [0..1]
        + creer() : void
        + modifier() : void
        + calculerTotal() : Montant
        + verifierDisponibiliteStock() : Boolean
        + confirmer() : void
        + livrer() : void
        + annuler() : void
    }

    class LigneCommandeClient {
        - id : UUID
        - quantite_commandee : Integer
        - prix_unitaire_ht : Montant
        - montant_ligne_ht : Montant
        + calculerMontantLigne() : Montant
        + modifierQuantiteEtPrix() : void
    }

    class Facture {
        - id : UUID
        - reference : String
        - date_emission : Date
        - date_echeance : Date
        - montant_ht : Montant
        - taux_tva : Decimal
        - montant_tva : Montant
        - montant_ttc : Montant
        - montant_paye : Montant
        - statut : StatutFacture
        + calculerMontants() : void
        + calculerSoldeRestant() : Montant
        + mettreAJourStatut() : void
        + estEnRetard() : Boolean
        + annuler() : void
    }

    class Paiement {
        - id : UUID
        - reference : String
        - date_paiement : Date
        - montant : Montant
        - mode_paiement : ModePaiement
        - reference_transaction : String [0..1]
        - observation : String [0..1]
        - statut : StatutPaiement
        - date_enregistrement : DateTime
        + enregistrer() : void
        + annuler() : void
    }

    class GestionClientService {
        + creerClient() : Client
        + modifierClient() : void
        + activerClient() : void
        + desactiverClient() : void
    }

    class GestionCommandeClientService {
        + creerCommande() : CommandeClient
        + modifierCommande() : void
        + confirmerCommande() : void
        + livrerCommande() : void
        + annulerCommande() : void
    }

    class GestionFacturationService {
        + emettreFacture() : Facture
        + annulerFacture() : void
        + enregistrerPaiement() : Paiement
        + annulerPaiement() : void
        + listerImpayes() : List
    }

    class FacturePdfService {
        + genererPdf() : Fichier
    }
}

' ============================================================
' TABLEAU DE BORD (ECRAN TRANSVERSAL)
' ============================================================

package "Tableau de bord" {

    class TableauDeBordService {
        + calculerBlocStockProduction() : Indicateurs
        + calculerBlocVentes() : Indicateurs
        + afficherTableauDeBord() : Indicateurs
    }
}

' ============================================================
' RELATIONS M1
' ============================================================

Utilisateur "0..*" --> "1" Role : possède

AuthentificationService ..> Utilisateur
GestionUtilisateurService ..> Utilisateur
AutorisationService ..> Utilisateur
AutorisationService ..> Role

' ============================================================
' RELATIONS M2
' ============================================================

Modele "1" *-- "0..*" VarianteModele
Modele "1" *-- "1" Nomenclature
Nomenclature "1" *-- "0..*" LigneNomenclature

GestionModeleService ..> Modele
GestionVarianteService ..> VarianteModele
GestionNomenclatureService ..> Nomenclature
GestionNomenclatureService ..> LigneNomenclature

' ============================================================
' RELATIONS M3
' ============================================================

ArticleStock "1" -- "0..*" MouvementStock
ArticleStock "0..*" --> "1" TypeArticle
MouvementStock "0..*" --> "1" TypeMouvementStock
MouvementStock "0..*" --> "1" OrigineMouvement
Utilisateur "1" -- "0..*" MouvementStock : effectue

GestionArticleStockService ..> ArticleStock
MouvementStockService ..> MouvementStock
MouvementStockService ..> ArticleStock
ConsultationStockService ..> ArticleStock
ConsultationStockService ..> MouvementStock

' ============================================================
' RELATIONS M4
' ============================================================

OrdreFabrication "1" *-- "1..*" LigneOrdreFabrication
OrdreFabrication "1" *-- "0..*" ConsommationMatiere
OrdreFabrication "0..*" --> "1" StatutOrdreFabrication
Utilisateur "1" -- "0..*" OrdreFabrication : crée

GestionOrdreFabricationService ..> OrdreFabrication
GestionOrdreFabricationService ..> LigneOrdreFabrication
CalculBesoinMatiereService ..> OrdreFabrication
CalculBesoinMatiereService ..> Nomenclature
GestionConsommationService ..> ConsommationMatiere

' ============================================================
' RELATIONS M5
' ============================================================

Client "1" -- "0..*" CommandeClient
CommandeClient "1" *-- "1..*" LigneCommandeClient
CommandeClient "0..*" --> "1" StatutCommandeClient
Utilisateur "1" -- "0..*" CommandeClient : crée

CommandeClient "1" -- "0..*" Facture : facturée par
Facture "0..*" --> "1" StatutFacture
Utilisateur "1" -- "0..*" Facture : émet

Facture "1" -- "0..*" Paiement
Paiement "0..*" --> "1" ModePaiement
Paiement "0..*" --> "1" StatutPaiement
Utilisateur "1" -- "0..*" Paiement : enregistre

GestionClientService ..> Client
GestionCommandeClientService ..> CommandeClient
GestionCommandeClientService ..> LigneCommandeClient
GestionFacturationService ..> Facture
GestionFacturationService ..> Paiement
FacturePdfService ..> Facture
FacturePdfService ..> LigneCommandeClient

' ============================================================
' DEPENDANCES INTERMODULES
' ============================================================

' M2 vers M3 : une variante possède son article produit fini ; une ligne de nomenclature cible une matière
VarianteModele "1" -- "1" ArticleStock : article produit fini
LigneNomenclature "0..*" --> "1" ArticleStock : matière

' M2 vers M4 : un ordre porte sur un modèle et ses variantes
OrdreFabrication "0..*" --> "1" Modele
LigneOrdreFabrication "0..*" --> "1" VarianteModele

' M3 vers M4 : consommation de matières
ConsommationMatiere "0..*" --> "1" ArticleStock

' M2 vers M5 : une ligne de commande cible une variante
LigneCommandeClient "0..*" --> "1" VarianteModele

' M4 / M5 vers M3 : mouvements automatiques (origine = document)
OrdreFabrication ..> MouvementStock : SORTIE_PRODUCTION\nENTREE_PRODUCTION
CommandeClient ..> MouvementStock : SORTIE_VENTE

GestionConsommationService ..> MouvementStockService
GestionOrdreFabricationService ..> MouvementStockService
GestionOrdreFabricationService ..> CalculBesoinMatiereService
GestionCommandeClientService ..> MouvementStockService
GestionCommandeClientService ..> ConsultationStockService

' Facturation : une facture porte sur une commande livrée
GestionFacturationService ..> CommandeClient

' Tableau de bord : lecture seule
TableauDeBordService ..> ArticleStock
TableauDeBordService ..> OrdreFabrication
TableauDeBordService ..> CommandeClient
TableauDeBordService ..> Facture
TableauDeBordService ..> Utilisateur

' Autorisation : appliquée par tous les services
GestionModeleService ..> AutorisationService
GestionArticleStockService ..> AutorisationService
GestionOrdreFabricationService ..> AutorisationService
GestionCommandeClientService ..> AutorisationService
GestionFacturationService ..> AutorisationService
TableauDeBordService ..> AutorisationService

' ============================================================
' REGLES METIER TRANSVERSALES
' ============================================================

note right of Utilisateur
  Quatre rôles prédéfinis ; un seul rôle par utilisateur,
  attribué à la création et jamais modifiable.

  L'administrateur crée les comptes et peut ensuite
  uniquement les activer ou les désactiver.

  Changement du mot de passe initial obligatoire
  à la première connexion. Aucune récupération prévue.

  Les permissions sont contrôlées côté serveur.
end note

note right of Modele
  Une seule nomenclature par modèle, commune
  à toutes les variantes.

  Aucune suppression de modèle : désactivation seulement.

  Un modèle est fabricable s'il est actif, possède
  au moins une variante et une ligne de nomenclature.
end note

note right of VarianteModele
  Chaque variante crée automatiquement un ArticleStock
  de type PRODUIT_FINI. Modification et suppression
  possibles seulement si la variante n'a jamais été utilisée.
end note

note right of ArticleStock
  La quantité en stock n'est modifiée que par
  un MouvementStock et ne devient jamais négative.

  Aucune réservation de stock.

  En alerte si seuil_alerte > 0 et
  quantite_en_stock <= seuil_alerte.
end note

note right of MouvementStock
  Immuable : jamais modifié ni supprimé.
  Horodaté, rattaché à un utilisateur et à une origine.
  Motif obligatoire pour un ajustement.
end note

note right of OrdreFabrication
  PLANIFIE -> EN_COURS (lancement : matières disponibles)
  PLANIFIE -> ANNULE
  EN_COURS -> TERMINE (clôture)

  Le lancement ne crée aucun mouvement de stock.
  Les consommations déclarées sortent les matières du stock.
  La clôture ajoute les produits finis au stock.
end note

note right of ConsommationMatiere
  Créée au lancement avec la quantité prévue figée.
  Les déclarations s'additionnent dans quantite_reelle
  et ne sont ni modifiables ni supprimables.
end note

note right of CommandeClient
  BROUILLON -> CONFIRMEE (stock suffisant)
  CONFIRMEE -> LIVREE (livraison totale, stock revérifié)
  BROUILLON ou CONFIRMEE -> ANNULEE

  Pas de bon de livraison ni de livraison partielle.
end note

note right of Facture
  Émise uniquement pour une commande livrée ; une seule
  facture non annulée par commande.

  Immuable après émission. Annulable seulement
  si aucun paiement n'est enregistré.

  TVA = arrondi demi-supérieur de HT x taux / 100,
  calculé une seule fois sur le total.
end note

note right of Paiement
  Saisi manuellement, jamais modifié : une erreur
  se corrige par annulation puis nouvelle saisie.

  Montant cumulé jamais supérieur au TTC de la facture.
  Aucune vérification bancaire ou Mobile Money.
end note

note as NoteGlobale
  Diagramme global des cinq modules SIGIH (version 1 réduite)
  et du tableau de bord.

  Flux couvert : modèle -> nomenclature -> stock de matières
  -> ordre de fabrication -> produit fini en stock
  -> commande client -> livraison -> facture -> paiement.

  Le client n'est pas un utilisateur du système : c'est une donnée.
  Aucun journal d'audit : la traçabilité repose sur les
  mouvements de stock et les champs de création.
end note

@enduml