_Tiuj informoj celas administranton de Revo!_

Aktualigo de Reta Vortaro okazas per du paralelaj procedoj. Dum artikoloj ĉiuhore aktualiĝas, la indeksoj aktualiĝas nur diurne.

La procedo per la procezujo [`voko-formiko`](https://github.com/revuloj/voko-formiko/wiki/Centra-pa%C4%9Do) por la ĉiuhora transformo okazas tiel:

1.  Eltrovi la poziciojn de la marko `hora-formiko` (`sha_hf`) kaj `HEAD master` (`sha_hm`).

2.  Aktualigi artikolojn kaj historiojn:
    - eltrovi kiuj dosieroj ŝanĝiĝis inter `sha_hf` kaj `sha_hm`
    - transformi tiujn dosierojn al artikoloj
    - krei novajn historio-dosierojn por ili
    - listigi dosierojn, kiuj foriĝis inter ambaŭ markoj
    - alŝuti la novajn artikolojn kune kun la XML-fontoj kaj koncernaj historio-dosieroj
      al la publika servilo (kiel tgz-arĥivo per ftp)
    - malpaki tie per CGI-skripto `uprevo.pl`. Tio aktualigas ankaŭ la datumbazon kaj la RSS-fluon

3.  Movi la markon `hora-formiko` al `sha_hm`

