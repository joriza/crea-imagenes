# Guía de prompts para Z-Image-Turbo (Q4_K)

Lecciones probadas con este setup (512x512, 8 pasos, cfg 1.0). Ver imágenes de ejemplo en `output/`.

## Reglas de oro

1. **Escribir el prompt en inglés.** El modelo entiende inglés mucho mejor. Si tu idea está en español, describila en inglés (no traduzcas literal: describe lo que se ve).
2. **Describir, no nombrar.** El modelo no "conoce" marcas ni personajes famosos por su nombre. En vez de "Python logo", escribir *"two intertwined blue and yellow snakes forming an emblem"*.
3. **Evitar texto y números.** Letras, dígitos y letreros salen deformes o sin sentido. Si la imagen necesita texto, agregalo después con un editor.
4. **Sujeto + escena + luz + estilo.** Fórmula que funcionó en todas las pruebas:

   ```
   [sujeto y acción], [lugar/ambiente], [iluminación], [detalles de movimiento o textura], [estilo: photorealistic / oil painting / logo, 3D metallic sculpture...]
   ```

## Ejemplos verificados

| Prompt | Resultado |
|---|---|
| `a red apple on a wooden table, simple studio photo` | Manzana fotorrealista limpia (stage1-smoke) |
| `a couple sunbathing on a sunny beach` | Pareja coherente, buena anatomía (playa-pareja) |
| `the official Python programming language logo, two intertwined blue and yellow snakes..., polished brushed metal with chrome finish, 3D metallic sculpture, studio product photo, white background` | Logo metálico logrado (logo-python-metal-v2) |
| `a herd of wild horses galloping across a green grassy prairie at golden hour, dust kicked up by hooves, manes flowing in the wind, dramatic clouds, photorealistic, motion blur on legs` | Escena dinámica con varios sujetos, sin artefactos (caballos-pradera) |

## Estilos verificados (serie "zorro en bosque", `output/muestras-estilos/`)

| Estilo | Directiva de estilo | Veredicto |
|---|---|---|
| Fotorrealismo | `photorealistic, wildlife photography, 85mm lens` | ⭐ el fuerte del modelo |
| Concept art | `digital painting, concept art, vibrant colors` | bien (híbrido foto/pintura) |
| Óleo | `oil painting, visible brushstrokes, classical style` | ⭐ muy bueno |
| Acuarela | `watercolor painting, soft edges, paper texture` | ⭐ excelente |
| Anime | `anime style, cel shading, bold outlines` | ⭐ muy bueno |
| Pixel art | `pixel art, 16-bit retro game style` | ⭐ perfecto |
| 3D Pixar | `3D render, Pixar style, soft studio lighting` | ⭐ muy bueno |
| B&N noir | `black and white photography, film noir` | bueno; reforzar con `monochrome, grayscale` para quitar color residual |

### Serie B — faro en acantilado con tormenta (`output/muestras-estilos-2/`, seed 7)

| Estilo | Directiva | Veredicto |
|---|---|---|
| Cyberpunk neón | `cyberpunk neon style, glowing pink and cyan lights` | ⭐ excelente |
| Gouache | `gouache painting, matte opaque colors, thick painterly strokes` | ⭐ muy bueno |
| Sumi-e | `japanese sumi-e ink painting, rice paper, negative space` | ⭐ excelente |
| Low poly | `low poly 3D art, geometric triangular facets, flat shading` | ⭐ impecable |
| Cómic | `comic book illustration, halftone dot shading, bold outlines` | ⭐ sobresaliente |
| Vitral | `stained glass window art, leaded glass panels, jewel tones` | ⭐ sobresaliente |
| Plasticina | `claymation stop motion, plasticine clay texture` | ⭐ excelente |
| Doble exposición | `double exposure, silhouette merged with landscape` | ⭐ excelente |

Nota: estilos "cute" o serenos (gouache, claymation, low poly) tienden a suavizar la tormenta del prompt; si el clima importa, nombrarlo también como sustantivo propio (`storm, rain, dramatic weather`).

## Parámetros

| Parámetro | Valor usado | Nota |
|---|---|---|
| `--steps 8` | 8 | Z-Image-Turbo está destilado; más pasos no mejora proporcionalmente |
| `--cfg-scale 1.0` | 1.0 | Recomendado para la versión turbo; valores altos pueden quemar colores |
| `-H 512 -W 512` | 512 | Más rápido; 1024 cuadruplica el tiempo y pide más RAM |

## Qué esperar (límites del setup actual)

- Escenas simples y medianamente complejas: **muy bien**
- Varias figuras en movimiento: **bien** (caballos OK)
- Texto legible, logos exactos, manos en poses raras: **falla o es inconsistente**
- Fotorrealismo: el punto fuerte a 512 con este modelo

## Semillas y reproducibilidad

Sin `--seed`, cada corrida es distinta. Para repetir una imagen que te gustó:

```
--seed 42
```

(el número que figure en el log de esa generación).
