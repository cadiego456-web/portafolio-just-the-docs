---
layout: default
title: MAQUINA CNC
nav_order: 3
---

# MAQUINA CNC

## Descripción

Este proyecto documenta una máquina CNC de escritorio construida con perfiles de aluminio y piezas impresas en 3D. El movimiento se transmite mediante bandas de 6 mm y motores a pasos NEMA 17. Arduino, una placa shield y sus drivers controlan los motores para desplazar los ejes y ejecutar trayectorias de corte o marcado.

La base de MDF funciona como superficie de trabajo. Los ángulos unen y refuerzan la estructura. El diseño modular facilita el montaje y el ajuste de los componentes.

## Materiales y función

| Material o componente | Función en la máquina |
| --- | --- |
| Motores a pasos NEMA 17 | Producen el movimiento controlado de los ejes. |
| Arduino | Ejecuta el programa de control y coordina las señales de movimiento. |
| Placa shield | Conecta el Arduino con los drivers y organiza las conexiones de los ejes. |
| Drivers para motores | Regulan la corriente y convierten las señales de control en pasos para cada motor. |
| Perfil de aluminio | Forma el bastidor y las guías estructurales de la máquina. |
| Ángulos | Unen perfiles y aportan soporte a las esquinas y ensambles. |
| Piezas impresas en 3D | Sirven como soportes, uniones y adaptadores para el montaje. |
| Banda de 6 mm | Transmite el movimiento del motor hacia los ejes móviles. |
| MDF | Se utiliza como base o mesa de trabajo. |

## Cómo trabaja

1. Arduino ejecuta las instrucciones de movimiento.
2. La placa shield distribuye las señales hacia los drivers.
3. Los drivers accionan los motores NEMA 17 en pasos controlados.
4. Las bandas transmiten el giro de los motores a los ejes.
5. El bastidor mantiene alineados los componentes y el MDF sostiene el material de trabajo.

La precisión final depende del ajuste mecánico, la tensión de las bandas, la configuración de los drivers y los parámetros del programa de control.

## Video del proyecto

El siguiente video muestra el prototipo y su montaje:

<video controls preload="metadata" style="width: 100%; max-width: 900px;">
  <source src="{{ site.baseurl }}/assets/maquina-cnc.mp4" type="video/mp4">
  Tu navegador no puede reproducir este video. <a href="{{ site.baseurl }}/assets/maquina-cnc.mp4">Descargar el video</a>.
</video>

## Registro fotográfico

El material compartido para este apartado es el video anterior. Se pueden añadir fotografías independientes del armado, el cableado y las pruebas para documentar cada etapa con más detalle.
