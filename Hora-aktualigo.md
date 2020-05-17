Aktualigo de Reta Vortaro okazas per du paralelaj procedoj. Dum artikoloj ĉiuhore aktualiĝas, la indeksoj aktualiĝas nur diurne.

La procedo por la ĉiuhora transformo estas tiel:

1.  Eltrovi la poziciojn de la marko `hora-formiko` (`sha_hf`) kaj `HEAD master` (`sha_hm`).

2.  Aktualigi artikolojn kaj historiojn:
    - eltrovi kiuj dosieroj ŝanĝiĝis inter `sha_hf` kaj `sha_hm`
    - transformi tiujn dosierojn al artikoloj
    - krei novajn historio-dosierojn por ili
    - listigi dosierojn, kiuj foriĝis inter ambaŭ markoj
    - alŝuti la novajn artikolojn kune kun la XML-fontoj kaj koncernaj historio-dosieroj
      al la publika servilo
    - malpaki tie: tio aktualigas ankaŭ la datumbazon kaj la RSS-fluon

3.  Movi la markon `hora-formiko` al `sha_hm`

