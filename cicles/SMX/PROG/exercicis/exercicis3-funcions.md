# Exercicis de classe 3: Funcions

Exercicis relacionats amb l'us de funcions

[Documentació sobre funcions amb Python](https://www.w3schools.com/python/python_functions.asp)

## Constructor d'emails

Hem de crear un programa que demani a l'usuari 3 dades:
- Nom
- Cognom
- Domini

Amb aquestes 3 dades hem de construir automàticament el seu e-mail.

De moment, no ens preocuparem de si el nom o el cognom porten accents (pero ja ho farem)

Per exemple:

```shell
Nom: Chus
Cognom: Vazquez
Domini: institutmvm.cat
------------------------
e-mail: ChusVazquez@institutmvm.cat
```

**NOTA 1**: El programa demanarà les 3 dades pero la construcció del mail l'haurem de fer a una funcio construir_mail que rebi les 3 dades i ens retorni una cadena de text amb el resultat que mostrarem.


### v2

Ara haurem de garantitzar que el mail resultant sigui sempre en minúscules.
Per exemple:

```shell
Nom: Chus
Cognom: Vazquez
Domini: institutmvm.cat
------------------------
e-mail: chusvazquez@institutmvm.cat
```

**NOTA**: Et pot ser de molta utilitat fer servir [aixó](https://www.w3schools.com/python/ref_string_lower.asp).

## Exercici 2: Traductor de díes de la setmana v4

Hem començat a fer les pràctiques duals a la Federació Unida de Planetes, al departament de xenolingüistica. Ens han demanat un prototip senzill de traductor entre dues civilitzacions, els **Interians** i els **Stringerians**.

Resulta que els Interians només entenen els díes de la setmana com a **números enters**, mentre que els Stringerians només els entenen com a **cadenes de text**.

Ens han demanat millorar la versió v3 i fer una v4 que faci servir funcions.

## Exercici 3: Millorar el control d'entrada de dades a la calculadora

Hem de millorar l'exercici anterior de la calculadora per controlar que realment ens entren numeros (fent servir el `try` i el `except`) però encapsulat en funcions.
Haurem de començar a moure part del nostre codi a dues funcions:
- `esNumero(valor)`: La funció comprova si el valor que li passem es pot convertir en un `float`, si es possible, retorna `True`, en cas contrari, retorna `False`
- `demanarNumero(missatge)`: Hem de demanar un nº a l'usuari fent servir el missatge passat com a paràmetre. Si l'usuari introdueix algun valor que no es pot convertir a `float`, mostrarem un missatge i assignarem un zero per defecte.

## Exercici 4: Funcions de decoració de text

Aprofitarem els nous coneixements sobre funcions per fer-nos unes quantes per decorar una mica el nostre text:

### Funcions de color de text

#### `vermell(text)` / `verd(text)` / `groc(text)` / `blau(text)`
Ens retornarà una nova cadena de text amb el text en color, de manera que si fem
```python
print(vermell("Hola")) 
```
hauria de pintar un `Hola` en vermell
(haurem de fer el mateix pel verd, el groc i el blau)

#### `color(text, color)`
Semblant a la funció anterior pero directament podem fer servir `color(text, "groc")`
Si el color no es "vermell", "verd", "groc" o "blau" no ha de fer res, retornarà el text sense color, tot i que estaría bé deixar la funció preparada per afegir-ne més colors si volem

>[!TIP]
>Si fem servir, per exemple, el codi ANSI `\033[91m` d'aquesta manera
>```python
>print("\033[91m" + text)
>```
>pintarà el nostre text en vermell
>
>Altres codis ANSI per colors son:
>```
>VERMELL  = "\033[91m"
>VERD     = "\033[92m"
>GROC     = "\033[93m"
>BLAU     = "\033[94m"
>MORAT    = "\033[95m"
>CIAN     = "\033[96m"
>BLANC    = "\033[97m"
>NEGRE    = "\033[30m"
>RESET    = "\033[0m"
>```

>[!WARNING]
>Si et trobes amb que surt més text en color del que voldríes i has entrat en panic, fes una ullada al color `RESET`

Pots trobar més info cercant sobre el codis ANSI a Python, per exemple: https://pylandschool.com/en/blog/article/ansi-color-table/

>[!TIP]
>Vols una paleta de combinacions de colors?
>Prova a enganxar aixó a un fitxer `.py` i executa-ho
>```python
>for style in [0, 1]:  # 0: normal, 1: bold/bright
>    for fg in range(30, 38): 
>        for bg in range(40, 48):
>            code = f"{style};{fg};{bg}"
>            print(f"\033[{code}m {code} \033[0m", end=" ")
>        print() 
>    print()
>```
>

### Funcions d'estil de text
De la mateixa manera que podem fer servir codis ANSI per canviar el color del text, també podem fer servir codis per posar el text en **negreta**, _cursiva_, etc...
Fes una mica de recerca sobre aquests codis i crea les següents funcions:
- `negreta(text)`
- `cursiva(text)`
- `subrralla(text)`

Intenta combinar les funciones entre elles i amb les funcions de colors

Fem també una funció que valgui per aplicar diversos estils:
`estil(text, estil)`

### Funcions per decorar titols
Ara hem de crear funcions per decorar titols dels nostres programes

#### `titol_sub(text)`
Ens decorarà el text pintant un resultat similar a
```text
Text de prova
-------------
```
#### `titol_marc1(text)`
Ens decorarà el text pintant un resultat similar a
```text
┏━━━━━━━━━━━━━━━┓
┃ Text de prova ┃
┗━━━━━━━━━━━━━━━┛
```
#### `titol_marc2(text)`
Ens decorarà el text pintant un resultat similar a
```text
╔═══════════════╗
║ Text de prova ║
╚═══════════════╝
```

Per fer aquestes funcions necessitareu:
- Cercar els caracters `Unicode` necessaris per decorar el text
- Esbrinar com mirar la longitud del text que ens passen a la funció
- Esbrinar com generar N caracters iguals seguits en funció de la longitud que trobeu
