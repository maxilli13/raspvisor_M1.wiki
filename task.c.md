Cette page décrit le code de [task.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c).

## [task_pt_regs](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L11-L14)
Cette fonction retourne un pointeur vers la structure pt_regs (initialisé dans task.h) contenu dans la structure task_struct. La structure pt_regs contient pour une tâche en cours d’exécution :
* Les 31 premiers enregistrements du processeur (regs[31])
* la valeur de la pile (sp)
* la valeur de notre compteur (pc)
* l’état du processeur (pstate)
Dans cette fonction, la valeur THREAD_SIZE est utilisée pour déterminer la position des pt_regs dans la mémoire allouée pour la structure task_struct.
Le calcul consiste à prendre la position actuelle de la structure task_struct et à soustraire la taille de la structure pt_regs, ce qui donne la position des pt_regs en mémoire. Enfin, le résultat est converti en un pointeur vers une structure pt_regs et retourné.

## [prepare_task](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L16-L30)
Cette fonction permet de préparer une tâche pour son exécution en initialisant ses variables pour son démarrage. Pour ce faire, la fonction récupère la structure pt_regs de la tâche en cours. La variable pstate est tout d’abord initialisé à l’adresse 0x00000000 puis force les bits 6 à 9 à être égal à 1. Puis, elle utilise la fonction loader pour définir les adresses de début et de fin de notre
pile en vérifiant que l’adresse de fin n’est pas avant celle du début. Enfin, elle utilise la fonction set_cpu_sysregs dans le fichier shed.c pour
* définir la VMID qui va être l’ID de notre machine virtuelle en utilisant la fonction set_stage2_pgd dans utils.S .
* puis va restaurer les registres système en utilisant la fonction restore_sysregs dans utils.S.

## [prepare_initial_sysregs](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L34-L44)
Cette fonction sert à préparer les registres système. Elle vérifie tout d’abord le nombre de fois qu’elle a était appelé.
* si c’est la première fois, elle enregistre les registres système actuels dans la structure initial_sysregs. Elle désactive également la MMU en désactivant le bit de contrôle SCTLR_EL1.
* si ce n’est pas la première fois qu’elle est appelée, la fonction ne fait rien.

## [increment_current_pc](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L46-L49)
Cette fonction incrémente la valeur du compteur d’instruction (pc) dans la structure "pt_regs" associée à la tâche en cours d’exécution. "ilen" correspond à la longueur d’une instruction.

## [create_task](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L51-L86)
Cette fonction est utilisée pour créer une nouvelle tâche dans le système.
* elle commence par allouer un bloc mémoire pour le nouveau processus en appelant la fonction allocate_page.
* ensuite, elle initialise les champs de la structure task_struct qui décrit le nouveau processus : le nom, l’état, la priorité…
* elle va préparer l’initialiser des registres système en appelant la fonction prepare_initial_sysregs
* elle va initialiser les informations de la console du processus en appelant la fonction init_task_console.
* elle configure ensuite la pile et le pointeur d’instruction du processus pour que le prochain appel à switch_from_kthread démarre le nouveau processus.
* elle ajoute la nouvelle tâche créée à la liste des tâches enregistrées dans notre tableau task.
* Enfin, elle initialise le nom de la première tâche du tableau en appelant la fonction init_initial_task avant de retourner le PID qui indique la position de notre nouvelle tâche dans le tableau task.

## [init_task_console](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L88-L91)
Cette fonction initialise la console d’un processus donné en allouant des espaces mémoire pour les files d’entrée et de sortie. Les files d’entrée et de sortie sont créées en appelant la fonction create_fifo du fichier fifo.c et stockées dans la structure de données task_struct de la tâche en cours.
## [flush_task_console](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L93-L99)
Cette fonction va nous permettre d’afficher sur notre console, tous les caractères que nous avons écrits pour une tâche. Elle récupère tous nos caractères dans notre queue de sortie et utilise la fonction dequeue_fifo du fichier fifo.c pour récupérer un par un tous les caractères pour les afficher, jusqu’à que notre file soit vide

## [init_initial_task](https://github.com/maxilli13/raspvisor_M1/blob/master/src/task.c#L101-L103)
Cette fonction va initialiser la première tache de notre tableau de tache initialisé dans le fichier shed.h, en lui donnant comme non IDLE.