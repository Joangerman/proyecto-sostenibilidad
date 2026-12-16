# Gestió intel·ligent de l'aigua a la UAB

Proposta de projecte · Grau en Gestió de Ciutats Intel·ligents i Sostenibles · Universitat Autònoma de Barcelona

Sistema per reduir el consum d'aigua al campus de la UAB mitjançant sensors de consum i fuites, i un dashboard per visualitzar les dades i detectar consums anòmals.

## Enllaços ràpids

| Què | On |
|---|---|
| Prototip (dashboard) | [prototip/index.html](prototip/index.html) · web: *enllaç de GitHub Pages* |
| Presentació | [PDF](presentacio/Aigua_UAB_presentacio.pdf) · [PowerPoint](presentacio/Aigua_UAB_presentacio.pptx) |
| Fase 2 · Disseny i pla de gestió | [Text](fases/fase2_disseny_i_pla_de_gestio.md) · [PDF amb diagrames](fases/fase2_disseny_i_pla_de_gestio.pdf) |
| Fase 3 · Costos, riscos i impacte | [Text](fases/fase3_costos_riscos_i_impacte.md) · [PDF amb diagrames](fases/fase3_costos_riscos_i_impacte.pdf) |
| Fase 4 · Actors, governança i comunicació | [Text](fases/fase4_actors_governanca_i_comunicacio.md) · [PDF amb diagrames](fases/fase4_actors_governanca_i_comunicacio.pdf) |
| Guió de l'exposició | [10 minuts + preguntes](presentacio/guio_exposicio_10_minuts.md) |

## Estat del projecte

| Fase | Contingut | Estat |
|---|---|---|
| 1 | Repte, objectius, criteris d'èxit i rols (aquest README) | Fet |
| 2 | Disseny i pla de gestió: Charter, WBS, Gantt, PERT, RACI i pla d'implementació | Fet |
| 3 | Costos, riscos i impacte | Fet |
| 4 | Actors, governança i comunicació | Fet |
| 5 | Prototip del dashboard amb panell d'alertes | Fet |

## Objectius i finalitat

**Problema.** Avui l'aigua del campus es gestiona sobretot amb lectures globals i revisions puntuals, de manera que una fuita o un consum excessiu pot passar setmanes sense detectar-se. En un context de sequera recurrent a Catalunya, cada metre cúbic perdut té un cost econòmic i ambiental evitable.

**Objectiu general.** Reduir el consum d'aigua del campus detectant pèrdues i usos anòmals gairebé en temps real, i donar als gestors informació clara per decidir on actuar primer.

