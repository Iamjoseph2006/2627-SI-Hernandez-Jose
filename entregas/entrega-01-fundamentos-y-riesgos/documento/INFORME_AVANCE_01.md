# Entrega 01: Fundamentos, entorno organizacional y gestión de riesgos

Universidad Estatal Amazónica | Seguridad Informática | Práctica 1

## Introducción
La información académica sostiene la continuidad de los procesos de matrícula, asistencia, calificaciones y comunicación. Su protección requiere políticas, responsabilidades y medidas técnicas acordes con los riesgos (International Organization for Standardization [ISO], 2022a; Pascoe et al., 2024). Este avance propone un esquema inicial de seguridad para el caso ficticio CEE.

## Objetivo
Caracterizar el entorno tecnológico, clasificar activos según confidencialidad, integridad y disponibilidad y establecer controles y tratamientos iniciales mediante una valoración cualitativa de riesgos.

## Desarrollo o procedimiento
Trabajo documental de escritorio, con supuestos conservadores y fuentes normativas. Se definió la organización, se identificaron activos y propietarios, se valoró CID en escala 1–3 y se estimó P e I en escala 1–5. Los datos generados no representan una entidad real; los puntajes corresponden a juicios del analista. Se aplican las secciones 1 a 3 de la Guía de Práctica 1 y la estructura del Anexo 2.

## Resultados
### 1. Entorno e inventario
La Corporación Educativa Ecuador (CEE) es una institución educativa privada ficticia de tamaño mediano, con 500 usuarios estimados: 450 estudiantes, 35 docentes y 15 administrativos (incluidos dos integrantes de TI). Ofrece matrícula, enseñanza y gestión académica. Secretaría, Coordinación Académica, Dirección, Docencia, Administración y TI utilizan un sistema de gestión académica (SGA), portal web, base de datos, correo en nube, red LAN y Wi-Fi. Se supone un router/firewall básico, copias locales y cuentas individuales, pero sin MFA generalizada, segmentación adecuada ni restauraciones periódicamente verificadas. Se requiere proteger expedientes y calificaciones y sostener la continuidad de los servicios. Todos los datos del escenario son generados; las valoraciones son juicios del analista. No se realizaron pruebas, escaneos ni accesos a sistemas reales.
| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | Bases de datos | Base de datos académica | Secretaría | 3 | 3 | 3 | 9 | Crítico | Matrículas y notas sostienen la operación. | Generado / juicio |
| A02 | Información sensible | Expedientes de estudiantes | Secretaría | 3 | 3 | 2 | 8 | Crítico | Contienen información privada y respaldan trámites. | Generado / juicio |
| A03 | Aplicaciones web | Sistema de gestión académica (SGA) | Coordinación académica | 3 | 3 | 3 | 9 | Crítico | Permite registrar asistencia y calificaciones. | Generado / juicio |
| A04 | Aplicaciones web | Portal web institucional | Comunicación | 2 | 3 | 3 | 8 | Crítico | Publica información oficial y recibe consultas. | Generado / juicio |
| A05 | Servidores | Servidor principal | TI | 3 | 3 | 3 | 9 | Crítico | Aloja el SGA y su base de datos. | Generado / juicio |
| A06 | Equipos | Equipos de secretaría | Secretaría | 3 | 3 | 3 | 9 | Crítico | Acceden a expedientes y registros. | Generado / juicio |
| A07 | Equipos | Equipos docentes | Docencia | 2 | 2 | 2 | 6 | Alto | Permiten preparar clases y registrar notas. | Generado / juicio |
| A08 | Redes LAN/Wi-Fi | LAN administrativa | TI | 3 | 3 | 3 | 9 | Crítico | Conecta recursos académicos y administrativos. | Generado / juicio |
| A09 | Redes LAN/Wi-Fi | Wi-Fi de estudiantes e invitados | TI | 1 | 2 | 2 | 5 | Medio | Conecta visitantes; debe aislarse de recursos privados. | Generado / juicio |
| A10 | Redes LAN/Wi-Fi | Router y firewall perimetral | TI | 3 | 3 | 3 | 9 | Crítico | Gestiona conectividad y tráfico externo. | Generado / juicio |
| A11 | Redes LAN/Wi-Fi | Switches de acceso | TI | 2 | 3 | 3 | 8 | Crítico | Dan conectividad a áreas institucionales. | Generado / juicio |
| A12 | Información sensible | Copias de seguridad | TI | 3 | 3 | 3 | 9 | Crítico | Permiten recuperar datos y continuidad. | Generado / juicio |
| A13 | Autenticación | Cuentas y credenciales institucionales | TI | 3 | 3 | 3 | 9 | Crítico | Protegen los accesos a sistemas. | Generado / juicio |
| A14 | Servicios | Servicio de Internet y DNS | TI | 2 | 3 | 3 | 8 | Crítico | Permite acceso a servicios externos. | Generado / juicio |
| A15 | Información sensible | Registros de auditoría (logs) | TI | 3 | 3 | 2 | 8 | Crítico | Permiten reconstruir incidentes y cambios. | Generado / juicio |
| A16 | Dispositivos móviles | Portátiles y móviles de acceso autorizado | Docencia | 3 | 2 | 2 | 7 | Alto | Pueden guardar sesiones o documentos. | Generado / juicio |
| A17 | Servicios en la nube | Correo y repositorio documental en nube | Administración | 3 | 3 | 2 | 8 | Crítico | Almacenan comunicaciones y archivos institucionales. | Generado / juicio |

