---
marp: true
size: 16:9
paginate: true
theme: default
style: |
  section { background: #f7f9fb; color: #15324c; font-family: Arial; }
  h1 { color: #15324c; }
  strong { color: #167c78; }
---

# Fundamentos, entorno organizacional y gestión de riesgos

**Corporación Educativa Ecuador (CEE)**

- Seguridad Informática • Universidad Estatal Amazónica
- Entrega 01 | Caso ficticio • 2026

---

# La CEE y sus servicios tecnológicos

**Escenario ficticio de institución educativa privada**

- 450 estudiantes
- 35 docentes
- 15 administrativos, incluidos 2 de TI
- Matrículas, calificaciones, portal web, correo y redes

---

# Protección de los procesos académicos

**La valoración es documental, no una prueba técnica**

- Confidencialidad: expedientes y cuentas
- Integridad: notas y registros académicos
- Disponibilidad: SGA, red y recuperación
- Autenticación, autorización, trazabilidad, no repudio y continuidad

---

# 17 activos clasificados por CID

**Escala 1–3 por dimensión. Criticidad = C + I + D**

- 14 críticos (8–9)
- 2 altos (6–7)
- 1 medio (4–5)
- Ejemplos críticos: base de datos, SGA, credenciales y copias

---

# Arquitectura lógica inicial

**Líneas continuas: escenario supuesto. Discontinuas: controles propuestos.**

![height:420px](../evidencias/diagrama_inicial_CEE.png)

- Modelo académico, no representa la red real

---

# Estándares y controles del caso

**Selección de controles orientada al riesgo**

- ISO/IEC 27001: cláusulas 6.1.2 y 6.1.3
- ISO/IEC 27002: 8.13 respaldos y 8.5 autenticación
- NIST CSF 2.0: PR.DS-11 y PR.AA-03
- CIS v8 IG1: 11.2, 11.4 y 6.5

---

# 13 riesgos y sus niveles

**Probabilidad × impacto, en escala de 1 a 5**

![height:360px](../evidencias/mapa_calor.png)

- 4 críticos (16–25)
- 7 altos (10–15)
- 2 moderados (5–9)
- 0 bajos (1–4)

---

# R01: ransomware, nivel 25

**El mayor riesgo afecta base de datos y servidor**

- Amenaza: cifrado malicioso
- Vulnerabilidad: respaldos no probados y protección irregular
- Impacto: interrupción de matrícula y calificaciones
- Probabilidad 5 × impacto 5 = 25 (crítico)

---

# Plan de tratamiento por plazos

**Las medidas inmediatas atacan las brechas de mayor impacto**

- 0–30 días: R01, R02, R03, R05. Copias aisladas, MFA, roles y VLAN.
- 1–3 meses: riesgos altos. Parches, restauración, seguridad web, logs y nube.
- 3–6 meses: riesgos moderados. SLA, continuidad y cifrado móvil.

---

# Conclusiones parciales

**El análisis orienta la siguiente etapa de seguridad**

- La base de datos y el SGA requieren protección prioritaria.
- Los controles propuestos reducen exposición y facilitan recuperación.
- La valoración es preliminar; deberá revisarse el riesgo residual.
- No se realizaron escaneos ni pruebas sobre sistemas.
