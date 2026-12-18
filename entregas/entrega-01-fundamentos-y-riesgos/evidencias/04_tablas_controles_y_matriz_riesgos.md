# Controles y riesgos

## Fundamentos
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

## Estándares
ISO/IEC 27001:2022: cláusulas 4 (contexto y alcance), 5 (liderazgo), 6.1.2 (evaluación) y 6.1.3 (tratamiento), 8 (operación), 9 (evaluación del desempeño), 10 (mejora). Se propone un SGSI inicial con inventario, responsables, criterios, riesgos y revisión; no se afirma certificación. ISO/IEC 27002:2022 orienta controles específicos. NIST CSF 2.0: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS), Recover (RC); se aplican mediante políticas, inventario, tratamiento, monitoreo, respuesta y recuperación. CIS Controls v8 IG1 sirve para seleccionar higiene básica de bajo costo; las referencias CIS con guion indican que no se asigna una salvaguarda IG1 específica. La relación es una propuesta del caso, no una equivalencia normativa ni evidencia de implementación.

## Diez medidas
| Tipo | Medida | ISO 27002 | NIST CSF 2.0 | Riesgos |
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

## Relación activo–amenaza–vulnerabilidad–impacto–control
| Riesgo | Activo | Amenaza | Vulnerabilidad | Impacto | ISO 27002 | NIST CSF 2.0 | CIS v8 IG1 | Origen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | A01/A05 | Ransomware | Respaldos no probados y protección de equipos irregular | Cifrado e indisponibilidad del SGA | 8.7, 8.13 | PR.DS-11 | 10.1, 11.2, 11.4 | Generado / juicio |
| R02 | A13/A03 | Phishing y robo de credenciales | MFA ausente y formación insuficiente | Suplantación y modificación de expedientes | 8.5, 6.3 | PR.AA-03, PR.AT-01 | 6.3, 6.5, 14.2 | Generado / juicio |
| R03 | A01/A03 | Acceso interno indebido | Permisos demasiado amplios y sin revisión | Alteración de notas y fuga de datos | 5.15, 5.18 | PR.AA-05 | 6.1, 6.2 | Generado / juicio |
| R04 | A12/A01 | Pérdida de datos al restaurar | Copias conectadas y sin pruebas frecuentes | Imposibilidad de recuperar información | 8.13 | PR.DS-11 | 11.2, 11.4 | Generado / juicio |
| R05 | A08/A09 | Movimiento lateral e interceptación Wi-Fi | Invitados no aislados de LAN interna | Acceso a recursos administrativos | 8.20, 8.22 | PR.IR-01 | 4.1, 12.1 | Generado / juicio |
| R06 | A04/A03 | Ataques a servicios web | Parches atrasados y validación débil | Exposición, alteración o interrupción del portal | 8.8, 8.28 | PR.PS-02, PR.PS-06 | 7.3, 7.4 | Generado / juicio |
| R07 | A05/A10 | Falla eléctrica o de hardware | UPS y mantenimiento limitados | Interrupción de servicios académicos | 7.11 | PR.PS-03 | — | Generado / juicio |
| R08 | A06/A02 | Exposición física de expedientes | Control físico y bloqueo de sesión inconsistentes | Consulta o sustracción de información | 7.2, 7.7 | PR.AA-06 | 4.3 | Generado / juicio |
| R09 | A15/A03 | Incidentes no detectados | Registros incompletos y sin alertas | Demora de contención y baja trazabilidad | 8.15 | PR.PS-04 | 8.2 | Generado / juicio |
| R10 | A14/A03 | Indisponibilidad de Internet | Proveedor único y sin procedimiento alterno | Interrupción parcial de atención externa | 5.22 | PR.IR-03 | — | Generado / juicio |
| R11 | A01/A03 | Inyección SQL | Consultas sin parametrización en módulos hipotéticos | Lectura o alteración de registros | 8.28 | PR.PS-06 | — | Generado / juicio |
| R12 | A16 | Pérdida o robo de móvil | Bloqueo y cifrado no uniformes | Acceso a sesiones o documentos | 8.1, 8.24 | PR.DS-01 | 3.6, 4.3 | Generado / juicio |
| R13 | A17 | Exposición por configuración incorrecta | Permisos de enlaces de nube sin revisión | Divulgación de documentos institucionales | 5.15, 5.23 | PR.AA-05 | 6.1, 6.2 | Generado / juicio |

