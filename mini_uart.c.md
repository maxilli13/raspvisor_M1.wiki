Cette page décrit le code de [mini_uart.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/mini_uart.c).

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