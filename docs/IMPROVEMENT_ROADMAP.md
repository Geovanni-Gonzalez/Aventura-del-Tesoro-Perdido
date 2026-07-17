# IMPROVEMENT_ROADMAP — Aventura-del-Tesoro-Perdido

Backlog priorizado. Impacto/Esfuerzo: Alto/Medio/Bajo.

## Quick Wins

| # | Mejora | Impacto | Esfuerzo | Prioridad |
|---|---|---|---|---|
| 1 | Reescribir la sección de descripción del README para destacar la arquitectura Prolog-HTTP + C# async (hoy dice "archivos Prolog" y esconde el activo principal) | Alto | Bajo | P0 |
| 2 | Commitear el untracking de `test_output.txt` y `test_server.ps1` (aplicado); mover `test_server.ps1` a `scripts/` si es útil | Medio | Bajo | P0 |
| 3 | Borrar localmente las carpetas `.vs/` en los 3 niveles (no trackeadas, solo ruido de disco) | Bajo | Bajo | P2 |
| 4 | GitHub Topics: `csharp`, `wpf`, `prolog`, `swi-prolog`, `logic-programming`, `polyglot` + descripción | Medio | Bajo | P1 |
| 5 | Diagrama simple de la arquitectura (WPF → HTTP/JSON → SWI-Prolog) en el README | Medio | Bajo | P1 |

## Mejoras técnicas

| # | Mejora | Impacto | Esfuerzo | Prioridad |
|---|---|---|---|---|
| 6 | Tests plunit para las reglas Prolog (`Reglas.pl`) — el framework viene con SWI | Medio | Medio | P2 |
| 7 | Tests del `GameController` con `HttpMessageHandler` mockeado | Medio | Medio | P2 |
| 8 | Script de arranque unificado (levanta servidor Prolog y luego la app) documentado en README | Medio | Bajo | P1 |

## Mejoras arquitectónicas

Ninguna prioritaria: la arquitectura políglota ES el valor del repo; consolidar su presentación antes que cambiarla.

## Mejoras de GitHub

Ya presentes: CI Windows (nuget+MSBuild), LICENSE, enunciado en docs. Faltan: Topics (item 4), README que venda la arquitectura (item 1), badge CI en README.
