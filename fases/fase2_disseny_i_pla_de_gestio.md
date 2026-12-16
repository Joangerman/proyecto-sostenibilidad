# Fase 2 · Disseny i pla de gestió

**Gestió intel·ligent de l'aigua a la UAB**

26/11/2026 · Joan German, Pol Gamez, Daniel Tormo i Gerard Rios

## 1. Project Charter

El projecte dissenya, en set setmanes, un sistema de sensors i un dashboard per detectar fuites i consums anòmals d'aigua al campus de la UAB, i el presenta el 15 de desembre de 2026.

| Camp | Contingut |
| --- | --- |
| **Nom del projecte** | Gestió intel·ligent de l'aigua a la UAB |
| **Justificació** | Ara l'aigua del campus es controla amb lectures globals i revisions puntuals, i una fuita pot passar setmanes sense detectar-se. En un context de sequera recurrent, cada m³ perdut és un cost econòmic i ambiental evitable. |
| **Objectiu general** | Reduir el consum d'aigua del campus detectant pèrdues i usos anòmals gairebé en temps real, i donar als gestors informació clara per decidir on actuar primer. |
| **Objectius específics** | 1) Proposar on col·locar sensors de consum i cabal. 2) Desenvolupar un dashboard amb mapa, indicadors, gràfics i filtres. 3) Definir tres regles automàtiques de detecció d'anomalies. 4) Estimar l'aigua que es podria estalviar. |
| **Abast resumit** | Disseny del sistema, proposta de sensors, prototip de dashboard amb dades simulades, web del projecte i memòria. No inclou la instal·lació real de sensors (vegeu l'apartat 2). |
| **Beneficiaris** | Servei de manteniment del campus (detecta i repara fuites abans), gestors de la universitat (dades per prioritzar inversions) i comunitat universitària (sensibilització). |
| **Durada** | Del 26 d'octubre al 15 de desembre de 2026 (7 setmanes). |
| **Fites clau** | Fi del disseny del sistema (17/11) · Dashboard acabat (02/12) · Web publicada (04/12) · Memòria acabada (10/12) · Entrega i presentació (15/12). |
| **Equip** | Joan German (coordinació), Pol Gamez (recerca i contingut), Daniel Tormo (dades i web), Gerard Rios (planificació i avaluació). |
| **Recursos** | 4 persones, eines gratuïtes (GitHub i GitHub Pages) i dades simulades. Cost directe del projecte acadèmic: 0 €. El cost d'una implantació real es calcula a la fase 3. |
| **Criteris d'èxit** | Els 7 criteris mínims del README (web publicada, dashboard funcional, 3 regles d'alerta, proposta de sensors, estimació de l'estalvi, seguiment del Gantt i entrega a temps). |
| **Patrocinador / client** | Professor de l'assignatura (avaluació). En una implantació real: la gerència i el servei de manteniment de la UAB. |

## 2. Abast

El projecte arriba fins al disseny i el prototip; la instal·lació real de sensors queda fora i es descriu com a pla d'implementació (apartat 9).

| Inclou | No inclou |
| --- | --- |
| Diagnòstic del consum d'aigua al campus a partir de fonts públiques | Compra i instal·lació física de sensors |
| Mapa de zones i proposta d'ubicació i tipus de sensors | Connexió amb els comptadors reals de la UAB |
| Arquitectura de dades (sensor → plataforma → dashboard) | Reparació de fuites o obres a les instal·lacions |
| Dashboard amb dades simulades: mapa, indicadors, gràfics, filtres i alertes | Manteniment del sistema després del curs |
| Tres regles de detecció: fuita nocturna, pic puntual i reg fora de pauta | Altres recursos (energia, residus) |
| Estimació de l'estalvi potencial (m³ i %) |  |
| Web del projecte, memòria i presentació final |  |

**Supòsits.** Les dades simulades reprodueixen patrons de consum realistes. Les fonts públiques sobre el consum de la UAB són suficients per al diagnòstic.

**Restriccions.** Data límit fixa (15/12/2026), pressupost de 0 €, equip de 4 persones a temps parcial i eines gratuïtes (el repositori ha de ser públic per usar GitHub Pages).

## 3. Entregables

El projecte lliura nou entregables, l'últim el 15 de desembre de 2026.

| # | Entregable | Data | Responsable |
| --- | --- | --- | --- |
| E1 | Repositori i GitHub Project (Kanban + Roadmap) | 21/10 (fet) | Joan |
| E2 | Fase 1: repte, objectius, criteris d'èxit i rols (README) | 13/11 (fet) | Pol i Daniel |
| E3 | Fase 2: aquest document (Charter, WBS, Gantt, PERT, RACI, pla d'implementació) | 07/12 | Joan i Gerard |
| E4 | Proposta de desplegament de sensors | 17/11 | Gerard |
| E5 | Prototip de dashboard amb panell d'alertes | 02/12 | Pol |
| E6 | Web del projecte a GitHub Pages | 04/12 | Daniel |
| E7 | Informe d'avaluació i estimació de l'estalvi | 04/12 | Gerard i Daniel |
| E8 | Memòria final | 10/12 | Pol |
| E9 | Presentació oral | 15/12 | Gerard (tot l'equip presenta) |

## 4. Estructura de desglossament del treball (WBS)

El projecte es divideix en 8 paquets de treball: les 7 etapes del README més un paquet transversal de gestió del projecte.

*Diagrama: El projecte es divideix en 8 paquets de treball i 23 tasques (WBS · 8 paquets de treball, 23 tasques). Es pot veure al [PDF d'aquesta fase](fase2_disseny_i_pla_de_gestio.pdf).*

Cada tasca de la WBS és una targeta al GitHub Project, amb les dates «Inici» i «Fi» del seu paquet.

## 5. Activitats i recursos

El projecte necessita unes 100 hores de feina de l'equip i cap despesa: totes les eines són gratuïtes.

| Recurs | Detall | Per a què | Cost |
| --- | --- | --- | --- |
| **Humans** | 4 persones, unes 3–4 h/setmana cadascuna durant 7 setmanes (≈ 100 h en total, estimació) | Totes les activitats de la WBS | 0 € (projecte acadèmic) |
| **GitHub + GitHub Projects** | Repositori, Kanban i Roadmap | Codi, documentació i seguiment de tasques | Gratuït |
| **GitHub Pages** | Allotjament de la web | Pàgina pública del projecte (requereix repositori públic) | Gratuït |
| **HTML, CSS i JavaScript (sense llibreries externes)** | Codi del dashboard | Mapa sobre el plànol del campus, gràfics i alertes | Gratuït |
| **Dades** | Dades simulades + fonts públiques sobre el consum d'aigua | Diagnòstic i proves de les alertes | Gratuït |
| **Ordinadors personals** | Un per membre | Desenvolupament i redacció | Ja disponibles |
| **Reunions** | 1 videotrucada setmanal de 30 min + revisió final el 14/12 | Coordinació i decisions | Gratuït |

Les activitats detallades són els paquets de treball de la WBS (apartat 4), amb les dates del Gantt (apartat 6).

## 6. Cronograma (diagrama de Gantt)

El treball va del 26 d'octubre al 15 de desembre de 2026 i les etapes se solapen per guanyar temps: el dashboard i les alertes avancen en paral·lel, i la memòria comença abans que acabi l'avaluació.

*Diagrama: Set setmanes de treball fins a l'entrega del 15 de desembre (Gantt · 26/10 – 15/12/2026). Es pot veure al [PDF d'aquesta fase](fase2_disseny_i_pla_de_gestio.pdf).*

Les mateixes dates estan als camps «Inici» i «Fi» de les targetes del GitHub Project, i la vista Roadmap mostra aquest mateix Gantt.

## 7. PERT i camí crític

El projecte dura 46,5 dies esperats dels 50 disponibles (26/10 – 15/12), i hi ha un 95 % de probabilitat d'acabar a temps. El camí crític és A → C → D → E → F → H → I → K → M: un retard en qualsevol d'aquestes activitats endarrereix l'entrega.

Per a cada activitat s'estimen tres durades en dies (optimista *o*, més probable *m* i pessimista *p*) i es calcula la durada esperada:

```latex
t_e = \frac{o + 4m + p}{6} \qquad \sigma^2 = \left(\frac{p - o}{6}\right)^2
```

| Act. | Descripció (paquet WBS) | Precedents | o | m | p | tₑ (dies) | Marge (dies) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | Recerca i context (1.1) | – | 3 | 5 | 8 | 5,2 | 0 |
| B | Problema, objectius i criteris (1.2–1.3) | A | 3 | 4 | 6 | 4,2 | 31,8 |
| C | Mapa de zones i ubicació de sensors (2.1, 2.3) | A | 5 | 7 | 10 | 7,2 | 0 |
| D | Sensors i arquitectura de dades (2.2) | C | 3 | 5 | 8 | 5,2 | 0 |
| E | Pilot i dades simulades (3) | D | 2 | 3 | 5 | 3,2 | 0 |
| F | Dashboard (4) | E | 8 | 10 | 14 | 10,3 | 0 |
| G | Regles d'alertes i panell (5.1–5.2) | E | 4 | 6 | 9 | 6,2 | 4,2 |
| H | Prova i calibratge de les alertes (5.3) | F, G | 2 | 3 | 5 | 3,2 | 0 |
| I | Avaluació i estimació de l'estalvi (6) | H | 2 | 3 | 4 | 3,0 | 0 |
| J | Web a GitHub Pages (7.1) | B, F | 3 | 4 | 6 | 4,2 | 10,2 |
| K | Memòria final (7.2) | I | 6 | 8 | 11 | 8,2 | 0 |
| L | Presentació oral (7.3) | I | 3 | 5 | 7 | 5,0 | 3,2 |
| M | Assaig, revisió i entrega (7.4) | J, K, L | 1 | 1 | 2 | 1,2 | 0 |

*Diagrama: Camí crític: 46,5 dies dels 50 disponibles (3,5 dies de marge) (Xarxa PERT · 13 activitats, camí crític en blau). Es pot veure al [PDF d'aquesta fase](fase2_disseny_i_pla_de_gestio.pdf).*

**Probabilitat d'acabar a temps.** La variància del camí crític és 4,42 (σ = 2,1 dies). Amb 50 dies disponibles, Z = (50 − 46,5) / 2,1 = 1,67, que correspon a un 95 % de probabilitat d'entregar a temps.

El PERT suposa que cada activitat comença quan acaben les anteriors; el Gantt solapa algunes etapes, per això les dates no coincideixen exactament. El paquet 8 (gestió del projecte) és transversal i no entra a la xarxa.

## 8. Estructura organitzativa i matriu RACI

L'equip té una estructura plana amb una coordinació: Joan coordina i aprova cada entrega, i Pol, Daniel i Gerard lideren cadascun la seva àrea. Les decisions importants es prenen entre tots a la reunió setmanal.

| Membre | Rol | Àrea que lidera |
| --- | --- | --- |
| Joan German | Coordinació i repositori | Gestió del projecte, GitHub, entregues |
| Pol Gamez | Recerca i contingut | Recerca, objectius, dashboard, memòria |
| Daniel Tormo | Dades i pàgina web | Criteris d'èxit, arquitectura de dades, alertes, web |
| Gerard Rios | Planificació i avaluació | Gantt i Kanban, sensors, avaluació, presentació |

**Matriu RACI.** R = fa la feina · A = respon del resultat i l'aprova (només un per tasca) · C = consultat · I = informat.

| Tasca | Joan | Pol | Daniel | Gerard |
| --- | --- | --- | --- | --- |
| Gestió del projecte i reunions | A/R | I | I | C |
| Recerca i context | A | R | C | C |
| Problema i objectius | A | R | C | C |
| Criteris d'èxit i indicadors | A | C | R | C |
| Mapa de zones i ubicació de sensors | A | I | C | R |
| Arquitectura de dades i tipus de sensors | A | C | R | C |
| Dades simulades i dashboard | A | R | C | C |
| Regles d'alertes i calibratge | A | C | R | C |
| Avaluació i estimació de l'estalvi | A | I | C | R |
| Gantt i Kanban | A | I | I | R |
| Web a GitHub Pages | A | C | R | I |
| Memòria final | A | R | C | C |
| Presentació | A | C | C | R |
| Entrega al Campus Virtual | A/R | I | I | I |

## 9. Pla d'implementació

Si la UAB adoptés la proposta, el sistema es desplegaria de manera gradual en cinc fases d'uns 18 mesos en total; cada fase només comença si l'anterior compleix el seu criteri de pas. Les durades són orientatives.

1. **Fase 0 – Acord i preparació (2 mesos).** Presentar la proposta a la gerència i al servei de manteniment, aconseguir accés a les lectures dels comptadors actuals i triar l'edifici pilot.
   - *Criteri de pas:* acord signat i edifici pilot escollit.
2. **Fase 1 – Pilot (3 mesos).** Instal·lar sensors al comptador general i a un edifici d'alt consum, connectar-los al dashboard i activar les tres regles d'alerta.
   - *Criteri de pas:* el sistema detecta les fuites reals del pilot i les falses alarmes són poques.
3. **Fase 2 – Calibratge i avaluació (2 mesos).** Ajustar els llindars de les alertes, mesurar l'aigua estalviada i el temps de reparació, i comparar-ho amb la situació anterior.
   - *Criteri de pas:* estalvi mesurat que justifica ampliar la inversió.
4. **Fase 3 – Ampliació (6 mesos).** Estendre els sensors als edificis principals i a les zones de reg, i formar el personal de manteniment en l'ús del dashboard.
   - *Criteri de pas:* tots els edificis prioritaris connectats.
5. **Fase 4 – Operació i millora contínua (permanent).** El servei de manteniment gestiona les alertes, es publica un informe anual de consum i el model es comparteix perquè altres campus o municipis el puguin replicar.

Els costos de cada fase, el finançament i els riscos es concretaran a la fase 3 del treball; els actors implicats i la governança, a la fase 4.
