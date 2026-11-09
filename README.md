# ☕ Mi Café

Calculadora de café, recetas, bitácora diaria y resumen mensual. Es una app web sencilla que funciona sin internet y se puede instalar en el celular.

## Qué incluye

- **Calculadora**: elige el método, los gramos de café y el ratio, y te da el agua (o al revés: cuánta agua/bebida quieres → cuánto café usar).
  - **Filtrado**: V60, Chemex, Kalita Wave, Origami, Melitta, Kono, fondo plano (April/Orea/Stagg), chorreador de tela, cafetera de goteo, percoladora.
  - **Inmersión**: prensa francesa, AeroPress, Clever, Hario Switch, sifón, café de olla.
  - **Espresso (máquina)**: ristretto, espresso, lungo, turbo shot, americano/long black, cortado, flat white, cappuccino, latte.
  - **Frío**: cold brew concentrado (con dilución), cold brew listo para tomar, cold drip/Kyoto, japonés con hielo.
  - **Otros**: moka, turco/cezve, phin vietnamita.
  - Muestra la bebida aproximada, el bloom, el hielo, la leche, la molienda, la temperatura y el tiempo, más un **paso a paso con temporizador**.
- **Recetas**: 20 recetas incluidas, más las tuyas (botón *Guardar receta* en la calculadora).
- **Bitácora**: registra cada preparación (café, gramos, agua, molienda, temperatura, tiempo, calificación, sabores y notas).
- **Resumen mensual**: total de preparaciones, días con café, gramos usados, calificación promedio, método favorito, calendario del mes, gráfica de los últimos 12 meses, cafés del mes y mejores preparaciones.

## Cómo abrirla

**Opción fácil (GitHub Pages)**: en GitHub ve a *Settings → Pages*, elige la rama y la carpeta `/ (root)` y guarda. En un par de minutos tendrás un enlace (algo como `https://<tu-usuario>.github.io/SGIS-Vita/`).

**Para instalarla en el celular**: abre ese enlace y elige *Agregar a pantalla de inicio* (en iPhone, desde el botón Compartir de Safari; en Android, desde el menú de Chrome).

También puedes descargar `index.html` y abrirlo directo en el navegador.

## Tus datos

Todo se guarda **en el navegador del dispositivo** donde usas la app. Para no perder nada:

- En **Bitácora → Copia de seguridad** usa *Exportar copia (.json)* de vez en cuando.
- Para pasar tus datos a otro dispositivo, exporta en uno e *Importar copia* en el otro.
- *Exportar bitácora (.csv)* la abre en Excel o Google Sheets.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Nombre e ícono al instalarla |
| `sw.js` | Hace que funcione sin internet |