![Diagrama](../evidencias/diagrama_inicial_CEE.png)

### 2. Fundamentos, estándares y controles
ISO/IEC 27001:2022: cláusulas 4 (contexto y alcance), 5 (liderazgo), 6.1.2 (evaluación) y 6.1.3 (tratamiento), 8 (operación), 9 (evaluación del desempeño), 10 (mejora). Se propone un SGSI inicial con inventario, responsables, criterios, riesgos y revisión; no se afirma certificación. ISO/IEC 27002:2022 orienta controles específicos. NIST CSF 2.0: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS), Recover (RC); se aplican mediante políticas, inventario, tratamiento, monitoreo, respuesta y recuperación. CIS Controls v8 IG1 sirve para seleccionar higiene básica de bajo costo; las referencias CIS con guion indican que no se asigna una salvaguarda IG1 específica. La relación es una propuesta del caso, no una equivalencia normativa ni evidencia de implementación.
| Fundamento | Aplicación |
| --- | --- |
| Confidencialidad | Expedientes solo accesibles según funciones. |
| Integridad | Cambios de notas autorizados y registrados. |
| Disponibilidad | SGA operativo durante matrícula y atención. |
| Autenticación | Identidad verificada con cuentas individuales y MFA propuesta. |
| Autorización | Docentes registran notas de sus cursos; Secretaría gestiona expedientes. |
| Trazabilidad | Registro de accesos y cambios de información. |
| No repudio | Aprobaciones vinculadas a identidades y registros protegidos; no se presume firma electrónica. |
| Continuidad | Recuperación del SGA con respaldos y procedimientos alternos. |
| Tipo | Medida | ISO 27002 | NIST | Riesgos |
| --- | --- | --- | --- | --- |
| Física | Control de accesos al servidor y expedientes | 7.2 | PR.AA-06 | R08 |
| Física | UPS y mantenimiento de equipos | 7.11 | PR.PS-03 | R07 |
| Lógica | Copias 3-2-1 aisladas y restauración | 8.13 | PR.DS-11 | R01, R04 |
| Lógica | Antimalware actualizado | 8.7 | PR.PS-05 | R01 |
| Lógica | Parches de sistema y aplicaciones | 8.8 | PR.PS-02 | R06 |
| Lógica | MFA y gestión segura de credenciales | 8.5 | PR.AA-03 | R02 |
| Organizativa | Roles, altas/bajas, mínimo privilegio | 5.15 | PR.AA-05 | R03, R13 |
| Lógica | Registros y alertas de eventos | 8.15 | PR.PS-04 | R09 |
| Lógica | Segmentación por VLAN y aislamiento Wi-Fi | 8.22 | PR.IR-01 | R05 |
| Lógica | Cifrado de datos y comunicaciones | 8.24 | PR.DS-01, PR.DS-02 | R12 |

