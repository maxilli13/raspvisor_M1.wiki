Cette page décrit le code de [irq.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/irq.S) et [irq.c](https://github.com/maxilli13/raspvisor_M1/blob/master/src/irq.c).
## irq.S

Ce fichier assenbleur contient trois fonctions
La fonction "irq_vector_init" permet d’initialiser la table des vecteurs d'interruptions en
chargeant l’adresse de la table des vecteurs dans le registre X0 puis place cette
adresse dans le registre VBAR_EL2. Ceci sert à définir l’adresse de début de la table
de vecteurs d'interruption pour le processeur.
Les fonctions "enable_irq" et "disable_irq" permettent l’activation et la désactivation des
interruptions.
Le registre DAIF( Disable Interrupts Flags ) est utilisé pour contrôler les interruptions en
fonction de leurs états, pour le mettre à jour on utilise les registres DAIFSET et
DAIFCLR.
La fonction "enable_irq" permet d’effacer le bit 2 pour mettre à jour le registre DAIL,
cette opération active les interruptions pour le processeur.
La fonction "disenable_irq" permet définir le bit 2 pour mettre à jour le registre DAIL,
cette opération désactive les interruptions pour le processeur.
Toutes ces fonctions se terminent par au retour dans le code qui les appellent avec
l'instruction ret

## irq.c

La fonction "enable_interrupt_controller()" permet d’activer les contrôleurs
d'interruptions avec la fonction "put32()" pour ecrire les registres ENABLE_IRQS_1 pour
les interruptions du timer système et l'interruption UART.
La fonction "show_invalid_entry_message(int type, unsigned long esr, unsigned long elr,
unsigned long far)" permet d'afficher un message d'erreur lorsqu'on rencontre une
exception non gérée . Elle affiche les informations de l'exception et le type d'exception.
La fonction "handle_irq(void)" gère les interruptions . Pour cela , elle lit le registre
IRQ_PENDING_1 avec get pour savoir les interruptions en attente. Ensuite, elle vérifie
de quelle interruption il s’agit afin d'appeler la bonne fonction de gestion d'interruption
(interruptions du timer système et de l'UART). Enfin, si une interruption non reconnue
est détectée, elle affiche un message d’erreur.
irq &= ~SYSTEM_TIMER_IRQ_1_BIT; permet de mettre a zero de bit de l’interruption.
Ce qui permet de savoir que l’interruption a été traitée.