---
title: Analítica de notas y asistencia académica
brand: PNA
subtitle: De las planillas institucionales a la analítica por grupo, evaluación y estudiante
description: Aplicación de escritorio que importa las planillas de notas y asistencia que los docentes ya usan y las convierte en analítica por grupo, evaluación y estudiante, con biblioteca local y reportes, sin cambiar el flujo institucional.
summary: Planillas de notas y asistencia convertidas en analítica, sin cambiar el flujo.
status: finished
featured: true
order: 2
kind: client
clientNote: sector educación
role: Diseño y desarrollo completo — dominio, aplicación de escritorio, persistencia local y analítica.

problem: >
  Las notas y asistencias se registran en planillas de formato fijo, poco
  legibles: leerlas exige interpretar filas y columnas a mano, y seguir el avance
  de cada estudiante o el derecho a examen insume tiempo.

challenge: >
  Aprovechar los datos sin cambiar el flujo de trabajo de la institución. La
  restricción: la planilla institucional no se podía reemplazar ni reformar la
  cultura organizacional de la institución. El sistema tenía que aceptar el
  formato existente tal como llega, conservar los datos en la máquina del
  docente y aun así entregar análisis que antes no existían.

solution: >
  PNA es una aplicación de escritorio construida con Tauri 2, Rust y React que
  importa archivos de notas y asistencia (.xls / .xlsx), los organiza en una
  biblioteca local y genera analítica por grupo, evaluación y estudiante. La
  persistencia es SQLite local, con historial de importaciones, reportes PDF/CSV
  y respaldo consistente, sin necesidad de un backend.

decisions:
  - "Aceptar el formato institucional como entrada en lugar de imponer uno nuevo: menos fricción y adopción real"
  - "Aplicación de escritorio con Tauri 2: motor de dominio y persistencia en Rust, interfaz en React y TypeScript"
  - "Base SQLite local en la máquina del docente, sin backend ni dependencia de conexión, con respaldo consistente"
  - "Biblioteca local de clases con historial de importaciones y detección de versiones por SHA-256 y contenido"
  - "Reimportación idempotente: una versión nueva reemplaza los hechos del parcial y los archivos idénticos se omiten"
  - "Dos parciales con estado automático, nota final calculada y contraste con la nota final oficial cuando existe"
  - "Tres niveles de lectura (grupo, evaluación, estudiante) en lugar de un tablero genérico único"
  - "Proyección del curso y esfuerzo requerido, separados del rendimiento del parcial y del derecho a examen"
  - "Asistencias de solo lectura por sesiones, con seguimiento del mínimo del 80% por parcial"
  - "Reportes PDF y CSV por clase, parcial, evaluación y estudiante"

improvements:
  - label: "Análisis"
    before: "Leer filas y columnas a mano"
    after: "Por grupo, evaluación y estudiante"
  - label: "Seguimiento"
    before: "Detección tardía de dificultades"
    after: "Proyección y esfuerzo requerido por estudiante"
  - label: "Importación"
    beforeLabel: "Contexto"
    before: "Los archivos cambian y se reimportan durante el período"
    after: "Detección de versiones y reimportación idempotente"
  - label: "Asistencia"
    beforeLabel: "Contexto"
    before: "El derecho a examen se controla por separado"
    after: "Sesiones importadas y seguimiento del 80% por parcial"
  - label: "Adopción"
    beforeLabel: "Contexto"
    before: "La institución no podía cambiar su forma de registrar"
    after: "Se usa la planilla institucional tal como llega"

result: >
  Los docentes pasan de leer una planilla a trabajar con información accionable
  por grupo, evaluación y estudiante, con asistencias integradas y reportes
  exportables, sin cambiar su forma de registrar. Los datos y el historial de
  cada clase quedan en la computadora del docente.

tech:
  - Tauri 2
  - Rust
  - React
  - TypeScript
  - SQLite
  - MagicORM

image: ../../assets/pna/pna-estudiantes.png
imageAlt: Estudiantes de Programación I en PNA con nota, rendimiento, ranking y asistencia

