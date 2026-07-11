# koa — Sleep Tracker (prototipo funcional)

Reproducción fiel del diseño del PDF `pantallas_finales_w.pdf` en HTML5 + CSS3 + JavaScript puro (sin frameworks).

## Estructura del proyecto

```
koa-app/
├── index.html   → Todas las pantallas de la app (una sola página, navegación por JS)
├── style.css    → Todos los estilos (colores, tipografía, layout, animaciones)
├── script.js    → Toda la lógica (navegación, cálculo de sueño, gráfica, estado)
└── README.md
```

## Cómo abrirlo en Visual Studio Code

1. Abre la carpeta `koa-app` en VS Code (`File → Open Folder…`).
2. Instala la extensión **Live Server** (Ritwick Dey) si no la tienes.
3. Clic derecho sobre `index.html` → **Open with Live Server**.
4. Reduce el ancho de la ventana del navegador a ~375–430px (o abre las DevTools
   en modo responsive / móvil) para ver la interfaz tal como está pensada.

También puedes abrir `index.html` directamente con doble clic; funciona sin
servidor, pero Live Server ofrece recarga automática al editar.

## Pantallas incluidas

1. **Splash** — logo "koa" + botón Iniciar.
2. **Home** — reloj en vivo, cuenta regresiva antes de dormir, "Añadir 30m más",
   deslizar (o tocar) para activar el modo sueño.
3. **Configurar objetivo de sueño** — selección de hora de dormir/despertar y botón Calcular.
4. **Advertencia de descanso insuficiente** — modal con opciones Omitir / Cambiar.
5. **Modo sueño activado ("¡Buenas noches!")** — horario, racha y días de la semana.
6. **Recompensa ("¡Meta cumplida!")** — monedas, energía y XP ganados.
7. **Historial** — resumen semanal, tarjetas de estadísticas y gráfica en `<canvas>`.
8. **Perfil** — usuario, racha e insignias (bloqueadas/desbloqueadas).
9. **Mascotas** — selección de mascota actual.
10. **Página en construcción** — placeholder para secciones futuras.

## Lógica implementada

- **Configurar → Calcular**: calcula las horas entre la hora de dormir y de
  despertar (soporta cruce de medianoche). Si son menos de 7h, se muestra el
  modal de advertencia; si no, se activa directamente el modo sueño.
- **Advertencia**: "Cambiar" regresa a Configuración; "Omitir" activa el modo
  sueño igualmente con las horas propuestas.
- **Modo sueño**: muestra hora de dormir/despertar, hora de alarma y racha con
  los días de la semana cumplidos.
- **Historial**: gráfica de líneas dibujada con JavaScript sobre `<canvas>`,
  usando datos de ejemplo.
- **Recompensa, Perfil y Mascotas**: usan datos de ejemplo/simulados tal como
  pide la consigna, y son completamente navegables.

## Notas de fidelidad visual

- Todas las ilustraciones (koala, conejo, panda, gato, zorro, nutria, mapache,
  luna, nubes) son **placeholders construidos con HTML/CSS puro** (formas,
  bordes y sombras), ya que el PDF no incluye los assets originales en alta
  resolución. Están ubicadas y proporcionadas para ocupar el mismo espacio y
  jerarquía visual que en el diseño original.
- Tipografías: **Rubik** (títulos) y **Baloo 2** (texto), cargadas desde Google
  Fonts, replicando la decisión tipográfica ya definida para el proyecto.
- Colores extraídos directamente del PDF: púrpura principal, rosa/vino para
  botones y acentos, turquesa y verde para tarjetas de estadísticas, negro
  para la barra de navegación inferior.
