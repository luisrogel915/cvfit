# ADR 0001 — Stack y cálculo del score

**Fecha:** 2026-12-10
**Estado:** Aceptada

## Contexto
Se necesita una app web de portafolio que adapte CVs a plazas y calcule un porcentaje de compatibilidad.

## Decisiones
1. **Blazor + ASP.NET Core + PostgreSQL (Supabase).** Refuerza C#/.NET, enfoque principal de las plazas objetivo, y reutiliza experiencia previa con Blazor y Supabase.
2. **Score determinístico en código, IA solo para extraer y redactar.** Un puntaje generado libremente por un modelo no es reproducible ni explicable; con pesos en código se puede probar y justificar.
3. **Entrada de plaza por texto primero, enlace después.** Muchos portales bloquean el scraping; pegar texto siempre debe funcionar.

## Consecuencias
- El motor de score vive en `CVFit.Core` y es altamente testeable.
- Añadir plataformas nuevas implica añadir una estrategia, no reescribir el flujo.
