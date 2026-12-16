# Fase 3 · Costos, riscos i impacte

**Gestió intel·ligent de l'aigua a la UAB**

26/11/2026 · Joan German, Pol Gamez, Daniel Tormo i Gerard Rios

## 1. Estimació de costos i recursos

Implantar el sistema a tot el campus costaria uns 35.000 € d'inversió inicial i uns 3.000 € l'any de manteniment. La proposta aprofita els 18 comptadors de companyia de la UAB, que ja són telemesurables, i els 10 comptadors propis instal·lats el 2023 a l'edifici C ([Política de l'aigua UAB](https://www.uab.cat/doc/Politica_Aigua_UAB)): s'hi afegeixen emissors LoRaWAN en lloc de canviar-los.

| Partida | Quantitat | Preu unitari | Total | Origen del preu |
| --- | --- | --- | --- | --- |
| Emissor de polsos LoRaWAN per als comptadors existents (tipus Milesight EM300-DI) | 28 | 90 € | 2.520 € | Botigues en línia, 63–96 € ([invibit](https://invibitshop.com/products/milesight-em300-di-lorawan-pulse-counter-sensor-eu868), [domadoo](https://www.domadoo.fr/es/contadores-inteligentes/7273-milesight-contador-de-impulsos-lorawan-ip67-em300-di-6974225033423.html)) |
| Comptadors divisionaris nous (edificis principals i reg) | 30 | 300 € | 9.000 € | Estimació nostra: cal demanar pressupost |
| Emissor de polsos per als comptadors nous | 30 | 90 € | 2.700 € | Com la primera fila |
| Passarel·les LoRaWAN (tipus Milesight UG65) | 4 | 470 € | 1.880 € | Botigues en línia, 356–558 € ([domadoo](https://www.domadoo.fr/es/pasarelas-lorawan/8595-milesight-pasarela-lora-4g-lte-con-antena-externa.html)) |
| Instal·lació dels comptadors nous (lampisteria) | 30 | 250 € | 7.500 € | Estimació nostra |
| Integració de dades i posada en producció del dashboard | 200 h | 35 €/h | 7.000 € | Estimació nostra |
| Formació del personal de manteniment | – | – | 1.000 € | Estimació nostra |
| **Subtotal** |  |  | **31.600 €** |  |
| Imprevistos (10 %) |  |  | 3.160 € |  |
| **Inversió inicial total** |  |  | **34.760 €** |  |
| **Manteniment anual** (bateries i recanvis, allotjament, 40 h de tècnic) |  |  | **3.000 €/any** | Estimació nostra |

Les passarel·les arriben a uns 2 km en zona urbana i admeten més de 2.000 sensors cadascuna, de manera que quatre n'haurien de cobrir el campus; el pilot ho ha de comprovar. El programari pot ser lliure (servidor LoRaWAN de codi obert i el dashboard del prototip), allotjat als servidors de la UAB.

**Recursos humans.** Un tècnic de la Unitat Tècnica d'Infraestructures i de Manteniment com a responsable de les alertes, una persona de l'Oficina de Sostenibilitat per a l'anàlisi de dades i, opcionalment, estudiants en pràctiques o TFG per millorar el dashboard. El projecte acadèmic actual (fases 1–5) té un cost directe de 0 €.

## 2. Estimació de l'estalvi i retorn de la inversió

En l'escenari central (evitar un 5 % del consum en fuites i usos anòmals), el sistema estalviaria uns 6.500 m³ i 28.600 € l'any, i la inversió es recuperaria en menys d'un any i mig.

**Dades de partida.** El 2025 la UAB va consumir 130.700 m³ d'aigua i hi va gastar uns 573.000 € ([UAB, consum d'aigua](https://www.uab.cat/web/water/water-consumption-1345849198890.html)). Això dona un cost mitjà de **4,38 €/m³** (subministrament, cànon i sanejament inclosos). Els pics de consum del campus s'atribueixen sobretot a fuites, i el 2019, l'any de més consum de la dècada, n'hi va haver diverses ([Política de l'aigua UAB](https://www.uab.cat/doc/Politica_Aigua_UAB)).

| Escenari | Consum evitat | m³/any | Estalvi brut | Estalvi net (− 3.000 € manteniment) | Retorn de la inversió (34.760 €) |
| --- | --- | --- | --- | --- | --- |
| Prudent | 3 % | 3.921 | 17.190 € | 14.190 € | 2,4 anys |
| **Central** | **5 %** | **6.535** | **28.650 €** | **25.650 €** | **1,4 anys** |
| Optimista | 8 % | 10.456 | 45.840 € | 42.840 € | 0,8 anys |

Els percentatges són una hipòtesi nostra que el pilot (fase 1 del pla d'implementació) ha de confirmar.

**Exemple d'una sola fuita.** La Política de l'aigua de la UAB descriu una fuita de 7 m³/h (168 m³/dia) a l'entrada de la Facultat de Traducció i d'Interpretació. Si el sistema la detecta en 1 dia en lloc de 14, s'eviten 2.184 m³, uns **9.570 €**: una sola fuita d'aquest tipus paga una quarta part de la inversió.

**Emissions.** La UAB atribueix 68 t de CO₂ equivalent al subministrament i sanejament de l'aigua; l'escenari central n'evitaria unes 3,4 t l'any.

## 3. Models de finançament

La via més realista és el pressupost propi de la UAB per al pilot, i un model d'autofinançament amb l'estalvi per a l'ampliació; els fons del PERTE de l'aigua només són accessibles amb un soci municipal o operador.

| Font | Com funciona | Encaix amb el projecte |
| --- | --- | --- |
| **Pressupost propi de la UAB** | La Política de l'aigua preveia una inversió d'uns 680.000 € el 2024, sobretot en canvi d'aixetes, dins del Pla Campus SiS 2023-2027 | **Alt.** El projecte complet seria un 5 % d'aquesta xifra. Recomanat per pagar el pilot (fase 1) |
| **Autofinançament amb l'estalvi** | L'estalvi dels primers anys paga l'ampliació a la resta del campus | **Alt.** Amb un retorn d'1,4 anys a l'escenari central, l'ampliació es pot pagar amb els diners estalviats |
| **Col·laboració amb Aigües de Barcelona** | La companyia ja va afegir telemesura als seus comptadors del campus entre 2018 i 2022 sense cost per a la UAB | **Mitjà.** Podria cedir les dades en temps real i assumir part dels emissors |
| **PERTE de digitalització del cicle de l'aigua (MITECO)** | Ajuts de 3 a 10 M€ per projecte, amb una intensitat del 60 % al 90 %, per a administracions i operadors que sumin més de 20.000 habitants ([La Moncloa](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/transicion-ecologica/Paginas/2022/300922-perte-agua-ayudas.aspx)) | **Baix directament.** La UAB sola no hi encaixa; caldria entrar dins d'un projecte més gran amb l'Ajuntament de Cerdanyola o l'operador. Cal comprovar si hi ha convocatòries obertes |
| **Recerca i innovació docènt** | TFG, TFM i projectes d'innovació docènt sobre el campus com a laboratori viu | **Mitjà.** Redueix el cost de desenvolupament del programari (7.000 € de la taula de costos) |

**Proposta.** Pilot pagat amb pressupost propi (≈ 8.000 €: 1 passarel·la, 10 emissors, 5 comptadors nous i la integració inicial), i ampliació pagada amb l'estalvi demostrat i, si escau, amb la col·laboració de l'operador.

## 4. Matriu de riscos

Quatre riscos són crítics. Les falses alarmes (R3) es resolen calibrant les regles al pilot; els altres tres no són tècnics sinó organitzatius: que la UAB no doni accés a les dades (R1), que les alertes no portin a reparacions ràpides (R4) i que no hi hagi diners per ampliar (R8). Tots tres es resolen abans del pilot amb un acord amb la universitat.

*Diagrama: Quatre riscos en zona vermella: R1, R3, R4 i R8 (Matriu de riscos · probabilitat × impacte, 9 riscos). Es pot veure al [PDF d'aquesta fase](fase3_costos_riscos_i_impacte.pdf).*

| Codi | Risc | Probabilitat | Impacte | Mesura de mitigació | Responsable |
| --- | --- | --- | --- | --- | --- |
| R1 | La UAB no dóna accés a les dades dels comptadors | Mitjana | Alt | Acord amb l'Oficina de Sostenibilitat a la fase 0; començar amb els comptadors propis de l'edifici C | Coordinació |
| R2 | Cobertura LoRaWAN insuficient (soterranis, edificis gruixuts) | Mitjana | Mitjà | Prova de cobertura al pilot; passarel·les addicionals o emissors NB-IoT | Dades |
| R3 | Massa falses alarmes i el personal deixa de fer-hi cas | Alta | Mitjà | Calibrar els llindars durant 2 mesos; revisar les regles cada mes; objectiu < 10 % | Dades |
| R4 | Les alertes no es tradueixen en reparacions ràpides | Mitjana | Alt | Protocol amb manteniment: responsable designat i termini de resposta (< 72 h) | Manteniment UAB |
| R5 | El cost real supera el pressupost | Mitjana | Mitjà | 10 % d'imprevistos; pressupostos reals abans de comprar; pilot abans d'ampliar | Coordinació |
| R6 | Bateries o sensors que fallen i dades perdudes | Mitjana | Baix | Bateries de 5–10 anys; alerta automàtica de «sensor sense senyal» | Manteniment UAB |
| R7 | Problemes de ciberseguretat o accés no autoritzat al dashboard | Baixa | Mitjà | Xarxa separada, accés amb credencials UAB, dades sense informació personal | Serveis informàtics |
| R8 | No hi ha finançament per ampliar a tot el campus | Mitjana | Alt | Demostrar l'estalvi al pilot; pagar l'ampliació amb l'estalvi; buscar socis (apartat 3) | Coordinació |
| R9 | L'estalvi real és menor que l'estimat | Mitjana | Mitjà | Escenari prudent (3 %) encara rendible; mesurar abans i després al pilot | Avaluació |

Probabilitat i impacte són valoracions de l'equip, en una escala de tres nivells.

## 5. Teoria del Canvi

La cadena del projecte és simple: si les dades arriben cada hora i algú actua sobre cada alerta, les fuites es reparen abans i el consum baixa. El punt clau són els resultats (en blau), que es mesuren amb els indicadors de l'apartat 7.

*Diagrama: Detectar les fuites en menys d'un dia redueix el consum un 5 % (Teoria del Canvi · del problema a l'impacte). Es pot veure al [PDF d'aquesta fase](fase3_costos_riscos_i_impacte.pdf).*

Si un dels supòsits falla, la cadena es trenca; per això cada un té una mesura a la matriu de riscos (R1, R4, R9 i R3).

## 6. Impactes directes, indirectes i induïts

L'impacte directe és menys aigua perduda i menys despesa; els indirectes i induïts arriben a la gestió del campus, a la comunitat universitària i a altres entorns urbans que puguin copiar el model.

| Tipus | Ambiental | Econòmic | Social i institucional |
| --- | --- | --- | --- |
| **Directe** (causat pel sistema) | ≈ 6.500 m³/any d'aigua potable estalviada; ≈ 3,4 t CO₂e/any menys | ≈ 28.600 €/any menys de factura; fuites reparades en hores en lloc de setmanes | Personal de manteniment amb informació en temps real; menys danys per aigua als edificis |
| **Indirecte** (conseqüència del directe) | Menys pressió sobre el sistema Ter-Llobregat en època de sequera | Dades per prioritzar la renovació de canonades i les inversions on més rendeixen | Compliment dels compromisos de la Política de l'aigua i del Pla Campus SiS 2023-2027 |
| **Induït** (canvis en altres actors) | Altres campus o municipis repliquen el sistema | Mercat per a serveis locals de sensors i anàlisi de dades | Sensibilització de la comunitat universitària; el campus com a laboratori viu per a la docència i la recerca (TFG, TFM) |

**Impactes negatius a vigilar.** Residus electrònics (bateries i sensors al final de la vida útil), que cal gestionar amb recollida selectiva, i una petita càrrega de feina nova per al servei de manteniment.

## 7. Indicadors de sostenibilitat

Nou indicadors mesuren si el sistema funciona i si redueix el consum; tots surten del mateix dashboard. Es vinculen a l'ODS 6.4 (ús eficient de l'aigua), l'ODS 11 (ciutats sostenibles) i l'ODS 13 (acció climàtica).

| Indicador | Valor de partida | Objectiu (1 any d'operació) | Font | Freqüència |
| --- | --- | --- | --- | --- |
| Consum total d'aigua del campus | 130.700 m³ (2025) | ≤ 124.200 m³ (− 5 %) | Comptadors + factures | Mensual |
| Reducció respecte de l'any base de la UAB (2022: 192.773 m³) | − 32 % (2025) | ≤ − 35 % | Indicador de la Política de l'aigua | Anual |
| Despesa en aigua | 573.000 € (2025) | − 28.600 € | Factures | Anual |
| Emissions associades a l'aigua | 68 t CO₂e | − 3,4 t CO₂e | Càlcul de l'Oficina de Sostenibilitat | Anual |
| Temps mitjà fins a detectar una fuita | Dies o setmanes (sense mesura) | < 24 h | Panell d'alertes | Per alerta |
| Temps mitjà de l'alerta a la reparació | Sense mesura | < 72 h | Registre de manteniment | Per alerta |
| Cabal nocturn mínim per edifici (indica fuites) | Es mesura al pilot | − 30 % respecte del pilot | Sensors | Setmanal |
| Percentatge del consum mesurat amb telemesura cada hora | Només comptadors generals i edifici C | ≥ 90 % | Inventari de sensors | Semestral |
| Alertes que resulten ser falses alarmes | – | < 10 % | Panell d'alertes | Mensual |

La reducció del 32 % des del 2022 ja s'ha aconseguit amb altres mesures (canvi d'aixetes, reg mínim), per això l'objectiu del sistema és mantenir aquest nivell i baixar uns punts més detectant fuites.

## Fonts

- [UAB – Water consumption](https://www.uab.cat/web/water/water-consumption-1345849198890.html): consum i despesa d'aigua del 2025, emissions.
- [UAB – Política de l'aigua](https://www.uab.cat/doc/Politica_Aigua_UAB): comptadors, fuites, reg, inversió prevista i òrgans responsables.
- [UAB – Seguiment de la política climàtica 2025-2026](https://www.uab.cat/doc/Seg_Politica_Climatica_UAB_26_en): consum d'aigua 2022–2024.
- [La Moncloa – Ajuts del PERTE de digitalització del cicle urbà de l'aigua (2022)](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/transicion-ecologica/Paginas/2022/300922-perte-agua-ayudas.aspx)
- Preus d'equips: [Milesight EM300-DI (invibit)](https://invibitshop.com/products/milesight-em300-di-lorawan-pulse-counter-sensor-eu868), [Milesight EM300-DI (domadoo)](https://www.domadoo.fr/es/contadores-inteligentes/7273-milesight-contador-de-impulsos-lorawan-ip67-em300-di-6974225033423.html), [Milesight UG65 (domadoo)](https://www.domadoo.fr/es/pasarelas-lorawan/8595-milesight-pasarela-lora-4g-lte-con-antena-externa.html).

Les xifres marcades com a «estimació nostra» no provenen de cap font i s'han de confirmar amb pressupostos reals.
