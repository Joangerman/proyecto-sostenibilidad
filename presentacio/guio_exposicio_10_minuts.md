# Guió de l'exposició · 10 minuts

14/12/2026

Exposició de dijous: 10 minuts de presentació i 5 minuts de preguntes. Les 23 diapositives duren 9 minuts i 40 segons, amb 20 segons de marge per als canvis de torn. Cada persona parla entre 2 i 2,5 minuts.

## Repartiment i temps

| Qui | Diapositives | Temps | Comença al minut |
| --- | --- | --- | --- |
| Joan | 1, 2, 3 | 1:15 | 0:00 |
| Pol | 4, 5 | 1:00 | 1:15 |
| Gerard | 6 a 11 | 2:40 | 2:15 |
| Daniel | 12 a 17 | 2:20 | 4:55 |
| Joan | 18 | 0:30 | 7:15 |
| Pol | 19, 20, 21 | 1:10 | 7:45 |
| Joan | 22, 23 | 0:45 | 8:55 |
| **Total** | 23 | **9:40** | fins al 9:40 + 20 s de canvis |

En total: Joan 2:30, Pol 2:10, Gerard 2:40 i Daniel 2:20. El ritme és d'unes 130 paraules per minut: el text de cada diapositiva està escrit per llegir-se en el temps que marca.

## Guió del Joan

**Diapositives 1, 2, 3, 18, 22 i 23 · 2:30 en total.** Obres la presentació (minut 0:00), tornes a parlar després del Daniel (minut 7:15) i la tanques (minut 8:55).

### 1 · Portada · Joan · 0:15

Bon dia. Som en Joan, en Pol, en Daniel i en Gerard. Us presentem un sistema per gestionar l'aigua del campus de forma intel·ligent: detectar les fuites en hores, no en setmanes.

### 2 · Una sola fuita, 168 m³ al dia · Joan · 0:30

Comencem amb un cas real. A l'entrada de la Facultat de Traducció hi havia una fuita que perdia 168 m³ d'aigua al dia: una piscina olímpica cada quinze dies. Avui la UAB no mesura cada edifici, i una fuita així es descobreix a la factura. Si s'hagués detectat en un dia, s'haurien estalviat gairebé 10.000 €.

### 3 · La UAB ja ha reduït un 32 % · Joan · 0:30

La UAB ja ha fet feina: des del 2022 ha baixat el consum un 32 %, fins a 130.700 m³. Però encara paga 573.000 € l'any i només té 28 comptadors amb lectura a distància. El pas següent és trobar les fuites a temps, i el nostre objectiu és baixar un 5 % més. El Pol us explica com.

### 18 · Governança · Joan · 0:30

Proposem quatre nivells. La Comissió de Campus aprova el pressupost, Arquitectura decideix les inversions i un comitè de l'aigua nou revisa els indicadors cada mes. A baix, manteniment té un protocol clar: revisar cada alerta en 24 hores i reparar-la en 72. El Pol us ensenya el prototip.

### 22 · Implantació · Joan · 0:25

No ho proposem tot de cop. Primer un acord per les dades, després un pilot de 8.000 € en un edifici. Al mes set el comitè decideix: només s'amplia si el pilot demostra que estalvia.

### 23 · Conclusió · Joan · 0:20

En resum: amb menys de 35.000 €, la UAB pot detectar les fuites en hores i recuperar la inversió en un any i mig. Després, 6.500 m³ d'aigua i 28.650 € cada any. Moltes gràcies. Preguntes?

---

## Guió del Pol

**Diapositives 4, 5, 19, 20 i 21 · 2:10 en total.** Parles després del Joan (minut 1:15) i tornes després del Joan per presentar el prototip (minut 7:45).

### 4 · La nostra proposta · Pol · 0:35

El sistema té sis peces. Aprofitem els 28 comptadors que ja hi ha i n'afegim 30. Cada un envia la lectura cada hora per LoRaWAN, una xarxa de ràdio de baix consum, i quatre passarel·les cobreixen tot el campus. Les dades arriben a un dashboard, on tres regles detecten fuites nocturnes, pics i reg fora d'hora. L'avís va directe a manteniment.

### 5 · Objectius i abast · Pol · 0:25

L'objectiu és reduir un 5 % el consum detectant les fuites en menys de 24 hores. Per fer-ho: decidir on van els sensors, fer el dashboard, automatitzar les alertes i calcular l'estalvi. Som un projecte de disseny: no comprem sensors ni fem obres, però deixem un prototip que funciona. El Gerard us explica com ens hem organitzat.

### 19 · Prototip · Pol · 0:25

Aquest és el prototip. Hem simulat 60 dies de lectures de 11 punts del campus, escalades al consum real, i hi hem amagat tres anomalies. El sistema les troba totes tres i no dona cap falsa alarma.

