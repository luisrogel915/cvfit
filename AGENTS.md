# AGENTS.md — Reglas del proyecto CVFit

## Qué es este proyecto
CVFit compara un CV con una plaza de empleo, calcula un porcentaje de compatibilidad y genera un CV adaptado (modos: ATS, LinkedIn, portales tipo Computrabajo). Es un proyecto de portafolio: el código debe ser claro, probado y bien documentado.

## Stack
- .NET 10 (LTS), C#
- ASP.NET Core Web API (`src/CVFit.Api`)
- Blazor (`src/CVFit.Web`)
- Lógica de dominio y score en `src/CVFit.Core` (sin dependencias de web ni de base de datos)
- PostgreSQL vía Supabase
- Pruebas con xUnit en `tests/CVFit.Tests`

## Reglas de arquitectura
1. **El porcentaje de compatibilidad lo calcula código determinístico** en `CVFit.Core`. La IA solo extrae/estructura información y redacta sugerencias.
2. Las llamadas al modelo de IA se hacen **solo desde el backend**. Nunca exponer claves en el cliente.
3. Cada modo de salida (ATS, LinkedIn, portales) es una estrategia independiente detrás de una interfaz común, para poder añadir plataformas sin tocar lo existente.
4. Los enlaces de plazas pueden fallar (login, bloqueos). Siempre debe existir la alternativa de pegar el texto de la plaza.
5. No guardar datos personales del CV más de lo necesario.

## Convenciones de código
- Nombres de clases, métodos y variables en inglés; comentarios y documentación pueden estar en español.
- Métodos pequeños, una responsabilidad por clase.
- Toda lógica de score y reglas de modos debe tener pruebas unitarias.

## Git
- Rama principal: `main`. Una rama por fase o funcionalidad: `feature/<nombre>`.
- **Conventional Commits**: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`.
- Commits pequeños y enfocados; un cambio lógico por commit.
- Antes de cada commit: `dotnet build` y `dotnet test` deben pasar.
- Nunca commitear `.env`, claves ni CVs reales.

## Forma de trabajar
- Seguir `ROADMAP.md` fase por fase; no adelantarse a fases futuras sin preguntar.
- Antes de cambios grandes (estructura, dependencias nuevas), explicar el plan y esperar confirmación.
- Al terminar una fase, actualizar `ROADMAP.md` y el README.
