# Guion cronometrado — 6:00

Duración estimada: seis minutos, diez láminas. Hablar con naturalidad; verificar duración real. Si se usa narración sintética, declararla al comenzar o en la descripción.

## 1. Fundamentos, entorno organizacional y gestión de riesgos (00:00–00:36)
**En pantalla:** Corporación Educativa Ecuador (CEE).

**Narración:** En esta presentación explico el primer avance de la práctica de Seguridad Informática. El caso de estudio es la Corporación Educativa Ecuador, una institución creada con fines académicos. El objetivo es comprender su entorno tecnológico, identificar sus activos, aplicar los principios de seguridad y establecer una priorización de riesgos. Se trata de un análisis documental: no he ejecutado pruebas, escaneos ni accesos sobre sistemas reales. Los datos son supuestos del escenario.

## 2. La CEE y sus servicios tecnológicos (00:36–01:12)
**En pantalla:** Escenario ficticio de institución educativa privada.

**Narración:** Para representar una institución de tamaño mediano, se plantearon quinientos usuarios: cuatrocientos cincuenta estudiantes, treinta y cinco docentes y quince administrativos, entre ellos dos integrantes de tecnología. Los servicios principales incluyen matrícula, registro de notas, asistencia, comunicación, portal web y correo institucional. La organización utiliza una red local y una red inalámbrica. Este entorno requiere mantener la información académica protegida, confiable y accesible cuando se realizan los procesos diarios.

## 3. Protección de los procesos académicos (01:12–01:48)
**En pantalla:** La valoración es documental, no una prueba técnica.

**Narración:** Los principios de seguridad se relacionan directamente con la actividad educativa. La confidencialidad permite que solo las personas autorizadas consulten expedientes. La integridad evita cambios indebidos en las calificaciones, y la disponibilidad mantiene operativo el sistema académico. La autenticación verifica identidades y la autorización limita las funciones. Además, los registros favorecen la trazabilidad, el no repudio requiere evidencias confiables, y las copias de seguridad contribuyen a la continuidad de los servicios.

## 4. 17 activos clasificados por CID (01:48–02:24)
**En pantalla:** Escala 1–3 por dimensión. Criticidad = C + I + D.

**Narración:** El inventario contiene diecisiete activos, incluyendo servidores, bases de datos, equipos, aplicaciones, cuentas, redes, dispositivos móviles y servicios en nube. Para valorar su importancia se utiliza la escala de uno a tres por cada dimensión de confidencialidad, integridad y disponibilidad. La suma permite identificar catorce activos críticos, dos altos y uno medio. La base de datos académica, el sistema de gestión y las copias de seguridad alcanzan la máxima importancia porque sostienen los registros y facilitan su recuperación.

## 5. Arquitectura lógica inicial (02:24–03:00)
**En pantalla:** Líneas continuas: escenario supuesto. Discontinuas: controles propuestos..

**Narración:** En el diagrama se observa cómo Internet se conecta al router y al firewall básico y, posteriormente, al switch principal. Desde allí se conectan las áreas administrativas, docentes, laboratorios, red inalámbrica y servidor académico. El servidor aloja el sistema y la base de datos. Las líneas discontinuas representan controles propuestos, como separación de invitados, autenticación multifactor y respaldo aislado. Este esquema es un modelo académico, no la configuración de una organización real.

## 6. Estándares y controles del caso (03:00–03:36)
**En pantalla:** Selección de controles orientada al riesgo.

**Narración:** Para orientar la propuesta se emplean cuatro referencias. ISO veintisiete mil uno establece requisitos para gestionar y tratar riesgos. ISO veintisiete mil dos ofrece controles específicos, como el respaldo y la autenticación segura. NIST permite organizar resultados mediante funciones y subcategorías. Por ejemplo, la subcategoría PR DS once se relaciona con copias de seguridad. CIS versión ocho, grupo de implementación uno, aporta medidas básicas, como respaldos automáticos y aislados y autenticación multifactor.

## 7. 13 riesgos y sus niveles (03:36–04:12)
**En pantalla:** Probabilidad × impacto, en escala de 1 a 5.

**Narración:** La matriz combina una probabilidad y un impacto valorados del uno al cinco. El producto determina el nivel de riesgo: de dieciséis a veinticinco es crítico, de diez a quince alto, de cinco a nueve moderado, y de uno a cuatro bajo. Identifiqué trece riesgos: cuatro críticos, siete altos y dos moderados. La ubicación en el mapa de calor permite observar qué escenarios necesitan atención inmediata en lugar de asignar los mismos recursos a todos.

## 8. R01: ransomware, nivel 25 (04:12–04:48)
**En pantalla:** El mayor riesgo afecta base de datos y servidor.

**Narración:** El escenario de mayor nivel es R cero uno, ransomware contra la base de datos y el servidor. La vulnerabilidad consiste en respaldos que no se han comprobado y protección irregular de equipos. Se estimó probabilidad cinco por la exposición diaria, e impacto cinco porque el cifrado podría paralizar matrículas y calificaciones. El nivel es veinticinco. Se recomienda antimalware, actualización de sistemas y respaldo tres dos uno, con una copia aislada y pruebas de restauración en un entorno autorizado.

## 9. Plan de tratamiento por plazos (04:48–05:24)
**En pantalla:** Las medidas inmediatas atacan las brechas de mayor impacto.

**Narración:** El tratamiento se organiza en tres horizontes. Durante los primeros treinta días se propone atender ransomware, phishing, acceso interno indebido y movimiento entre redes, mediante respaldo, autenticación multifactor, revisión de permisos y segmentación. De uno a tres meses deben tratarse los riesgos altos, incluyendo actualizaciones, revisión de registros y protección de los servicios web. Finalmente, de tres a seis meses se proponen medidas para los riesgos moderados, como acuerdos con el proveedor de Internet y protección de dispositivos móviles.

## 10. Conclusiones parciales (05:24–06:00)
**En pantalla:** El análisis orienta la siguiente etapa de seguridad.

**Narración:** El primer avance permite comprender que la protección de la información no depende de una sola herramienta. La continuidad del sistema académico requiere controles técnicos y decisiones organizativas, especialmente para proteger credenciales, expedientes y respaldos. Los resultados son estimaciones preliminares y deberán actualizarse en las siguientes etapas. La prioridad es reducir la exposición y mantener la capacidad de recuperación. Con esto finaliza el análisis de fundamentos, entorno organizacional y gestión de riesgos de la Corporación Educativa Ecuador.