## Perfiles
| Perfil | Motivación | Riesgos |
| --- | --- | --- |
| Interno negligente | Error o descuido | R02, R13 |
| Interno malintencionado | Abuso de acceso otorgado | R03 |
| Atacante externo | Acceso no autorizado | R05, R06 |
| Ciberdelincuente | Extorsión o robo de información | R01, R02 |
| Bot automatizado | Intentos masivos contra servicios expuestos | R06, R11 |
| Competidor desleal | Obtención de información privada | R03, R13 |
| Oportunista | Aprovecha equipos o sesiones desatendidos | R08, R12 |

## Matriz 5×5
P: 1 muy baja, 2 baja, 3 posible, 4 alta, 5 muy alta. I: 1 insignificante, 2 menor, 3 moderado, 4 mayor, 5 crítico. NR = P×I. Bajo 1–4, moderado 5–9, alto 10–15, crítico 16–25.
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

## Justificación de probabilidad e impacto
| ID | Justificación conjunta |
| --- | --- |
| R01 | Exposición diaria en equipos y protección irregular; paralizaría matrículas y notas. |
| R02 | Correo de uso diario sin segunda verificación; una cuenta privilegiada puede alterar registros. |
| R03 | Muchos usuarios con permisos amplios; notas y expedientes son críticos. |
| R04 | La recuperación es eventual; copias defectuosas podrían impedir toda restauración. |
| R05 | Acceso frecuente de invitados; la red plana facilita alcanzar recursos internos. |
| R06 | Portal expuesto a Internet; una falla podría alcanzar datos y servicios esenciales. |
| R07 | Cortes y fallas son plausibles; detendrían temporalmente los servicios. |
| R08 | Hay circulación de usuarios; la exposición afecta privacidad y trámites. |
| R09 | Los cambios ocurren diariamente; sin evidencia aumenta el tiempo de recuperación. |
| R10 | Una falla del proveedor es plausible; la operación local puede continuar parcialmente. |
| R11 | La exposición depende de módulos de entrada; la alteración puede comprometer registros. |
| R12 | La pérdida es menos frecuente; una sesión activa podría dar acceso a archivos. |
| R13 | Compartir archivos es habitual; una configuración incorrecta puede exponer documentos. |

## Mapa de calor 5×5
| P\I | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 5 | 5  | 10  | 15  | 20  | 25 R01 |
| 4 | 4  | 8  | 12  | 16 R05 | 20 R02, R03 |
| 3 | 3  | 6  | 9 R10 | 12 R07, R08, R09, R11, R13 | 15 R04, R06 |
| 2 | 2  | 4  | 6  | 8 R12 | 10  |
| 1 | 1  | 2  | 3  | 4  | 5  |

![Mapa de calor](mapa_calor.png)

## Priorización y tratamiento
Se priorizan R01 (25), R02 y R03 (20), y R05 (16), porque afectan procesos centrales y pueden prevenirse con medidas que aprovechan recursos existentes. R01: copias aisladas y restauración cierran la brecha de recuperabilidad; antimalware reduce exposición, sin depender solo de rescate. R02: MFA agrega una barrera frente al robo de credenciales, con costo bajo si el proveedor ya lo incluye; la formación complementa, no sustituye, esa barrera. R03: roles y revisión de permisos tienen bajo costo directo frente a la alteración de notas. R05: segmentar con VLAN/ACL y separar el SSID evita el acceso de invitados a recursos internos; requiere planificación del administrador y puede aprovechar equipos compatibles. Los riesgos altos se organizan de 1 a 3 meses; los moderados de 3 a 6 meses. Se propone asignar responsables de TI y dueños de activos, aprobar recursos y revisar el riesgo residual después de implantar controles. No se presume que los tratamientos ya se hayan implementado.

## Referencias
- Center for Internet Security. (2021). *CIS Critical Security Controls version 8.* https://www.cisecurity.org/controls/v8
- International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection—Information security management systems—Requirements.* https://www.iso.org/standard/27001
- International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection—Information security controls.* https://www.iso.org/standard/75652.html
- Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29).* https://doi.org/10.6028/NIST.CSWP.29