### 3. Riesgos y priorización
| ID | Activo | Amenaza | Vulnerabilidad | P | I | P×I | Nivel | Tratamiento | Plazo | Origen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | A01/A05 | Ransomware | Respaldos no probados y protección de equipos irregular | 5 | 5 | 25 | Crítico | Mitigar: antimalware actualizado, parches y copias 3-2-1 con restauración | 0–30 días | Generado / juicio |
| R02 | A13/A03 | Phishing y robo de credenciales | MFA ausente y formación insuficiente | 4 | 5 | 20 | Crítico | Mitigar: MFA, capacitación y filtro de correo | 0–30 días | Generado / juicio |
| R03 | A01/A03 | Acceso interno indebido | Permisos demasiado amplios y sin revisión | 4 | 5 | 20 | Crítico | Mitigar: roles por función, mínimo privilegio y revisión trimestral | 0–30 días | Generado / juicio |
| R04 | A12/A01 | Pérdida de datos al restaurar | Copias conectadas y sin pruebas frecuentes | 3 | 5 | 15 | Alto | Mitigar: copia aislada, cifrada y prueba de restauración | 1–3 meses | Generado / juicio |
| R05 | A08/A09 | Movimiento lateral e interceptación Wi-Fi | Invitados no aislados de LAN interna | 4 | 4 | 16 | Crítico | Mitigar: VLAN y SSID separados, ACL y cifrado Wi-Fi | 0–30 días | Generado / juicio |
| R06 | A04/A03 | Ataques a servicios web | Parches atrasados y validación débil | 3 | 5 | 15 | Alto | Mitigar: parches, HTTPS y revisión de desarrollo seguro | 1–3 meses | Generado / juicio |
| R07 | A05/A10 | Falla eléctrica o de hardware | UPS y mantenimiento limitados | 3 | 4 | 12 | Alto | Mitigar: UPS, mantenimiento y recuperación planificada | 1–3 meses | Generado / juicio |
| R08 | A06/A02 | Exposición física de expedientes | Control físico y bloqueo de sesión inconsistentes | 3 | 4 | 12 | Alto | Mitigar: cerradura, registro de visitas y bloqueo de pantalla | 1–3 meses | Generado / juicio |
| R09 | A15/A03 | Incidentes no detectados | Registros incompletos y sin alertas | 3 | 4 | 12 | Alto | Mitigar: centralizar logs, revisar alertas y retención | 1–3 meses | Generado / juicio |
| R10 | A14/A03 | Indisponibilidad de Internet | Proveedor único y sin procedimiento alterno | 3 | 3 | 9 | Moderado | Mitigar/transferir: SLA y procedimiento manual temporal | 3–6 meses | Generado / juicio |
| R11 | A01/A03 | Inyección SQL | Consultas sin parametrización en módulos hipotéticos | 3 | 4 | 12 | Alto | Mitigar: consultas parametrizadas, permisos mínimos y revisión en laboratorio autorizado | 1–3 meses | Generado / juicio |
| R12 | A16 | Pérdida o robo de móvil | Bloqueo y cifrado no uniformes | 2 | 4 | 8 | Moderado | Mitigar: cifrado, bloqueo y revocación de sesiones | 3–6 meses | Generado / juicio |
| R13 | A17 | Exposición por configuración incorrecta | Permisos de enlaces de nube sin revisión | 3 | 4 | 12 | Alto | Mitigar: permisos restringidos, revisión de enlaces y MFA | 1–3 meses | Generado / juicio |

Se priorizan R01 (25), R02 y R03 (20), y R05 (16), porque afectan procesos centrales y pueden prevenirse con medidas que aprovechan recursos existentes. R01: copias aisladas y restauración cierran la brecha de recuperabilidad; antimalware reduce exposición, sin depender solo de rescate. R02: MFA agrega una barrera frente al robo de credenciales, con costo bajo si el proveedor ya lo incluye; la formación complementa, no sustituye, esa barrera. R03: roles y revisión de permisos tienen bajo costo directo frente a la alteración de notas. R05: segmentar con VLAN/ACL y separar el SSID evita el acceso de invitados a recursos internos; requiere planificación del administrador y puede aprovechar equipos compatibles. Los riesgos altos se organizan de 1 a 3 meses; los moderados de 3 a 6 meses. Se propone asignar responsables de TI y dueños de activos, aprobar recursos y revisar el riesgo residual después de implantar controles. No se presume que los tratamientos ya se hayan implementado.

El análisis produjo 17 activos (14 críticos, 2 altos, 1 medios) y 13 riesgos (4 críticos, 7 altos, 2 moderados). R01 es el escenario de mayor nivel (25). El análisis es preliminar y no describe incidentes ocurridos.

## Conclusiones parciales
La prioridad de CEE es mantener accesibles y confiables sus registros académicos. Las copias aisladas y la restauración, el MFA, los permisos por rol y la segregación de invitados constituyen medidas inmediatas compatibles con el escenario. En los siguientes avances deben validarse las decisiones mediante laboratorios controlados y autorizados y revisarse los riesgos residuales; el avance actual no acredita implementación ni certificación.

## Referencias
- Center for Internet Security. (2021). *CIS Critical Security Controls version 8.* https://www.cisecurity.org/controls/v8
- International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection—Information security management systems—Requirements.* https://www.iso.org/standard/27001
- International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection—Information security controls.* https://www.iso.org/standard/75652.html
- Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29).* https://doi.org/10.6028/NIST.CSWP.29

## Anexos
[Inventario](../evidencias/02_inventario_y_clasificacion_activos_cid.md), [diagrama](../evidencias/03_diagrama_general_entorno_inicial.md), [controles y riesgos](../evidencias/04_tablas_controles_y_matriz_riesgos.md), [procedencia](../evidencias/05_registro_procedencia_datos.md).
