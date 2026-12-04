---
layout: default
title: MAQUINA CNC
parent: Proyectos
nav_order: 4
---

<style>
.cnc-hero{position:relative;overflow:hidden;padding:2.4rem;border:1px solid #284b60;border-radius:18px;background:radial-gradient(ellipse at 88% 15%,rgba(0,214,201,.18),transparent 38%),linear-gradient(135deg,#101b2b 0%,#132c3a 58%,#103638 100%);box-shadow:0 18px 48px rgba(0,0,0,.25)}
.cnc-kicker{margin:0 0 .8rem;color:#57e1d1;font-size:.8rem;font-weight:800;letter-spacing:.16em;text-transform:uppercase}
.cnc-hero h2{margin:0 0 .8rem;font-size:clamp(2rem,5vw,3.25rem);line-height:1.04;letter-spacing:-.035em;color:#f3f8fb}
.cnc-hero p{max-width:700px;color:#d2e1e8;font-size:1.05rem;line-height:1.75}
.cnc-tags{display:flex;flex-wrap:wrap;gap:.55rem;margin-top:1.2rem}
.cnc-tag{padding:.38rem .68rem;border:1px solid #396779;border-radius:99px;background:rgba(10,26,39,.58);color:#c7f7ef;font-size:.78rem;font-weight:700}
.cnc-stat-grid,.cnc-material-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:1rem;margin:1.2rem 0 1.8rem}
.cnc-stat,.cnc-material{padding:1.2rem;border:1px solid #294252;border-radius:14px;background:linear-gradient(145deg,#142433,#101c28)}
.cnc-stat span,.cnc-material span{display:block;margin-bottom:.45rem;color:#55dccc;font-size:.72rem;font-weight:800;letter-spacing:.11em;text-transform:uppercase}
.cnc-stat strong{display:block;color:#f0f7fa;font-size:1.06rem}
.cnc-stat p,.cnc-material p{margin:.45rem 0 0;color:#c4d3dc;line-height:1.6}
.cnc-material h3{margin:.2rem 0;color:#eff7fa;font-size:1.02rem}
.cnc-video{overflow:hidden;margin:1rem 0 1.8rem;border:1px solid #2d5363;border-radius:16px;background:#08121a;box-shadow:0 14px 34px rgba(0,0,0,.2)}
.cnc-video video{display:block;width:100%;max-height:620px;background:#05090d}
.cnc-video-caption{padding:.85rem 1rem;color:#c4d3dc;font-size:.9rem}\n.cnc-gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1rem;margin:1.2rem 0 1.8rem}\n.cnc-gallery figure{overflow:hidden;margin:0;border:1px solid #294252;border-radius:14px;background:#101c28;box-shadow:0 10px 26px rgba(0,0,0,.16)}\n.cnc-gallery img{display:block;width:100%;height:300px;object-fit:contain;background:#080e14}\n.cnc-gallery figcaption{padding:.9rem 1rem;color:#c4d3dc;line-height:1.55}\n.cnc-gallery figcaption strong{display:block;margin-bottom:.25rem;color:#f0f7fa}
.cnc-flow{overflow-x:auto;margin:1.2rem 0 1.8rem;padding:1.2rem;border:1px solid #294252;border-radius:14px;background:#101c28}
.cnc-flow svg{display:block;min-width:680px;width:100%;height:auto}
.cnc-note{padding:1rem 1.2rem;border-left:4px solid #52d6c4;border-radius:0 10px 10px 0;background:#132630;color:#d6e7eb}
@media(max-width:600px){.cnc-hero{padding:1.5rem}.cnc-hero p{font-size:.98rem}}
</style>

<div class="cnc-hero">
  <p class="cnc-kicker">Proyecto de mecatrónica · Diseño y movimiento</p>
  <h2>MAQUINA CNC</h2>
  <p>Prototipo de control numérico construido con estructura de aluminio, transmisión por banda y motores a pasos. El sistema combina diseño mecánico, electrónica y programación para mover una herramienta sobre una superficie de trabajo.</p>
  <div class="cnc-tags">
    <span class="cnc-tag">Arduino</span>
    <span class="cnc-tag">NEMA 17</span>
    <span class="cnc-tag">Bandas de 6 mm</span>
    <span class="cnc-tag">Piezas impresas en 3D</span>
  </div>
</div>

## El proyecto en breve

<div class="cnc-stat-grid">
  <div class="cnc-stat"><span>Estructura</span><strong>Perfil de aluminio</strong><p>Da soporte al conjunto y mantiene los elementos alineados.</p></div>
  <div class="cnc-stat"><span>Movimiento</span><strong>Motores a pasos NEMA 17</strong><p>Permiten controlar el desplazamiento de los ejes mediante pasos.</p></div>
  <div class="cnc-stat"><span>Transmisión</span><strong>Banda de 6 mm</strong><p>Transfiere el giro de los motores a los elementos móviles.</p></div>
  <div class="cnc-stat"><span>Control</span><strong>Arduino + shield + drivers</strong><p>Generan y acondicionan las señales que accionan los motores.</p></div>
</div>

## Materiales y función

<div class="cnc-material-grid">
  <div class="cnc-material"><span>01 · Control</span><h3>Arduino</h3><p>Ejecuta las instrucciones de movimiento y coordina las señales de control.</p></div>
  <div class="cnc-material"><span>02 · Conexión</span><h3>Placa shield</h3><p>Organiza la conexión entre Arduino, drivers y motores.</p></div>
  <div class="cnc-material"><span>03 · Potencia</span><h3>Drivers para motores</h3><p>Controlan la corriente de los motores y convierten las señales en movimiento por pasos.</p></div>
  <div class="cnc-material"><span>04 · Actuación</span><h3>Motores NEMA 17</h3><p>Producen el giro controlado que impulsa los ejes de la máquina.</p></div>
  <div class="cnc-material"><span>05 · Bastidor</span><h3>Perfil de aluminio y ángulos</h3><p>Forman el soporte estructural; los ángulos unen y refuerzan las piezas.</p></div>
  <div class="cnc-material"><span>06 · Transmisión</span><h3>Banda de 6 mm</h3><p>Lleva el movimiento desde los motores hasta los ejes móviles.</p></div>
  <div class="cnc-material"><span>07 · Ensamble</span><h3>Piezas impresas en 3D</h3><p>Funcionan como soportes, uniones y adaptadores del prototipo.</p></div>
  <div class="cnc-material"><span>08 · Superficie</span><h3>MDF</h3><p>Sirve como base o mesa donde se coloca el material de trabajo.</p></div>
</div>

## ¿Cómo funciona?

<div class="cnc-flow">
<svg viewBox="0 0 900 180" role="img" aria-label="Flujo de control: Arduino, shield, drivers, motores, bandas y movimiento de los ejes">
  <defs><marker id="cnc-arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#54ddcc"/></marker></defs>
  <g fill="#142b39" stroke="#347084" stroke-width="2">
    <rect x="12" y="48" width="120" height="76" rx="13"/><rect x="166" y="48" width="120" height="76" rx="13"/>
    <rect x="320" y="48" width="120" height="76" rx="13"/><rect x="474" y="48" width="120" height="76" rx="13"/>
    <rect x="628" y="48" width="120" height="76" rx="13"/><rect x="782" y="48" width="106" height="76" rx="13"/>
  </g>
  <g stroke="#54ddcc" stroke-width="3" marker-end="url(#cnc-arrow)">
    <path d="M136 86h22"/><path d="M290 86h22"/><path d="M444 86h22"/><path d="M598 86h22"/><path d="M752 86h22"/>
  </g>
  <g fill="#effafa" font-family="system-ui,sans-serif" font-size="16" font-weight="700" text-anchor="middle">
    <text x="72" y="91">Arduino</text><text x="226" y="82">Placa</text><text x="226" y="104">shield</text>
    <text x="380" y="91">Drivers</text><text x="534" y="82">Motores</text><text x="534" y="104">NEMA 17</text>
    <text x="688" y="82">Bandas</text><text x="688" y="104">6 mm</text><text x="835" y="82">Ejes en</text><text x="835" y="104">movimiento</text>
  </g>
  <text x="450" y="160" fill="#9bbac5" font-family="system-ui,sans-serif" font-size="13" text-anchor="middle">Las instrucciones de control se convierten en desplazamiento mecánico</text>
</svg>
</div>

1. **Arduino** envía las señales de movimiento.
2. La **shield** organiza las conexiones con los drivers.
3. Los **drivers** accionan los motores NEMA 17.
4. Las **bandas** transmiten el giro para desplazar los ejes.

## Galería del proyecto

Las fotografías muestran el prototipo desde distintos ángulos, el sistema de control y una prueba de trazado.

<div class="cnc-gallery">
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-control.jpg" alt="Placa shield CNC con drivers conectados y cableado de control" loading="lazy">
    <figcaption><strong>Electrónica de control</strong>Shield CNC con drivers para motores y conexiones de cableado.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-frontal.jpg" alt="Vista frontal de la máquina CNC con estructura de aluminio, eje vertical y cama MDF" loading="lazy">
    <figcaption><strong>Estructura y ejes</strong>Vista frontal del bastidor de aluminio, el soporte del eje vertical y la superficie de MDF.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-armado.jpg" alt="Montaje del prototipo CNC y conexiones durante el armado en el taller" loading="lazy">
    <figcaption><strong>Armado del prototipo</strong>Montaje y revisión de las conexiones durante el trabajo en el taller.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-vista-general.jpg" alt="Vista general de la máquina CNC en el espacio de trabajo junto a su modelo CAD" loading="lazy">
    <figcaption><strong>Vista general</strong>Prototipo en el espacio de trabajo; en la laptop se observa el modelo CAD.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-prueba.jpg" alt="Prueba de trazado con lápiz sobre la mesa de trabajo de la máquina CNC" loading="lazy">
    <figcaption><strong>Prueba de trazado</strong>Un lápiz sujeto al eje permite observar el desplazamiento y trazar figuras sobre la mesa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/maquina-cnc-componentes.jpg" alt="Componentes mecánicos y perfiles de aluminio preparados para el ensamble CNC" loading="lazy">
    <figcaption><strong>Componentes mecánicos</strong>Perfiles y piezas del mecanismo durante la etapa de ensamble.</figcaption>
  </figure>
</div>

## Video del prototipo

<div class="cnc-video">
  <video controls playsinline preload="metadata" aria-label="Video del prototipo de máquina CNC">
    <source src="{{ site.baseurl }}/assets/maquina-cnc.mp4" type="video/mp4">
    Tu navegador no puede reproducir este video.
    <a href="{{ site.baseurl }}/assets/maquina-cnc.mp4">Descargar el video del proyecto</a>.
  </video>
  <div class="cnc-video-caption">Registro en video del prototipo compartido para documentar el proyecto.</div>
</div>

> **Nota de alcance:** las dimensiones, el área útil, la herramienta instalada y la configuración del firmware no se especificaron en el material disponible. Se pueden añadir cuando se confirmen esos datos.
