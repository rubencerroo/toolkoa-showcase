<p align="center">
  <img src="toolkoa-logo.svg" alt="Toolkoa" width="96" />
</p>

<h1 align="center">Toolkoa</h1>

<p align="center">
  265 herramientas web que funcionan <b>enteras en tu navegador</b>: tus archivos no salen de tu dispositivo.<br/>
  <a href="https://toolkoa.com"><b>toolkoa.com</b></a>
</p>

<p align="center"><img src="img/toolkoa.png" alt="Toolkoa" width="100%" /></p>

> Este repositorio es un **escaparate** del proyecto. El código fuente es privado porque Toolkoa es un producto que quiero monetizar.

---

## Qué es

Toolkoa reúne en una sola web herramientas de **PDF, imagen, vídeo, audio, texto, desarrollo y seguridad**: unir y dividir PDFs, quitar el fondo de una foto, recortar vídeo, convertir audio, formatear JSON, generar contraseñas…

Todo se ejecuta en el cliente. No hay servidor que reciba tus archivos, así que es privado por diseño y no cuesta nada escalarlo.

## Stack

| Área | Tecnología |
|---|---|
| Interfaz | React 18, TypeScript, Vite, Tailwind v4, react-router, framer-motion |
| Vídeo y audio | **ffmpeg.wasm** (WebAssembly) |
| IA en el navegador | **transformers.js** (quitar fondos con el modelo ormbg en ONNX int8) y **MediaPipe** (detección de objetos y caras) |
| PDF | pdf-lib (edición) y pdf.js (miniaturas) |
| Infraestructura | Cloudflare Pages + Pages Functions, D1 (feedback) |
| Idiomas y SEO | Español e inglés, páginas por categoría, sitemap, IndexNow, `llms.txt` |

## Arquitectura

```
                 ┌──────────────────────── Navegador ────────────────────────┐
  toolkoa.com ──►│  Registro de herramientas ──► componente con carga diferida │
                 │          │                         │                       │
                 │          ▼                         ▼                       │
                 │   Buscador / categorías     Motores bajo demanda:          │
                 │   (ES / EN)                 ffmpeg.wasm · transformers.js  │
                 │                             MediaPipe · pdf-lib            │
                 │                                    │                       │
                 │                       Cache Storage (modelos descargados)  │
                 └────────────────────────────────────────────────────────────┘
                                     │ (solo feedback anónimo)
                                     ▼
                         Cloudflare Pages Functions + D1
```

- **Registro de herramientas:** cada herramienta es una entrada de metadatos (nombre, categoría, textos SEO, idiomas) más un componente que solo se descarga al abrirla. Así la web sigue siendo ligera aunque tenga cientos de herramientas.
- **Modelos bajo demanda:** los modelos de IA y los binarios WebAssembly se descargan la primera vez que hacen falta y se guardan en Cache Storage.

## Decisiones técnicas

- **Solo modelos con licencia comercial.** Descarté modelos AGPL o no comerciales, que son habituales en el borrado de fondos, y elegí ormbg y MediaPipe (Apache‑2.0).
- **WASM en lugar de WebGPU** para el borrado de fondos. Con este modelo, WebGPU fallaba de forma intermitente y la estabilidad pesó más que la velocidad.
- **Post‑proceso propio de la máscara.** La salida del modelo necesitaba una normalización *min‑max* antes de usarla como canal alfa. Sin ella, los bordes quedaban como "fantasmas".
- **Límite de 25 MiB por fichero en Cloudflare Pages.** Los binarios pesados se quitan del build y se cargan desde CDN.
- **Privacidad como requisito.** Ninguna herramienta sube archivos. El servidor solo recibe el feedback que el usuario envía de forma voluntaria.

## Estado

En producción en **[toolkoa.com](https://toolkoa.com)** y en desarrollo activo.
