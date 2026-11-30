# P0.0 – Desplegament de la infraestructura

Projecte intermodular ASIXc2 · Institut Tecnològic de Barcelona · **Grup G03**

Aquest repositori conté la documentació, la configuració i el codi del desplegament d'una infraestructura de xarxa a IsardVDI: un router amb tallafocs i NAT, una zona desmilitaritzada (DMZ) amb els serveis exposats, una Intranet amb la base de dades, el DNS, el DHCP i els clients, i una aplicació web que mostra les dades d'un CSV municipal.

---

## La pràctica

L'objectiu és muntar una infraestructura completa, provar-la i documentar-la. Els requisits principals són:

- **Xarxa:** un router que connecta la DMZ i la Intranet entre elles i amb Internet, amb NAT per a les màquines internes i un tallafocs que controla el trànsit entre les dues xarxes.
- **DMZ:** servidors amb IP fixa, accessibles des de l'exterior. Hi ha el servidor FTP i el servidor web amb l'aplicació.
- **Intranet:** la base de dades MySQL amb les dades del CSV, el servidor DNS i DHCP, i els clients Windows i Linux, que reben la configuració per DHCP.
- **Seguretat:** de la DMZ cap a la Intranet només es permet el trànsit imprescindible: el web cap a la base de dades, i la DMZ cap al DNS.
- **Accés:** tots els equips tenen l'usuari `bchecker`, que el professor fa servir per corregir.
- **Control de versions:** el codi de l'aplicació, la configuració i la documentació es publiquen a GitHub, i el servidor web es desplega amb `git pull`.

## Equip

| Membre | Rol | Màquines |
|---|---|---|
| Victor Barreda | Xarxa | R-N01, D-N01, PC Windows, PC Linux |
| Adam Ben Mansor | Dades | B-N01 |
| Marc Balastegui | Web i Git | W-N01, F-N01 |

El repartiment de tasques i la planificació dels sprints són al document [01 – Equip i planificació d'sprints](docs/01-equip-i-sprints.md).

---

## Índex de documentació

| Document | Contingut |
|---|---|
| [01 – Equip i planificació d'sprints](docs/01-equip-i-sprints.md) | Rols, planificació i seguiment dels sprints |
| [02 – Arquitectura](docs/02-arquitectura.md) | Xarxes, pla d'adreçament, diagrama, justificació del disseny i tecnologies escollides |
| [03 – Router R-N01](docs/03-router.md) | Reenviament, NAT i tallafocs a R-N01 |
| [04 – DNS i DHCP](docs/04-dns-dhcp.md) | Servidor DNS (bind9) i DHCP a D-N01 |
| [05 – Base de dades](docs/05-bbdd.md) | MySQL a B-N01, esquema i importació del CSV |
| [06 – FTP](docs/06-ftp.md) | Servidor vsftpd a F-N01 |
| [07 – Servidor web](docs/07-web.md) | Apache i aplicació a W-N01 |
| [08 – Clients](docs/08-clients.md) | Clients Windows i Linux a la Intranet |
| [09 – Proves](docs/09-proves.md) | Bateria de proves, rendiment i disponibilitat |
| [10 – Flux Git](docs/10-git.md) | Control de versions i pujada a producció |

### Manuals

| Manual | Per a qui |
|---|---|
| [Manual d'usuari](manuals/manual-usuari.md) | Qui consulta l'aplicació web |
| [Manual d'administració](manuals/manual-administrador.md) | Qui manté la infraestructura |

---

## Estructura del repositori

```
P0.0-ASIXc2gC-G03/
├── README.md        Aquesta pàgina
├── app/             Codi de l'aplicació web (W-N01)
├── config/          Fitxers de configuració reals de cada servidor
│   ├── R-N01/
│   ├── D-N01/
│   ├── B-N01/
│   ├── W-N01/
│   └── F-N01/
├── docs/            Documentació, un fitxer per apartat
│   └── img/         Captures i diagrames, una carpeta per document
├── manuals/         Manual d'usuari i manual d'administració
└── sql/             Script de creació de la taula de la base de dades
```

## Accés

Tots els equips tenen l'usuari `bchecker`, amb permisos d'administrador (`sudo` a Linux, grup d'administradors a Windows) i accés per SSH als servidors. La contrasenya es comunica al professor per separat.
