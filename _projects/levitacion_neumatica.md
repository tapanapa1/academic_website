---
layout: page
title: Sistema de levitación neumática
description: ""
permalink: /projects/levitacion-neumatica/
nav: false
importance: 3
category: ingenieria
img: assets/img/levitacion_montaje.jpg
---

<style>

.post-header {
  display: none !important;
}

:root {
  --global-theme-color: #2563eb;
  --global-hover-color: #17365d;
}

.lv-page {
  --lv-title: #17365d;
  --lv-text: #334155;
  --lv-card: #ffffff;
  --lv-border: #dbe3ed;
  --lv-soft: #f1f5f9;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
  color: var(--lv-text);
}

html[data-theme="dark"] .lv-page {
  --lv-title: #bfdbfe;
  --lv-text: #cbd5e1;
  --lv-card: #1e293b;
  --lv-border: #334155;
  --lv-soft: #0f172a;
}

.lv-back {
  display: inline-block;
  margin-bottom: 22px;
  font-weight: 600;
  color: #2563eb;
  text-decoration: none;
}

.lv-hero {
  background: linear-gradient(135deg, #10243e, #17365d);
  border-radius: 16px;
  padding: 30px;
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  align-items: center;
  gap: 25px;
  margin-bottom: 24px;
}

.lv-hero h1 {
  color: #ffffff !important;
  font-size: 30px;
  font-weight: 700;
  line-height: 1.25;
  margin-bottom: 16px;
}

.lv-hero p {
  color: #dbeafe;
  font-size: 14px;
}

.lv-hero img {
  width: 100%;
  max-height: 350px;
  object-fit: contain;
  background: #10243e;
  border-radius: 12px;
}

.lv-label {
  color: #93c5fd;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 14px;
}

.lv-metrics {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-bottom: 30px;
}

.lv-metric {
  padding: 20px 10px;
  text-align: center;
  background: var(--lv-soft);
  border: 1px solid var(--lv-border);
  border-radius: 12px;
  font-size: 12px;
}

.lv-metric strong {
  display: block;
  color: var(--lv-title);
  font-size: 25px;
  margin-bottom: 6px;
}

.lv-section {
  margin: 34px 0;
}

.lv-section h2 {
  color: var(--lv-title);
  font-size: 25px;
  font-weight: 700;
  padding-bottom: 10px;
  margin-bottom: 20px;
  border-bottom: 2px solid #2563eb;
}

.lv-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.lv-card {
  background: var(--lv-card);
  border: 1px solid var(--lv-border);
  border-radius: 12px;
  padding: 20px;
}

.lv-card h3 {
  color: var(--lv-title);
  font-size: 18px;
  font-weight: 700;
  margin-top: 0;
}

.lv-card p,
.lv-card li {
  font-size: 14px;
}

.lv-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.lv-gallery figure {
  margin: 0;
  background: var(--lv-card);
  border: 1px solid var(--lv-border);
  border-radius: 12px;
  overflow: hidden;
}

.lv-gallery img {
  width: 100%;
  height: 260px;
  object-fit: contain;
  background: #ffffff;
  display: block;
}

.lv-gallery figcaption {
  padding: 14px;
  text-align: center;
  font-size: 13px;
}

.lv-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.lv-table th {
  background: #17365d;
  color: #ffffff;
  padding: 12px;
  text-align: left;
}

.lv-table td {
  padding: 12px;
  border-bottom: 1px solid var(--lv-border);
}

.lv-table tr:nth-child(even) {
  background: var(--lv-soft);
}

.lv-note {
  background: var(--lv-soft);
  padding: 20px;
  border-left: 4px solid #2563eb;
  border-radius: 8px;
  margin-top: 18px;
}

.lv-equation {
  background: var(--lv-soft);
  border: 1px solid var(--lv-border);
  border-radius: 10px;
  padding: 22px;
  text-align: center;
  font-size: 18px;
  font-family: Georgia, serif;
  overflow-x: auto;
  margin: 18px 0;
}

.lv-flow {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin: 25px 0;
}

.lv-block {
  background: #17365d;
  color: #ffffff;
  padding: 15px;
  border-radius: 8px;
  text-align: center;
  font-size: 13px;
}

.lv-arrow {
  font-size: 22px;
  font-weight: 700;
  color: #2563eb;
}

.lv-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.lv-tags span {
  background: var(--lv-soft);
  color: var(--lv-text);
  border: 1px solid var(--lv-border);
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 12px;
}

.lv-button {
  display: inline-block;
  background: #2563eb;
  color: #ffffff !important;
  padding: 12px 20px;
  border-radius: 8px;
  font-weight: 600;
  text-decoration: none !important;
}

.lv-button:hover {
  background: #1d4ed8;
}

@media (max-width: 700px) {

  .lv-hero,
  .lv-gallery,
  .lv-grid {
    grid-template-columns: 1fr;
  }

  .lv-metrics {
    grid-template-columns: repeat(2, 1fr);
  }

  .lv-hero {
    padding: 22px;
  }

}

</style>

<div class="lv-page" markdown="0">

  <a class="lv-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver a proyectos
  </a>

  <!-- ENCABEZADO -->

  <section class="lv-hero">

    <div>

      <div class="lv-label">
        PROYECTO 03 · CONTROL AUTOMÁTICO
      </div>

      <h1>
        Sistema de levitación neumática
        con control PID
      </h1>

      <p>
        Identificación experimental, modelado dinámico
        y regulación de posición de una esfera mediante
        control PID discreto con prealimentación
        y estrategia Anti-Windup.
      </p>

      <p>
        Instituto Tecnológico Metropolitano — ITM
        <br>
        Ingeniería Electrónica · 2026
      </p>

    </div>

    <img
      src="{{ '/assets/img/levitacion_montaje.jpg' | relative_url }}"
      alt="Montaje experimental de la planta de levitación neumática">

  </section>

  <!-- INDICADORES -->

  <div class="lv-metrics">

    <div class="lv-metric">
      <strong>92,48 %</strong>
      Ajuste del modelo
    </div>

    <div class="lv-metric">
      <strong>4,8 %</strong>
      Sobreimpulso reportado
    </div>

    <div class="lv-metric">
      <strong>2,9 s</strong>
      Tiempo de establecimiento
    </div>

    <div class="lv-metric">
      <strong>±2 mm</strong>
      Error estacionario reportado
    </div>

    <div class="lv-metric">
      <strong>50 Hz</strong>
      Frecuencia de muestreo
    </div>

    <div class="lv-metric">
      <strong>350–550 mm</strong>
      Rango operativo
    </div>

  </div>

  <!-- DESCRIPCION -->

  <section class="lv-section">

    <h2>Descripción del proyecto</h2>

    <p>
      El proyecto consiste en la identificación
      experimental y el control automático de una
      planta de levitación neumática tipo Ball and Tube.
    </p>

    <p>
      La posición vertical de una esfera se regula
      mediante el flujo de aire generado por un
      soplador, utilizando un sensor de distancia
      VL53L0X y un controlador digital implementado
      en Arduino.
    </p>

    <p>
      Debido al comportamiento no lineal de la
      planta, se empleó una metodología de
      identificación experimental alrededor de un
      punto de operación, obteniendo modelos
      dinámicos de primer y segundo orden.
    </p>

  </section>

  <!-- EQUIPO -->

  <section class="lv-section">

    <h2>Equipo de trabajo</h2>

    <div class="lv-grid">

      <div class="lv-card">
        <h3>Jhonnathan Franco Martínez</h3>
        <p>Integrante del proyecto de control automático.</p>
      </div>

      <div class="lv-card">
        <h3>Aldrink Gonzalez</h3>
        <p>Integrante del proyecto de control automático.</p>
      </div>

    </div>

  </section>

  <!-- ARQUITECTURA -->

  <section class="lv-section">

    <h2>Arquitectura del sistema de control</h2>

    <div class="lv-flow">

      <div class="lv-block">Referencia de altura</div>

      <span class="lv-arrow">→</span>

      <div class="lv-block">PID + Bias</div>

      <span class="lv-arrow">→</span>

      <div class="lv-block">PWM y L298N</div>

      <span class="lv-arrow">→</span>

      <div class="lv-block">Planta neumática</div>

    </div>

    <div class="lv-note">

      <strong>Realimentación:</strong>

      El sensor VL53L0X mide la posición de la esfera
      y proporciona la variable de proceso al
      controlador digital, cerrando el lazo de control.

    </div>

  </section>

  <!-- HARDWARE -->

  <section class="lv-section">

    <h2>Hardware e instrumentación</h2>

    <div style="overflow-x:auto;">

      <table class="lv-table">

        <thead>
          <tr>
            <th>Componente</th>
            <th>Especificación</th>
          </tr>
        </thead>

        <tbody>

          <tr>
            <td>Plataforma de control</td>
            <td>Arduino / ATmega328P según informe</td>
          </tr>

          <tr>
            <td>Sensor de distancia</td>
            <td>VL53L0X — Time of Flight</td>
          </tr>

          <tr>
            <td>Comunicación del sensor</td>
            <td>I2C</td>
          </tr>

          <tr>
            <td>Resolución nominal</td>
            <td>1 mm</td>
          </tr>

          <tr>
            <td>Etapa de potencia</td>
            <td>L298N</td>
          </tr>

          <tr>
            <td>Actuador</td>
            <td>Soplador radial de 12 V</td>
          </tr>

          <tr>
            <td>Periodo de muestreo nominal</td>
            <td>20 ms</td>
          </tr>

          <tr>
            <td>Altura del tubo</td>
            <td>1 m</td>
          </tr>

          <tr>
            <td>Punto de operación</td>
            <td>470 mm aproximadamente</td>
          </tr>

          <tr>
            <td>PWM de equilibrio</td>
            <td>59 unidades</td>
          </tr>

        </tbody>

      </table>

    </div>

  </section>

  <!-- IDENTIFICACION -->

  <section class="lv-section">

    <h2>Identificación experimental</h2>

    <p>
      Mediante ensayos en lazo abierto y adquisición
      de datos por comunicación serial, se caracterizó
      la respuesta dinámica de la planta alrededor
      de su punto de operación.
    </p>

    <div class="lv-card">

      <h3>Respuesta al escalón</h3>

      <ul>
        <li>PWM inicial de equilibrio: 59.</li>
        <li>PWM aplicado durante el escalón: 61.</li>
        <li>Altura inicial aproximada: 470 mm.</li>
        <li>Altura final aproximada: 492 mm.</li>
      </ul>

    </div>

    <div class="lv-gallery" style="margin-top:20px;">

      <figure>

        <a href="{{ '/assets/img/levitacion_escalon.png' | relative_url }}"
           target="_blank" rel="noopener">

          <img
            src="{{ '/assets/img/levitacion_escalon.png' | relative_url }}"
            alt="Respuesta experimental al escalón"
            loading="lazy">

        </a>

        <figcaption>
          Respuesta experimental en lazo abierto.
        </figcaption>

      </figure>

      <figure>

        <a href="{{ '/assets/img/levitacion_modelos.png' | relative_url }}"
           target="_blank" rel="noopener">

          <img
            src="{{ '/assets/img/levitacion_modelos.png' | relative_url }}"
            alt="Comparación de modelos dinámicos"
            loading="lazy">

        </a>

        <figcaption>
          Comparación de los modelos identificados.
        </figcaption>

      </figure>

    </div>

  </section>

  <!-- MODELADO -->

  <section class="lv-section">

    <h2>Modelado matemático</h2>

    <div class="lv-card">

      <h3>Modelo de primer orden con retardo</h3>

      <div class="lv-equation">
        G₁(s) = [8,13 / (0,81s + 1)] · e<sup>−0,52s</sup>
      </div>

      <p>
        Modelo FOPDT identificado experimentalmente
        mediante MATLAB.
      </p>

    </div>

    <div class="lv-card" style="margin-top:18px;">

      <h3>Modelo de segundo orden con retardo</h3>

      <div class="lv-equation">
        G₂(s) = [46,83 / (s² + 4,52s + 5,76)] · e<sup>−0,52s</sup>
      </div>

      <p>
        Modelo SOPDT seleccionado por presentar
        un mejor ajuste respecto a los datos
        experimentales.
      </p>

    </div>

    <div style="overflow-x:auto; margin-top:20px;">

      <table class="lv-table">

        <thead>
          <tr>
            <th>Modelo</th>
            <th>Ajuste FIT</th>
            <th>RMSE</th>
          </tr>
        </thead>

        <tbody>

          <tr>
            <td>Primer orden</td>
            <td>84,15 %</td>
            <td>3,12 mm</td>
          </tr>

          <tr>
            <td>Segundo orden</td>
            <td>92,48 %</td>
            <td>1,45 mm</td>
          </tr>

        </tbody>

      </table>

    </div>

  </section>

  <!-- CONTROL PID -->

  <section class="lv-section">

    <h2>Diseño del controlador PID</h2>

    <p>
      Se implementó un controlador PID discreto
      complementado con una prealimentación estática
      que proporciona el esfuerzo nominal necesario
      para mantener la esfera suspendida.
    </p>

    <div class="lv-equation">
      u[k] = PWM<sub>BIAS</sub> + K<sub>p</sub>e[k]
      + K<sub>i</sub>I[k] + K<sub>d</sub>D[k]
    </div>

    <div class="lv-grid">

      <div class="lv-card">

        <h3>Ganancias finales</h3>

        <ul>
          <li>Kp = 0,8</li>
          <li>Ki = 0,05</li>
          <li>Kd = 0,3</li>
          <li>PWM BIAS = 59</li>
        </ul>

      </div>

      <div class="lv-card">

        <h3>Estrategias implementadas</h3>

        <ul>
          <li>Prealimentación estática.</li>
          <li>Anti-Windup por limitación integral.</li>
          <li>Filtrado de la variable de proceso.</li>
          <li>Derivada sobre la posición medida.</li>
          <li>Saturación de la señal de control.</li>
        </ul>

      </div>

    </div>

  </section>

  <!-- RESULTADOS -->

  <section class="lv-section">

    <h2>Resultados experimentales</h2>

    <div style="overflow-x:auto;">

      <table class="lv-table">

        <thead>
          <tr>
            <th>Indicador de desempeño</th>
            <th>Valor reportado</th>
          </tr>
        </thead>

        <tbody>

          <tr>
            <td>Sobreimpulso máximo</td>
            <td>4,8 %</td>
          </tr>

          <tr>
            <td>Tiempo de establecimiento</td>
            <td>2,9 s</td>
          </tr>

          <tr>
            <td>Tiempo de subida</td>
            <td>1,1 s</td>
          </tr>

          <tr>
            <td>Error en estado estable</td>
            <td>±2 mm</td>
          </tr>

          <tr>
            <td>Recuperación ante perturbaciones</td>
            <td>3,2 s</td>
          </tr>

          <tr>
            <td>Rango operativo de referencia</td>
            <td>350–550 mm</td>
          </tr>

        </tbody>

      </table>

    </div>

    <div class="lv-note">

      <strong>Alcance experimental:</strong>

      Los resultados corresponden a los ensayos
      documentados en el informe académico.
      Los modelos identificados representan la
      dinámica local de la planta y no constituyen
      una descripción lineal global del sistema.

    </div>

  </section>

  <!-- DOCUMENTACION -->

  <section class="lv-section">

    <h2>Documentación y código fuente</h2>

    <div class="lv-card">

      <h3>Informe técnico completo</h3>

      <p>
        Identificación Experimental y Control PID
        con Prealimentación de una Planta
        de Levitación Neumática.
      </p>

      <p>El documento incluye:</p>

      <ul>
        <li>Descripción del montaje experimental.</li>
        <li>Modelado matemático de la planta.</li>
        <li>Identificación experimental en MATLAB.</li>
        <li>Diseño del controlador PID.</li>
        <li>Análisis de resultados.</li>
        <li>Código fuente de Arduino.</li>
        <li>Scripts de procesamiento en MATLAB.</li>
        <li>Comparación de modelos dinámicos.</li>
      </ul>

      <a class="lv-button"
         href="{{ '/assets/pdf/informe_levitacion.pdf' | relative_url }}"
         target="_blank" rel="noopener">
        Consultar informe y códigos PDF →
      </a>

    </div>

  </section>

  <!-- TECNOLOGIAS -->

  <section class="lv-section">

    <h2>Tecnologías utilizadas</h2>

    <div class="lv-tags">

      <span>Arduino</span>
      <span>C/C++</span>
      <span>MATLAB</span>
      <span>VL53L0X</span>
      <span>L298N</span>
      <span>Control PID</span>
      <span>Feedforward</span>
      <span>Anti-Windup</span>
      <span>System Identification</span>
      <span>Telemetría serial</span>

    </div>

  </section>

  <a class="lv-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver al catálogo de proyectos
  </a>

</div>
