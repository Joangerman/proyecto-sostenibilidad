# Fase 3 · Costos, riscos i impacte

**Gestió intel·ligent de l'aigua a la UAB**

26/11/2026 · Joan German, Pol Gamez, Daniel Tormo i Gerard Rios

## 1. Estimació de costos i recursos

*(pendent)*

## 2. Estimació de l'estalvi i retorn de la inversió

*(pendent)*

## 3. Models de finançament

*(pendent)*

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

*(pendent)*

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

*(pendent)*
