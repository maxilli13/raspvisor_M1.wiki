Cette fonction est appelée pour trouver la prochaine tâche qui sera exécutée par la système.
Elle initialise les valeurs de "next" et "c" qui représentent respectivement le numéro de la prochaine tâche et son compteur.
Ensuite, elle parcourt toutes les taches et sélectionne celle qui est dans l’état "TASK_RUNNING", c'est a dire qu'elle est en attente d'etre exécutée et ayant le compteurs le plus élevé, une fois cette tache trouvée elle met son indice dans la variable next ainsi que son compteur dans la variable c.
Puis, elle utilise une autre boucle pour mettre a jour les valeurs des compteurs toutes les taches en fonction de la priorité de chacune d'entre elles.
Enfin, elle fait appel à la fonction "witch_to" pour passer la tache sélectionnée comme prochaine à exécuter