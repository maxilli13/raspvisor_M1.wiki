La différence entre les macros et les fonctions en assembleur
Dans ce fichier, nous avons l'implémentation des différentes macros qui gèrent les
exceptions du système et la table de vecteur.
Handle_invalid_entry: Cette macro gère les entrées non valides pour les exceptions
dans le noyau. Elle charge les caractéristiques de l'exception dans des registres
ensuite, appelle la fonction show_invalid_entry_message définie dans irs.c pour
afficher ces informations. Enfin, elle saute vers err_hang pour finir son exécution.
macro kernel_entry: Cette macro prépare l’état du noyau lorsque l’on passe d’un
mode à un mode (changement de contexte). Elle commence par définir la taille de pile
sp, puis enregistre dessus les registres X0 à X29. après elle met à jour l’adresse de la
pile dans X21. Elle récupère les valeurs des ELR_EL2 et SPSR_EL2 dans les registres
x22 et x23., ensuite enregistre les registres X30, X21 et X22, X23 dans la pile. Enfin
fait un branchement sur la fonction bl vm_leaving_work
Elr_el2: "Exception Link Register at Exception Level 2". Il contient l'adresse de la
prochaine instruction à exécuter après un traitement d'exception à ce niveau
d'exception (EL2).
Spsr_el2: "Saved Program Status Register at Exception Level 2". Il contient l'état du
registre du programme enregistré pour la prochaine instruction à exécuter après un
traitement d'exception à ce niveau d'exception (EL2).
macro kernel_exit: Cette macro définit la sortie du noyau. Il appelle la fonction
vm_entering_work, remet les différentes valeurs des registres à jour en fonction des
valeurs dans les registres en fonction de la pile. En suite, libère l'espace alloué pour la
pile. Enfin, l'instruction permet de retourner l'état normal d'exception avec l’instruction
eret "Exception Return".
Vecteurs : Ce bloc crée les vecteurs d’exception pour les différents types d’entrée et
saut vers un label avec la macro Ventry.
El01_sync: Ce bloc gère les exceptions de synchronisation pour le niveau EL0 et EL1.
Il entre dans le noyau pour créer un contexte, puis stocke les caractéristiques de
l’exception dans les registres "Exception Syndrome Register (ESR)_EL2", "Exception
Link Register (ELR)_EL2" et "Fault Address Register (FAR)_EL2", ensuite copie le
number d’instruction Hypervisor Call (hvc) dans x3 et appelle la fonction
handle_sync_exception, enfin sort du noyau.
Switch_from_kthread: Ce bloc change le contexte d’un thread à une autre en copiant
les informations dans des registres. Ensuite, on effectue un branchement sur le registre
x19 pour l'exécution du nouveau thread. Le registre x19 est utilisé comme adresse
de retour, enfin, on sort du noyau avec kernel_exit.
err_hang: b err_hang: crée une boucle infinie qui ne se termine jamais. Le label
"err_hang" désigne le début de la boucle. Elle est exécutée en cas de problème critique,
en empêchant tout autre traitement de se poursuivre.
macro ventry: Cette macro crée une entrée de vecteur sur une mémoire avec un offset
de 7 octets et fait un saut le label (étiquette) donné en argument.