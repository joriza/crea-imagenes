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

## Pendiente de medir

- **Punto dulce de hilos**: probar `--threads 4` y `--threads 6` con el mismo prompt/seed y comparar tiempo por imagen. La hipótesis es que se puede bajar del 50 % de CPU sin perder mucho tiempo.
- Vulkan con `--threads 8` (la iGPU toma parte del trabajo de CPU).
