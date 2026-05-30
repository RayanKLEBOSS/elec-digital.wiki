# 📚 Synthèse Théorique - Base de Données 

---

### Q1. Définir les contraintes d'intégrité référentielles et les expliciter à l'aide d'un exemple.

* **Définition :** C'est une règle logique de cohérence qui lie deux tables entre elles. Elle stipule que toute valeur saisie dans la colonne de clé étrangère (`FK`) d'une table "enfant" doit **obligatoirement** exister au préalable au sein de la clé primaire (`PK`) de la table "parent". Son but premier est d'interdire la présence de données orphelines.
* **Exemple concret :** Soit la relation entre un employé et son département. Le champ `Dept_Num (FK)` situé dans la table `EMPLOYE` référence directement la clé primaire `Dept_Num (PK)` de la table `DEPARTEMENT`. Si on tente d'affecter un nouvel employé au département numéro `99`, le moteur du SGBD rejettera immédiatement l'insertion tant qu'un département `99` n'a pas été créé au préalable dans la table parent.

---

### Q2. Expliquer le rôle d'un système de gestion de base de données (SGBD).

* **Définition :** Le SGBD est l'interface logicielle intermédiaire cruciale entre les utilisateurs (ou applications) et le stockage de bas niveau (les octets disposés sur le disque dur). Ses rôles fondamentaux sont :
    1.  **L'accès partagé (Concurrence) :** Permettre à des milliers d'utilisateurs de lire et d'écrire en même temps au sein de la base de données en évitant les conflits de blocage ou les pertes d'informations.
    2.  **L'intégrité :** Garantir que toutes les règles logiques métier et les contraintes structurelles (`PK`, `FK`, `CHECK`, `UNIQUE`) soient scrupuleusement respectées lors de chaque insertion ou modification.
    3.  **La sécurité :** Filtrer les accès aux données selon les rôles définis à l'aide de droits et privilèges précis (`GRANT`, `REVOKE`).
    4.  **La persistance et résilience :** Garantir la survie des données suite à des incidents lourds (panne électrique, crash du système) via la gestion des transactions `ACID` et l'écriture dans des fichiers de logs (journaux de transactions).
    5.  **L'abstraction :** Permettre aux programmeurs de travailler avec des modèles logiques intuitifs (des tables) plutôt que de gérer manuellement l'emplacement physique des blocs sur le disque.

---

### Q3. Expliquer la configuration d'un système de gestion de base de données pour contrer la violation de la contrainte d'intégrité référentielle.

* **Définition :** Si on effectue une suppression (`DELETE`) ou une modification (`UPDATE`) sur une ligne "parent" qui possède encore des enregistrements liés dans la table "enfant", le SGBD lève une erreur de violation d'intégrité. Pour contrôler ce comportement, on configure des comportements d'actions automatisés directement en `DDL` lors de la déclaration de la `FOREIGN KEY` :
    * `ON DELETE RESTRICT` (ou `NO ACTION`) : Option par défaut restrictive. Le SGBD bloque immédiatement l'action de suppression sur la ligne parent tant que des lignes enfants y font encore référence.
    * `ON DELETE CASCADE` : Option destructive automatique. La suppression ou modification de la ligne parent déclenche instantanément, en chaîne, la suppression automatique de toutes ses lignes enfants liées.
    * `ON DELETE SET NULL` : Option de neutralisation. Le SGBD efface la ligne parent et modifie automatiquement la valeur de la clé étrangère (`FK`) des enfants par la valeur `NULL`. Les enfants sont découplés sans être supprimés.

---

### Q4. Expliquer le principe d'indexation dans une base de données, et son objectif.

