---
title: Monitoreo y ejecución robótica industrial
brand: Thalos
subtitle: Plataforma de modelado, planificación y ejecución de sistemas robóticos
description: Plataforma de escritorio que modela, planifica y ejecuta programas robóticos, con un motor de dominio en Rust desacoplado de la interfaz y del hardware. El mismo programa corre en simulación o se dirige a hardware físico a través de adaptadores de comunicación.
summary: Ejecuciones robóticas comparables entre simulación y hardware.
status: ongoing
featured: true
order: 3
kind: own
role: Arquitectura y desarrollo del motor de dominio, el compilador de movimiento y la aplicación de escritorio.

problem: >
  No existía una plataforma ligera para modelar, planificar y ejecutar
  programas robóticos que evolucionara de simulación a hardware real sin
  reescribir el dominio en cada etapa.

challenge: >
  Diseñar una arquitectura donde la planificación y la ejecución estuvieran
  separadas del backend de hardware, de modo que un mismo programa pudiera
  ejecutarse en simulación o dirigirse a un controlador físico sin modificar
  el código de dominio. La restricción: cambiar de backend no debía implicar
  reescritura ni adaptadores espurios.

solution: >
  Thalos se organiza en dos capas: un engine puro en Rust —dominio,
  cinemática, planificación, lenguaje .thls, análisis y telemetría— y una
  aplicación de escritorio en Tauri + React que aporta el runtime, la
  persistencia y la comunicación con hardware.

decisions:
  - "Separación explícita entre planning y execution: el motion compiler genera trayectorias agnósticas del backend; el runtime decide cómo ejecutarlas"
  - "Engine como librería pura y autónoma: no conoce UI, persistencia, red ni hardware; la aplicación consume solo su API pública"
  - "Workspace multi-crate para aislar matemática, modelos, cinemática, planificación, lenguaje, análisis y telemetría"
  - "Tauri 2 + React 19 + Three.js para una aplicación de escritorio con visualización 3D"
  - "Adaptadores de transporte (serial, TCP, ESP32, MQTT) que traducen el hardware al contrato de dominio"
  - "DSL propio (.thls) con unidades, funciones y control de flujo para describir programas robóticos"

improvements:
  - label: "Backends"
    beforeLabel: "Contexto"
    before: "La ejecución debe evolucionar de simulación a hardware real"
    after: "Un runtime desacoplado cambia entre simulación y hardware sin reescribir el dominio"
  - label: "Planning / execution"
    beforeLabel: "Contexto"
    before: "Generar trayectorias y ejecutarlas son responsabilidades distintas"
    after: "Motion compiler independiente del runtime"
  - label: "Estructura"
    beforeLabel: "Contexto"
    before: "Matemática, visualización y orquestación no deben contaminarse"
    after: "Workspace multi-crate con responsabilidades aisladas por capa"

result: >
  Un mismo programa planifica una trayectoria y la ejecuta en simulación o la
  dirige a hardware físico sin cambios en el dominio. Thalos se utiliza además
  como instrumento experimental en una investigación en curso.

tech:
  - Rust
  - Tauri 2
  - React 19
  - Three.js
  - SQLite
  - ESP32
  - MQTT

areas:
  - robotics
  - simulation
  - backend

repo: "https://github.com/Void-CA/Thalos"
date: 2026-01-15
---

## Arquitectura

Thalos se organiza en dos capas con una frontera explícita:

- **Thalos Engine**: librería pura y autónoma. Contiene el dominio, la
  matemática y cinemática (FK/IK), los modelos canónicos, la planificación y
  el `ExecutionPlan`, el lenguaje `.thls` con su pipeline de compilación, la
  importación URDF, los servicios de análisis (workspace, manipulabilidad,
  singularidad), la telemetría y la construcción de escena. Su única frontera
  pública es `thalos-api`.
- **Thalos Industrial**: aplicación de escritorio. Aporta el runtime, la
  persistencia SQLite por feature, los adaptadores de transporte (serial, TCP,
  ESP32, MQTT), el host Tauri y la interfaz en React 19 + Three.js.

La regla estructural es que el engine **no conoce** Tauri, React, SQLite, red
ni hardware. La aplicación consume únicamente `thalos-api`, y el I/O concreto
vive en los adaptadores de transporte. Esa frontera es la que permite cambiar
de backend sin tocar el dominio.

## Decisión central: planning vs execution

La decisión arquitectónica más importante de Thalos es la separación entre la
generación de trayectorias y la materialización del movimiento. El motion
compiler produce trayectorias agnósticas del backend —secuencias de puntos en
el espacio, restricciones temporales, perfiles de velocidad—. El runtime las
recibe y decide cómo ejecutarlas según el backend disponible: simulación,
comunicación serial o TCP con un controlador, o un puente ESP32/MQTT.

Esta separación responde a una restricción concreta: las plataformas de
robótica suelen atar el dominio a un backend particular, lo que obliga a
reescribir cuando se cambia de etapa o de proveedor. Thalos trata esa decisión
como explícita y reversible desde el inicio.

## Programas, movimiento y evidencia

El lenguaje `.thls` permite describir programas con unidades, funciones,
control de flujo y acceso a canales. El pipeline —parse, compile, resolve, IR,
validation y lowering— produce un `ExecutionPlan` con instrucciones como
`MoveJ`, `MoveL` y `MoveC`, junto con perfiles temporales y validación de
límites articulares.

Sobre ese núcleo, la aplicación incorpora cinemática inversa con mínimos
cuadrados amortiguados y transpuesta del Jacobiano, importación de modelos
URDF, análisis de workspace y singularidad, y telemetría de ejecución. El
objetivo es que la observación de una ejecución —en simulación o en hardware—
sea comparable y verificable; el engine se valida además con pruebas
automatizadas y contra un controlador de referencia.

## Estado actual y dirección

Thalos se encuentra en desarrollo activo. El engine y el motion compiler están
operativos; la aplicación de escritorio permite modelar, planificar y
supervisar ejecuciones, y la integración física se apoya en adaptadores de
transporte para controladores y hardware embebido. La ejecución con el
manipulador de la estación piloto continúa en desarrollo, y el proyecto es la
base de una tesis en construcción sobre sistemas robóticos y supervisión.
