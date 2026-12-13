# SpriteDeck Tracker — Fortnite

Página estática (sin backend) para marcar qué espíritus (SpriteDeck) de Fortnite tienes: Misterio / Bloqueada / Coleccionada, con su nivel (1-5) o su costo en monedas. Cubre los 59 espíritus actuales: los 21 nuevos del Capítulo 8 Temporada 1 (Fortnite Infinite) + 38 que volvieron (unvaulted) de la Temporada 3 Fugitivos, con sus imágenes reales.

## Uso

Abre `index.html` (o la página publicada en GitHub Pages). El progreso se guarda automáticamente en el navegador de cada persona (localStorage), sin cuenta ni login.

Incluye:
- Búsqueda, filtros (Todas / Coleccionadas / Bloqueadas / Misterio) y orden.
- Edición individual de cada carta (estado, nivel, costo).
- Selección múltiple para marcar varias a la vez.
- Copia de seguridad manual (exportar/importar JSON).
- Botón **"📸 Tarjeta de progreso"**: genera y descarga una imagen PNG con tu colección completa (coloreadas las que tienes, en gris las que faltan), para compartirla con un solo archivo.

## Desarrollo

Es un único `index.html` sin dependencias ni build. Para previsualizar localmente, sirve la carpeta con cualquier servidor estático, por ejemplo:

```
npx serve .
```
