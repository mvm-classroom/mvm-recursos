# Exercici: HTML + CSS + JavaScript

Feu servir HTML, CSS i JavaScript per elaborar una plana web similar a aquesta:

![Exemple de la plana en mode clar](mode-clar.png)

## Requeriments

Heu de lliurar, al vostre repositori de lliuraments, a la ruta **`Lliuraments-2627\LMSGI\practica2-html-css-js\`** els següents elements:
- un fitxer `index.html` amb l'estructura sense estils
- un fitxer `styles.css` amb els estils a part
- un fitxer `script.js` amb l'interactivitat per canviar entre mode clar i mode fosc
- un fitxer `recollir-dades.html` on enviarem les dades del formulari
- un fitxer `recollir-dades.js` on programarem el necessari per recollir les dades i mostrar-les al `recollir-dades.hmtl`
- un resum `README.md` en Markdown explicant tot el que heu fet

>[!WARNING]
>El lliurament s'ha de fer afegint el link al repositori al lliurament de Moodle
>
>Si, en el moment de corregir, no tinc accés al repositori, la nota serà un 0
>
>Si la ruta al repositori no es exactament com la indicada, la nota serà un 0
>
>Si els noms dels fitxers no son exactament com els indicats, la nota serà un 0
>
>Si no expliqueu tot el procés **AMB LES VOSTRES PARAULES**, la nota serà un 0

### `index.html` + `styles.css` + `script.js`
Els heu de fer servir per:
- El vostre horari complet amb les diferents assignatures per colors (els que volgeu, pero que no facin mal a l'ull)
- Un petit formulari per enviar dades:
    - Nom complet: Amb un text d'exemple i requerit
    - Correu electrònic: Amb un text d'exemple, requerit i validant que sigui un e-mail vàlid
    - Botó `Desar` (ha de fer servir el method `GET` per enviar les dades a `recollir-dades.html`

- Un botó per canviar entre el mode clar i el mode fosc de la pàgina: 
    - El seu text ha de canviar en funció del mode escollit
    - Al clicar el botó, els estils de la web canviaràn entre mode clar i mode fosc (fent servir jQuery)

![Exemple de la plana en mode fosc](mode-fosc.png)

### `recollir-dades.html` + `recollir-dades.js`
Els heu de fer servir per:
- Recuperar les dades enviades pel formulari i mostrar-les per pantalla.
- També ha d'incloure un enllaç per tornar a la pàgina anterior

#### Exemples de com podem mostrar les dades recollides

![Exemple de com mostrar les dades recollides](dades-recollides.png)

![Exemple de com mostrar les dades recollides2](dades-recollides2.png)

## Rúbrica

| Implementació | 0 punts | 1 punt | 2 punts |
|---|---|---|---|
| Implementació HTML | No fet o fet malament | Parcialment correcte | Totalment correcte |
| Implementació CSS | No fet o fet malament | Parcialment correcte | Totalment correcte |
| Implementació JS | No fet o fet malament | Parcialment correcte | Totalment correcte |

| Documentació i explicació del procés | 0 punts | 2 punts | 4 punts |
|---|---|---|---|
| Explicació del procés | No fet o es fa servir IA | Parcialment correcte | Totalment correcte |

>[!WARNING]
> Si es detecta que feu servir IA, tant a l'implementació com a la documentació, la nota serà un 0
>
>No poseu cap línia de codi ni cap explicació que no entengeu i no sigui obra vostra
