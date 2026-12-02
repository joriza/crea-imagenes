# Generación local de imágenes con IA (CPU, sin GPU)

Proyecto portable para generar imágenes con IA en una máquina **solo CPU** (AMD Ryzen 7 5700G, 32 GB RAM, sin GPU dedicada), usando [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) y **Z-Image-Turbo**.

Nada se instala en el sistema: todo vive en la carpeta del proyecto y borrarla revierte todo. Este repo contiene **solo documentación y muestras** (~4 MB); los binarios (138 MB) y los modelos (12 GB) se descargan aparte — ver [Instalación](#instalar-los-binarios-no-incluidos-en-el-repo) y [Modelos](#modelos-descarga-manual-no-incluidos-en-el-repo).

## Orden de puesta en marcha

1. [Instalar los binarios](#instalar-los-binarios-no-incluidos-en-el-repo) (2 ZIP, 138 MB)
2. [Descargar los modelos](#modelos-descarga-manual-no-incluidos-en-el-repo) (4 archivos, 12 GB)
3. [Generar la primera imagen](#generar-una-imagen-cli)

## Stack tecnológico

| Capa | Tecnología | Rol |
|---|---|---|
| Runtime de difusión | [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) v `master-1171-f93d45b` | motor de generación (ggml/GGUF, mismo ecosistema que llama.cpp) |
| Modelo de difusión | [Z-Image-Turbo](https://huggingface.co/leejet/Z-Image-Turbo-GGUF) 6B (Tongyi-MAI, Apache 2.0), cuantizado Q4_K GGUF | genera la imagen en 8 pasos (destilada turbo) |
| Text encoder | [Qwen3-4B-Instruct-2507](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF) Q4_K_M | interpreta el prompt |
| VAE | `ae.safetensors` (FLUX.1-schnell, mirror ungated `auroraintech/flux-vae`) | decodifica latentes a imagen final |
| Backend | CPU (AVX2, 8C/16T) o Vulkan (iGPU Vega 8) | cómputo |
| Interfaces | `sd-cli.exe` (línea de comandos) y `sd-server.exe` (Web UI en puerto 1234) | uso |

## Modo de trabajo recomendado: 50 % de CPU

Generar con `--threads 8` (mitad de los 16 hilos): **libera el equipo para seguir trabajando** mientras renderiza. Cuesta ~3m40s-4m por imagen en vez de ~3m — más tiempo, pero **no el doble**.

**Punto dulce medido (seed fija, mismo prompt, calidad idéntica — ver `docs/operacion-y-troubleshooting.md`):**

| Hilos | % CPU | Muestreo | vs 16 h |
|---|---|---|---|
| 16 | ~100 % | 132 s | — |
| 12 | ~75 % | 141 s | +7 % |
| 8 | ~50 % | 153 s | +16 % |
| 6 | ~37 % | 179 s | +36 % |
| 4 | ~25 % | 246 s | +86 % |

- La curva es plana entre 16 y 8 hilos; **6 hilos** es el mejor compromiso si necesitás más margen (+36 % de tiempo, ~4 min/imagen).
- **4 hilos o menos no conviene**: los núcleos físicos se saturan y también degrada el VAE.
- Regla: **8 por defecto, 6 si trabajás algo pesado en paralelo.**

## Estructura

```text
bin/               binarios sd.cpp (138 MB, NO versionado — ver "Instalar los binarios")
models/            modelos GGUF y VAE (12 GB, NO versionado — ver "Modelos")
output/            imágenes generadas + logs (NO versionado)
docs/muestras/     muestras de estilos incluidas en este README
odd/tasks/         plan de trabajo punta a punta
docs/              documentación adicional
```

## Requisitos

- Windows x64, 32 GB RAM recomendado (el pico de VAE es ~1,7 GB; modelo residente ~3,7 GB)
- ~12 GB en disco para modelos y binarios
- No se necesita compilador

## Instalar los binarios (no incluidos en el repo)

Descargar los dos ZIP del release [master-1171-f93d45b](https://github.com/leejet/stable-diffusion.cpp/releases/tag/master-1171-f93d45b) de stable-diffusion.cpp y extraer:

| ZIP | Extraer en |
|---|---|
| `sd-master-f93d45b-bin-win-cpu-x64.zip` | `bin/sd-cpu/` |
| `sd-master-f93d45b-bin-win-vulkan-x64.zip` (opcional) | `bin/sd-vulkan/` |

## Modelos (descarga manual, no incluidos en el repo)

Por tamaño (12 GB total, archivos >100 MB) los modelos no están versionados. Descargarlos así:

| Archivo | Destino | Fuente |
|---|---|---|
| `z_image_turbo-Q4_K.gguf` (3,9 GB) | `models/diffusion/` | `leejet/Z-Image-Turbo-GGUF` (Hugging Face) |
| `z_image_turbo-Q6_K.gguf` (5,3 GB, opcional) | `models/diffusion/` | ídem |
| `Qwen3-4B-Instruct-2507-Q4_K_M.gguf` (2,5 GB) | `models/text_encoders/` | `unsloth/Qwen3-4B-Instruct-2507-GGUF` |
| `ae.safetensors` (335 MB) | `models/vae/` | mirror ungated `auroraintech/flux-vae` |

## Generar una imagen (CLI)

Desde la raíz del proyecto:

```text
bin\sd-cpu\sd-cli.exe --threads 8 --diffusion-model models/diffusion/z_image_turbo-Q4_K.gguf
  --vae models/vae/ae.safetensors --llm models/text_encoders/Qwen3-4B-Instruct-2507-Q4_K_M.gguf
  -p "<prompt en inglés>" --cfg-scale 1.0 --steps 8 -H 512 -W 512 -o output/mi-imagen.png -v
```

Tiempo típico: **~4 minutos** por imagen a 512x512 con 8 hilos (50 % CPU).

## Servidor con Web UI

```text
bin\sd-cpu\sd-server.exe --model-dir models --port 1234
```

Abrir `http://localhost:1234`. Consumir memoria mientras esté corriendo; detenerlo antes de renders pesados por CLI.

## Rendimiento medido (512x512, 8 pasos, Q4_K)

| Modo | Total | Muestreo | VAE |
|---|---|---|---|
| CPU 16 hilos | 171-260 s | ~19 s/paso | 12-18 s |
| CPU 8 hilos (50 %, recomendado) | ~220-240 s | ~24 s/paso | 12-18 s |
| Vulkan iGPU | 164 s | ~18 s/paso | 7 s |

La ganancia de Vulkan es marginal (~4 %); CPU con 8 hilos queda como modo por defecto porque libera el equipo mientras renderiza.

## Documentación adicional

- [docs/guia-de-prompts.md](docs/guia-de-prompts.md) — cómo escribir prompts que funcionan con este modelo
- [docs/operacion-y-troubleshooting.md](docs/operacion-y-troubleshooting.md) — operación diaria, límites de recursos y errores conocidos
- [docs/hoja-de-ruta.md](docs/hoja-de-ruta.md) — etapas de mejora pendientes (calidad, resolución, otros modelos)
- [odd/tasks/imagen-local-cpu.md](odd/tasks/imagen-local-cpu.md) — plan original con evidencia de cada etapa

## Galería: un mismo sujeto, 16 estilos

Sujeto único: `a red fox in a forest`. Cada imagen cambia solo la directiva de estilo. Parámetros completos de cada prompt en [`docs/guia-de-prompts.md`](docs/guia-de-prompts.md). Muestras generadas a 512x512, 8 pasos, 8 hilos.

| 1. Fotorrealismo — *foto de fauna, 85mm, luz dorada* | 2. Concept art — *pintura digital fantasía* |
|---|---|
| ![Fotorrealismo](docs/muestras/1-fotorrealismo.png) | ![Concept art](docs/muestras/2-concept-art.png) |
| **3. Óleo** — *pinceladas visibles, estilo clásico* | **4. Acuarela** — *bordes suaves, papel* |
| ![Óleo](docs/muestras/3-oleo.png) | ![Acuarela](docs/muestras/4-acuarela.png) |
| **5. Anime** — *cel shading, estética Ghibli* | **6. Pixel art** — *sprite 16-bit estilo SNES* |
| ![Anime](docs/muestras/5-anime.png) | ![Pixel art](docs/muestras/6-pixel-art.png) |
| **7. Render 3D (Pixar)** — *personaje tierno, luz de estudio* | **8. B&N film noir** — *alto contraste, sombras* |
| ![Render 3D](docs/muestras/7-render-3d.png) | ![B&N](docs/muestras/8-bn-film-noir.png) |
| **9. Cyberpunk neón** — *luces rosa/cian, lluvia, ciudad* | **10. Gouache** — *colores mates, pincelada gruesa* |
| ![Cyberpunk](docs/muestras/cruce-zorro/1-cyberpunk.png) | ![Gouache](docs/muestras/cruce-zorro/2-gouache.png) |
| **11. Sumi-e** — *tinta japonesa, espacio negativo* | **12. Low poly** — *facetas geométricas* |
| ![Sumi-e](docs/muestras/cruce-zorro/3-sumie.png) | ![Low poly](docs/muestras/cruce-zorro/4-lowpoly.png) |
| **13. Cómic** — *halftone, tinta gruesa* | **14. Vitral** — *vidrio emplomado gótico* |
| ![Cómic](docs/muestras/cruce-zorro/5-comic.png) | ![Vitral](docs/muestras/cruce-zorro/6-vitral.png) |
| **15. Plasticina** — *claymation, textura a mano* | **16. Doble exposición** — *silueta con bosque y niebla* |
| ![Plasticina](docs/muestras/cruce-zorro/7-plasticina.png) | ![Doble exposición](docs/muestras/cruce-zorro/8-doble-exposicion.png) |

Conclusión: el modelo maneja bien **cualquier estilo** sobre el mismo sujeto; sus puntos débiles son el texto/números y los logos exactos.

## Estado actual

- Etapas 1 y 2 completadas y verificadas (primera imagen, comparación CPU vs Vulkan)
- Modo de trabajo: **exploración de cantidad con Q4_K** (calidad se sube más adelante)
- Q6_K descargado y disponible pero sin usar

## Licencias / atribución

- stable-diffusion.cpp: MIT (leejet)
- Z-Image-Turbo: Apache 2.0 (Tongyi-MAI / Alibaba)
- Qwen3-4B-Instruct-2507: Apache 2.0 (pesos GGUF por unsloth)
- ae.safetensors (VAE FLUX.1-schnell): mirror sin gate de `auroraintech/flux-vae`
