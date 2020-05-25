Kial Reta Vortaro uzas XML kiel fonto-lingvo, kvankam ĝi estas ne tro eleganta lingvo por redaktado? Jen konsidero el pluraj vidpunktoj.

# historia klarigo

La unua, ankoraŭ ne publika provo enretigi kompleksstrukturan vortaron kiel PV kaj PIV okazis per SGML (Standard Generalized Markup Language - Norma Ĝeneraligita Markolingvo) kun transformlingvo DSSSL (Document Style Semantics and Specification Language - Dokumentstila Semantiko- kaj Specifolingvo). Tiutempe ĝi estis la plej moderna maniero kodigi kompleksajn dokumentojn, ekz. uzata de eldonejoj por siaj verkoj. 

Tamen SGML havis la malavantaĝon, ke ĝi estis iom tro fleksebla, ekz. oni povis forlasi la finan markon, agordi la manieron de markado ks. Tiel ekestis ambiguecaj situacioj, malfacile analizeblaj de la algoritmoj kaj sekve malfaciligantaj la forigadon de sintakseraroj en la teksto.

Tiel estiĝis en 1999 plisimpliga normo XML, kiu tuj ricevis larĝan subtenon de produktantoj de XML-analiziloj kaj transformiloj (plej konata XSLT - eXtensible Stylesheet Language Transformation - Etendebla Stildifina Lingvo-Transformo). En XSL ekzemple oni devas havi finan markon, sed oni povas kunigi komencan kaj finan markon per `<.../>` anstatŭ `<...></...>`.

Ambaŭ lingvoj havas komune, ke ili estas meta-lingvoj, do ili ne rekte esprimas la gramatikon, sed nur la sintakson kaj oni aldone difinas la strukturon de la propraj dokumentoj per dokumenttip-difino. Ĝi specifas, kiuj etikedoj kaj kombinoj de ili estas permesitaj. Do unu dokumenttipo povas konsisti el ĉapitroj, kiuj konsistas el alineoj, kiuj povas esti proza teksto aŭ poemoj ktp. Alia dokumenttipo povas esti vortaro el alineoj konsistantaj el kapvorto kaj difina strukturo kun ekzemploj kaj tradukoj, kiel ni uzas ĝin por Reta Vortaro. Oni nomas tiujn dokumenttipdifinojn ankaŭ aplikoj de la metalingvo XML.

*Flanka noto*: origine oni transprenis de SGML la lingvon DTD por difini dokumenttipojn, sed intertempe ekzistas du pliaj tiaj difinlingvoj: XML-Schema kaj RelaxNG, kiuj povas pli limigi, kio estas permesata en la dokumento.

