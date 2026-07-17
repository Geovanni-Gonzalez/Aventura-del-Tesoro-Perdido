# CV_EVIDENCE — Aventura-del-Tesoro-Perdido

Unique portfolio evidence: **logic programming (Prolog) + polyglot interop**. This is the 5th programming paradigm demonstrated across the portfolio.

## Resume bullets (pick & adapt)

- Designed a polyglot desktop game: game logic implemented declaratively in Prolog (knowledge base, rules, and state) exposed through an SWI-Prolog HTTP/JSON microservice, consumed by a C# WPF client via async HttpClient with DTO mapping.
- Structured the C# side as a three-assembly MVC solution (Model/Controller/View) with XAML UI, built via MSBuild in Windows CI.

## Skills matrix

| Skill | Evidence | Depth | Confidence |
|---|---|---|---|
| Logic programming (Prolog: facts, rules, state) | `PrologFiles/BaseDeConocimiento.pl`, `Reglas.pl`, `Estado.pl` | Basic-Medium | High |
| Service design in an unusual runtime (SWI-Prolog `thread_httpd` + JSON endpoints) | `ServidorProlog.pl` | Medium | High |
| C# async/await + HttpClient | `GameController.cs` (427 LOC) | Medium | High |
| WPF/XAML desktop UI | `Aventura.View/` | Basic-Medium | High |
| MVC via assembly separation | 3-project solution | Medium | High |
| Windows CI (nuget + MSBuild) | `ci.yml` | Basic-Medium | High |

## What this project proves

- First appearance of: **Prolog / declarative paradigm**, C#, WPF, cross-language HTTP interop.
- Interview talking point: "I've shipped code in 5 paradigms — imperative ASM, OO Java/C#, functional Haskell, event-driven TS, and logic Prolog" — this repo completes the claim.

## ATS keywords

Prolog, SWI-Prolog, logic programming, declarative programming, knowledge base, C#, .NET, WPF, XAML, async/await, HttpClient, REST, JSON, MVC, MSBuild, polyglot architecture, interoperability.