* **Le principe :** L'indexation consiste à générer une structure de données annexe (le plus souvent matérialisée sous la forme d'un arbre de recherche équilibré appelé **B-Tree**) indexée sur une ou plusieurs colonnes spécifiques d'une table. Cet arbre contient la liste triée des valeurs de la colonne, associées à des adresses/pointeurs physiques menant vers les lignes de données correspondantes stockées sur le support.
* **L'objectif :** Accélérer de manière drastique les temps de réponse lors d'opérations d'interrogation (`SELECT` exploitant des clauses `WHERE`, `JOIN` ou `ORDER BY`). L'index permet au moteur de localiser l'information en quelques opérations logiques seulement, s'épargnant ainsi l'obligation de lire l'intégralité de la table ligne par ligne depuis le début (processus lourd nommé *Full Table Scan*).

---

### Q5. Expliquer le principe de la dépendance fonctionnelle, d'en donner un exemple, et quelles seraient les conséquences, par exemple, d'une dépendance fonctionnelle anormale.

* **Le principe :** Dans le domaine conceptuel d'une table, on affirme qu'un attribut $B$ dépend fonctionnellement d'un attribut $A$ (formalisé par la notation $A \rightarrow B$) si et seulement si la connaissance d'une valeur unique donnée de $A$ détermine de façon certaine et unique la valeur associée de $B$.
* **Exemple concret :** `Matricule_Etudiant -> Nom_Etudiant`. (Connaître un numéro matricule permet de cibler un nom unique).
* **Conséquences d'une DF anormale :** Une DF est qualifiée d'anormale si elle viole les Formes Normales (notamment la 3NF), c'est-à-dire qu'un attribut non-clé dépend d'un autre attribut qui n'est pas lui-même une clé. Les répercussions majeures sont :
    1.  **La redondance de données :** Répétition inutile d'informations identiques au fil des lignes.
    2.  **Des anomalies de mise à jour :** Si une donnée répétée change, il faut la modifier partout manuellement, créant un fort risque d'incohérence si une ligne est oubliée.
    3.  **Des anomalies d'insertion et de suppression :** Impossibilité d'enregistrer une information de manière isolée tant qu'un autre fait lié ne s'est pas produit.

---

### Q6. Expliquer les avantages d'un espace de stockage (Base de données relationnelle).

* **Définition :** Par rapport à l'utilisation archaïque de simples fichiers plats décentralisés (fichiers textes, feuilles Excel), les bénéfices structurels d'une base de données relationnelle centralisée sont :
    * **L'éradication de la redondance inutile** grâce aux étapes de normalisation.
    * **La garantie d'une cohérence forte** et permanente via l'application stricte des règles logiques et d'intégrité.
    * **La centralisation globale du contrôle** des accès, des sauvegardes et de l'administration.
    * **La mise à disposition d'un langage standardisé et optimisé (SQL)** facilitant l'interrogation de relations interconnectées complexes en quelques lignes de code.

---

### Q7. Expliquer le principe de l'indépendance entre la couche logique et la couche physique d'une base de données.

* **Définition :** Ce concept découle directement de l'architecture de référence ANSI/SPARC.
    * **L'indépendance physique** stipule que l'on doit pouvoir réorganiser librement la structure de stockage bas niveau (migrer vers un autre disque dur, partitionner les disques, modifier le format interne des fichiers ou ajouter/supprimer des index pour gagner en performance) **sans qu'aucune modification** ne soit nécessaire au niveau de la couche logique (la définition des tables, le nom des colonnes) ni au niveau du code de programmation des applications ou des requêtes SQL des utilisateurs. C'est le SGBD qui prend en charge la traduction transparente entre le monde logique et le monde physique.

---

### Q8. Expliquer ce qu'est une vue et le rôle d'une vue.

* **Définition :** Une vue est une **table virtuelle** dont le schéma et les données sont calculés dynamiquement à partir d'une requête `SELECT` préalablement sauvegardée au sein du catalogue du SGBD. Par défaut, une vue standard ne stocke pas de données physiques autonomes sur le disque.
* **Les rôles essentiels :**
    1.  **La sécurité d'accès :** Offrir une passerelle sécurisée en masquant les données sensibles d'une table d'origine (en masquant des colonnes de salaires ou des fiches de clients confidentiels).
    2.  **La simplification du développement :** Dissimuler aux yeux des utilisateurs ou des analystes l'existence de requêtes complexes comprenant des jointures multiples. Ils l'interrogent simplement à la manière d'une table classique.
    3.  **L'isolation logique :** Présenter les données sous un format idéalement restructuré pour les besoins métiers d'un profil d'utilisateur bien spécifique.

