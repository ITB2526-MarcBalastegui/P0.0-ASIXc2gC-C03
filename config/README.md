# Configuració de les màquines

Aquesta carpeta conté els fitxers de configuració reals de cada servidor, copiats tal com estan a la màquina. Cada subcarpeta correspon a un servidor, i la taula indica on va cada fitxer al sistema. Els fitxers no contenen contrasenyes ni claus: el fitxer de connexió de l'aplicació (`/var/www/config/db.php`) no es puja, i al repositori només n'hi ha la plantilla, `app/db.php`.

L'script per crear la taula de la base de dades és a `sql/create_table.sql`.

## R-N01 – Router

| Fitxer | Ruta al servidor | Què configura |
|---|---|---|
| `50-cloud-init.yaml` | `/etc/netplan/` | Interfícies: Default (DHCP), DMZ 10.3.1.1, Intranet 10.3.2.1 i VPN |
| `99-router.conf` | `/etc/sysctl.d/` | Reenviament de paquets (`net.ipv4.ip_forward=1`) |
| `rules.v4` | `/etc/iptables/` | Regla de NAT i regles del tallafocs, que `netfilter-persistent` carrega en arrencar |

## D-N01 – DNS i DHCP

| Fitxer | Ruta al servidor | Què configura |
|---|---|---|
| `50-cloud-init.yaml` | `/etc/netplan/` | IP fixa 10.3.2.20, gateway 10.3.2.1 i DNS 127.0.0.1 |
| `isc-dhcp-server` | `/etc/default/` | Interfície on escolta el DHCP (`enp1s0`) |
| `dhcpd.conf` | `/etc/dhcp/` | Rang 10.3.2.100–200, gateway, DNS i domini `g03.intra` |
| `named.conf.options` | `/etc/bind/` | Interfícies on escolta, xarxes que poden consultar i reenviament a 8.8.8.8 |
| `named.conf.local` | `/etc/bind/` | Declaració de la zona directa i de les dues inverses |
| `db.g03.intra` | `/etc/bind/` | Zona directa: registres A de tots els servidors i l'àlies `R` |
| `db.10.3.2` | `/etc/bind/` | Zona inversa de la Intranet |
| `db.10.3.1` | `/etc/bind/` | Zona inversa de la DMZ |

## B-N01 – Base de dades

| Fitxer | Ruta al servidor | Què configura |
|---|---|---|
| `50-cloud-init.yaml` | `/etc/netplan/` | IP fixa 10.3.2.10, gateway 10.3.2.1 i DNS 10.3.2.20 |
| `mysqld.cnf` | `/etc/mysql/mysql.conf.d/` | `bind-address`, perquè MySQL escolti a la IP de la Intranet |
| `user.rules` | `/etc/ufw/` | Regles del tallafocs UFW: SSH i el port 3306 només des de W-N01 |

## W-N01 – Servidor web

| Fitxer | Ruta al servidor | Què configura |
|---|---|---|
| `60-itb13.yaml` | `/etc/netplan/` | IP fixa 10.3.1.20, gateway 10.3.1.1, ruta a la Intranet pel router, DNS 10.3.2.20 i VPN |
| `dir.conf` | `/etc/apache2/mods-enabled/` | `DirectoryIndex`, perquè Apache serveixi `index.php` primer |
| `000-default.conf` | `/etc/apache2/sites-available/` | `DocumentRoot /var/www/p00/app`: Apache serveix l'aplicació des del repositori clonat, i un `git pull` la publica |

## F-N01 – FTP

| Fitxer | Ruta al servidor | Què configura |
|---|---|---|
| `60-itb13.yaml` | `/etc/netplan/` | IP fixa 10.3.1.10, gateway 10.3.1.1 i DNS 10.3.2.20 |
| `vsftpd.conf` | `/etc/` | Usuaris locals, engabiament (*chroot*) i rang de ports passius 40000–40100 |

## cloud-init

A les màquines, cloud-init està desactivat del tot amb el fitxer buit `/etc/cloud/cloud-init.disabled`. Mentre aquest fitxer existeixi, cloud-init no s'executa en arrencar i no pot sobreescriure el netplan. Com que és un fitxer buit, no es guarda en aquesta carpeta: si cal, es torna a crear amb `sudo touch /etc/cloud/cloud-init.disabled`.

## Com restaurar un fitxer

Es copia a la seva ruta, es comprova la sintaxi si el servei ho permet i es reinicia el servei corresponent. Per exemple, per a la zona directa del DNS:

```bash
sudo cp db.g03.intra /etc/bind/db.g03.intra
sudo named-checkzone g03.intra /etc/bind/db.g03.intra
sudo systemctl restart bind9
```
