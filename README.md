# Aventura del Tesoro Perdido

> **Bloque Prolog del portafolio (1 de 2).** El otro mecanismo de integración — invocación de `swipl` por subproceso desde Java — está en [Sudoku-GUI-App](https://github.com/Geovanni-Gonzalez/Sudoku-GUI-App).

## Descripción
Juego de aventura de escritorio con **arquitectura políglota**: la lógica del juego vive en **Prolog** (base de conocimiento, reglas y estado declarativos) expuesta como **microservicio HTTP/JSON con SWI-Prolog** (`thread_httpd`), y la interfaz es **C# WPF** (solución MVC de 3 ensamblados) que consume el servidor vía `HttpClient` asíncrono.

```
WPF (Aventura.View) → GameController (async HttpClient, DTOs) → HTTP/JSON → SWI-Prolog (ServidorProlog.pl → Reglas.pl + BaseDeConocimiento.pl + Estado.pl)
```

## Objetivo
Practicar integración entre interfaz gráfica, lógica de dominio y reglas declarativas.

## Tecnologías utilizadas
- C#
- WPF
- Visual Studio/MSBuild
- Prolog
- MVC

## Funcionalidades principales
- Interfaz WPF
- Modelo de estado
- Controlador de acciones
- Archivos Prolog de reglas
- Recursos gráficos

## Mi rol
Desarrollé la estructura de capas, la interfaz principal y la conexión con reglas Prolog disponibles.

## Aprendizajes clave
- Capas desktop
- XAML y eventos
- Conocimiento con Prolog
- Coordinación MVC

## Instalación y ejecución
Compilar la solución C#:
```powershell
cd Aventura-del-Tesoro-Perdido/programa/src/AventuraDelTesoroPerdido
msbuild AventuraDelTesoroPerdido.sln
```
La aplicación espera un servidor Prolog HTTP en `http://localhost:5000`, configurado en `Aventura.View/App.config`. El servidor se encuentra en `Aventura.View/PrologFiles/ServidorProlog.pl`.

## Estructura del proyecto
- AventuraDelTesoroPerdido.sln: solución
- Aventura.View/: interfaz y assets
- Aventura.Model/: estado
- Aventura.Controlador/: controlador

## Capturas o demo
![Captura principal](screenshots/principalImage.png)

## Estado del proyecto
Proyecto académico funcional/experimental.

## Valor técnico demostrado
Demuestra integración multi-paradigma y desarrollo desktop en .NET.

## Mejoras futuras
- Documentar instalación de SWI-Prolog y arranque del servidor en puerto 5000
- Agregar pruebas de reglas
- Separar dependencias generadas

## Autor
Geovanni González  
Estudiante de Ingeniería en Computación  
GitHub: [Geovanni-Gonzalez](https://github.com/Geovanni-Gonzalez)












![CI](https://github.com/Geovanni-Gonzalez/Aventura-del-Tesoro-Perdido/actions/workflows/ci.yml/badge.svg)
