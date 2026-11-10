# Classe ConnexionBaseDeDonnee

Implémentation de la connexion à la base de données statique pour toute l'application. Cette classe sert aussi à la création des tables utilisés dans l'application : utilisateur, programme, cours, etudiant, etudiant_cours, etudiant_admis, etudiant_inscrits.

# Classe CoursDAO

Une fonction pour insérer dans la table cours et une fonction pour obtenir un cours en utilisant le code du cours et son type.

# Classe EtudiantAdmisDAO

Une fonction pour insérer le code permanent et le code du programme dans la table etudiant_admis et une fonction pour obtenir le code permanent d'un étudiant admis à un programme en utilisant le code du programme et le code permanent de l'étudiant. Une fonction pour obtenir tous les étudiants admis dans un programme est aussi incluse dans la classe.

# Classe EtudiantCoursDAO

Une fonction pour insérer le code du programme, le code du cours, le code permanent, le nom de l'étudiant et les notes de l'étudiant dans la table etudiant et une fonction pour obtenir les informations sur l'étudiant en utilisant le code du programme, le code du cours et le code permanent de l'étudiant. Une fonction pour obtenir tous les étudiants dans un programme et inscrits dans un cours est aussi incluse dans la classe. Cette dernière fonction est utilisée pour obtenir tous les étudiants au programme 7833 (informatique) et au cours INF101 (Techniques de programmation I). 


# Classe ProgrammeDAO

Une fonction pour insérer un programme avec son code et son titre est incluse dans cette classe. Un autre fonction set à obtenir le titre d'un programme en utilisant le code du programme en paramètre. Des fonctions pour obtenir les cours obligations, optionnels, libres et les prérequis d'un programme sont aussi incluses.

Notez que seules les objets DAO ont été créés pour les besoins de la mise en application. Les tables-elles ont été créées. 