# Exercici: Formulari de dades de l'alumne

## Objectiu

Crea una pàgina HTML anomenada `informar-dades.html` que contingui un formulari per informar les dades d'un alumne i que, en clicar el botó **Enviar**, enviï les dades a una pàgina anomenada `rebre-dades.html`.

## Requisits del formulari

El formulari ha de contenir els camps següents:

1. **Nom**: quadre de text.
2. **Cognoms**: quadre de text.
3. **Cicle**: desplegable amb les opcions `ASIX`, `DAW` i `SMX`.
4. **Curs**: dos checkbox dins d'un `fieldset` (o un `div` amb un títol) amb els valors `1r` i `2n`.
5. **Botó Enviar**: en clicar-lo, s'han d'enviar les dades a `rebre-dades.html`.

## Indicacions

- El formulari ha de fer servir el mètode `GET` (perquè les dades es vegin a la URL de la pàgina de destí).
- L'atribut `action` del formulari ha de ser `rebre-dades.html`.
- Cada camp ha de tenir el seu atribut `name` perquè les dades s'enviïn correctament.
- Els dos checkbox del curs han de compartir el mateix `name` perquè es puguin enviar com a valors múltiples.
- No cal que creïs la pàgina `rebre-dades.html` (només el formulari que hi envia les dades).

## Imatge de referència

![Imatge de referència del resultat esperat](dades-alumne.png)

## Pista

L'estructura bàsica d'un formulari és:

```html
<form action="..." method="...">
    <!-- camps del formulari -->
    <button type="submit">Enviar</button>
</form>
```
