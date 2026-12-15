---
label: "IoT"
title: "Conectar dispositivos y sensores a tu operación"
need: "Conectar dispositivos y sensores"
description: "Conecto dispositivos, sensores y equipos a software para monitorear señales, automatizar respuestas y llevar los datos a tu operación."
icon: "cpu"
order: 5
image: "../../assets/servicios/iot.jpg"
imageAlt: "Dispositivo físico conectado a un sistema de monitoreo y control"
summary:
  problem: "Dispositivos y sensores que hoy no están conectados a nada."
  points:
    - "Señales leídas automáticamente"
    - "Estado de los dispositivos a la vista"
    - "Alertas ante desvíos"
  scope:
    - "Sensores"
    - "Dispositivos"
    - "Equipos"
    - "Conectividad"
    - "Alertas"
detail:
  problem: >
    Sensores, medidores y dispositivos generan información que hoy se lee, se
    anota o se controla de forma manual. Sin una conexión con el software, saber
    qué está pasando —y reaccionar a tiempo— depende de que alguien esté
    mirando.
  situations:
    - "Los datos de los dispositivos se leen o se anotan a mano."
    - "No hay una forma directa de ver el estado de un dispositivo o proceso en el momento."
    - "Detectar un desvío depende de que alguien lo note."
    - "La información de los dispositivos no llega a los sistemas de gestión."
  changes:
    - "Las señales de los dispositivos se leen automáticamente."
    - "El estado de los dispositivos y procesos se observa en un solo lugar."
    - "Un desvío genera una alerta en lugar de esperar a que alguien lo vea."
    - "Las lecturas quedan registradas para consultarlas después."
  applications:
    - title: "Monitoreo de sensores y dispositivos"
      description: "Lectura continua de sensores y medidores, con el estado visible en un tablero."
    - title: "Control de dispositivos"
      description: "Respuestas automáticas según reglas definidas por la operación."
    - title: "Alertas ante desvíos"
      description: "Avisos cuando una lectura sale del rango esperado."
    - title: "Historial de lecturas"
      description: "Registro de las señales en el tiempo, para análisis y trazabilidad."
  integrations:
    - "Sensores y dispositivos"
    - "Controladores y microcontroladores"
    - "Sistemas de gestión"
  build:
    - "Rust"
    - "Procesamiento en tiempo real"
    - "Adaptadores de transporte: serial, TCP, ESP32 y MQTT"
  fit:
    - "Los dispositivos o sensores son parte central de la operación."
    - "Necesitas ver lo que pasa sin estar presente."
    - "Un desvío tiene consecuencias si no se detecta."
    - "La información de los dispositivos tiene que llegar a la gestión."
---
