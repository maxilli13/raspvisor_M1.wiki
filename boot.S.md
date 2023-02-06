Cette page décrit le code de [boot.S](https://github.com/maxilli13/raspvisor_M1/blob/master/src/boot.S).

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