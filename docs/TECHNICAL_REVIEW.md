# TECHNICAL_REVIEW — Aventura-del-Tesoro-Perdido

Fecha de revisión: 2026-07-16
Método: análisis estático, enunciado (`docs/Proyecto Programado 3 -Aventura Lógica.md`), CI y git. Sin ejecución (requiere SWI-Prolog + WPF/Windows); CI compila la solución con MSBuild en Windows.

## 1. Comprensión del proyecto

Juego de aventura de escritorio con arquitectura **políglota**: la lógica del juego vive en **Prolog** (base de conocimiento + reglas + estado) servida por un **servidor HTTP SWI-Prolog** (`thread_httpd` + JSON), y la interfaz es **C# WPF** en 3 ensamblados (Model/Controlador/View) que consume el servidor vía `HttpClient` asíncrono. Es el único proyecto del portafolio con **programación lógica/declarativa** — quinto paradigma demostrado.

## 2. Arquitectura

| Componente | Evidencia |
|---|---|
| Servidor HTTP en Prolog con endpoints JSON (`/estado`, `/reiniciar`, `/donde_estoy`, acciones) | `Aventura.View/PrologFiles/ServidorProlog.pl` (http_dispatch, http_json) |
| Base de conocimiento y reglas declarativas separadas del estado mutable | `BaseDeConocimiento.pl`, `Reglas.pl`, `Estado.pl` |
| Cliente C# async con `HttpClient` reutilizable y DTOs | `Aventura.Controlador/GameController.cs` (427 LOC), `DTOs.cs` |
| MVC por ensamblado: `Aventura.Model` / `Aventura.Controlador` / `Aventura.View` (WPF/XAML) | Solución de 3 proyectos |
| CI Windows: nuget restore + MSBuild Release | `.github/workflows/ci.yml` |

## 3. Cumplimiento del enunciado

Enunciado ("Aventura Lógica") exige juego de aventura con motor de conocimiento en Prolog. ✅ estático: la lógica reside íntegramente en los `.pl` y el C# solo orquesta/presenta — la separación que el curso evalúa. Flujo interactivo no verificado por ejecución.

## 4. Debilidades y riesgos

| Hallazgo | Severidad | Nota |
|---|---|---|
| Carpetas `.vs/` con bases sqlite e índices de Copilot **en disco** en 3 niveles (no trackeadas, pero ~decenas de MB de ruido local) | Baja | Borrarlas localmente; ya están ignoradas |
| ~~`test_output.txt` y `test_server.ps1` trackeados en raíz~~ | — | Corregido: untrackeados; si `test_server.ps1` es útil, moverlo a `scripts/` |
| `PrologFiles/` duplicado en `bin/Debug/` (copia de build) | Baja | Verificar que `bin/` esté ignorado |
| Sin tests automatizados (el servidor Prolog es testeable con plunit; el controller con mocks de HttpClient) | Media | |
| README no menciona el servidor HTTP Prolog — el rasgo más distintivo | Media | Corregir (quick win) |

## 5. Evaluación profesional

- Nivel demostrado: **Mid en integración de sistemas**. Levantar un microservicio HTTP en Prolog y consumirlo async desde WPF es diseño de interop real, no un ejercicio de plantilla.
- Rol en el portafolio: la pieza de **programación lógica + interoperabilidad políglota** — única en su categoría.

## 6. Recomendaciones

Ver `IMPROVEMENT_ROADMAP.md`. P0: vender la arquitectura Prolog-HTTP en el README.
