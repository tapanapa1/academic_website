---
layout: page
title: Juego de memoria en FPGA
description: ""
permalink: /projects/fpga-concentrese/
nav: false
importance: 2
category: ingenieria
img: assets/img/fpga_memorizacion.jpg
---

<style>

.post-header {
  display: none !important;
}

:root {
  --global-theme-color: #2563eb;
  --global-hover-color: #17365d;
}

.fpga-page {
  --fp-title: #17365d;
  --fp-text: #334155;
  --fp-card: #ffffff;
  --fp-border: #dbe3ed;
  --fp-soft: #f1f5f9;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
  color: var(--fp-text);
}

html[data-theme="dark"] .fpga-page {
  --fp-title: #bfdbfe;
  --fp-text: #cbd5e1;
  --fp-card: #1e293b;
  --fp-border: #334155;
  --fp-soft: #0f172a;
}

.fp-back {
  display: inline-block;
  margin-bottom: 22px;
  color: #2563eb;
  font-weight: 600;
  text-decoration: none;
}

.fp-hero {
  background: linear-gradient(135deg, #10243e, #17365d);
  padding: 30px;
  border-radius: 16px;
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  align-items: center;
  gap: 24px;
  margin-bottom: 24px;
}

.fp-hero h1 {
  color: #ffffff !important;
  font-size: 30px;
  font-weight: 700;
  line-height: 1.25;
  margin-bottom: 16px;
}

.fp-hero p {
  color: #dbeafe;
  font-size: 14px;
}

.fp-hero img {
  width: 100%;
  max-height: 320px;
  object-fit: contain;
  border-radius: 12px;
  background: #10243e;
}

.fp-label {
  font-size: 11px;
  font-weight: 700;
  color: #93c5fd;
  letter-spacing: 2px;
  margin-bottom: 14px;
}

.fp-metrics {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-bottom: 32px;
}

.fp-metric {
  background: var(--fp-soft);
  border: 1px solid var(--fp-border);
  border-radius: 10px;
  padding: 18px 8px;
  text-align: center;
  font-size: 12px;
}

.fp-metric strong {
  display: block;
  color: var(--fp-title);
  font-size: 25px;
  margin-bottom: 6px;
}

.fp-section {
  margin: 34px 0;
}

.fp-section h2 {
  color: var(--fp-title);
  font-size: 25px;
  font-weight: 700;
  border-bottom: 2px solid #2563eb;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.fp-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.fp-card {
  background: var(--fp-card);
  border: 1px solid var(--fp-border);
  border-radius: 12px;
  padding: 20px;
}

.fp-card h3 {
  color: var(--fp-title);
  font-size: 18px;
  font-weight: 700;
  margin-top: 0;
}

.fp-card p,
.fp-card li {
  color: var(--fp-text);
  font-size: 14px;
}

.fp-gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.fp-gallery figure {
  margin: 0;
  border: 1px solid var(--fp-border);
  border-radius: 12px;
  overflow: hidden;
  background: var(--fp-card);
}

.fp-gallery img {
  width: 100%;
  height: 280px;
  object-fit: contain;
  background: #0f172a;
  display: block;
  transition: opacity 0.2s;
}

.fp-gallery img:hover {
  opacity: 0.85;
}

.fp-gallery figcaption {
  padding: 12px;
  font-size: 13px;
  text-align: center;
}

.fp-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.fp-table th {
  background: #17365d;
  color: #ffffff;
  padding: 12px;
  text-align: left;
}

.fp-table td {
  padding: 12px;
  border-bottom: 1px solid var(--fp-border);
}

.fp-table tr:nth-child(even) {
  background: var(--fp-soft);
}

.fp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.fp-tags span {
  background: var(--fp-soft);
  border: 1px solid var(--fp-border);
  color: var(--fp-text);
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 12px;
}

.fp-note {
  background: var(--fp-soft);
  border-left: 4px solid #2563eb;
  padding: 20px;
  border-radius: 8px;
}

.fp-button {
  display: inline-block;
  padding: 12px 20px;
  background: #2563eb;
  color: #ffffff !important;
  border-radius: 8px;
  font-weight: 600;
  text-decoration: none !important;
}

.fp-button:hover {
  background: #1d4ed8;
}

.fp-flow {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin: 25px 0;
}

.fp-flow-box {
  background: #17365d;
  color: #ffffff;
  padding: 14px;
  border-radius: 8px;
  text-align: center;
  font-size: 13px;
  min-width: 110px;
}

.fp-arrow {
  color: #2563eb;
  font-size: 22px;
  font-weight: 700;
}

@media (max-width: 750px) {

  .fp-hero,
  .fp-grid {
    grid-template-columns: 1fr;
  }

  .fp-gallery,
  .fp-metrics {
    grid-template-columns: repeat(2, 1fr);
  }

  .fp-hero {
    padding: 22px;
  }

  .fp-gallery img {
    height: 220px;
  }

}

@media (max-width: 450px) {

  .fp-gallery {
    grid-template-columns: 1fr;
  }

}

</style>

<div class="fpga-page" markdown="0">

  <a class="fp-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver a proyectos
  </a>

  <!-- ENCABEZADO PRINCIPAL -->

  <section class="fp-hero">

    <div>

      <div class="fp-label">
        PROYECTO 02 · DISEÑO DIGITAL
      </div>

      <h1>
        Juego de memoria Concéntrese en FPGA
      </h1>

      <p>
        Diseño e implementación de un sistema digital
        interactivo mediante VHDL, máquinas de estados,
        generación pseudoaleatoria de parejas e
        interfaz gráfica VGA.
      </p>

      <p>
        Instituto Tecnológico Metropolitano — ITM
        <br>
        Ingeniería Electrónica · Diseño Digital · 2026
      </p>

    </div>

    <img
      src="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
      alt="Juego de memoria FPGA funcionando en un monitor">

  </section>

  <!-- INDICADORES -->

  <div class="fp-metrics">

    <div class="fp-metric">
      <strong>8</strong>
      Parejas
    </div>

    <div class="fp-metric">
      <strong>16</strong>
      Posiciones
    </div>

    <div class="fp-metric">
      <strong>3</strong>
      Vidas
    </div>

    <div class="fp-metric">
      <strong>VGA</strong>
      Interfaz gráfica
    </div>

  </div>

  <!-- DESCRIPCION -->

  <section class="fp-section">

    <h2>Descripción del proyecto</h2>

    <p>
      El proyecto consiste en el diseño e implementación
      de un juego de memoria tipo Concéntrese,
      desarrollado en lenguaje VHDL para una
      plataforma FPGA Nexys A7.
    </p>

    <p>
      El sistema presenta un tablero de 16 posiciones
      que contiene ocho parejas de colores. El usuario
      debe memorizar su distribución y seleccionar
      las posiciones correspondientes mediante
      los interruptores de la tarjeta.
    </p>

    <p>
      La lógica digital administra la generación
      pseudoaleatoria de parejas, la captura de las
      selecciones, la comparación, los temporizadores,
      las vidas y la visualización mediante VGA.
    </p>

  </section>

  <!-- EQUIPO -->

  <section class="fp-section">

    <h2>Equipo de trabajo</h2>

    <div class="fp-grid">

      <div class="fp-card">
        <h3>Jhonnathan Franco Martínez</h3>
        <p>Integrante del proyecto de diseño digital.</p>
      </div>

      <div class="fp-card">
        <h3>Cristian Jair Lopera Taborda</h3>
        <p>Integrante del proyecto de diseño digital.</p>
      </div>

    </div>

  </section>

  <!-- FUNCIONAMIENTO -->

  <section class="fp-section">

    <h2>Funcionamiento del juego</h2>

    <div class="fp-flow">

      <div class="fp-flow-box">Bienvenida</div>

      <span class="fp-arrow">→</span>

      <div class="fp-flow-box">Memorización</div>

      <span class="fp-arrow">→</span>

      <div class="fp-flow-box">Selección</div>

      <span class="fp-arrow">→</span>

      <div class="fp-flow-box">Validación</div>

    </div>

    <div class="fp-grid">

      <div class="fp-card">

        <h3>Memorización</h3>

        <p>
          El tablero muestra la distribución de los
          colores durante un intervalo de tiempo,
          permitiendo al jugador memorizar las parejas.
        </p>

      </div>

      <div class="fp-card">

        <h3>Selección de parejas</h3>

        <p>
          El jugador selecciona dos posiciones
          mediante los switches y confirma
          la elección mediante un pulsador.
        </p>

      </div>

      <div class="fp-card">

        <h3>Comparación</h3>

        <p>
          La lógica digital verifica si ambas
          posiciones pertenecen a la misma pareja.
          Las parejas acertadas permanecen visibles.
        </p>

      </div>

      <div class="fp-card">

        <h3>Victoria o derrota</h3>

        <p>
          El jugador gana al completar las parejas
          o pierde al agotar las vidas disponibles.
          El resultado se presenta en el monitor.
        </p>

      </div>

    </div>

  </section>

  <!-- GALERIA -->

  <section class="fp-section">

    <h2>Evidencia experimental</h2>

    <p>
      Fotografías reales del juego ejecutándose
      sobre la plataforma FPGA y su interfaz VGA.
    </p>

    <div class="fp-gallery">

      <figure>
        <a href="{{ '/assets/img/fpga_hola.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_hola.jpg' | relative_url }}"
               alt="Pantalla de bienvenida"
               loading="lazy">
        </a>
        <figcaption>Pantalla de bienvenida</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
               alt="Memorización inicial"
               loading="lazy">
        </a>
        <figcaption>Memorización inicial</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_tablero_1.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_tablero_1.jpg' | relative_url }}"
               alt="Tablero de juego"
               loading="lazy">
        </a>
        <figcaption>Tablero durante la partida</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_tablero_2.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_tablero_2.jpg' | relative_url }}"
               alt="Selección de parejas"
               loading="lazy">
        </a>
        <figcaption>Selección de parejas</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_juego_1.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_juego_1.jpg' | relative_url }}"
               alt="Juego en ejecución"
               loading="lazy">
        </a>
        <figcaption>Juego en ejecución</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_juego_2.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_juego_2.jpg' | relative_url }}"
               alt="Avance de la partida"
               loading="lazy">
        </a>
        <figcaption>Avance de la partida</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_juego_3.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_juego_3.jpg' | relative_url }}"
               alt="Tablero del juego"
               loading="lazy">
        </a>
        <figcaption>Visualización del tablero</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_victoria.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_victoria.jpg' | relative_url }}"
               alt="Pantalla de victoria"
               loading="lazy">
        </a>
        <figcaption>Victoria del jugador</figcaption>
      </figure>

      <figure>
        <a href="{{ '/assets/img/fpga_derrota.jpg' | relative_url }}"
           target="_blank" rel="noopener">
          <img src="{{ '/assets/img/fpga_derrota.jpg' | relative_url }}"
               alt="Pantalla de derrota"
               loading="lazy">
        </a>
        <figcaption>Fin de partida por derrota</figcaption>
      </figure>

    </div>

  </section>

  <!-- ESPECIFICACIONES -->

  <section class="fp-section">

    <h2>Especificaciones técnicas</h2>

    <div style="overflow-x:auto;">

      <table class="fp-table">

        <thead>
          <tr>
            <th>Parámetro</th>
            <th>Especificación</th>
          </tr>
        </thead>

        <tbody>

          <tr>
            <td>Plataforma</td>
            <td>Nexys A7</td>
          </tr>

          <tr>
            <td>Familia FPGA</td>
            <td>Xilinx Artix-7</td>
          </tr>

          <tr>
            <td>Lenguaje de descripción</td>
            <td>VHDL</td>
          </tr>

          <tr>
            <td>Entorno de desarrollo</td>
            <td>AMD Vivado</td>
          </tr>

          <tr>
            <td>Reloj de referencia</td>
            <td>100 MHz</td>
          </tr>

          <tr>
            <td>Interfaz de video</td>
            <td>VGA</td>
          </tr>

          <tr>
            <td>Tablero</td>
            <td>4 × 4 posiciones</td>
          </tr>

          <tr>
            <td>Número de parejas</td>
            <td>8</td>
          </tr>

          <tr>
            <td>Vidas iniciales</td>
            <td>3</td>
          </tr>

          <tr>
            <td>Generación de parejas</td>
            <td>LFSR y distribución pseudoaleatoria</td>
          </tr>

          <tr>
            <td>Unidad de control</td>
            <td>Máquina de estados finitos</td>
          </tr>

          <tr>
            <td>Temporización</td>
            <td>Configurable mediante VHDL</td>
          </tr>

        </tbody>

      </table>

    </div>

  </section>

  <!-- ARQUITECTURA -->

  <section class="fp-section">

    <h2>Arquitectura del sistema digital</h2>

    <p>
      El diseño emplea una arquitectura modular
      que separa la unidad de control del
      procesamiento de datos y de las interfaces
      de entrada y salida.
    </p>

    <div class="fp-grid">

      <div class="fp-card">

        <h3>Unidad de control — FSM</h3>

        <p>
          Gestiona la secuencia de estados
          y las señales de habilitación que
          determinan el comportamiento del juego.
        </p>

      </div>

      <div class="fp-card">

        <h3>Datapath</h3>

        <p>
          Procesa las selecciones, compara parejas
          y administra los registros asociados
          a las vidas y los aciertos.
        </p>

      </div>

      <div class="fp-card">

        <h3>Generador LFSR</h3>

        <p>
          Utiliza registros de desplazamiento
          con realimentación lógica para generar
          secuencias pseudoaleatorias.
        </p>

      </div>

      <div class="fp-card">

        <h3>Temporizadores</h3>

        <p>
          Controlan los intervalos de memorización,
          selección y visualización de las
          parejas comparadas.
        </p>

      </div>

      <div class="fp-card">

        <h3>Interfaz VGA</h3>

        <p>
          Permite representar gráficamente
          el tablero, los colores, las vidas
          y los mensajes del juego.
        </p>

      </div>

      <div class="fp-card">

        <h3>Antirrebote</h3>

        <p>
          Acondiciona las señales de los pulsadores
          para evitar múltiples activaciones
          no deseadas.
        </p>

      </div>

    </div>

  </section>

  <!-- MEJORAS -->

  <section class="fp-section">

    <h2>Optimización del diseño</h2>

    <div class="fp-note">

      <strong>Temporización independiente</strong>

      <p>
        Como parte del desarrollo del proyecto,
        se trabajó en la separación del tiempo
        inicial de memorización y del tiempo
        utilizado para comparar las parejas.
      </p>

      <p>
        Esta modificación permite aumentar el
        intervalo disponible para memorizar
        el tablero sin incrementar innecesariamente
        la espera durante cada comparación.
      </p>

    </div>

  </section>

  <!-- RESULTADOS -->

  <section class="fp-section">

    <h2>Resultados y validación</h2>

    <div class="fp-card">

      <ul>

        <li>
          Implementación del juego en lenguaje VHDL.
        </li>

        <li>
          Visualización del tablero mediante VGA.
        </li>

        <li>
          Generación pseudoaleatoria de parejas.
        </li>

        <li>
          Integración de interruptores y pulsadores
          para la interacción con el usuario.
        </li>

        <li>
          Visualización de estados de bienvenida,
          partida, victoria y derrota.
        </li>

        <li>
          Generación del archivo bitstream
          mediante Vivado.
        </li>

        <li>
          Pruebas funcionales documentadas
          mediante fotografías.
        </li>

      </ul>

    </div>

    <div class="fp-note" style="margin-top:20px;">

      <strong>Alcance de la documentación:</strong>

      El informe corresponde a una etapa anterior
      del desarrollo. Las fotografías documentan
      la implementación con interfaz VGA.
      No se afirma que todos los casos límite
      identificados en la simulación inicial
      hayan sido verificados nuevamente.

    </div>

  </section>

  <!-- DOCUMENTACION -->

  <section class="fp-section">

    <h2>Documentación técnica</h2>

    <div class="fp-card">

      <h3>Informe académico del proyecto</h3>

      <p>
        Descripción de la arquitectura digital,
        máquinas de estados, módulos VHDL,
        simulaciones y análisis del diseño inicial.
      </p>

      <a class="fp-button"
         href="{{ '/assets/pdf/informe_fpga_concentrese.docx' | relative_url }}"
         download>
        Descargar informe Word ↓
      </a>

    </div>

  </section>
<!-- ARCHIVOS DEL PROYECTO -->

<section class="fp-section">

  <h2>Archivos del proyecto Vivado</h2>

  <div class="fp-card">

    <h3>Proyecto Concéntrese VGA</h3>

    <p>
      Archivo del proyecto desarrollado en AMD Vivado
      para la implementación del juego de memoria
      sobre la plataforma FPGA Nexys A7.
    </p>

    <ul>
      <li>Archivo de proyecto XPR.</li>
      <li>Archivo de programación Bitstream.</li>
      <li>Reportes de síntesis.</li>
      <li>Reportes de implementación.</li>
      <li>Resultados del análisis temporal.</li>
    </ul>

    <p>
      Formato ZIP · Tamaño aproximado: 3.13 MB.
    </p>

    <a class="fp-button"
       href="{{ '/assets/pdf/fpga_proyecto_vivado.zip' | relative_url }}"
       download>
      Descargar proyecto Vivado ↓
    </a>

  </div>

</section>
  <!-- TECNOLOGIAS -->

  <section class="fp-section">

    <h2>Tecnologías utilizadas</h2>

    <div class="fp-tags">

      <span>FPGA</span>
      <span>Nexys A7</span>
      <span>Artix-7</span>
      <span>VHDL</span>
      <span>Vivado</span>
      <span>VGA</span>
      <span>FSM</span>
      <span>ASM</span>
      <span>LFSR</span>
      <span>Datapath</span>
      <span>Diseño digital</span>

    </div>

  </section>

  <a class="fp-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver al catálogo de proyectos
  </a>

</div>
