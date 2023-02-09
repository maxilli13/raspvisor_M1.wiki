Cette page décrit le code de [delays.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/delays.c).

## [wait_cycles](https://github.com/maxilli13/raspvisor_M1/blob/master/src/delays.c#L32-L37)
Cette fonction est utilisée dans le fichier sd.c, elle récupère un nombre strictement positif. Dans cette fonction est utilisé le mot clé asm qui permet d’utiliser des instructions en langage assembleur directement dans les programmes en C. L’utilisation asm volatile() permet que le compilateur n’optimise pas le code de notre fonction. L’instruction assembleur utilisé NOP (No Opération) consiste à ne rien faire pendant un cycle d’horloge afin de laisser le temps aux instructions précédente de se terminer. Cette instruction peut utiliser pour :
— Supprimer l’exécution de certaines instructions, car le pointeur d’instruction (programme counter) correspondant au registre PC continue a incrémenté pour pointer l’instruction suivante. Finalement, cette fonction va nous permettre de ne faire aucune nouvelle instruction assembleur pendant n cycles d’horloge.

## [wait_msec](https://github.com/maxilli13/raspvisor_M1/blob/master/src/delays.c#L42-L53)
Cette fonction n’est pas utilisée, mais son but est de nous faire attendre n microsecondes demandé par l’utilisateur.
Pour ce faire, la fonction fait plusieurs étapes :
— Elle commence par créer trois registres locaux pouvant contenir une variable de type unsigned long.
— Ensuite, nous copions la fréquence de notre compteur du registre cntfrq_el0 à notre registre local f et la valeur actuels de notre compteur du registre cntpct_el0 au registre t.
— Elle ajoute en suite à la valeur dans le registre t une valeur d’attente
— Enfin, nous utilisons notre registre local r pour prendre en boucle la valeur actuel de notre compteur du registre cntpct_el0, tant qu’elle est
inférieur à la valeur du registre t pour lequel avait été rajouté une valeur d’attente.  
[Lien documentation CNTFRQ_EL0 and CNTPCT_EL0](https://forums.raspberrypi.com/viewtopic.php?t=309297)

## [get_system_timer](https://github.com/maxilli13/raspvisor_M1/blob/master/src/delays.c#L58-L70)
Cette fonction est utilisée pour renvoyer la valeur de notre compteur. Pour ce faire, elle récupère notre Memory Mapped IO ou MMIO séparé dans deux registres différents TIMER_CLO et TIMER_CHI de 32 bits que nous mettant dans les deux variables différentes de type unsigned int. Si la valeur de
TIMER_CHI change pendant la lecture, elle relie les valeurs pour garder de la cohérence. Mais la variable contenant la valeur de TIMER_CHI va toujours être mis à 0 donc nous ne récupérons que la valeur contenu dans TIMER_CLO qui est la valeur de notre compteur.

## [wait_msec_st](https://github.com/maxilli13/raspvisor_M1/blob/master/src/delays.c#L75-L82)
Cette fonction est utilisée dans le fichier sd.c et remplace la fonction wait_msec.
Globalement, cette fonction fait le même chose que la fonction wait_msec mais en plus simple sans utiliser de registre local.
— Pour ce faire, elle utilise notre fonction précédente get_system_timer pour récupérer la valeur du compteur dans une variable t de type unsigned int.
— Ensuite, nous appelant en boucle la fonction get_system_timer tant que notre compteur n’a pas dépassé la valeur dans t additionner à une valeur n qui correspond à notre temps d’attente en microsecondes.