### 20 · Com es veu una fuita · Pol · 0:25

De nit, un edifici gairebé no hauria de gastar aigua. A l'edifici K, en canvi, el consum no baixa de 0,76 m³ per hora, gairebé cinc vegades l'habitual. Després de tres nits així salta l'alerta. Aquesta fuita perd 14 m³ al dia.

### 21 · Solucions i estalvi · Pol · 0:20

El dashboard no només avisa: cada alerta té els passos per reparar-la, un responsable i un termini. I a la pestanya d'estalvi es veu l'impacte: amb un 5 % menys, 6,5 milions de litres l'any.

---

## Guió del Gerard

**Diapositives 6 a 11 · 2:40 en total.** Parles després del Pol (minut 2:15), tot seguit.

### 6 · WBS · Gerard · 0:25

Hem dividit la feina en 8 paquets: les set etapes, del diagnòstic al tancament, més la gestió del projecte. En total són 23 tasques, i cadascuna té un responsable i unes dates al Kanban de GitHub.

### 7 · Gantt · Gerard · 0:30

Aquí teniu les 13 activitats del 26 d'octubre al 15 de desembre. Les barres fosques són el camí crític: si una es retarda, es retarda l'entrega. Per guanyar temps hem solapat etapes: el dashboard i les alertes es fan en paral·lel. Els rombes vermells són les fites.

### 8 · PERT · Gerard · 0:30

Per a cada activitat hem estimat una durada optimista, una probable i una pessimista. El camí crític, en vermell, dura 46,5 dies, i en teníem 50. Amb una desviació de 2,1 dies, la probabilitat d'acabar a temps és del 95 %.

### 9 · Equip i responsabilitats · Gerard · 0:20

En Joan coordina i aprova totes les entregues. Cadascú lidera una àrea, i a la matriu RACI es veu que cada tasca té una persona que la fa i només una que l'aprova, que és en Joan.

### 10 · Costos · Gerard · 0:25

La inversió inicial és de 34.760 €. El més car són els 30 comptadors nous i la seva instal·lació. Als existents només hi posem un emissor de 90 €. Hi hem sumat un 10 % d'imprevistos, i mantenir-lo costa 3.000 € l'any.

### 11 · Retorn de la inversió · Gerard · 0:30

Si el sistema evita un 5 % del consum, la UAB estalvia 28.650 € l'any i recupera la inversió en 1,4 anys. Fins i tot en l'escenari prudent, un 3 %, es recupera en menys de dos anys i mig. El pilot es pagaria amb pressupost propi, i l'ampliació, amb el mateix estalvi. El Daniel us parla dels riscos.

---

## Guió del Daniel

**Diapositives 12 a 17 · 2:20 en total.** Parles després del Gerard (minut 4:55), tot seguit.

### 12 · Riscos · Daniel · 0:30

Hem analitzat 9 riscos per probabilitat i impacte. Els quatre crítics, en negre, són sobretot organitzatius: que la UAB no doni accés a les dades, que les alertes no es reparin o que no hi hagi diners per ampliar. L'únic tècnic són les falses alarmes, i es resolen calibrant les regles durant el pilot.

### 13 · Teoria del canvi · Daniel · 0:30

La teoria del canvi explica per què ha de funcionar. Amb sensors i dashboard mesurem cada hora i generem alertes. El resultat clau és que les fuites es reparen en dies, no setmanes, i l'impacte final és un 5 % menys de consum. Cada pas té el seu indicador.

### 14 · Supòsits · Daniel · 0:20

Cada fletxa depèn d'un supòsit: que tinguem les dades i que manteniment actuï. Si un falla, la cadena es trenca. Per això comencem amb un pilot.

### 15 · Impactes · Daniel · 0:20

L'impacte directe és menys aigua, menys factura i 3,4 tones de CO₂ menys. A més, ajuda en època de sequera i el model es pot copiar en altres campus. Cal vigilar els residus electrònics.

### 16 · Indicadors · Daniel · 0:20

Tot es mesura amb vuit indicadors que surten del mateix dashboard. Per exemple, detectar una fuita passa de setmanes a menys de 24 hores.

### 17 · Actors · Daniel · 0:20

Amb els actors de dalt a la dreta hem de treballar de prop: la Comissió de Campus, Arquitectura, Sostenibilitat i Manteniment. Com s'organitzen, us ho explica en Joan.

---

## Consells i què retallar si anem tard

- **Assageu-ho dues vegades amb cronòmetre.** Si passeu de 10 minuts, retalleu en aquest ordre:
  1. Diapositiva 9 (Equip): digueu només «cada tasca té un responsable».
  2. Diapositives 15 i 16 (Impactes i Indicadors): una frase cadascuna.
  3. Diapositiva 21 (Solucions i estalvi): només la xifra de 6,5 milions de litres.
