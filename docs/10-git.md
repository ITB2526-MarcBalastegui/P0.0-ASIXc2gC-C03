# Control de versions i pujada a producció

[⬅ Tornar a l'índex](../README.md)

Aquest document explica com es fa servir Git al projecte: on és el repositori, com s'hi connecten els equips de treball i el servidor, quin és el cicle de treball (`pull`, `add`, `commit -m` i `push`) i com es puja una versió nova a producció amb `git pull`.

Totes les captures són d'un cicle real: el commit `520b19f`, que afegeix el `.gitignore` i corregeix les extensions de les imatges, fet des del PC-Linux i desplegat a W-N01.

---

## 1. Visió general

El flux té tres punts:

| On | Què hi passa | Accés al repositori |
|---|---|---|
| **Equip de treball** (PC-Linux) | Es fan els canvis, els commits i els `push` | Lectura i escriptura, amb la clau SSH personal del membre |
| **GitHub** | Guarda el repositori i l'historial de versions | — |
| **W-N01** (producció) | Fa `git pull` i Apache serveix la versió nova | Només lectura, amb la deploy key |

```mermaid
flowchart LR
    PC["Equip de treball<br/>PC-Linux"] -- "git push<br/>(clau personal)" --> GH[("GitHub<br/>P0.0-ASIXc2gC-G03")]
    GH -- "git pull<br/>(deploy key, només lectura)" --> W["W-N01<br/>/var/www/p00"]
    W -- "DocumentRoot<br/>/var/www/p00/app" --> A["Apache<br/>http://10.3.1.20"]
```

La regla principal és que **a producció no es modifica mai res**. Tots els canvis es fan a l'equip de treball, passen per GitHub i arriben a W-N01 amb `git pull`. Així, el que hi ha a producció sempre és una versió que existeix a l'historial del repositori.

---

## 2. El repositori

| Dada | Valor |
|---|---|
| Nom | `P0.0-ASIXc2gC-G03` |
| Propietari | `ITB2526-MarcBalastegui` |
| Col·laboradors | Victor Barreda, Adam Ben Mansor |
| Branca | `main` |
| Adreça SSH | `git@github.com:ITB2526-MarcBalastegui/P0.0-ASIXc2gC-G03.git` |

L'estructura de carpetes és al [README](../README.md#estructura-del-repositori).

### 2.1 Canvi de nom del repositori

El repositori es va crear amb el nom `P0.0-ASIXc2gC-C03`, però l'enunciat demana `P0.0-ASIXc2gC-Gnn`. Es va canviar el nom a GitHub, a **Settings → General → Repository name**. GitHub redirigeix el nom antic, però totes les còpies clonades es van actualitzar perquè apuntin al nom nou:

```bash
git remote set-url origin git@github.com:ITB2526-MarcBalastegui/P0.0-ASIXc2gC-G03.git
git remote -v
git fetch
git status
```

- **`git remote set-url origin`:** canvia l'adreça del repositori remot (`origin`) a la còpia local.
- **`git remote -v`:** mostra l'adreça que es fa servir per baixar (`fetch`) i per pujar (`push`).
- **`git fetch`:** es connecta a GitHub i baixa la informació dels commits nous, però no toca els fitxers. Serveix per comprovar que l'adreça i la clau funcionen.
- **`git status`:** compara la còpia local amb la de GitHub.

![Canvi de l'adreça del repositori a W-N01](img/git/remote-g03.png)

*Canvi de l'adreça a W-N01. El `git fetch` funciona amb el nom nou, i el `git status` indica que producció anava 29 commits per darrere (vegeu la incidència 1 de l'apartat 8).*

### 2.2 Què no es puja al repositori

Al repositori no hi ha cap contrasenya. Les credencials de la base de dades són a W-N01, a `/var/www/config/db.php`, fora del repositori i fora del directori web. Al repositori només hi ha la plantilla `app/db.php`, amb valors d'exemple.

Per evitar pujar-hi fitxers per error, a l'arrel del repositori hi ha un `.gitignore`:

```
# Credencials reals: mai al repositori (la plantilla és app/db.php)
*.local.php
.env

# Còpies de seguretat i fitxers temporals dels editors
*.bak
*.swp
*~
```

- **`*.local.php` i `.env`:** fitxers on es podrien desar credencials reals. Git els ignora encara que algú els creï dins del repositori.
- **`*.bak`:** còpies de seguretat, com les que es fan abans de modificar un fitxer de configuració (`000-default.conf.bak`).
- **`*.swp` i `*~`:** fitxers temporals que creen els editors `vim` i `nano`.

---

## 3. Validació amb clau pública/privada

Tant el servidor com els equips de treball s'autentiquen a GitHub per SSH, amb un parell de claus:

- La clau **privada** es queda a la màquina i no en surt mai.
- La clau **pública** es dona d'alta a GitHub.

Quan la màquina es connecta, GitHub li proposa un repte que només es pot resoldre amb la clau privada. Si el resol, l'autentica. Així no s'escriu cap contrasenya, i la clau privada no viatja mai per la xarxa.

Al projecte hi ha dos tipus de clau:

| | Deploy key (W-N01) | Clau personal (equip de treball) |
|---|---|---|
| On es dona d'alta | Al repositori: **Settings → Deploy keys** | Al perfil de l'usuari: **Settings → SSH and GPG keys** |
| A què dona accés | Només a aquest repositori | A tots els repositoris de l'usuari |
| Permisos | Només lectura (`clone`, `fetch`, `pull`) | Lectura i escriptura (també `push`) |
| Resposta de `ssh -T` | `Hi ITB2526-MarcBalastegui/P0.0-ASIXc2gC-G03!` (el repositori) | `Hi ITB2526-MarcBalastegui!` (l'usuari) |

D'aquesta manera, si algú aconseguís la clau de W-N01, només podria llegir el repositori, i no podria modificar ni el codi ni la documentació.

### 3.1 Deploy key de W-N01

A W-N01 es genera el parell de claus:

```bash
ssh-keygen -t ed25519 -C "W-N01 deploy" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub
```

- **`-t ed25519`:** tipus de clau modern i segur.
- **`-C "W-N01 deploy"`:** etiqueta per identificar la clau.
- **`-f ~/.ssh/id_ed25519`:** on es desen els fitxers. Se'n creen dos: la clau privada (`id_ed25519`) i la pública (`id_ed25519.pub`).
- **`-N ""`:** sense contrasenya, perquè el servidor pugui fer `git pull` sense que ningú l'hagi d'escriure.

El contingut de la clau pública es dona d'alta a GitHub, al repositori: **Settings → Deploy keys → Add deploy key**, deixant *Allow write access* sense marcar.

![Generació de la deploy key](img/git/keygen.png)

*Generació de la deploy key a W-N01 i contingut de la clau pública.*

Es comprova que W-N01 s'autentica correctament:

```bash
ssh -T git@github.com
```

![Comprovació de la deploy key](img/git/ssh-deploy-g03.png)

*Resposta de GitHub a W-N01. Surt el nom del **repositori**, i no el d'un usuari: l'autenticació s'ha fet amb la deploy key d'aquest projecte.*

Finalment, es clona el repositori al directori web:

```bash
git clone git@github.com:ITB2526-MarcBalastegui/P0.0-ASIXc2gC-C03.git /var/www/p00
```

El `clone` funciona sense demanar cap contrasenya, i això demostra que el servidor es valida per clau pública/privada.

![Clonat del repositori a W-N01](img/git/clone.png)

*Clonat inicial a W-N01. La captura és d'abans del canvi de nom, per això l'adreça encara acaba en `C03`.*

### 3.2 Clau personal a l'equip de treball

A l'equip de treball es genera una clau igual, però en aquest cas amb les opcions per defecte:

```bash
ssh-keygen -t ed25519 -C "marc-github"
cat ~/.ssh/id_ed25519.pub
```

![Generació de la clau personal](img/git/keygen-personal.png)

*Generació de la clau personal al PC-Linux.*

La clau pública es dona d'alta al **perfil** de GitHub de l'usuari, a **Settings → SSH and GPG keys → New SSH key**. Després es comprova la connexió i es clona el repositori:

```bash
ssh -T git@github.com
cd ~
git clone git@github.com:ITB2526-MarcBalastegui/P0.0-ASIXc2gC-G03.git
cd P0.0-ASIXc2gC-G03
git log --oneline -5
```

![Clau personal i clonat a l'equip de treball](img/git/ssh-personal-clone.png)

*Ara GitHub respon amb el nom de l'**usuari**, perquè és una clau personal amb permís d'escriptura. El `git log --oneline -5` mostra els cinc últims commits del repositori.*

---

## 4. Configuració de l'equip de treball

Abans del primer commit, cada membre configura el seu nom i el seu correu. Git els desa a cada commit, i així a l'historial es veu qui ha fet cada canvi:

```bash
git --version
git config --global user.name "Marc Balastegui"
git config --global user.email "marc.balastegui.7e9@itb.cat"
git config --global --list
```

- **`--global`:** la configuració val per a tots els repositoris de l'usuari en aquest equip.
- **`user.email`:** ha de ser el correu del compte de GitHub, perquè GitHub associï els commits a l'usuari.

![Configuració de Git](img/git/config.png)

*Configuració de la identitat de Git al PC-Linux.*

A W-N01 **no** es configura cap identitat, perquè al servidor no s'hi fan commits.

---

## 5. Cicle de treball: `pull`, `add`, `commit -m` i `push`

Cada canvi al repositori segueix sempre els mateixos passos:

```bash
cd ~/P0.0-ASIXc2gC-G03
git pull                       # 1. Baixar els canvis dels companys
# ... editar els fitxers ...   # 2. Fer el canvi
git status                     # 3. Veure què ha canviat
git add <fitxers>              # 4. Preparar els canvis per al commit
git status                     # 5. Comprovar què entrarà al commit
git commit -m "Missatge"       # 6. Desar els canvis a l'historial local
git push                       # 7. Pujar el commit a GitHub
git log --oneline -3           # 8. Comprovar l'historial
```

### 5.1 Exemple real

El canvi va consistir a afegir el fitxer `.gitignore` i a posar l'extensió `.png` a les tres captures d'aquest document, que s'havien pujat sense extensió i no es veien:

```bash
git pull
nano .gitignore
git mv docs/img/git/keygen docs/img/git/keygen.png
git mv docs/img/git/ssh docs/img/git/ssh.png
git mv docs/img/git/clone docs/img/git/clone.png
git status
git add .gitignore
git status
```

- **`git pull`:** abans de començar, s'actualitza la còpia local. Així no es treballa sobre una versió antiga i s'eviten conflictes.
- **`git mv`:** canvia el nom d'un fitxer i deixa el canvi ja preparat per al commit. Si es canviés el nom amb `mv`, Git ho veuria com un fitxer esborrat i un de nou.
- **`git status`:** mostra en quin estat és cada fitxer.
- **`git add .gitignore`:** afegeix el fitxer nou a l'**àrea de preparació** (*staging area*), que conté els canvis que entraran al pròxim commit.

![git status abans i després del git add](img/git/status.png)

*Al primer `git status`, els canvis de nom ja estan preparats (en verd) i el `.gitignore` és un fitxer sense seguiment (en vermell). Després del `git add`, tot està preparat per al commit.*

```bash
git commit -m "Afegeix .gitignore i extensió .png a les captures de Git"
git push
git log --oneline -3
```

- **`git commit -m`:** desa els canvis preparats a l'historial local, amb un missatge que explica què s'ha fet. Git hi assigna un identificador (`520b19f`).
- **`git push`:** puja el commit a GitHub. La línia `32d3601..520b19f main -> main` indica que la branca `main` de GitHub ha passat del commit `32d3601` al `520b19f`.
- **`git log --oneline -3`:** mostra els tres últims commits. `HEAD`, `main` i `origin/main` apunten al mateix commit, és a dir, la còpia local i GitHub estan iguals.

![git commit, git push i git log](img/git/commit-push.png)

*Commit `520b19f` (4 fitxers: el `.gitignore` nou i els tres canvis de nom) i pujada a GitHub.*

### 5.2 Normes de l'equip

- **Sempre `git pull` abans de començar**, per treballar sobre l'última versió.
- **Un commit per canvi.** Cada commit fa una sola cosa i es pot entendre per si sol.
- **Missatges que expliquen el canvi**, en català i en imperatiu: *Afegeix .gitignore...*, *Corregeix la ruta de les imatges de 07-web.md*. Un missatge com *Update 07-web.md* no explica què ha canviat.
- **Revisar el `git status` abans del commit**, per no pujar fitxers que no toquen.
- **No es treballa mai directament a W-N01.**

---

## 6. Pujada a producció

Apache serveix directament la carpeta `app/` del repositori clonat a W-N01 (`DocumentRoot /var/www/p00/app`, vegeu [07 – Servidor web](07-web.md)). Per tant, publicar una versió nova és fer un `git pull` a W-N01. No cal reiniciar Apache, perquè PHP llegeix els fitxers a cada petició.

A W-N01, amb l'usuari `bchecker`:

```bash
cd /var/www/p00
git log --oneline -1
git pull
git log --oneline -3
ls docs/img/git
git status
```

- **`git log --oneline -1`:** abans del `pull`, mostra la versió que hi ha a producció (`2cd5442`).
- **`git pull`:** baixa els commits nous de GitHub i els aplica. És la combinació de `git fetch` (baixar) i `git merge` (aplicar).
- **`Fast-forward`:** com que a W-N01 no hi ha cap canvi local, Git només ha d'avançar la branca fins a l'últim commit. No hi pot haver conflictes.
- **`git log --oneline -3`:** després del `pull`, producció és al commit `520b19f`, el mateix que GitHub.
- **`git status`:** `Your branch is up to date with 'origin/main'` i `working tree clean`. Producció és idèntica a GitHub i no té cap canvi local.

![git pull a W-N01](img/git/pull-produccio.png)

*Pujada a producció: el `git pull` passa de `2cd5442` a `520b19f` amb un `Fast-forward`, i mostra tots els fitxers que canvien.*

![Comprovació després del git pull](img/git/pull-produccio-2.png)

*Després del `pull`, W-N01 és a l'últim commit, les imatges ja tenen l'extensió `.png` i no hi ha cap canvi local.*

Finalment, es comprova des d'un client de la Intranet que l'aplicació funciona:

![Aplicació després de la pujada a producció](img/git/web-produccio.png)

*L'aplicació, servida per W-N01 a `http://10.3.1.20`, vista des del navegador del PC-Linux.*

**Fitxers de configuració.** Els fitxers de la carpeta `config/` són còpies de la configuració de cada servidor, per documentar-la i poder-la restaurar. Un `git pull` els actualitza al repositori, però no canvia la configuració real del servidor. Si canvia un fitxer de configuració, s'ha de copiar al seu lloc i reiniciar el servei a mà, com s'explica al [README de config](../config/README.md).

---

## 7. Tornar a una versió anterior

Si una versió nova falla a producció, es desfà el commit des de l'equip de treball i es torna a fer la pujada:

```bash
# A l'equip de treball
git log --oneline -5           # Localitzar el commit que falla
git revert <commit>            # Crear un commit nou que desfà els canvis
git push

# A W-N01
cd /var/www/p00
git pull
```

- **`git revert`:** no esborra el commit de l'historial. En crea un de nou que fa els canvis contraris. Així l'historial reflecteix què ha passat i W-N01 pot continuar actualitzant-se amb `git pull` normal.
- No es fan servir `git reset --hard` ni `git push --force` a la branca `main`, perquè reescriuen l'historial i trencarien les còpies dels companys i de W-N01.

Aquest procediment no s'ha hagut de fer servir durant el projecte.

---

## 8. Incidències

| # | Problema | Causa | Solució |
|---|---|---|---|
| 1 | A W-N01, el `git fetch` donava `ERROR: Repository not found`, i producció no s'actualitzava | L'adreça del remot estava mal escrita (`P0.0-ASIXgC-G03`, sense `c2`). Producció s'havia quedat 29 commits per darrere | `git remote set-url` amb l'adreça copiada de GitHub (**Code → SSH**), no escrita a mà, i `git pull` (apartats 2.1 i 6) |
| 2 | Les captures d'aquest document no es veien | Les imatges s'havien pujat sense extensió (`keygen`, `ssh`, `clone`) | Commit `520b19f`: `git mv` per posar-hi l'extensió `.png` |
| 3 | La identitat de Git es va configurar a W-N01 per error | Es va executar la configuració de l'equip de treball al servidor | `git config --global --unset user.name` i `user.email` a W-N01. Al servidor no s'hi fan commits |
| 4 | El fitxer `000-default.conf` d'Apache era a `config/F-N01/` | Es va pujar a la carpeta d'una altra màquina | `git mv` a `config/W-N01/` |

---

## 9. Resum d'ordres

| Ordre | On | Què fa |
|---|---|---|
| `git clone <url>` | Equip / W-N01 | Descarrega el repositori complet per primera vegada |
| `git config --global user.name / user.email` | Equip | Configura qui signa els commits |
| `git status` | Equip / W-N01 | Mostra l'estat dels fitxers i si la còpia està al dia |
| `git pull` | Equip / W-N01 | Baixa i aplica els commits nous de GitHub. A W-N01, és la pujada a producció |
| `git add <fitxer>` | Equip | Prepara un canvi per al pròxim commit |
| `git mv <origen> <destí>` | Equip | Canvia el nom d'un fitxer i el prepara per al commit |
| `git commit -m "missatge"` | Equip | Desa els canvis preparats a l'historial local |
| `git push` | Equip | Puja els commits a GitHub |
| `git log --oneline` | Equip / W-N01 | Mostra l'historial de commits |
| `git fetch` | Equip / W-N01 | Baixa la informació dels commits nous sense aplicar-los |
| `git remote -v` / `set-url` | Equip / W-N01 | Mostra o canvia l'adreça del repositori a GitHub |
| `git revert <commit>` | Equip | Desfà un commit amb un commit nou |
| `ssh -T git@github.com` | Equip / W-N01 | Comprova l'autenticació amb GitHub |