---

### Q9. Expliquer ce qu'est la différence entre une vue matérialisée et non matérialisée.

* **Vue non matérialisée (standard) :** Elle n'occupe aucune place physique. C'est un simple pointeur logique sur une requête. Lorsqu'on saisit un `SELECT * FROM ma_vue`, le SGBD va réexécuter en arrière-plan la requête d'origine en temps réel. Les données renvoyées sont toujours parfaitement à jour, mais l'opération peut être coûteuse en ressources machines si les jointures de base sont massives.
* **Vue matérialisée :** Elle exécute sa requête de définition lors de sa création et **sauvegarde physiquement** le résultat obtenu sur le disque dur, comme s'il s'agissait d'une vraie table figée. Les temps de lecture deviennent ultra-rapides (idéal pour du reporting ou du décisionnel lourd). En revanche, les données vieillissent : il est nécessaire d'invoquer une action de rafraîchissement (`REFRESH`) programmée pour resynchroniser sa structure lorsque les tables sources sous-jacentes subissent des mises à jour.

---

### Q10. Expliquer comment exprimer une contrainte métier en SQL si cette contrainte métier ne peut pas être exprimée à l'aide des trois contraintes d'intégrité standards (PK, FK, UNIQUE/CHECK).

* **Définition :** Lorsque la validation logique dépasse les capacités de vérification d'une simple ligne (par exemple s'il faut comparer des volumes de données ou valider des critères dynamiques entre plusieurs tables distinctes), la seule solution native en SQL consiste à implémenter un **Trigger (ou déclencheur)** associé à une procédure stockée.
    * On développe un bloc de code algorithmique procédural contenant les vérifications logiques nécessaires (avec des blocs conditionnels `IF`, des sélections ou des requêtes inter-tables).
    * On configure un Trigger rattaché à la table qui interceptera de manière automatique les requêtes d'écriture sensibles (`BEFORE INSERT` ou `BEFORE UPDATE`).
    * Si le traitement détermine que la règle métier n'est pas respectée, le trigger déclenche volontairement l'envoi d'une exception système standardisée (ex : `RAISE EXCEPTION` ou `SIGNAL SQLSTATE`), provoquant l'annulation immédiate de l'action en cours via un mécanisme de `ROLLBACK` de la transaction.

---

### Q11. Écrivez le DDL d'une structure cyclique directe.

* **Principe théorique :** Une structure cyclique directe survient dès lors que deux tables distinctes se pointent l'une l'autre réciproquement via des clés étrangères. Lors de l'écriture brute du script de création, il est impossible de déclarer ces deux tables avec leurs contraintes actives d'un seul coup (car l'exécution de la première table échouera en signalant que la table cible n'existe pas encore).
* **Le script DDL standardisé :** On crée d'abord l'intégralité des structures de tables vides de contraintes croisées, puis on lie le tout a posteriori en injectant la contrainte bloquante à l'aide de l'instruction de modification `ALTER TABLE`.

```sql
-- 1. Création de la première table (parent/enfant temporaire)
CREATE TABLE DEPARTEMENT (
    dept_num INT PRIMARY KEY,
    dept_nom VARCHAR(50),
    manager_matricule INT -- Colonne stockée nue, sans FK pour l'instant
);

-- 2. Création de la seconde table qui peut faire sa liaison immédiatement
CREATE TABLE EMPLOYE (
    matricule INT PRIMARY KEY,
    nom VARCHAR(50),
    departement_id INT,
    CONSTRAINT fk_employe_dept FOREIGN KEY (departement_id) REFERENCES DEPARTEMENT(dept_num)
);

-- 3. Application tardive du DDL pour verrouiller la boucle cyclique
ALTER TABLE DEPARTEMENT 
ADD CONSTRAINT fk_dept_manager FOREIGN KEY (manager_matricule) REFERENCES EMPLOYE(matricule);
```


