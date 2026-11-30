# Equip i planificació dels sprints

[⬅ Tornar a l'índex](../README.md)

Aquest document explica com està organitzat el treball del grup: qui fa cada part, quines tasques té cadascú amb les seves hores, el calendari, els recursos i els riscos, què s'ha fet a cada sprint i com ha evolucionat la planificació. L'estat de cada sprint es mostra amb les captures del tauler de ProofHub a l'inici i al final.

---

## 1. Equip i rols

| Membre | Rol | Màquines | Responsabilitat |
|---|---|---|---|
| Victor Barreda | Xarxa | R-N01, D-N01, PC Windows, PC Linux | Router, tallafocs, DNS, DHCP i clients |
| Adam Ben Mansor | Dades | B-N01 | MySQL, importació del CSV i aplicació web |
| Marc Balastegui | Web i Git | W-N01, F-N01 | Servidor web, FTP, repositori GitHub i desplegament |

**Criteri del repartiment.** Cada persona és responsable de la seva part de principi a fi: crea les seves màquines, les configura, les prova i en fa la documentació. Així ningú depèn de la feina dels altres per avançar.

**Regles comunes a tot l'equip:**

- **Configuració base:** igual a totes les màquines: hostname, IP fixa, usuari `bchecker` amb sudo, SSH actiu i zona horària Europe/Madrid.
- **Estructura de documentació:** igual per a tothom: creació de la màquina (adaptadors i recursos), configuració base i serveis, cadascú amb la seva comprovació i captures.
- **Tasques a ProofHub:** amb responsable i dependències marcades. Cada tasca passa de *Pendents backlog (To Do)* a *Finalitzades (Done)* quan està feta i comprovada.

---

## 2. Planificació general

El projecte es divideix en tres sprints:

| Sprint | Objectiu | Resultat esperat al final |
|---|---|---|
| **1. Xarxa base i màquines** | Crear i configurar les màquines i la xarxa base, excepte el DHCP i el DNS | El router funciona amb NAT, i totes les màquines estan creades i configurades |
| **2. Serveis** | Cada servei funciona correctament | DHCP i DNS, MySQL amb les dades del CSV, FTP, Apache, clau SSH per al desplegament, tallafocs i clients |
| **3. Revisió i tancament** | Tot funciona de principi a fi i està documentat | Aplicació acabada i desplegada, manuals, documentació revisada i assaig final |

### Dependències entre tasques

- **El router bloqueja gairebé tot.** Les altres màquines no tenen sortida a Internet fins que R-N01 funciona. Per això és la primera tasca del Sprint 1.
- **La importació del CSV bloqueja l'aplicació.** Sense les dades a MySQL, l'aplicació no té res a mostrar.
- **El tallafocs va després dels serveis.** Es configura quan els serveis ja funcionen. Si es fa abans i alguna cosa falla, no es pot saber si és per la regla o pel servei.
- **Les màquines sense Default depenen del router.** Quan R-N01 està operatiu, es treu la interfície Default a les màquines de la DMZ i la Intranet, i només queden amb ITB13 o ITB14.

### Cronograma

| Sprint | Inici | Final | Fita al final del sprint |
|---|---|---|---|
| 1. Xarxa base i màquines | 19/10/2026 | 02/11/2026 | R-N01 amb NAT; B-N01, W-N01 i F-N01 creades; repositori creat |
| 2. Serveis | 03/11/2026 | 16/11/2026 | DNS, DHCP, MySQL amb el CSV, FTP, tallafocs i clients funcionant |
| 3. Revisió i tancament | 17/11/2026 | 30/11/2026 | Aplicació desplegada amb `git pull`, manuals, documentació revisada i assaig final |

### Hores

Cada persona hi dedica 10 hores per sprint, és a dir, 30 hores per sprint i 90 hores en total. Les hores de cada tasca són a ProofHub com a *temps estimat* i també a les taules de tasques de cada sprint.

| Persona | Sprint 1 | Sprint 2 | Sprint 3 | Total |
|---|---|---|---|---|
| Victor | 10 h | 10 h | 10 h | 30 h |
| Adam | 10 h | 10 h | 10 h | 30 h |
| Marc | 10 h | 10 h | 10 h | 30 h |
| **Total** | **30 h** | **30 h** | **30 h** | **90 h** |

### Recursos

**Màquines** (IsardVDI, plantilla Ubuntu Server 24.04):

| Màquina | vCPU | RAM | Xarxes |
|---|---|---|---|
| R-N01 | 2 | 2 GB | Default, ITB13, ITB14, VPN |
| D-N01 | 2 | 2 GB | ITB14 |
| B-N01 | 4 | 8 GB | ITB14 |
| W-N01 | 2 | 4 GB | ITB13, VPN |
| F-N01 | 2 | 4 GB | ITB13 |

Els clients Windows i Linux es creen a partir de les plantilles d'escriptori d'Isard, només amb ITB14.

**Programari i serveis:** GitHub (repositori i desplegament), ProofHub (planificació i seguiment), bind9, isc-dhcp-server, iptables, MySQL 8.0, Apache 2.4 + PHP 8.3 i vsftpd.

### Riscos

| Risc | Probabilitat | Impacte | Mesura | Estat |
|---|---|---|---|---|
| R-N01 cau o es configura malament: cap màquina interna té Internet | Mitjana | Alt | És la primera tasca del Sprint 1; configuració guardada a `config/R-N01/` per refer-la ràpidament | Controlat |
| D-N01 cau: els clients no reben IP i ningú resol noms | Baixa | Alt | Configuració guardada a `config/D-N01/`; les màquines de la DMZ i la Intranet tenen IP fixa i no depenen del DHCP | Controlat |
| Una regla del tallafocs talla un servei | Mitjana | Mitjà | El tallafocs es configura quan els serveis ja funcionen, i es comprova amb els comptadors de cada regla | Controlat |
| La VPN d'Isard interfereix amb l'encaminament | Mitjana | Mitjà | Ruta explícita a la Intranet al netplan de W-N01 | Es va produir a l'assaig final i es va resoldre (apartat 5) |
| Endarreriment respecte a la data de l'enunciat (18/11) | Mitjana | Mitjà | Avançar el tallafocs, els clients i les proves al Sprint 2 | Es va produir: el tancament es va allargar fins al 30/11 |
| Programari a prop del final de suport: `isc-dhcp-server` (substituït per Kea) i MySQL 8.0 | Alta | Baix | Es documenta com a millora futura: migrar a Kea i a MySQL 8.4 LTS | Pendent (millora) |
| Pèrdua de la configuració d'una màquina | Baixa | Alt | Fitxers de configuració al repositori (`config/`) i codi desplegat amb `git pull` | Controlat |

---
### Prevenció de riscos laborals

La feina del projecte és treball amb ordinador: a l'aula i des de casa, amb sessions llargues davant de la pantalla configurant màquines, escrivint documentació i fent proves. Segons la Llei 31/1995 de Prevenció de Riscos Laborals i el Reial Decret 488/1997, sobre el treball amb equips amb pantalla, els riscos principals són ergonòmics, visuals i psicosocials.

| Risc | On apareix al projecte | Mesura preventiva | Responsable | Recursos |
|---|---|---|---|---|
| Trastorns musculoesquelètics (esquena, coll, canells) | Sessions llargues configurant servidors i documentant | Cadira regulada a l'alçada de la taula, pantalla a l'altura dels ulls i a uns 50–70 cm, canells recolzats i peus a terra | Cada membre, al seu lloc de treball | Cadira regulable, suport per al portàtil o pantalla externa |
| Fatiga visual | Lectura contínua de terminals i de captures | Regla 20-20-20: cada 20 minuts, mirar 20 segons a uns 6 metres. Pantalla sense reflexos i brillantor adaptada a la llum de la sala. Tema fosc al terminal | Cada membre | Il·luminació adequada, ajust de pantalla |
| Sedentarisme i fatiga física | Blocs de feina de diverses hores seguides | Pausa de 5–10 minuts cada hora per aixecar-se i moure's. Les sessions de treball no superen les 2 hores sense un descans llarg | Cada membre | — |
| Estrès per les dates d'entrega | Endarreriment respecte a la data de l'enunciat i acumulació de feina al Sprint 3 | Planificació en sprints de 10 h per persona, tasques repartides a ProofHub i revisió de l'estat de cada tasca. Si algú no arriba, es redistribueix la feina en lloc d'allargar les sessions | Victor (coordinació de la planificació) | ProofHub |
| Fatiga mental i errors per cansament | Configuració de xarxa i tallafocs, on un error pot deixar una màquina sense accés | Les tasques delicades (tallafocs, netplan, base de dades) no es fan al final d'una sessió llarga. Es fan còpies `.bak` i `netplan try` abans de cada canvi | Responsable de cada màquina | Procediments del manual d'administració |
| Risc elèctric i caigudes | Cables de carregadors i equips a l'aula i a casa | Cables recollits i fora de les zones de pas. No es connecten massa equips a la mateixa regleta | Cada membre | Regletes amb protecció |

**Seguiment.** Al començament de cada sprint, l'equip revisa si algú ha tingut molèsties o sobrecàrrega de feina i, si cal, ajusta el repartiment de tasques a ProofHub. Cada membre és responsable de preparar el seu propi lloc de treball seguint aquestes mesures.

**Fonts:**

- [Llei 31/1995, de 8 de novembre, de Prevenció de Riscos Laborals](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292) (BOE).
- [Reial Decret 488/1997, sobre equips que inclouen pantalles de visualització](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8671) (BOE).
- INSST. [Guía técnica para la evaluación y prevención de los riesgos relativos a la utilización de equipos con pantallas de visualización](https://www.insst.es/documentacion/catalogo-de-publicaciones/guia-tecnica-para-la-evaluacion-y-prevencion-de-los-riesgos-relativos-a-la-utilizacion-de-equipos-con-pantallas-de-visualizacion).

## 3. Sprint 1 – Xarxa base i màquines

### Tasques

Dates: del 19/10/2026 al 02/11/2026.

| Persona | Tasca | Hores |
|---|---|---|
| **Victor** | Crear el projecte i el backlog a ProofHub | 1 h |
| | Pla IP i diagrama d'arquitectura | 2 h |
| | Crear R-N01 des de la plantilla d'Isard: configuració base, interfícies, reenviament i NAT | 5 h |
| | Documentar el router i el pla IP | 2 h |
| **Adam** | Crear B-N01 des de la plantilla d'Isard amb IP 10.3.2.10 | 2 h |
| | Instal·lar MySQL i crear l'usuari bchecker amb accés remot | 3 h |
| | Descarregar el CSV, analitzar-lo i preparar l'esquema de la taula | 3 h |
| | Documentar B-N01 i MySQL | 2 h |
| **Marc** | Anàlisi de serveis (amb Victor) | 1 h 30 min |
| | Crear el repositori GitHub amb l'esquema de directoris complet i afegir-hi l'equip | 1 h 30 min |
| | Crear W-N01 des de la plantilla d'Isard amb la IP 10.3.1.20 | 1 h 30 min |
| | Crear F-N01 des de la plantilla d'Isard amb la IP 10.3.1.10 | 1 h 30 min |
| | Instal·lar Apache i PHP a W-N01 | 2 h |
| | Documentar W-N01 i F-N01 | 2 h |
| | **Total del sprint** | **30 h** |

### Inici del sprint

El sprint comença amb les 14 tasques al backlog (*Pendents backlog*), totes al 0%.

![Inici Sprint 1](img/sprints/sprint1-inici.png)

*Tauler de ProofHub a l'inici del Sprint 1: 14 tasques pendents.*

### Què hem fet

**Organització i disseny.** S'ha creat el projecte a ProofHub amb el backlog dels tres sprints, i s'han analitzat els serveis que demana l'enunciat per decidir quines màquines calien i on anava cadascuna. A partir d'aquí s'ha fet el pla d'adreçament i el diagrama d'arquitectura: la DMZ a 10.3.1.0/24 (ITB13), la Intranet a 10.3.2.0/24 (ITB14) i una IP fixa per a cada servidor.

**Router (Victor).** R-N01 s'ha creat a partir de la plantilla Ubuntu Server 24.04, amb quatre adaptadors: Default (sortida a Internet), ITB13 (gateway de la DMZ, 10.3.1.1), ITB14 (gateway de la Intranet, 10.3.2.1) i la VPN d'Isard per a l'administració remota. S'hi ha aplicat la configuració base, el netplan, el reenviament de paquets i el NAT amb una regla `MASQUERADE` persistent.

**Base de dades (Adam).** S'ha creat B-N01 a la Intranet amb la IP 10.3.2.10, s'hi ha instal·lat MySQL i s'ha creat l'usuari `bchecker` amb accés remot. També s'ha descarregat el CSV de dades i s'ha analitzat per definir l'esquema de la taula.

**Web i Git (Marc).** S'ha creat el repositori `P0.0-ASIXc2gC-G03` a GitHub amb l'estructura de directoris (`app/`, `config/`, `docs/`, `sql/`) i s'hi ha afegit l'equip. S'han creat W-N01 i F-N01 a la DMZ, amb les IPs 10.3.1.20 i 10.3.1.10, i s'ha instal·lat Apache i PHP a W-N01.

**Incidències:**

- **El NAT no comptava paquets.** El comptador de la regla `MASQUERADE` es mantenia a 0 perquè W-N01 encara tenia la ruta per defecte per la interfície Default, i el trànsit no passava pel router. Es va solucionar posant la ruta per defecte via 10.3.1.1.
- **El reenviament no s'aplicava.** El fitxer de `sysctl` s'havia creat sense l'extensió `.conf`, i `sysctl --system` l'ignorava. Es va reanomenar a `99-router.conf`.

### Final del sprint

Les 14 tasques estan finalitzades al 100%.

![Final Sprint 1](img/sprints/sprint1-final.png)

*Tauler de ProofHub al final del Sprint 1: 14 de 14 tasques finalitzades.*

---

## 4. Sprint 2 – Serveis

### Tasques

Dates: del 03/11/2026 al 16/11/2026.

| Persona | Tasca | Hores |
|---|---|---|
| **Victor** | Crear D-N01 des de la plantilla d'Isard, amb configuració base i IP 10.3.2.20 | 1 h |
| | Servidor DHCP a D-N01: rang 10.3.2.100–200, gateway 10.3.2.1 | 1 h 30 min |
| | Servidor DNS (bind9) a D-N01: registres de totes les màquines i reenviament a un DNS públic | 2 h |
| | Documentar D-N01, DHCP i DNS | 1 h |
| | Tallafocs a R-N01 | 1 h 30 min |
| | Crear els clients Windows i Linux, només amb ITB14 i per DHCP, i amb l'usuari bchecker (amb Marc) | 2 h |
| | Bateria de proves des dels clients: DHCP, DNS (R i R-N01), web, FTP i tallafocs | 30 min |
| | Documentar els clients, el tallafocs i les proves | 30 min |
| **Adam** | Treure la interfície Default de B-N01 i posar-hi el DNS 10.3.2.20 | 30 min |
| | Crear la taula i importar el CSV a MySQL, comprovant el nombre de files i els accents | 3 h 30 min |
| | Crear l'usuari de l'aplicació, només de lectura i només des de W-N01 | 1 h |
| | Pàgina PHP de prova a W-N01 que es connecti a B-N01 | 1 h 30 min |
| | Primera versió de l'aplicació: connexió a B-N01 i llistat de la taula | 2 h |
| | Documentar la importació i els usuaris de MySQL | 1 h 30 min |
| **Marc** | Treure la interfície Default de W-N01 i F-N01 i posar-hi el DNS 10.3.2.20 | — (vegeu els canvis) |
| | Servidor FTP vsftpd a F-N01: usuaris locals, engabiats i ports passius fixos | 3 h |
| | Clau SSH de W-N01 a GitHub (deploy key) i clonar el repositori al directori de la web | 2 h |
| | Icona de tornar a l'índex a la documentació | 30 min |
| | Documentar l'FTP i la connexió de W-N01 amb GitHub | 1 h 30 min |
| **Equip** | Canvis a la pàgina d'arquitectura | 30 min |
| | Pàgina de planificació de sprints | 30 min |
| | Revisió de la documentació dels serveis | 1 h |
| | Revisió de l'índex | 1 h |
| | **Total del sprint** | **30 h** |

### Inici del sprint

El sprint comença amb 23 tasques al backlog.

![Inici Sprint 2](img/sprints/sprint2-inici.png)

*Tauler de ProofHub a l'inici del Sprint 2: 23 tasques pendents.*

### Què hem fet

**DNS i DHCP (Victor).** S'ha creat D-N01 a la Intranet, només amb l'adaptador ITB14 i la IP 10.3.2.20. S'hi ha instal·lat el servidor DHCP (`isc-dhcp-server`), que només escolta a la Intranet i reparteix IPs del rang 10.3.2.100–200 amb el gateway 10.3.2.1, el DNS 10.3.2.20 i el domini `g03.intra`. També s'hi ha configurat el DNS amb bind9: una zona directa (`g03.intra`) amb totes les màquines i l'àlies `R`, dues zones inverses (una per a la DMZ i una per a la Intranet) i el reenviament a 8.8.8.8 per als noms d'Internet. S'ha comprovat amb `dig` que resol els noms interns, els inversos i els externs.

**Tallafocs (Victor).** S'han afegit cinc regles a la cadena `FORWARD` de R-N01: de la DMZ cap a la Intranet només es permet W-N01 → B-N01 pel port 3306 (MySQL) i la DMZ → D-N01 pel port 53 (DNS). La resta del trànsit de la DMZ cap a la Intranet es descarta. S'ha comprovat des de F-N01, W-N01 i un client, i amb els comptadors de cada regla.

**Clients (Victor i Marc).** S'han creat els clients Windows i Linux, només amb ITB14 i en mode DHCP, amb l'usuari `bchecker` i els hostnames `PC-Windows` i `PC-Linux`. El client Windows ha rebut la IP 10.3.2.103 amb el gateway, el DNS i el domini correctes.

**Base de dades i aplicació (Adam).** S'ha deixat B-N01 només amb ITB14 i el DNS 10.3.2.20. S'ha creat la taula i s'ha importat el CSV a MySQL, comprovant el nombre de files i que els accents es veiessin bé. S'ha creat l'usuari de l'aplicació, que només té permís de lectura i només es pot connectar des de W-N01. S'ha fet una pàgina PHP de prova i la primera versió de l'aplicació, que es connecta a B-N01 i mostra el llistat de la taula.

**Web, FTP i Git (Marc).** S'ha configurat el servidor FTP vsftpd a F-N01, amb usuaris locals engabiats al seu directori i ports passius fixos. S'ha creat una clau SSH a W-N01, s'ha afegit a GitHub com a *deploy key* i s'ha clonat el repositori al directori de la web. També s'ha afegit una icona de tornar a l'índex a la documentació, perquè sigui més fàcil moure's entre pàgines.

**Canvis respecte a la planificació inicial:**

- **Tasques avançades del Sprint 3.** El tallafocs, els clients i la bateria de proves estaven previstos per al Sprint 3, però es van fer en aquest sprint, un cop els serveis ja funcionaven. Per això el Sprint 3 ha quedat dedicat a la revisió i el tancament.
- **Tasques de l'equip.** S'han afegit tasques compartides de documentació: canvis a la pàgina d'arquitectura, la pàgina de planificació de sprints, la revisió de la documentació dels serveis i la revisió de l'índex.
- **De 23 a 22 tasques.** La tasca *Treure la interfície Default a W-N01 i F-N01* era al backlog inicial i no apareix al tauler final.

### Final del sprint

Les 22 tasques estan finalitzades al 100%.

![Final Sprint 2](img/sprints/sprint2-final.png)

*Tauler de ProofHub al final del Sprint 2: 22 de 22 tasques finalitzades.*

---

## 5. Sprint 3 – Revisió i tancament

### Tasques

Dates: del 17/11/2026 al 30/11/2026.

| Persona | Tasca | Hores |
|---|---|---|
| **Victor** | Revisar que tota la documentació del repositori estigui completa | 9 h |
| | Assaig final conjunt | 1 h |
| **Adam** | Acabar l'aplicació: taula HTML, paginació i cercador | 4 h |
| | Pujar l'aplicació al repositori i desplegar-la a W-N01 amb `git pull` | 1 h |
| | Proves de l'aplicació i accés amb bchecker a MySQL | 1 h |
| | Documentar l'aplicació | 1 h 30 min |
| | Manual d'usuari | 1 h 30 min |
| | Assaig final conjunt | 1 h |
| **Marc** | Documentar el flux Git (`clone`, `add`, `commit`, `push`, `pull`) i la pujada a producció | 5 h |
| | Manual d'administració | 4 h |
| | Assaig final conjunt | 1 h |
| | **Total del sprint** | **30 h** |

L'assaig final conjunt és una sola tasca a ProofHub, de 3 h, repartida a 1 h per persona.

### Inici del sprint

El sprint comença amb 7 tasques al backlog.

![Inici Sprint 3](img/sprints/sprint3-inici.png)

*Tauler de ProofHub a l'inici del Sprint 3: 7 tasques pendents.*

### Què hem fet

**Aplicació (Adam).** S'ha acabat l'aplicació web, que mostra les dades del CSV en una taula HTML amb paginació i un cercador. S'ha pujat al repositori i s'ha desplegat a W-N01 amb `git pull`, i s'ha provat l'aplicació i l'accés amb `bchecker` a MySQL. També s'ha documentat l'aplicació i s'ha fet el manual d'usuari.

**Git i administració (Marc).** S'ha documentat el flux de treball amb Git (`clone`, `add`, `commit`, `push`, `pull`) i com es puja una nova versió a producció. També s'ha fet el manual d'administració.

**Revisió de la documentació (Victor).** S'ha revisat que tots els documents del repositori estiguin complets, que segueixin la mateixa estructura i que els enllaços de l'índex i de les captures funcionin.

**Assaig final conjunt (equip).** S'han engegat totes les màquines en ordre (R-N01, D-N01, B-N01, W-N01, F-N01 i els clients) i s'han repetit les proves de principi a fi.

**Incidència de l'assaig final.** B-N01 no podia fer ping a W-N01. Amb `tcpdump` es va veure que el ping arribava a W-N01, però la resposta sortia per l'adaptador de la VPN (`enp2s0`) i no per la DMZ. La causa és la ruta `10.0.0.0/14` que afegeix la VPN d'Isard, que inclou les adreces 10.3.2.x i és més específica que la ruta per defecte. Es va solucionar afegint al netplan de W-N01 una ruta explícita a la Intranet (`10.3.2.0/24 via 10.3.1.1`), que té preferència sobre la de la VPN. Després del canvi, el ping de B-N01 a W-N01 va funcionar i les proves es van repetir correctament.

**Canvis respecte a la planificació inicial:**

- **De 7 a 9 tasques.** Durant el sprint es van afegir dues tasques: el *Manual d'usuari* (Adam) i el *Manual d'administrador* (Marc).

### Final del sprint

Les 9 tasques estan finalitzades al 100%.

![Final Sprint 3](img/sprints/sprint3-final.png)

*Tauler de ProofHub al final del Sprint 3: 9 de 9 tasques finalitzades.*
