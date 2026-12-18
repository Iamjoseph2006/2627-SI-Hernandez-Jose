# Diagrama inicial

Modelo académico, no representa la red real. 🟣 Generado. Líneas continuas: escenario supuesto; líneas discontinuas: controles propuestos. No existen MFA generalizada, separación eficaz de invitados ni copia aislada probada.

```mermaid
flowchart TD
  internet["Internet / DNS"]
  cloud["Correo y documentos en nube"]
  fw["Router / firewall básico"]
  sw["Switch principal / LAN"]
  admin["Dirección / Secretaría / TI"]
  teachers["Docentes y móviles"]
  lab["Estudiantes y laboratorios"]
  wifi["Wi-Fi invitados"]
  server["Servidor / SGA / portal web"]
  db["Base de datos académica"]
  backup["Copias locales"]
  isolated["VLAN + ACL / Wi-Fi aislado"]
  secure["MFA, registros y respaldo aislado"]
  internet --> fw
  internet --> cloud
  fw --> sw
  sw --> admin
  sw --> teachers
  sw --> lab
  sw --> wifi
  sw --> server
  server --> db
  server --> backup
  isolated -.-> sw
  secure -.-> server
  classDef proposed fill:#fff1d6,stroke:#ac6900,stroke-dasharray:5 5
  class isolated,secure proposed
```

![Diagrama](diagrama_inicial_CEE.png)

[Archivo editable Draw.io](diagrama_inicial_CEE.drawio)
