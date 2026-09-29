# Calcul de notes pondérées d'un groupe de 30 étudiants, de la notation littérale (A+ à E) et la moyenne des notes pondérées

La classe TravailPratique.java contient une fonction main() qui initialise un tableau à deux dimensions, puis utilise une boucle for pour calculer la note pondérée de chaque travail pratique, les 3 premières notes dans le tableau pour chaque étudiant. Même chose pour l'examen de mi-session et de fin de session, les 2 dernières notes dans le tableau pour chaque étudiant. Basé sur cette note pondérée, la notation littérale est déterminée. Prenez note que c'est le barème de notation littérale valide au Québec. 

Plusieurs choses pourraient être améliorées mais pour l'instant on le laisse comme ça dans l'état où cette version serait remise pour un travail pratique.

## Au lieu d'un String pour la notation littérale, utiliser un enum.

La première étape, c'est créer l'enum. 
public enum NotationLitterale {
      A_PLUS,
      A,
      A_MINUS,
      B_PLUS,
      B,
      B_MINUS,
      C_PLUS,
      C,
      C_MINUS,
      D_PLUS,
      D,
      E
   }

Puis ajouter une déclaration pour la variable qui contiendra le bon élément dans l'Enum pour chaque note pondérée.
Finalement, on ajoute un if pour s'assurer que l'ancienne façon de calculer la notation littérale avec l'enum donne le même résultat qu'avant.
J'ai laissé les deux façons pour votre bénéfice.

Le bénéfice principal d'utiliser enum : sécurité du type, peut inclure un descriptif en texte, simple à utiliser dans un switch et le meilleur là-dedans cela documente les processus affaires!

## Au lieu d'un tableau à deux dimensions, une autre structure de données comme une liste chaînée d'objets Etudiant

Pour cette amélioration, il faut d'abord créer Etudiant.java. Avec l'expérience on peut déjà appréhender le nombre de lignes nécessaires pour créer 30 objets Etudiant en plus de les initialiser 30 pour la création des objets, 180 pour initialiser chaque valeur. Donc on va en profiter pour introduire le patron de conception Fabrique. Tout ce travail va être utile si un jour pas si lointain on a avoir des étudiants de premier cycle, second cycle, troisième cycle. 

Pour éviter plus d'une copie de FabriqueEtudiant.java en mémoire je l'ai définie comme Singleton. Avec celle-ci, seulement 32 lignes ajoutées (import, getInstance(), et les 30 appels à create pour les 30 étudiants). Ce nombre de lignes excluent les lignes qu'il faut pour mettre les objet Etudiant dans une liste chaînée. Si on crée un autre objet FabriqueStructureDeDonnee on peut alors changer la liste chaînée pour un HashMap, ou LinkedArray, etc.


