Cette page décrit le code de [sched.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c) et [sched.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S).

# sched.c

## [\_schedule](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L16-L41)
Cette fonction permet de choisir la prochaine tâche à exécuter.
Elle a le comportement suivant :
* On cherche parmi les tâches en attente d'exécution (TASK\_RUNNING) celle dont le counter est maximum.
* Si le max est supérieur à 0, on switch sur cette tâche
* Si aucun counter de tâche n'est supérieur à 0, on change la valeur des counter de chaque tâche par : _(p->counter >> 1) + p->priority_ et on recommence au début.

## [schedule](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L43-L46)
Cette fonction va seulement mettre le counter à 0 pour la tâche courante et appeler \_schedule.

## [set\_cpu\_virtual\_interrupt](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L48-L60)

## [switch\_to](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L62-L69)
Cette fonction permet de switcher de la tâche courante vers une nouvelle tâche.
Pour cela, elle va appeler la fonction cpu\_switch\_to définit en assembleur dans sched.S.

## [timer\_tick](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L71-L78)
Cette fonction est appelé à chaque interruption du timer (laquelle ?).
Elle va réduire le counter de la tâche courante de 1.
Si le counter est égal à 0, on appelle \_schedule.
Sinon on continue l'exécution de la tâche courante.

## [exit\_task](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L80-L88)
Cette fonction permet de terminer une tâche.
Elle va passer la tâche en argument de l'état TASK\_RUNNING à l'état TASK\_ZOMBIE.
Puis, elle va appeler schedule.

## [set\_cpu\_sysregs](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L90-L93)

## [vm\_entering\_work](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L95-L104)

## [vm\_leaving\_work](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L106-L114)

## [show\_task\_list](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c#L121-L128)
Cette fonction permet d'afficher la liste des tâches avec leur pid, nom, état.
Il affiche aussi certaines caractéristiques telles que : 

# sched.S

## [cpu\_switch\_to](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S#L4-L24)
Cette fonction permet de switcher de la tâche courante vers une nouvelle tâche.
Elle a pour objectif de sauvegarder le contexte de la tâche courante et de charger le contexte de la nouvelle tâche.