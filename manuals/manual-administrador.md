# Manual d'administració

[⬅ Tornar a l'índex](../README.md)

Aquest manual permet operar la infraestructura sense conèixer-ne el disseny intern: com entrar a cada màquina, en quin ordre s'engega l'entorn, com comprovar que tot funciona i com fer les tasques més habituals. Per entendre com està muntada la xarxa, consulta [l'arquitectura](../docs/02-arquitectura.md).

---

## 1. Accés a les màquines

Totes les màquines tenen l'usuari administrador `bchecker`, amb permís de `sudo`. La contrasenya es comunica per separat i no es publica al repositori.

S'hi entra per SSH des d'un client de la Intranet o des d'una màquina de la DMZ:

```bash
ssh bchecker@<IP de la màquina>
```

Les tasques d'administració es fan amb `sudo` davant de l'ordre.

### Mapa de màquines

| Màquina | IP | Què fa | Xarxa | Serveis |
|---|---|---|---|---|
| R-N01 | 10.3.1.1 / 10.3.2.1 | Router, NAT i tallafocs | DMZ i Intranet | `netfilter-persistent` (regles d'iptables) |
| D-N01 | 10.3.2.20 | DNS i DHCP | Intranet | `bind9`, `isc-dhcp-server` |
| B-N01 | 10.3.2.10 | Base de dades | Intranet | `mysql` |
| W-N01 | 10.3.1.20 | Servidor web i aplicació | DMZ | `apache2` |
| F-N01 | 10.3.1.10 | Servidor FTP | DMZ | `vsftpd` |
| PC-Windows, PC-Linux | 10.3.2.100–200 (DHCP) | Clients | Intranet | — |

Totes les màquines tenen també el servei `ssh`. Les adreces `10.3.1.x` són de la DMZ (serveis accessibles des de fora) i les `10.3.2.x`, de la Intranet (serveis interns i clients). El domini intern és `g03.intra`.

---

## 2. Engegar i aturar l'entorn

Les màquines són a IsardVDI. Engega-les **en aquest ordre**:

1. **R-N01.** Sense el router, cap màquina té Internet i la DMZ i la Intranet no es veuen.
2. **D-N01.** Sense el DNS no es resolen noms, i sense el DHCP els clients no reben IP.
3. **B-N01.** L'aplicació web la necessita per mostrar dades.
4. **W-N01** i **F-N01.**
5. **Els clients.**

Per aturar-les, segueix l'ordre invers: primer els clients i R-N01 l'últim.

---

## 3. Comprovar que tot funciona

Fes aquestes comprovacions des del **PC-Linux** després d'engegar l'entorn. Si totes funcionen, la infraestructura està operativa.

| Servei | Ordre | Resultat correcte |
|---|---|---|
| DHCP | `ip -br a` | Una IP del rang 10.3.2.100–200 |
| Router | `ping -c 3 10.3.2.1` | Respon |
| Internet | `ping -c 3 8.8.8.8` | Respon |
| DNS intern | `dig +short w-n01.g03.intra` | `10.3.1.20` |
| DNS extern | `dig +short www.google.com` | Una o més IP |
| Web | Navegador: `http://W-N01` | Es veu l'aplicació amb el llistat d'equipaments |
| FTP | `lftp -u bchecker 10.3.1.10` i després `ls` | Demana la contrasenya i es veu la carpeta `files` |
| SSH | `ssh bchecker@10.3.2.10` | Entra a B-N01 |

---

## 4. Tasques habituals

### 4.1 Veure l'estat d'un servei i reiniciar-lo

```bash
sudo systemctl status <servei>
sudo systemctl restart <servei>
sudo journalctl -u <servei> -n 30
```

- **`status`:** ha de dir `active (running)`. Si diu `failed`, el servei està aturat per un error.
- **`journalctl -n 30`:** mostra les 30 últimes línies del registre del servei, on sol aparèixer el motiu de l'error.

Els noms dels serveis de cada màquina són a la taula de l'apartat 1.

### 4.2 Publicar una versió nova de l'aplicació (W-N01)

L'aplicació no s'edita mai al servidor. Els canvis es fan a l'equip de treball i es pugen a GitHub amb `git push`. Després, a W-N01:

```bash
cd /var/www/p00
git pull
git status
```

La web s'actualitza al moment, sense reiniciar Apache. El `git status` ha de dir `Your branch is up to date with 'origin/main'`. El procediment complet, i com tornar a una versió anterior, és a [10 – Flux Git](../docs/10-git.md).

### 4.3 Afegir un nom al DNS (D-N01)

1. Edita la zona directa:

   ```bash
   sudo nano /etc/bind/db.g03.intra
   ```

2. Afegeix el registre, per exemple `nou-pc  IN  A  10.3.2.50`.
3. **Augmenta en 1 el número de sèrie** (`Serial`) de la capçalera. Si no es canvia, el canvi no es té en compte.
4. Si el nom ha de tenir resolució inversa, afegeix-lo també a `/etc/bind/db.10.3.2` (Intranet) o a `/etc/bind/db.10.3.1` (DMZ).
5. Comprova la sintaxi i aplica el canvi:

   ```bash
   sudo named-checkzone g03.intra /etc/bind/db.g03.intra
   sudo systemctl restart bind9
   dig +short nou-pc.g03.intra @10.3.2.20
   ```

### 4.4 Veure quines IP ha repartit el DHCP (D-N01)

```bash
sudo cat /var/lib/dhcp/dhcpd.leases
```

Cada bloc `lease` mostra la IP, la MAC del client, el seu nom (`client-hostname`) i fins quan té la IP. Si es modifica `/etc/dhcp/dhcpd.conf`, s'aplica amb:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server
```

La primera ordre comprova la sintaxi abans de reiniciar el servei.

### 4.5 Revisar el tallafocs (R-N01)

```bash
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -t nat -L POSTROUTING -n -v
```

- **`FORWARD`:** regles entre la DMZ i la Intranet. La columna `pkts` indica quants paquets ha aplicat cada regla. És útil per saber si una connexió s'està bloquejant.
- **`POSTROUTING`:** la regla de NAT (`MASQUERADE`) que dona Internet a les màquines internes.

Si es canvia alguna regla, s'ha de desar perquè sobrevisqui a un reinici:

```bash
sudo netfilter-persistent save
```

Les regles queden a `/etc/iptables/rules.v4`, i n'hi ha una còpia a `config/R-N01/rules.v4`.

### 4.6 Base de dades (B-N01)

Entrar a MySQL i comprovar les dades:

```bash
sudo mysql
```

```sql
USE equipaments;
SELECT COUNT(DISTINCT register_id) FROM equipaments_educacio;
```

Fer una còpia de seguretat de la base de dades:

```bash
sudo mysqldump equipaments > ~/equipaments-$(date +%F).sql
```

Per restaurar-la, es carrega la còpia a la base de dades amb `sudo mysql equipaments < fitxer.sql`. El fitxer conté la creació de la taula i totes les dades.

### 4.7 Gestionar els fitxers de l'FTP (F-N01)

Els fitxers que es pugen per FTP queden a `/home/<usuari>/ftp/files`. Per a l'usuari `bchecker`:

```bash
ls -l /home/bchecker/ftp/files
```

L'usuari queda tancat a la seva carpeta `ftp` i només pot pujar fitxers a `files`.

### 4.8 Canviar la configuració de xarxa d'una màquina

```bash
sudo nano /etc/netplan/<fitxer>.yaml
sudo netplan try
```

`netplan try` aplica la configuració i, si no es confirma amb Enter en 120 segons, torna a l'anterior. Així, si el canvi talla la connexió SSH, la màquina es recupera sola.

### 4.9 Restaurar la configuració d'una màquina

La carpeta [`config/`](../config/README.md) del repositori té els fitxers de configuració reals de cada servidor, amb la ruta on van i com aplicar-los. Amb aquests fitxers i la documentació de `docs/`, qualsevol màquina es pot reconstruir.

---

## 5. Problemes habituals

| Símptoma | Causa probable | Solució |
|---|---|---|
| Cap màquina interna surt a Internet | R-N01 apagat, o s'ha perdut la regla de NAT | Engega R-N01. Comprova la regla amb `iptables -t nat -L POSTROUTING -n -v` (apartat 4.5) |
| Un client no rep IP | D-N01 apagat, o el client no és a la xarxa ITB14 | Engega D-N01 i comprova `systemctl status isc-dhcp-server`. A Isard, el client només ha de tenir la xarxa ITB14 |
| `http://W-N01` no carrega però `http://10.3.1.20` sí | El DNS no resol | Comprova que D-N01 està engegat i que el client té el DNS 10.3.2.20 (`resolvectl status`) |
| La web carrega però surt un error de base de dades | B-N01 apagat, o el tallafocs bloqueja el port 3306 | Engega B-N01. A R-N01, la regla de W-N01 cap a B-N01 pel 3306 ha de comptar paquets (apartat 4.5) |
| B-N01 no fa ping a W-N01, o la web no arriba a la base de dades amb la VPN activa | La ruta de la VPN d'Isard (`10.0.0.0/14`) desvia les respostes de W-N01 | A W-N01, `ip route get 10.3.2.10` ha de sortir per `via 10.3.1.1`. Si no, revisa la ruta a la Intranet del netplan |
| Després d'un `git pull`, la web no canvia | El `pull` no s'ha fet al directori correcte, o ha fallat | `cd /var/www/p00 && git status && git log --oneline -1`, i compara-ho amb l'últim commit de GitHub |
| L'FTP connecta però es penja en fer `ls` | Mode passiu: el client no pot obrir els ports de dades | Comprova que el client fa servir el mode passiu i que el rang 40000–40100 de `vsftpd.conf` és correcte |
