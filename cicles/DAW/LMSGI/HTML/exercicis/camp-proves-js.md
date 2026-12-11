# Camp de proves JavaScript

## Escenari i enunciat

Partint d'aquest fitxer `index.html` que conté els elements de la nostra pàgina

```html
<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Camp de proves - Selecció d'elements</title>
  <link rel="stylesheet" href="estils.css">
</head>
<body>

  <h1>Camp de proves: selecció i modificació d'elements</h1>

  <!-- Divs contenidors -->
  <div id="div-vermell" class="contenidor">
    <div id="tarja-1" class="tarja">
      <h3>Tarja 1</h3>
      <p>Contingut de la tarja vermella.</p>
    </div>
  </div>

  <div id="div-verd" class="contenidor">
    <div id="tarja-2" class="tarja">
      <h3>Tarja 2</h3>
      <p>Contingut de la tarja verda.</p>
    </div>
  </div>

  <div id="div-blau" class="contenidor">
    <div id="tarja-3" class="tarja">
      <h3>Tarja 3</h3>
      <p>Contingut de la tarja blava.</p>
    </div>
  </div>

  <div id="div-groc" class="contenidor">
    <div id="tarja-4" class="tarja">
      <h3>Tarja 4</h3>
      <p>Contingut de la tarja groga.</p>
    </div>
  </div>

  <!-- Botons d'interactivitat -->
  <div class="controls">
    <button id="btn-text">Canviar text</button>
    <button id="btn-classe">Canviar classe</button>
    <button id="btn-ocultar">Ocultar/Mostrar tarja</button>
    <button id="btn-reset">Restaurar</button>
    <button id="btn-alerta">Alerta</button>
  </div>

  <script src="interactivitat.js"></script>
</body>
</html>
```

i d'aquest fitxer `estils.css` que defineix certs estils

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
  padding: 20px;
}

h1 {
  color: #333;
}

/* Contenidors principals (mateixa classe, diferent id) */
.contenidor {
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 8px;
  border: 2px solid #333;
}

#div-vermell { background-color: #ff6b6b; }
#div-verd   { background-color: #6bff8f; }
#div-blau   { background-color: #6bb8ff; }
#div-groc   { background-color: #ffdb6b; }

/* Tarja comuna (mateixa classe, diferent id) */
.tarja {
  background-color: #ffffff;
  border-radius: 6px;
  padding: 15px;
  max-width: 300px;      /* no ocupa tot el div */
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  border-left: 5px solid #333;
  transition: all 0.3s ease;
}

.tarja h3 {
  margin: 0 0 8px 0;
  color: #222;
}

.tarja p {
  margin: 0;
  color: #555;
}

/* Classe extra que aplicarem via JS */
.destacada {
  background-color: #fffacd;
  border-left-color: #e6a700;
  transform: scale(1.05);
}

/* Classe per ocultar via JS */
.ocult {
  display: none;
}

/* Botonera */
.controls {
  margin-top: 30px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.controls button {
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  background-color: #333;
  color: white;
  cursor: pointer;
  font-size: 14px;
}

.controls button:hover {
  background-color: #555;
}
```

crearem un nou fitxer anomenat `interactivitat.js` per fer canvis a certs elements de la nostra pàgina.


## Exercici

### Canviar contingut
Fer servir el primer botó per canviar els dos texts de la tarja 1

### Canviar la classe
Fer servir el segon botó per canviar la classe de totes les tarjes

### Canviar la visibilitat
Fer servir el tercer botó per canviar la visibilitat de la tarja 3

### Restaurar tots els canvis anteriors
Fer servir el quart botó per revertir tots els canvis anteriors (deixar els elements com estaven inicialment)

### Llençar una alerta
Fer servir el cinqué botó per llençar una alerta per pantalla
