# Hoja de ruta de mejoras

Estado al 2026-12-01. Prioridad actual del usuario: **cantidad de opciones primero, calidad después**.

## Hecho

- ✅ Etapa 1: primera imagen con binarios precompilados (CPU) + Z-Image-Turbo Q4_K @ 512
- ✅ Etapa 2: backend Vulkan probado (iGPU Vega 8) — ~4 % más rápido, CPU queda por defecto
- ✅ Descarga completa de Q6_K (disponible, sin usar)
- ✅ Guía de prompts validada con 5 imágenes de prueba (`docs/guia-de-prompts.md`)

## Pendiente (por orden de relación esfuerzo/beneficio)

1. **Variantes de exploración baratas** — distintas semillas y estilos con Q4_K @ 512 (sin costo extra de tiempo por imagen: ~3-4 min c/u). Es el trabajo actual.
2. **Resolución 768x768 intermedia** — probar si la calidad justifica el tiempo (~2x) antes de saltar a 1024.
3. **Comparación Q4_K vs Q6_K** — mismo prompt y semilla, decidir si la ganancia de detalle amerita el mayor uso de RAM (~5 GB del modelo) y tiempo de carga.
4. **Text encoder sin censura (etapa 4 del plan)** — swap drop-in del encoder `BennyDaBall/Qwen3-4b-Z-Image-Turbo-AbliteratedV1`. Solo si se necesita levantar restricciones del encoder.
5. **Qwen-Image-2.1-Turbo (etapa 5)** — segundo modelo, 7B, licencia no comercial. Requiere leer `docs/models/qwen_image_2.1.md` de stable-diffusion.cpp antes de bajar GGUFs.
6. **1024x1024 + Q8_0** — salto de calidad completo (~4x tiempo por imagen). Solo si las etapas anteriores lo justifican.

## Notas operativas

- Un render a la vez: el pico combinado (modelo + buffer VAE ~1,7 GB) no deja margen para dos en paralelo.
- Si sd.cpp reporta `RAM weight capacity exceeded`, verificar RAM libre (~9 GB necesarios) y reintentar; fue transitorio en las pruebas.
- Logs de cada generación se guardan como `output/gen-<tema>.log` para poder diagnosticar fallos (no recortar con `tail` el log al lanzar).
