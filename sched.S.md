Cette page décrit le code de [sched.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S).

## [cpu\_switch\_to](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S#L4-L24)
Cette fonction permet de switcher de la tâche courante vers une nouvelle tâche.
Elle a pour objectif de sauvegarder le contexte de la tâche courante et de charger le contexte de la nouvelle tâche.