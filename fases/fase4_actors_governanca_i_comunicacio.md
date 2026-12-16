# Fase 4 · Actors, governança i comunicació

**Gestió intel·ligent de l'aigua a la UAB**

26/11/2026 · Joan German, Pol Gamez, Daniel Tormo i Gerard Rios

## 1. Identificació d'actors

El projecte depèn sobretot de quatre actors interns de la UAB, que tenen les dades, el pressupost i el personal; els externs aporten dades de la xarxa, normativa i possible finançament. Els noms dels òrgans de la UAB surten de la seva [Política de l'aigua](https://www.uab.cat/doc/Politica_Aigua_UAB) i de la [Memòria de sostenibilitat 2025](https://www.uab.cat/doc/memoria_sost_OSUAB_2025).

| # | Actor | Tipus | Interès en el projecte | Rol | Poder |
| --- | --- | --- | --- | --- | --- |
| A1 | Equip de govern i Gerència de la UAB | Intern | Estalviar costos i complir els compromisos climàtics | Aprova el pressupost | Alt |
| A2 | Comissió d'Economia, Organització, Digitalització i Campus (Consell de Govern) | Intern | Seguiment de la política de sostenibilitat | Aprova el projecte i en rep l'informe anual | Alt |
| A3 | Direcció d'Arquitectura i de Logística | Intern | Gestió de les instal·lacions del campus | Patrocinador intern; coordina les unitats | Alt |
| A4 | Oficina de Sostenibilitat | Intern | Reduir el consum i tenir dades per als informes | Lidera el sistema i analitza les dades | Mitjà |
| A5 | Unitat Tècnica d'Infraestructures i de Manteniment | Intern | Trobar i reparar fuites abans | Rep les alertes i fa les reparacions | Mitjà |
| A6 | Serveis d'informàtica de la UAB | Intern | Seguretat i manteniment dels servidors | Allotja la plataforma i en gestiona els accessos | Mitjà |
| A7 | Grans usuaris: Servei d'Activitat Física, Hospital Veterinari, restauració i laboratoris | Intern | Que el sistema no interfereixi en la seva activitat | Usuaris dels edificis amb més consum; reben informes propis | Baix |
| A8 | Comunitat universitària (estudiants, PDI i PTGAS) | Intern | Campus sostenible; poder avisar de fuites | Usuaris; poden reportar incidències | Baix |
| A9 | Equip del projecte i grups de recerca | Intern | Campus com a laboratori viu | Dissenyen i milloren el sistema | Baix |
| E1 | Aigües de Barcelona | Extern | Xarxa eficient i clients satisfets | Gestiona la xarxa i els 18 comptadors de companyia | Alt |
| E2 | Agència Catalana de l'Aigua | Extern | Estalvi d'aigua en època de sequera | Regula i cobra el cànon de l'aigua | Alt |
| E3 | Ajuntament de Cerdanyola del Vallès | Extern | Gestió de l'aigua al municipi | Possible soci per a ajuts públics | Mitjà |
| E4 | MITECO (PERTE de l'aigua) | Extern | Digitalitzar el cicle de l'aigua | Possible finançador | Alt |
| E5 | Proveïdors de sensors i instal·ladors | Extern | Vendre i mantenir equips | Subministrament i instal·lació | Baix |
| E6 | Altres universitats i municipis | Extern | Copiar solucions que funcionin | Possibles replicadors del model | Baix |

**Com llegir la taula.** A1–A9 són actors interns de la UAB i E1–E6, externs. El poder indica la capacitat de l'actor per aprovar, finançar o bloquejar el projecte (alt, mitjà o baix).

## 2. Mapa d'actors (poder × interès)

Les quatre unitats que decideixen i operen el sistema (A2–A5) tenen alt poder i alt interès, i són les que cal implicar des del primer dia. La posició de cada actor és una valoració de l'equip.

*Diagrama: Quatre unitats de la UAB s'han de gestionar de prop (Mapa d'actors · poder × interès, 15 actors). Es pot veure al [PDF d'aquesta fase](fase4_actors_governanca_i_comunicacio.pdf).*

| Quadrant | Estratègia | Com ho fem |
| --- | --- | --- |
| **Gestionar de prop** (A2–A5) | Implicar-los en les decisions | Formen part del comitè de l'aigua o en reben els informes; participen en el disseny del pilot |
| **Mantenir satisfets** (A1, A6, E1, E2, E4) | Donar-los la informació que necessiten per dir que sí | Informe executiu amb costos i estalvi; reunions puntuals; Aigües de Barcelona com a convidada al comitè |
| **Mantenir informats** (A7–A9, E6) | Explicar el projecte i recollir propostes | Informes per edifici, web, campanya a la comunitat, codi obert |
| **Seguiment mínim** (E3, E5) | Contactar-los quan calgui | Proveïdors en la compra; l'Ajuntament si es busquen ajuts conjunts |

El mapa s'ha de revisar en acabar el pilot: si l'Ajuntament de Cerdanyola (E3) entra com a soci per demanar ajuts del PERTE de l'aigua, passaria al quadrant *Mantenir satisfets*.

## 3. Model de governança

Proposem un **comitè de l'aigua** presidit per l'Oficina de Sostenibilitat, que es reuneix cada mes i fa de pont entre qui aprova el pressupost i qui repara les fuites. Aprofita els òrgans que la UAB ja té i només n'afegeix un.

*Diagrama: Un comitè de l'aigua connecta les decisions de la UAB amb el dia a dia (Model de governança · 5 nivells, qui decideix què). Es pot veure al [PDF d'aquesta fase](fase4_actors_governanca_i_comunicacio.pdf).*

Les decisions baixen de l'estratègia a l'operació, i els informes i indicadors pugen: informe mensual al comitè, trimestral a la Direcció i anual a la Comissió.

**Protocol de resposta a una alerta**

1. El dashboard detecta una anomalia (fuita nocturna, pic puntual o reg fora de pauta) i avisa el tècnic de guàrdia.
2. El tècnic la verifica en menys de 24 h i la marca com a fuita real o falsa alarma.
3. Si és real, es repara en menys de 72 h; si és a la xarxa general, s'avisa Aigües de Barcelona.
4. Es registra el temps de detecció, el de reparació i l'aigua perduda; aquestes dades alimenten els indicadors de la fase 3.

**Dades i transparència.** Les dades són de la UAB, no inclouen informació personal i es publiquen de forma agregada a la web del projecte; el codi del dashboard és obert perquè altres el puguin reutilitzar.

## 4. Estratègia de comunicació

La comunicació té tres objectius: aconseguir l'aprovació i el finançament (equip de govern), que les alertes es converteixin en reparacions (manteniment) i que la comunitat entengui i recolzi el projecte.

**Missatges clau**

1. **A qui decideix:** amb uns 35.000 € la UAB pot estalviar uns 28.600 € l'any; la inversió es recupera en menys d'un any i mig.
2. **A qui gestiona:** cada fuita detectada en hores en lloc de setmanes estalvia milers d'euros i danys als edificis.
3. **A la comunitat:** l'aigua del campus es vigila cada hora; si veus una fuita, avisa-ho.

| Públic | Què li expliquem | Canal | Freqüència | Responsable |
| --- | --- | --- | --- | --- |
| Equip de govern i Comissió de Campus (A1, A2) | Estalvi, retorn de la inversió, indicadors | Informe executiu de 2 pàgines + presentació | Abans del pilot i anual | Oficina de Sostenibilitat |
| Direcció, Oficina i Manteniment (A3–A5) | Alertes, indicadors, prioritats de reparació | Dashboard + reunió del comitè de l'aigua | Contínua; reunió mensual | Coordinador del comitè |
| Tècnics de manteniment (A5) | Com funcionen les alertes i el protocol de resposta | Avisos per correu o mòbil + formació inicial de 2 h | Per alerta; formació a l'inici | Oficina de Sostenibilitat |
| Grans usuaris (A7) | Consum del seu edifici i consells d'estalvi | Informe per edifici | Trimestral | Oficina de Sostenibilitat |
| Comunitat universitària (A8) | Aigua estalviada i com avisar d'una fuita | Web del projecte, codi QR als lavabos, xarxes socials de la UAB, Dia Mundial de l'Aigua (22 de març) | Trimestral + campanya anual | Equip del projecte |
| Aigües de Barcelona i ACA (E1, E2) | Dades de consum i fuites a la xarxa | Reunió tècnica i intercanvi de dades | Semestral | Direcció d'Arquitectura i Logística |
| Altres universitats i municipis (E6) | Resultats i com replicar-ho | Codi obert a GitHub, jornada o article | Anual | Equip del projecte i recerca |

**Calendari de comunicació**

1. **Abans del pilot:** informe executiu i presentació a la Comissió; acord amb manteniment i Aigües de Barcelona.
2. **Inici del pilot:** formació dels tècnics; notícia a la web de la UAB i QR a l'edifici pilot.
3. **Final del pilot:** informe de resultats (aigua i euros estalviats) per decidir l'ampliació.
4. **Operació:** informes mensuals al comitè, trimestrals als usuaris i a la comunitat, i un informe anual públic.

## Fonts

- [UAB – Política de l'aigua](https://www.uab.cat/doc/Politica_Aigua_UAB): unitats responsables de les dades, comptadors, grans usuaris del campus.
- [UAB – Memòria de sostenibilitat 2025](https://www.uab.cat/doc/memoria_sost_OSUAB_2025): comissió del Consell de Govern responsable del campus i la sostenibilitat.
- [La Moncloa – Ajuts del PERTE de digitalització del cicle urbà de l'aigua](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/transicion-ecologica/Paginas/2022/300922-perte-agua-ayudas.aspx)

El comitè de l'aigua i el protocol de resposta són una proposta de l'equip; no existeixen actualment a la UAB.
