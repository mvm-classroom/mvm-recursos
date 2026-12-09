# Introducció a JavaScript

## Què és `JavaScript`?

`JavaScript` és un llenguatge de programació que s'executa al navegador i ens permet interactuar amb la pàgina web.

No és una llibreria ni un framework: és el llenguatge base que utilitzem directament per manipular el DOM, detectar events, etc.

## Què permet fer?

Nosaltres el farem servir per manipular el DOM (trobar i modificar certs elements), però també permet:

- Detectar events
- Efectes per mostrar/ocultar elements
- Integració amb AJAX (mitjançant `fetch` o `XMLHttpRequest`)

## Còm el començo a fer servir?

No cal incloure cap llibreria externa: `JavaScript` ja ve incorporat al navegador. Només has d'afegir la teva etiqueta `<script>` al document `html`:

```html
<script src="el-meu-script.js"></script>
```

O bé escriure el codi directament dins de l'etiqueta:

```html
<script>
    //El nostre codi JavaScript
</script>
```

Amb això ja tindràs a la teva disposició tot el llenguatge `JavaScript`.

Amb les presses no oblidis esperar que la pàgina hagi carregat per complet, altrament, no tindrem tots els elements disponibles.

```javascript
document.addEventListener("DOMContentLoaded", function() {
    //El nostre codi JavaScript
});
```

## Sintaxi

La sintaxi bàsica de `JavaScript` per seleccionar i actuar sobre elements és

```javascript
document.querySelector(selector).accio();
```

o amb un exemple més concret

```javascript
document.querySelectorAll("p").forEach(function(el) {
    el.style.display = "none";
});
```

- `document`: És l'objecte que representa el document `html`
- `querySelectorAll("p")`: Sel.leccionem tots els elements del DOM que siguin de tipus `<p>`
- `forEach(...)`: Recorrem tots els elements recuperats pel sel.lector anterior i els amaguem

>[!TIP]
>Fixat que en `JavaScript` pur has de recórrer la llista d'elements manualment (amb `forEach` o un bucle `for`) per aplicar-hi canvis a cadascun.

Podem sel.leccionar elements pel seu ID

```javascript
document.querySelector("#boto-mode-fosc")
```

o per la seva classe

```javascript
document.querySelectorAll(".taula-horari")
```

## Exemples

### Manipular la visiblitat dels elements del DOM

```javascript
// Oculta l'element amb ID "caixa" al clicar al botó amb ID "btn-ocultar"
document.querySelector("#btn-ocultar").addEventListener("click", function() {
    document.querySelector("#caixa").style.display = "none";
});

// Mostra l'element amb ID "caixa" al clicar al botó amb ID "btn-mostrar"
document.querySelector("#btn-mostrar").addEventListener("click", function() {
    document.querySelector("#caixa").style.display = "block";
});

// Alterna la la visibiltat amb un únic botó i una única acció
document.querySelector("#boto-amaga-mostra").addEventListener("click", function() {
    const caixa = document.querySelector("#caixa");
    if (caixa.style.display === "none") {
        caixa.style.display = "block";
    } else {
        caixa.style.display = "none";
    }
});
```

### Manipular la classe d'elements del DOM

```javascript
//Fem servir un botó per afegir una classe i treure una altra
document.querySelector("#boto-fosc").addEventListener("mouseenter", function() {
    document.querySelectorAll(".graella").forEach(function(el) {
        el.classList.add("mode-fosc");
        el.classList.remove("mode-clar");
    });
});

// Resalta una fila d'una taula al passar el ratolí per sobre
document.querySelectorAll("tr").forEach(function(fila) {
    fila.addEventListener("mouseenter", function() {
        fila.classList.toggle("fila-resaltada");
    });
});
```

### Manipular el contingut HTML directament

```javascript
// Cambiar el text d'un títol
document.querySelector("#boto-canvia-contingut").addEventListener("click", function() {
    document.querySelector("#titol-principal").textContent = "Hem canviat el titol amb JavaScript";
    
    //Afegir contingut html a un div existent 
    document.querySelector("#div-missatge").innerHTML = "Podem afegir html com, per exemple, <strong>text amb l'etiqueta strong</strong>";
});
```

### Recollir paràmetres GET de la URL

Quan una pàgina rep paràmetres a la URL (per exemple `https://exemple.com/pagina.html?nom=Anna&edat=25`), podem llegir-los amb `URLSearchParams`.

La sintaxi bàsica és:

```javascript
const params = new URLSearchParams(window.location.search);
const valor = params.get("nom-del-parametre");
```

- `window.location.search`: retorna la part de la URL que comença per `?` (la cadena de consulta)
- `new URLSearchParams(...)`: converteix aquesta cadena en un objecte fàcil de consultar
- `params.get("clau")`: retorna el valor associat a una clau, o `null` si no existeix

També pots recórrer tots els paràmetres amb `forEach`:

```javascript
params.forEach(function(valor, clau) {
    console.log(clau + " = " + valor);
});
```

>[!TIP]
>Els valors arriben sempre com a text (`string`). Si necessites números, hauràs de convertir-los amb `parseInt()` o `parseFloat()`.

## Exemple complet: pàgina que només recull i mostra els paràmetres GET

Aquest és un exemple d'una pàgina sencera que llegeix tots els paràmetres de la URL i els mostra en una taula. No fa res més.

```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>Paràmetres GET</title>
</head>
<body>
    <h1>Paràmetres rebuts per la URL</h1>
    <div id="contenidor-params"></div>

    <script>
        document.addEventListener("DOMContentLoaded", function() {
            const params = new URLSearchParams(window.location.search);
            const contenidor = document.querySelector("#contenidor-params");

            // Si no hi ha cap paràmetre, ho indiquem
            if ([...params.keys()].length === 0) {
                contenidor.textContent = "No s'ha rebut cap paràmetre GET.";
                return;
            }

            // Creem una taula per mostrar clau i valor
            let html = "<table border='1'><thead><tr><th>Paràmetre</th><th>Valor</th></tr></thead><tbody>";

            params.forEach(function(valor, clau) {
                html += "<tr><td>" + clau + "</td><td>" + valor + "</td></tr>";
            });

            html += "</tbody></table>";
            contenidor.innerHTML = html;
        });
    </script>
</body>
</html>
```

### Com provar-ho

Obre la pàgina amb una URL com aquesta:

```
pagina.html?nom=Anna&edat=25&ciutat=Barcelona
```

Veureu una taula amb tres files:

| Paràmetre | Valor |
|-----------|-------|
| nom       | Anna  |
| edat      | 25    |
| ciutat    | Barcelona |

### Variant: mostrar un paràmetre concret

Si només vols mostrar un paràmetre específic (per exemple `nom`), pots fer-ho així:

```javascript
const params = new URLSearchParams(window.location.search);
const nom = params.get("nom");

if (nom) {
    document.querySelector("#contenidor-params").textContent = "Hola, " + nom + "!";
} else {
    document.querySelector("#contenidor-params").textContent = "No s'ha indicat cap nom.";
}
```

>[!TIP]
>Recorda que `params.get()` retorna `null` si el paràmetre no existeix. Per això convé comprovar-ho abans de fer servir el valor (per exemple amb un `if (nom)`).

Amb aquest bloc ja tens una pàgina mínima que només recull i mostra la informació rebuda per GET.
