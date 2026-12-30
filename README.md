# ¡La tengo!

Juego para adivinar canciones en equipos. Es un solo archivo (`index.html`).

## Instalarlo en el iPhone

1. Abrí el link en Safari.
2. Tocá el botón Compartir.
3. Elegí "Agregar a pantalla de inicio".

## Enfrentamiento con celulares

Cada jugador aprieta desde su celular. Los celulares se conectan con Firebase Realtime Database (plan gratis):

1. En Firebase, crear un proyecto y adentro una Realtime Database.
2. En la pestaña Reglas, pegar el contenido de `firebase-reglas.json` y publicar.
3. Poner la dirección de la base en `LINEA`, dentro de `index.html`.

Si `LINEA` está vacía, el enfrentamiento se juega con un solo celular.