**Objectius específics.**
- Proposar on col·locar sensors de consum i cabal (entrada general, edificis principals, reg i zones d'alt consum).
- Desenvolupar un dashboard amb mapa, indicadors clau, gràfics i filtres per zona i període.
- Definir regles automàtiques de detecció d'anomalies (fuita nocturna, pic puntual i reg fora de pauta).
- Estimar l'aigua que es podria estalviar si les fuites es detecten i es reparen a temps.

**Finalitat.** Convertir el campus en un laboratori viu de ciutat intel·ligent i sostenible: estalviar aigua i costos, reparar fuites més ràpid, aportar dades per planificar inversions i sensibilitzar la comunitat universitària, amb un model replicable en altres entorns urbans.

## Prototip del dashboard

Obre [`prototip/index.html`](prototip/index.html) amb doble clic. Funciona sense connexió a internet i té tres pestanyes: control de consum, solucions i estalvi.
Arquitectura prevista en una implantació real: sensors, passarel·les LoRaWAN, plataforma (servidors de la UAB, programari lliure) i dashboard.

> **Les dades són simulades.** S'han creat per mostrar el funcionament de l'eina i no representen consums reals de la UAB. Les ubicacions al mapa són orientatives.

El prototip inclou mapa del campus, indicadors clau, evolució diària, perfil horari, comparació entre zones, filtres per zona i període, i un panell d'alertes. Les regles de detecció són: consum nocturn sostingut (possible fuita), pic puntual i reg fora de pauta. S'han introduït tres anomalies a propòsit per demostrar que el sistema les detecta.

## Resultats clau de l'estudi (escenari central)

| Concepte | Valor |
|----------|-------|
| Inversió inicial (campus complet) | 34.760 € |
| Manteniment anual | 3.000 €/any |
| Consum evitat (5 %) | 6.500 m³/any |
| Estalvi brut | 28.600 €/any |
| Retorn de la inversió | 1,4 anys |
| Emissions evitades | 3,4 t CO₂e/any |

Són estimacions de l'equip (escenaris del 3 %, 5 % i 8 %) que un pilot hauria de confirmar.

## Criteris mínims d'èxit

Considerarem que el projecte ha assolit l'èxit si, en acabar el curs, compleix com a mínim aquests criteris:

| # | Criteri | Com ho comprovarem |
|---|---------|--------------------|
| 1 | **Pàgina web del projecte publicada** amb la descripció, els objectius, la planificació i els resultats. | La pàgina és accessible públicament (GitHub Pages) i està enllaçada des d'aquest README. |
| 2 | **Prototip de dashboard funcional** amb mapa del campus, indicadors clau, gràfics de consum i filtres per zona i període. | El dashboard s'obre sense errors i tots els filtres actualitzen el mapa, els indicadors i els gràfics. |
| 3 | **Detecció automàtica d'anomalies** amb almenys tres regles (fuita nocturna, pic puntual i reg fora de pauta). | El panell d'alertes detecta el 100 % de les anomalies introduïdes a les dades de prova, sense falses alarmes a les zones sense anomalies. |
| 4 | **Proposta de desplegament de sensors** al campus: on col·locar-los, quin tipus i quantes dades recullen. | Hi ha un document amb la ubicació dels sensors per zona i la justificació de cada tria. |
| 5 | **Estimació de l'impacte**: aigua que es podria estalviar si es detecten i reparen les fuites a temps. | S'inclou un càlcul raonat de l'estalvi potencial (m³ i %) a partir de les dades del prototip o de fonts públiques. |
| 6 | **Seguiment de la planificació**: el projecte avança segons el diagrama de Gantt. | Cada etapa té les seves tasques al tauler Kanban i, com a mínim, el 80 % estan a "Fet" a la data prevista. |
| 7 | **Memòria i presentació finals** entregades dins del termini. | Entrega al Campus Virtual i presentació oral feta a la data fixada (15 de desembre de 2026). |

## Rols de l'equip

Cada membre té un rol principal, però tothom participa en les decisions importants i en la revisió final de cada entrega.

| Membre | Rol | Responsabilitats principals |
|--------|-----|-----------------------------|
| Joan German | **Coordinació i repositori** | Gestiona el repositori i el GitHub Project, convoca les reunions, vetlla pels terminis i fa les entregues al Campus Virtual. |
| Pol Gamez | **Recerca i contingut** | Recull informació sobre el consum d'aigua a la UAB i casos similars, redacta els objectius i la memòria, cuida la coherència dels textos i ha desenvolupat el prototip del dashboard. |
| Daniel Tormo | **Dades i pàgina web** | Defineix els criteris d'èxit i els indicadors, dissenya les regles d'alertes i desenvolupa la pàgina web del projecte. |
| Gerard Rios | **Planificació i avaluació** | Manté el diagrama de Gantt i el tauler Kanban, proposa la ubicació dels sensors, avalua els resultats del prototip i prepara la presentació visual. |

## Etapes del treball

1. Diagnòstic i plantejament
2. Disseny del sistema
3. Pilot amb sensors
4. Dashboard
5. Regles d'alertes i calibratge
6. Avaluació
7. Ampliació i tancament

## Planificació (diagrama de Gantt)

Del 26 d'octubre al 15 de desembre de 2026, data de l'entrega i la presentació finals. Les tasques detallades i les dates exactes són al GitHub Project.

```mermaid
gantt
    title Gestió intel·ligent de l'aigua a la UAB
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Preparació
    Diagnòstic i plantejament      :a1, 2026-10-26, 19d
    Disseny del sistema            :a2, 2026-10-29, 20d

    section Desenvolupament
    Pilot amb sensors              :b1, 2026-11-09, 9d
    Dashboard                      :b2, 2026-11-16, 17d
    Regles d'alertes i calibratge  :b3, 2026-11-18, 17d

    section Tancament
    Pàgina web (GitHub Pages)      :c1, 2026-12-01, 4d
    Avaluació i ampliació          :c2, 2026-12-02, 3d
    Memòria                        :c3, 2026-11-30, 11d
    Presentació                    :c4, 2026-12-07, 5d
    Assaig i revisió final         :c5, 2026-12-14, 1d
    Entrega i presentació          :milestone, m1, 2026-12-15, 0d
```
Fites clau: fi del disseny del sistema (17/11), dashboard acabat (02/12), web publicada (04/12), memòria acabada (10/12) i entrega (15/12) i presentació (17/12).


## Fonts i llicències

Mapa: plànol del campus de la UAB. El dashboard està fet amb HTML, CSS i JavaScript, sense llibreries externes.
- Dades de consum i política de l'aigua: web de la UAB.
