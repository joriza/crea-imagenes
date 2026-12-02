# Operación diaria y resolución de problemas

## Antes de generar: verificación rápida

1. **RAM libre ≥ 9 GB** (modelo ~3,7 GB + buffer VAE ~1,7 GB + margen). Verificar en el Administrador de Tareas o:

   ```powershell
   Get-CimInstance Win32_OperatingSystem |
     ForEach-Object { "GB libres: " + [math]::Round($_.FreePhysicalMemory/1MB,2) }
   ```

2. **Un solo render a la vez.** Lanzar dos en paralelo compite por RAM y CPU.
3. **Cerrar el Web UI server** (`sd-server.exe`) antes de renders largos por CLI si la RAM está justa.

## Receta estándar (50 % CPU, trabajar mientras renderiza)

```
bin\sd-cpu\sd-cli.exe --threads 8 --diffusion-model models/diffusion/z_image_turbo-Q4_K.gguf
  --vae models/vae/ae.safetensors --llm models/text_encoders/Qwen3-4B-Instruct-2507-Q4_K_M.gguf
  -p "<prompt en inglés>" --cfg-scale 1.0 --steps 8 -H 512 -W 512
  -o output/<nombre>.png -v > output/gen-<nombre>.log 2>&1
```

- `--threads 8`: mitad de los 16 hilos → el equipo queda usable. ~4 min/imagen.
- Redirigir la salida a un log **siempre**: si algo falla, el detalle del error quedó guardado.
- `--seed <n>` para reproducir una imagen que gustó (el seed aparece en el log).

## Errores conocidos y solución

| Error | Causa | Solución |
|---|---|---|
| `RAM weight capacity exceeded` | RAM libre insuficiente al cargar el modelo | Verificar ≥ 9 GB libres, cerrar consumidor pesado, reintentar (en las pruebas fue transitorio) |
| `diffusion compute failed` sin detalle | El log se recortó al lanzar el comando | Relanzar guardando el log completo (`> output/gen-x.log 2>&1`) y leer el final |
| Imagen no generada, proceso termina OK | Error antes del muestreo (carga de modelos) | Revisar las líneas `[E]` del log completo |
| Colores raros / imagen quemada | `--cfg-scale` demasiado alto | Mantener 1.0 (modelo turbo destilado) |
| Texto/números deformes, logos irreconocibles | Límite del modelo | Evitar texto en prompts; describir marcas en vez de nombrarlas |

## Costos de recurso por generación (medidos)

| Recurso | Valor |
|---|---|
| Modelo residente | ~3,7 GB RAM |
| Buffer VAE (pico) | ~1,7 GB RAM |
| Muestreo 16 hilos | ~19 s/paso → ~2,5 min los 8 pasos |
| Muestreo 8 hilos (50 % CPU) | ~24 s/paso → ~3,2 min los 8 pasos |
| VAE decode | 12-18 s |
| Carga de modelos desde disco | <1 s a 4,3 GB/s (SSD, en caliente) |

## Punto dulce de hilos (medido 2026-12-02)

Benchmark con seed 42, mismo prompt, 512x512, 8 pasos, Q4_K (`output/bench-hilos/`). Las 5 imágenes resultaron idénticas (md5): los hilos solo afectan velocidad, no calidad.

| Hilos | Muestreo | VAE | vs 16 h |
|---|---|---|---|
| 16 | 132 s | 12 s | — |
| 12 | 141 s | 12 s | +7 % |
| 8 | 153 s | 12 s | +16 % |
| 6 | 179 s | 13 s | +36 % |
| 4 | 246 s | 18 s | +86 % |

- 16→8: plano (+16 % por bajar a mitad de CPU) → 8 hilos es default.
- 8→6: +18 % por liberar otro 12 % de CPU → aceptable si hay que trabajar en paralelo.
- 6→4: +37 % → evitar; 4 hilos satura los núcleos físicos y degrada también el VAE.
- Pendiente: Vulkan a 8 hilos (no medido).
