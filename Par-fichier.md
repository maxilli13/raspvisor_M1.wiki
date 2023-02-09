# [boot.S](https://github.com/maxilli13/raspvisor_M1/wiki/boot.S)
Le code de démarrage est mis dans la section .text.boot qui permettra ensuite de le mettre à l'adresse 0 dans le linker.
La fonction d'entrée est \_start.

* [\_start](https://github.com/maxilli13/raspvisor_M1/wiki/boot.S#_start)
* [master](https://github.com/maxilli13/raspvisor_M1/wiki/boot.S#master)
* [el2\_entry](https://github.com/maxilli13/raspvisor_M1/wiki/boot.S#el2\_entry)
    * [create\_pgd\_entry](https://github.com/maxilli13/raspvisor_M1/wiki/boot.S#create\_pgd\_entry)

# [mini\_uart.c](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c)
Ce code nous permet de recevoir ou d'envoyer des données sur le port série.
Le raspberry pi 3 possède deux ports séries.

* [\_uart\_send](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c#\_uart\_send)
* [uart\_send](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c#uart\_send)
* [uart\_recv](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c#uart\_recv)
* [is\_uart\_forwarded\_task](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c#is\_uart\_forwarded\_task)
* [handle\_uart\_irq](https://github.com/maxilli13/raspvisor_M1/wiki/mini_uart.c#handle\_uart\_irq)

# [sched.c](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c-sched.S#schedc)
On récupère la tâche initiale définit dans sched.h.
Puis, on définit une liste qui contiendra nos tâches ainsi qu'un entier qui contient le nombre de tâches courantes.

* [\_schedule](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#\_schedule)
* [schedule](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#schedule)
* [set\_cpu\_virtual\_interrupt](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#set\_cpu\_virtual\_interrupt)
* [switch\_to](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#switch\_to)
* [timer\_tick](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#timer\_tick)
* [exit\_task](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#exit\_task)
* [set\_cpu\_sysregs](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#set\_cpu\_sysregs)
* [vm\_entering\_work](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#vm\_entering\_work)
* [vm\_leaving\_work](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#vm\_leaving\_work)
* [show\_task\_list](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c#show\_task\_list)

# [sched.S](https://github.com/maxilli13/raspvisor_M1/wiki/sched.c-sched.S#scheds)
Ce fichier contient une seule fonction : cpu\_switch\_to.

* [cpu\_switch\_to](https://github.com/maxilli13/raspvisor_M1/wiki/sched.S#cpu\_switch\_to)

# [irq.c](https://github.com/maxilli13/raspvisor_M1/wiki/irq.c-irq.S#irqc)

# [irq.S](https://github.com/maxilli13/raspvisor_M1/wiki/irq.c-irq.S#irqs)

# [entry.S](https://github.com/maxilli13/raspvisor_M1/wiki/entry.S)

# [timer.c](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c)
* [timer_init](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c#timer_init)
* [handle_timer1_irq](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c#handle_timer1_irq)
* [handle_timer3_irq](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c#handle_timer3_irq)
* [get_physical_timer_count](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c#get_physical_timer_count)
* [show_systimer_info](https://github.com/maxilli13/raspvisor_M1/wiki/timer.c#show_systimer_info)
