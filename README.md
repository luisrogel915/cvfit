# CVFit

> Adapta tu CV a cada plaza: mide qué tan compatible es, detecta lo que falta y genera una versión optimizada para ATS, LinkedIn o portales como Computrabajo.

**Estado:** 🚧 En desarrollo (Fase 0 – preparación del proyecto)

## ¿Qué problema resuelve?

Enviar el mismo CV a todas las plazas funciona mal: los filtros ATS descartan CVs que no tienen las palabras clave correctas, y cada plataforma pide un formato distinto. CVFit analiza tu CV contra una plaza concreta y te dice cómo mejorarlo.

## Funcionalidades planeadas

- [ ] Subir CV (texto/PDF) y extraer su información de forma estructurada
- [ ] Pegar la plaza (texto) o pasar el enlace
- [ ] **Porcentaje de compatibilidad** con desglose (habilidades, experiencia, educación, palabras clave)
- [ ] Palabras clave y requisitos que faltan
- [ ] CV adaptado en modo **ATS**
- [ ] Modos **LinkedIn** (titular, "Acerca de", viñetas) y **Computrabajo/portales**
- [ ] Exportar a PDF / DOCX
- [ ] Desplegado en línea con demo pública

## Stack

| Capa | Tecnología |
|------|------------|
| Frontend | Blazor |
| Backend | ASP.NET Core Web API (.NET LTS) |
| Base de datos | PostgreSQL (Supabase) |
| IA | API de un modelo de lenguaje, llamada solo desde el backend |
| Pruebas | xUnit |

## Cómo se calcula el porcentaje

El score **no lo inventa la IA**. La IA extrae y estructura la información (CV y plaza → JSON) y redacta mejoras; el puntaje lo calcula código propio, con pesos configurables, para que sea explicable y reproducible. Ver [`docs/decisions`](docs/decisions).

## Estructura del repositorio

```
cvfit/
├── src/
│   ├── CVFit.Core/    # Lógica de dominio y motor de score (sin dependencias externas)
│   ├── CVFit.Api/     # Web API
│   └── CVFit.Web/     # Interfaz Blazor
├── tests/
│   └── CVFit.Tests/
├── docs/
│   └── decisions/     # Decisiones de arquitectura (ADR)
├── AGENTS.md          # Reglas del proyecto para opencode
├── ROADMAP.md
└── README.md
```

## Ejecutar en local

> Se completará en la Fase 1.

## Privacidad

Un CV contiene datos personales. CVFit no guarda el contenido del CV más de lo necesario para generar el resultado, y las claves de API nunca se suben al repositorio.

## Autor

Luis Angel Rogel Gutiérrez — Ingeniería en Sistemas de Información, UMG.
