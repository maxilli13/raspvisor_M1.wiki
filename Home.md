# [boot.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/boot.S)
Le code de démarrage est mis dans la section .text.boot qui permettra ensuite de le mettre à l'adresse 0 dans le linker.
La fonction d'entrée est \_start.

* [\_start](#\_start)
* [master](#master)
* [el2\_entry](#el2\_entry)
    * [create\_pgd\_entry](#create\_pgd\_entry)

<details>
<summary>More details</summary>

## [\_start](https://github.com/maxilli13/raspvisor_M1/blob/eec39f5cd91165286d48031a6df5e85c6db9be76/src/boot.S#L8-L13)

MSR permet de récuperer les registres de configuration du processeur.
Les 8 bits de poids faibles du registre mpidr\_el1 sont récupérés. (définit dans sched.h et initialisé grâce get\_all\_sysreges dans utils.S).
Ils représentent le Affinity Level 0 (Aff0) (comment est-il définit pour chaque cœur ?) du cœur, qui est un identifiant unique donné à chaque cœur.
Le cœur avec Aff0 = 0 est branché sur master.
Les autres ne seront pas utilisés et sont branchés sur proc\_hang qui est une boucle infinie pour les faire arrêter de travailler.

## [master](https://github.com/maxilli13/raspvisor_M1/blob/eec39f5cd91165286d48031a6df5e85c6db9be76/src/boot.S#L18-36)
Cette partie initialise certains registres EL2 et EL3.
Tout d'abord, le registre sctlr\_el2 prend la valeur de SCTLR\_VALUE\_MMU\_DISABLED (expliquer ce que signifient ces nouvelles valeurs),
hcr\_el2 prend HCR\_VALUE, scr\_el3 prend SCR\_VALUE, spsr\_el3 prend SPSR\_VALUE. (le résumer autrement ?tableaux?)
Le registre elr\_el3 contient la valeur de retour du mode EL3.
Il lui est donnée la valeur de la fonction el2\_entry, et le mnemonique eret est utilisé pour passer au mode EL2.

## [el2\_entry](https://github.com/maxilli13/raspvisor_M1/blob/eec39f5cd91165286d48031a6df5e85c6db9be76/src/boot.S#L38-127)
La mémoire des variables non initialisés (bss) est initialisé avec des 0.
Pour cela, l'adresse de début et de fin de la section .bss définit dans le linker sont récupérés.
La fonction memzero (définit dans utils.S) est appelé avec l'adresse de début et la taille de la section en argument pour initialiser cette mémoire à 0.
Puis, la table des pages est créée. (expliquer comment cela se fait).
Ensuite, le stack pointer est initialisé à l'adresse VA\_START + LOW\_MEMORY (PK ???).
Le registre ttbr0\_el2 prend la valeur de l'adresse de la table des pages (avec un décalage multiple de 4KB du registre PC PK???),
le registre tcr\_el2 prend la valeur de TCR\_VALUE,
le registre vtcr\_el2 prend la valeur de VTCR\_VALUE,
le registre mair\_el2 prend la valeur de MAIR\_VALUE.
Par la suite, toutes les TLB (translation lookaside buffer) EL1 sont vidés (ALL E1).
L'adresse de la fonction hypervisor\_main est placé dans le registre x2.
La barrière de synchronisation DSB ISH est activé, ce qui permet de s'assurer que toutes les instructions précédentes soient bien exécutées (lesquelles ISH ?).
Une autre barrière de synchronisation ISB est activé qui vide le pipeline du processeur pour s'assurer que toutes les instructions précédentes concernant des modifications de contextes, de l'ASID, sur la TLB, sur le prédicteur de branchement, sur le registre CP15, soient visibles pour les instructions suivantes.
La MMU est réactivé avec le registre sctlr\_el2 qui prend la valeur de SCTLR\_MMU\_ENABLED.
La barrière de synchronisation ISB est réactivé.
Enfin, le programme se branche sur la fonction hypervisor\_main, dont l'adresse est stockée dans le registre x2.

Des macros create\_pgd\_entry, create\_table\_entry, create\_block\_map sont créées.
(comment ça marche ? Qu'est-ce qu'elles font ?)

### [create\_pgd\_entry](https://github.com/maxilli13/raspvisor_M1/blob/eec39f5cd91165286d48031a6df5e85c6db9be76/src/boot.S#L74-77)
Récupère le link register (x30) et le stocke dans le frame pointer (x29).
Récupère le registre pg\_dir (différence multiple de 4 KB) et le stocke dans x0.
Récupère la taille PG\_DIR\_SIZE et le stockons dans x1.
Ensuite, la fonction memzero est appelé avec x0 et x1 en argument.
Puis, une page de table est créée à l'adresse pg\_dir
</details>

# [mini\_uart.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c)
Ce code nous permet de recevoir ou d'envoyer des données sur le port série.
Le raspberry pi 3 possède deux ports séries.

* [\_uart\_send](#\_uart\_send)
* [uart\_send](#uart\_send)
* [uart\_recv](#uart\_recv)
* [is\_uart\_forwarded\_task](#is\_uart\_forwarded\_task)
* [handle\_uart\_irq](#handle\_uart\_irq)

<details>
<summary>More details</summary>

## [\_uart\_send](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c#L9-L15)
Cette fonction permet d'envoyer un caractère sur le port série.

## [uart\_send](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c#L17-24)
Cette fonction envoie '$\backslash$ r' puis '$\backslash$ si le caractère en argument est égal à un des deux caractères. 
Sinon, il envoie le caractère reçu.

## [uart\_recv](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c#L26-L30)
Cette fonction permet de recevoir un caractère sur le port série.

## [is\_uart\_forwarded\_task](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c#L42-L44)
Cette fonction permet de savoir si le pid de la tâche en argument est égal à la variable uart\_forwarded\_task.

## [handle\_uart\_irq](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c#L46-L77)
Cette fonction permet de gérer les interruptions du port série.
Elle a le comportement suivant :

* Si la ESCAPE\_CHAR n'a pas été et n'est pas appuyée, elle envoie seulement le caractère vers la tâche en cours via sa queue.
* Si la ESCAPE\_CHAR est appuyée, elle garde en mémoire cette information
* Si la ESCAPE\_CHAR a été appuyé et que :
    * un chiffre est tapé, cela change la tâche courante vers celle dont le pid correspond au chiffre
    * le caractère 'l' est tapé, cela affiche la liste des tâches
    * la ESCAPE\_CHAR est tapé, cela envoie la ESCAPE\_CHAR vers la tâche courante (permet d'éviter l'impossibilité d'envoyer la ESCAPE\_CHAR à une tâche).
</details>

# [sched.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.c)
On récupère la tâche initiale définit dans sched.h.
Puis, on définit une liste qui contiendra nos tâches ainsi qu'un entier qui contient le nombre de tâches courantes.

* [\_schedule](#\_schedule)
* [schedule](#schedule)
* [set\_cpu\_virtual\_interrupt](#set\_cpu\_virtual\_interrupt)
* [switch\_to](#switch\_to)
* [timer\_tick](#timer\_tick)
* [exit\_task](#exit\_task)
* [set\_cpu\_sysregs](#set\_cpu\_sysregs)
* [vm\_entering\_work](#vm\_entering\_work)
* [vm\_leaving\_work](#vm\_leaving\_work)
* [show\_task\_list](#show\_task\_list)

<details>
<summary>More details</summary>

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
</details>

# [sched.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S)
Ce fichier contient une seule fonction : cpu\_switch\_to.

* [cpu\_switch\_to](#cpu\_switch\_to)

<details>
<summary>More details</summary>

## [cpu\_switch\_to](https://github.com/maxilli13/raspvisor_M1/blob/master/src/sched.S#L4-L24)
Cette fonction permet de switcher de la tâche courante vers une nouvelle tâche.
Elle a pour objectif de sauvegarder le contexte de la tâche courante et de charger le contexte de la nouvelle tâche.
</details>