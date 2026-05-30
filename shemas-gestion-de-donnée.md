```mermaid
erDiagram
    %% =========================================================
    %% 1. DEFINITION DES ENTITES ET LEURS ATTRIBUTS
    %% =========================================================
    
    PROPRIETAIRE {
        int Id_Proprietaire PK
    }

    CONSTRUCTEUR {
        string Nom_Constructeur
        string Adresse_Constructeur
    }

    GARAGE {
        string Nom_Garage
        string Adresse_Garage
        string Num_Registre_Commerce
        string Num_TVA
    }

    PERSONNE_PRIVEE {
        string Nom_Particulier
        string Prenom_Particulier
        string Adresse_Particulier
    }

    MODELE {
        string Code_Modele PK
        float Consommation
        float Poids
    }

    VEHICULE {
        string Num_Enregistrement PK
        string Num_Serie
        date Date_Construction
    }

    TRANSACTION {
        date Date_Transaction PK
        float Prix
    }

    %% =========================================================
    %% 2. RELATIONS ET CARDINALITES (SYNTAXE FAULKNER)
    %% =========================================================
    
    %% Un constructeur produit 0 à N modèles, un modèle est produit par 1 et 1 seul constructeur
    CONSTRUCTEUR ||--o{ MODELE : "PRODUIRE"
    
    %% Un modèle regroupe 0 à N véhicules physiques, un véhicule a 1 et 1 seul modèle
    MODELE ||--o{ VEHICULE : "ETRE_DE_MODELE"
    
    %% Réseau commercial : Many-to-Many entre Constructeurs et Garages
    CONSTRUCTEUR }o--o{ GARAGE : "TRAVAILLER_AVEC"
    
    %% Propriétaire actuel du véhicule (Toujours 1 seul propriétaire à l'instant T)
    VEHICULE ||--|| PROPRIETAIRE : "POSSEDER_ACTUELLEMENT"

    %% Héritage (Superclasse PROPRIETAIRE vers les 3 sous-classes)
    PROPRIETAIRE ||--|| CONSTRUCTEUR : "Héritage_Est_Un"
    PROPRIETAIRE ||--|| GARAGE : "Héritage_Est_Un"
    PROPRIETAIRE ||--|| PERSONNE_PRIVEE : "Héritage_Est_Un"

    %% Association Ternaire pour l'historique des Transactions (Achat/Vente)
    PROPRIETAIRE ||--o{ TRANSACTION : "Vendeur"
    PROPRIETAIRE ||--o{ TRANSACTION : "Acheteur"
    VEHICULE ||--o{ TRANSACTION : "Concerner"
```



















```mermaid
erDiagram
    %% =========================================================
    %% 1. DEFINITION DES ENTITES ET LEURS ATTRIBUTS
    %% =========================================================
    
    MEMBRE {
        int Num_Carte PK
    }

    ETUDIANT {
        string Nom_Etudiant
        string Prenom_Etudiant
        string Ecole
    }

    ADULTE {
        string Nom_Adulte
        string Prenom_Adulte
        string Profession
    }

    LIVRE {
        string ISBN PK
        string Titre
        int Annee_Parution
    }

    EDITEUR {
        string Nom_Editeur PK
        string Adresse_Editeur
    }

    EMPRUNT {
        date Date_Emprunt PK
        date Date_Retour
    }

    %% =========================================================
    %% 2. RELATIONS ET CARDINALITES (SYNTAXE FAULKNER)
    %% =========================================================
    
    %% Un éditeur publie 0 à N livres, un livre a 1 et 1 seul éditeur
    EDITEUR ||--o{ LIVRE : "PUBLIER"

    %% Héritage de la Superclasse MEMBRE (Total et Exclusif)
    MEMBRE ||--|| ETUDIANT : "Est un"
    MEMBRE ||--|| ADULTE : "Est un"

    %% Association Historique d'Emprunt (Ternaire ou Entité Associative)
    MEMBRE ||--o{ EMPRUNT : "Emprunteur"
    LIVRE ||--o{ EMPRUNT : "Concerner"
```

Une association culturelle veut gérer ses livres. Un livre est caractérisé par un code ISBN unique, un titre et une année de parution. Chaque livre possède un éditeur (nom, adresse), sachant qu'un éditeur publie plusieurs livres mais qu'un livre n'a qu'un seul éditeur.

L'association possède deux types de membres : les étudiants (nom, prénom, école) et les adultes (nom, prénom, profession). Tous les membres reçoivent un numéro de carte unique dès leur inscription.

Un membre peut emprunter plusieurs livres. Pour chaque emprunt, l'administration note la date d'emprunt et la date de retour. Un même membre peut emprunter le même livre à des dates différentes.






```mermaid
erDiagram
    %% =========================================================
    %% 1. ENCORES ET ATTRIBUTS
    %% =========================================================
    
    CLIENT {
        int Num_Client PK
    }

    ENTREPRISE {
        string Nom_Societe
        string Num_TVA
    }

    PARTICULIER {
        string Nom
        string Prenom
        string Num_Registre_National
    }

    BOX {
        int Num_Box PK
        int Capacite_m3
    }

    LOCATION {
        date Date_Debut PK
        int Num_Client FK
        int Num_Box FK
        float Tarif_Mensuel
    }

    %% =========================================================
    %% 2. RELATIONS ET CARDINALITES (METHODE FAULKNER)
    %% =========================================================
    
    %% Héritage (Superclasse CLIENT vers ses 2 sous-classes)
    CLIENT ||--|| ENTREPRISE : "Est un (Héritage)"
    CLIENT ||--|| PARTICULIER : "Est un (Héritage)"

    %% Liens vers la table associative LOCATION
    %% Un client fait 0 à N locations, une location concerne 1 et 1 seul client (1,1)
    CLIENT ||--o{ LOCATION : "Effectuer"

    %% Un box subit 0 à N locations, une location concerne 1 et 1 seul box (1,1)
    BOX ||--o{ LOCATION : "Concerner"```

Une entreprise loue des box de stockage à des clients. Un box est identifié par un numéro unique et possède une capacité en $m^3$.L'entreprise gère deux types de clients : les entreprises (nom de société, numéro de TVA) et les particuliers (nom, prénom, numéro de registre national). Tous les clients reçoivent un numéro de client unique dès leur inscription.On veut garder l'historique de toutes les locations : un client peut louer plusieurs box, et un box peut être loué par plusieurs clients. Un même client peut louer le même box à des dates différentes. Pour chaque location, on doit enregistrer la date de début et le tarif mensuel.