### Q12. Expliquez le DDL d'une structure physique indirecte.

* **Définition :** En langage de définition de données (`DDL`), une structure physique indirecte fait référence à des instructions d'optimisation bas niveau au sein du SGBD (comme la création de **Clusters de tables** ou d'**Index clusterisés de jointure**). 
* **Le principe :** Ces commandes n'altèrent en rien la vision ou la structure logique des tables du point de vue du développeur. Elles ordonnent explicitement au SGBD de stocker physiquement et géographiquement les lignes de deux tables différentes fréquemment liées (par exemple, la table `DEPARTEMENT` et ses `EMPLOYE` associés) côte à côte dans les mêmes blocs ou secteurs du disque dur.
* **L'objectif :** Éliminer totalement le coût d'accès matériel et les temps de lecture sur le disque lors de l'exécution d'une jointure très fréquente entre ces tables. Le DDL associé consiste généralement à déclarer un espace de stockage partagé (`CREATE CLUSTER`), à l'indexer, puis à y rattacher les tables au moment de leur création.

---

### Q13. Expliquez la différence entre une jointure externe totale (FULL OUTER JOIN) et une UNION entre deux tables.

* **FULL OUTER JOIN (Liaison horizontale) :** C'est une opération relationnelle qui fusionne les structures de deux tables en **largeur** en combinant leurs colonnes. Elle associe les lignes respectives sur la base d'un critère de correspondance strict (ex : `ON A.id = B.id`). Si une ligne de la Table A n'a pas d'équivalent dans la Table B (ou inversement), la ligne est tout de même conservée dans le résultat final et les colonnes de la table manquante sont automatiquement complétées par des valeurs `NULL`.
* **UNION (Fusion verticale) :** C'est une opération ensembliste qui fusionne les données en **hauteur** en empilant les lignes du second résultat sous les lignes du premier résultat. Pour effectuer une `UNION`, les deux sous-requêtes doivent **impérativement respecter la même structure** : posséder le même nombre de colonnes et présenter des types de données compatibles dans le même ordre. De plus, l'opérateur `UNION` standard applique un tri interne pour éliminer automatiquement les doublons (contrairement à `UNION ALL`).

---

### Q14. Expliquer la différence entre une procédure stockée et un trigger.

La différence réside fondamentalement dans leur **mode de déclenchement** au sein du système :

* **Procédure stockée :** C'est un bloc de code SQL procédural enregistré qui possède un caractère **actif et explicite**. C'est le développeur, un script applicatif ou l'utilisateur qui doit ordonner manuellement et volontairement son exécution à un moment précis en tapant une commande d'appel (ex : `CALL recalculer_statistiques_mensuelles();`).
* **Trigger (Déclencheur) :** C'est un bloc de code procédural ayant un caractère **passif et automatique**. Il est structurellement greffé sur une table spécifique et "dort" en tâche de fond. Il s'exécute tout seul, de manière totalement transparente, dès qu'un événement matériel d'altération ou de modification de données (`INSERT`, `UPDATE` ou `DELETE`) survient sur la table à laquelle il est rattaché.

---

### Q15. Comment traduit-on en SQL 2 Un produit cartésien ? (CROSS JOIN)

* **Définition :** Un produit cartésien réalise le croisement arithmétique total de deux tables : chaque ligne individuelle de la Table A est systématiquement associée à l'intégralité des lignes de la Table B (si la Table A contient 5 lignes et la Table B contient 10 lignes, le résultat renverra un tableau croisé de 50 lignes). 
* **Les traductions en SQL 2 / SQL standard :** Il existe deux syntaxes valides pour l'écrire :

1. **La syntaxe explicite officielle (Norme moderne SQL-92 / SQL 2) :** On utilise directement le mot-clé de jointure `CROSS JOIN` sans renseigner de clause de liaison restrictive `ON`.
   ```sql
   SELECT * FROM TABLE_A CROSS JOIN TABLE_B;