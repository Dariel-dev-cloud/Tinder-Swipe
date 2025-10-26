# Tinder Swipe

Pequeño proyecto de interacción tipo "swipe" (Tinder) hecho en HTML/CSS/JS.

Descripción
- Interfaz móvil simulada con cartas que se pueden arrastrar a la izquierda/derecha para "NOPE" o "LIKE".
- Las cartas y la lógica están en [index.html](index.html).
- Imágenes de ejemplo en la carpeta [photos/](photos/).

Cómo usar
- Abrir [index.html](index.html) en un navegador moderno (soporta mouse y touch).
- Arrastrar una carta para ver la acción; si el desplazamiento supera el umbral se elimina la carta.

Puntos clave del código
- Umbral de decisión: [`DECISION_THRESHOLD`](index.html)
- Manejador principal de arrastre: [`startDrag`](index.html)
- Estado de animación: [`isAnimating`](index.html)
- Delta de arrastre en X: [`pullDeltaX`](index.html)

Archivos
- [index.html](index.html)
- [photos/](photos/)

Licencia
- Uso personal / educativo.