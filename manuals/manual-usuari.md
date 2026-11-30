# Manual d'usuari: Equipaments d'educació de Barcelona

[⬅ Tornar a l'índex](../README.md)

Aquest manual és per a qualsevol persona que vulgui consultar l'aplicació web. No cal cap coneixement tècnic.

---

## 1. Què és l'aplicació

L'aplicació mostra els **equipaments d'educació de la ciutat de Barcelona**: escoles, instituts, escoles bressol, centres de formació, etc. Les dades són les dades obertes oficials de l'Ajuntament de Barcelona, i es consulten directament a la base de dades del servidor.

Amb l'aplicació pots:

- Buscar un equipament pel nom, pel carrer o pel barri.
- Filtrar el llistat per districte i per nivell educatiu.
- Veure la fitxa de cada equipament, amb les dades de contacte, l'horari i l'enllaç al mapa.

L'aplicació és **només de consulta**: no es pot modificar ni esborrar cap dada.

---

## 2. Com hi accedeixo

1. Fes servir un dels ordinadors de la xarxa interna (PC-Windows o PC-Linux).
2. Obre un navegador: Firefox, Chrome o Edge.
3. A la barra d'adreces, escriu `http://W-N01` i prem Enter.

Si la pàgina no carrega pel nom, escriu l'adreça directa: `http://10.3.1.20`.

![Pàgina principal de l'aplicació](../docs/img/proves/proves-fig06-web-nom.png)

*Pàgina principal de l'aplicació, oberta amb `http://W-N01`.*

---

## 3. La pàgina principal

La pàgina principal té tres parts:

| Part | Què hi trobes |
|---|---|
| **Barra de cerca i filtres** | Un quadre per escriure, dos desplegables (districte i nivell) i el botó **Filtrar** |
| **Comptador** | Quants equipaments hi ha, per exemple *1.982 equipaments*. Si has fet una cerca, diu *... trobats amb aquests filtres* |
| **Llistat** | Una targeta per equipament, amb el nom, l'adreça, el barri, el districte i els nivells educatius |

El llistat mostra **24 equipaments per pàgina**. Al final del llistat hi ha **← Anterior**, **Pàgina X de Y** i **Següent →** per moure't entre pàgines.

Per tornar a la pàgina principal des de qualsevol lloc, fes clic al títol *Equipaments d'educació de Barcelona*.

---

## 4. Buscar un equipament

1. Escriu al quadre de cerca una part del **nom**, del **carrer** o del **barri**. Per exemple: `escola`, `Rosselló` o `Gràcia`.
2. Prem **Filtrar** o la tecla Enter.

El llistat només mostra els equipaments que coincideixen, i el comptador indica quants n'hi ha. No cal escriure el nom sencer ni respectar les majúscules.

![Resultat d'una cerca](../docs/img/proves/prova-cercador.png)

*Resultat de la cerca `escola`: el comptador i el llistat s'actualitzen.*

---

## 5. Filtrar per districte i per nivell

1. Tria un districte al desplegable **Tots els districtes**, per exemple *Eixample*.
2. Si vols, tria també un nivell educatiu al desplegable **Tots els nivells**.
3. Prem **Filtrar**.

Pots combinar la cerca amb els dos filtres. En passar de pàgina, la cerca i els filtres es mantenen.

Per tornar a veure tots els equipaments, fes clic a **Netejar**, al costat del comptador.

![Cerca amb filtres](../docs/img/proves/proves-fig07-app-cerca-filtres.png)

*Cerca amb filtre de districte, a la pàgina 2 del resultat.*

---

## 6. Veure la fitxa d'un equipament

Fes clic al nom d'un equipament del llistat. S'obre la seva fitxa, amb:

- L'adreça, el barri i el districte.
- Les dades de contacte: telèfon, correu i pàgina web, si en té.
- L'horari.
- L'enllaç **Veure a OpenStreetMap**, que obre la ubicació al mapa.
- La data de l'última actualització de les dades (*Actualitzat*).

Per tornar al llistat, fes clic a **← Tornar al llistat**. Tornaràs a la mateixa cerca i a la mateixa pàgina on eres.

![Fitxa d'un equipament](../docs/img/proves/proves-fig08-app-fitxa.png)

*Fitxa de detall d'un equipament.*

---

## 7. Si alguna cosa no funciona

| Què passa | Què pots fer |
|---|---|
| La pàgina no carrega amb `http://W-N01` | Prova amb `http://10.3.1.20`. Si així funciona, avisa l'administrador: el problema és del servidor de noms (DNS) |
| La pàgina no carrega de cap manera | Comprova que l'ordinador està connectat a la xarxa interna. Si ho està, avisa l'administrador |
| La cerca no troba res | Escriu menys lletres (per exemple `escol` en lloc d'`escoles`) o fes clic a **Netejar** i torna-ho a provar |
| Surt *Equipament no trobat* | L'enllaç de la fitxa no és correcte. Fes clic a **Tornar al llistat** i obre l'equipament des del llistat |
| Surt un missatge d'error a la pàgina | Espera uns minuts i torna-ho a provar. Si continua, avisa l'administrador |
| Les dades d'un equipament no són correctes | Les dades són les de l'Ajuntament de Barcelona. Comprova la data d'actualització de la fitxa i avisa l'administrador |