images:
  - key: starting-data
    src: ../../assets/pna/pna-starting-data.png
    alt: Planilla institucional de notas en formato de hoja de cálculo
    caption: >
      Punto de partida: la planilla institucional que los docentes ya usan.
      Poco legible por sí misma y difícil de analizar sin procesarla.
  - key: estudiantes
    src: ../../assets/pna/pna-estudiantes.png
    alt: Listado de estudiantes en PNA con nota, puntos perdidos, rendimiento, ranking y asistencia
    caption: >
      Estudiantes: nota del parcial, puntos perdidos, rendimiento, posición en
      el grupo y asistencia, con búsqueda y filtros por carrera.
  - key: resumen
    src: ../../assets/pna/pna-resumen.png
    alt: Resumen del parcial en PNA con distribución de notas, proyección y dispersión por evaluación
    caption: >
      Resumen del parcial: distribución de notas, proyección para aprobar por
      estudiante y promedio con dispersión de cada evaluación.
  - key: evaluaciones
    src: ../../assets/pna/pna-evaluaciones.png
    alt: Listado de evaluaciones de Programación I con promedio, desviación, entregas y estado
    caption: >
      Evaluaciones: promedio, desviación, entregas y estado por evaluación, con
      acceso al detalle y a la distribución de cada instrumento.
  - key: detalle-evaluacion
    src: ../../assets/pna/pna-detalle-evaluacion.png
    alt: Detalle del examen en PNA con distribución de notas, lectura rápida y ranking de estudiantes
    caption: >
      Detalle por evaluación: indicadores, distribución de notas, lectura rápida
      y ranking de estudiantes para identificar casos individuales.
  - key: detalle-estudiante
    src: ../../assets/pna/pna-detalle-estudiante.png
    alt: Detalle de una estudiante en PNA con proyección, evolución por evaluación y asistencia
    caption: >
      Seguimiento por estudiante: proyección del curso, evolución de sus notas
      frente al promedio del grupo, entregas y asistencia del parcial.
  - key: asistencia
    src: ../../assets/pna/pna-asistencia.png
    alt: Asistencia en PNA con calendario de sesiones, ausentes y derecho a examen
    caption: >
      Asistencia: calendario de sesiones, ausentes por fecha y seguimiento del
      mínimo del 80% por parcial, con el cálculo del derecho a examen.

date: 2025-04-15
---

## La idea

La restricción institucional no era un obstáculo, era el punto de partida. PNA
parte de una idea simple: **no hace falta reformar toda la cultura organizacional
de una empresa para demostrar que sus datos tienen valor**. Si el formato
institucional ya existe y funciona, el software debería adaptarse a él, no al
revés.

## De la planilla a la biblioteca local

PNA importa las planillas de notas y asistencia tal como llegan del sistema
académico, detecta el período, la asignatura, el grupo y los estudiantes, y las
guarda en una biblioteca local. Cada clase conserva su historial de
importaciones: si un archivo se actualiza, la versión nueva reemplaza los datos
del parcial correspondiente y los archivos idénticos se omiten.

Todo vive en SQLite dentro de la computadora del docente, con respaldo
consistente desde la propia aplicación. No hay backend ni cuentas en la nube:
los datos no salen de la máquina.

## Tres niveles de lectura

PNA organiza la información según la decisión que habilita:

- **Grupo**: estado general, distribución de notas, proyección del curso y
  cuántos estudiantes requieren atención.
- **Evaluación**: participación, dificultad, pérdida de puntos y rendimiento por
  actividad, para encontrar dónde se está trabando el grupo.
- **Estudiante**: puntaje, percentil, esfuerzo requerido —qué porcentaje de los
  puntos restantes necesita— y su historial frente al promedio del grupo.

Ese último indicador es el que convierte los datos en acción: permite apoyar a
tiempo, con evidencia, antes de que el resultado sea irreversible.

## Seguimiento, asistencia y reportes

El sistema separa el rendimiento del parcial, la proyección del curso y el
derecho a examen. Las asistencias se importan por sesiones y se contrastan con
el mínimo del 80% por parcial; las evaluaciones posiblemente no realizadas se
marcan para no mezclarlas con el rendimiento. Desde la misma aplicación se
exportan reportes PDF y CSV por clase, parcial, evaluación o estudiante.
