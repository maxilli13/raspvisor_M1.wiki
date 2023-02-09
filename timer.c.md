Cette page décrit le code de [timer.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c).
https://github.com/s-matyukevich/raspberry-pi-os/blob/master/docs/lesson03/rpi-os.md

## [timer_init(void)](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c#L9-L11)
Cette fonction va initialiser notre timer. GET32 va charger la valeur contenue dans l’adresse x0 vers pour le mettre registre w0. PUT32 va stocker la valeur w1 à l’adresse que stocke x0.
get32(a) : récupère la valeur du registre a.
put32(a,b) : récupère la valeur b pour la mettre sous 32 bits dans le registre
a. 
Globalement, cette fonction va initialiser la valeur contenue dans le registre TIMER_C1 qui va être le moment ou la première interruption sera appelée.

## [handle_timer1_irq(void)](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c#L14-L18)
Cette fonction est appelée dans la fonction handle _irq(void) du fichier irq.c qui elle-même est appelée en langage assembleur dans le fichier entry.S par el01_irq et el2_irq qui sont des étiquettes qui définissent un point d’entrée pour une interruption. Donc handle _irq(void) est la fonction qui va regarder quelle interruption a été déclencher et va choisir la fonction en conséquence. Ainsi, notre fonction est appelée lorsqu’il y a une interruption sur TIMER_C1.
— Cette fonction va tout d’abord réinitialiser la valeur dans TIMER_C1 de sorte que la prochaine interruption sera générée après le même intervalle de temps.
— Ensuite, elle va accuser l’interruption 1 en écrivant 1 au registre TIMER_CS("Timer Control/Status"), les bits [0 :3] de ce registre peuvent être utilisés pour accuser les interruptions provenant de l’une des 4 lignes d’interruption disponible (TIMER_CS_M0, ..., TIMER_CS_M3).
— Enfin, grâce à timer_stick() il va y avoir une mise à jour du temps ainsi qu’un travaille sur les tâches planifiées avec modification de plusieurs registres dans le fichier shed.c.

## [handle_timer3_irq(void)](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c#L21-L23)
Cette fonction va accuser l’interruption 3 en écrivant 3 au registre TIMER_cs

## [get_physical_timer_count()](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c#L25-L29)
Cette fonction va retourner un compteur de temporisation physique de 64bits.
— Elle va d’abord récupérer les valeurs de temporisation (valeur permettant d’attendre un laps de temps entre deux évènements) des registres TIMER_CLO et TIMER_CHI.
— Elle va ensuite combiner la valeur de TIMER_CLO avec la valeur de TIMER_CHI décalé de 32 bits avec l’opérateur OR. Mais comme TIMER_CHI est décalé de 32 bits, sa valeur vaut toujours 0, donc en fait, on ne retourne que la valeur dans TIMER_CLO qui est notre compteur de temps.  
![adl1](https://user-images.githubusercontent.com/70491931/217747323-4c1cf613-9cbb-4f0f-a4b6-eece4623336f.png)  
![adl2](https://user-images.githubusercontent.com/70491931/217747355-a4213711-bb84-487a-8ff5-27f807c4e260.png)  
![adl3](https://user-images.githubusercontent.com/70491931/217747369-6c47af95-53e2-4649-aa66-c28a50f99ca4.png)  

## [show_systimer_info()](https://github.com/maxilli13/raspvisor_M1/blob/master/src/timer.c#L31-L35)
Cette fonction va nous permettre de récupérer les informations des timers systèmes dans des variables initialisés dans le fichier bcm2837.c. Puis, ces variables sont actualisés en récupérant les valeurs dans les registres mémoires des différents compteurs.