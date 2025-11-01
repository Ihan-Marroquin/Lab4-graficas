# lab_modelos

Mini rasterizador por software en Rust que carga un modelo OBJ y lo dibuja en pantalla en modo wireframe (bordes de triángulos). El modelo se centra y escala automáticamente para verse en un tamaño razonable.

## Cómo ejecutar

Coloca tu modelo en:
- `assets/models/nave.obj`
- `assets/models/nave.mtl` (opcional; no se usa en wireframe)

Luego ejecuta:

```powershell
cargo run
```

Se abrirá una ventana con el modelo dibujado en wireframe.

## Controles

- Flechas: mover (trasladar) el modelo en pantalla
- Q / W: rotar en eje X
- E / R: rotar en eje Y
- T / Y: rotar en eje Z
- A / S: disminuir / aumentar escala
- Esc: salir

## Qué hace este proyecto

- Carga un archivo OBJ (`tobj`).
- Recorre las caras usando sus índices y obtiene los tres vértices de cada triángulo.
- Dibuja todos los triángulos en modo wireframe usando líneas (Bresenham) sobre un `Framebuffer` propio.
- Aplica una transformación de modelo (traslación, rotación, escala) y centra el modelo en pantalla con una escala razonable.

## Estructura breve

- `src/main.rs`: bucle principal, uniforms y pipeline de render.
- `src/framebuffer.rs`: buffer de píxeles y utilidades de dibujo.
- `src/vertex.rs`: definición de vértice.
- `src/fragment.rs`: datos de fragmento.
- `src/color.rs`: utilidades de color.
- `src/line.rs`: rasterización de líneas (Bresenham).
- `src/triangle.rs`: armado de triángulos (wireframe).
- `src/obj.rs`: cargador OBJ con `tobj`.
- `src/shaders.rs`: “vertex shader” simple (transformación de modelo y centrado).

Notas: es un rasterizador por CPU usando `minifb` para la ventana; no usa GPU. Las normales/UVs del OBJ se leen pero no se usan aún para sombreado.

## Imagen de renderizado
<img width="789" height="705" alt="Captura de pantalla 2025-10-31 183323" src="https://github.com/user-attachments/assets/5930297d-84d5-423b-bb68-8af856dc020a" />