- **No llegiu la diapositiva.** El text d'aquí és el que dieu; la pantalla ja ensenya els gràfics. Assenyaleu el gràfic quan doneu la xifra.
- **Els canvis de torn ja estan escrits.** Cada persona acaba presentant el següent («El Pol us explica com»), així no es perd temps.
- **La demostració en directe no hi cap en 10 minuts.** Ensenyeu les captures. Teniu el dashboard obert en una pestanya per si el professor el demana a les preguntes.
- **Xifres que s'han de dir sense dubtar:** 168 m³ al dia, 34.760 €, 1,4 anys, 95 %, 6.535 m³ i 28.650 € l'any.

## Preguntes probables (5 minuts)

Cada persona prepara les preguntes del seu tema. Respostes curtes, de 20 a 30 segons: als 5 minuts hi caben unes 8 preguntes. Si no sabeu una cosa, digueu-ho clar: «És un punt que el pilot ha de validar».

| Qui respon | Pregunta | Resposta |
| --- | --- | --- |
| Joan | Per què us hauria de fer cas la UAB? | Perquè el risc és petit: un pilot de 8.000 € amb un punt de decisió al mes 7. Si funciona, la inversió es recupera en 1,4 anys, i encaixa amb la Política de l'aigua i el Pla Campus SiS. |
| Joan | El comitè de l'aigua ja existeix? | No, és una proposta nostra. Reuniria Sostenibilitat, Manteniment, Informàtica i Aigües de Barcelona un cop al mes. |
| Joan | Com us heu organitzat com a equip? | Amb un Kanban al GitHub Project, una reunió setmanal i la matriu RACI: cada tasca té un sol responsable i jo aprovo les entregues. |
| Joan | Quins serien els passos següents? | Demanar pressupostos reals, fer l'acord de dades amb l'Oficina de Sostenibilitat i triar l'edifici pilot. |
| Pol | Les dades del prototip són reals? | No, són simulades, però escalades al consum real de la UAB del 2025, amb tres anomalies amagades per comprovar que les regles funcionen. |
| Pol | Per què no n'hi ha prou amb els comptadors que ja hi ha? | Els 28 que es llegeixen a distància són generals o d'un sol edifici, el C. No diuen quin edifici perd aigua. Amb 58 punts, cada edifici principal i el reg tenen el seu. |
| Pol | Per què LoRaWAN i no wifi? | Arriba a uns 2 km, gasta tan poca bateria que dura de 5 a 10 anys i una passarel·la admet milers de sensors. |
| Pol | Com sabeu que detectarà fuites reals? | La regla principal mira el consum mínim de nit: si un edifici no baixa de nit, hi ha aigua que s'escapa. Al prototip funciona amb dades simulades; el pilot ho ha de confirmar amb dades reals. |
| Gerard | D'on surt el 5 % d'estalvi? | És una hipòtesi nostra. Per això hi ha tres escenaris: amb un 3 % encara es recupera en 2,4 anys. El pilot ho ha de confirmar. |
| Gerard | Els preus són reals? | Els sensors i les passarel·les són preus de botigues en línia. La instal·lació i la integració són estimacions nostres, i per això hi ha un 10 % d'imprevistos. |
| Gerard | Qui paga? | El pilot, uns 8.000 €, el pressupost de la UAB. L'ampliació, l'estalvi del mateix pilot i, si cal, Aigües de Barcelona com a soci. |
| Gerard | Com heu calculat el 95 %? | Per a cada activitat, durada esperada = (optimista + 4 × probable + pessimista) / 6. El camí crític suma 46,5 dies amb una desviació de 2,1. Z = (50 − 46,5) / 2,1 = 1,67, que és un 95 %. |
| Gerard | Què passa si el dashboard es retarda? | És al camí crític i no té marge: el retard passa a l'entrega. Per això l'hem fet en paral·lel amb les alertes. |
| Daniel | Quin és el risc més gran? | Que les alertes no es reparin (R4). Sense un protocol, el sistema detecta fuites però no estalvia res. Per això proposem el termini de 72 hores. |
| Daniel | Què passa si hi ha moltes falses alarmes? | És el risc R3. Calibrem les regles durant 2 mesos al pilot, amb l'objectiu de menys d'un 10 %. |
| Daniel | I si un sensor deixa de funcionar? | El dashboard dona una alerta de «sensor sense senyal», i les bateries duren de 5 a 10 anys. |
| Daniel | És segur? Hi ha dades personals? | No hi ha dades personals, només litres per hora. La xarxa va separada i s'hi accedeix amb les credencials de la UAB. |
| Daniel | Com mesurareu l'impacte real? | Comparant el consum abans i després al pilot, amb el cabal de nit i amb les factures: són els 8 indicadors. |
| Daniel | Es pot fer servir en altres llocs? | Sí, és el que anomenem impacte induït: altres campus o municipis podrien copiar el model. |
