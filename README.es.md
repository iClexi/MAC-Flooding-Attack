[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">Aprendizaje de direcciones MAC y seguridad de puertos</h1>

Anota cuántos equipos legítimos comparten cada puerto de acceso. Compara las direcciones aprendidas con el límite configurado y el contador de infracciones.

Revisé las capturas que ya acompañaban a este laboratorio. Las observaciones corresponden al material original. La revisión del 27 de diciembre de 2026 no incluyó tráfico en vivo.

## 1. Leer la política guardada para el puerto de acceso

En la configuración de `GigabitEthernet0/1` identifiqué el máximo de una dirección y la acción `shutdown`. Antes de interpretar el registro, anoté ambos valores junto al nombre de la interfaz.

![Leer la política guardada para el puerto de acceso](images/mitigation_port_security.png)

## 2. Relacionar el evento con el estado de la interfaz

El registro identifica `PSECURE_VIOLATION` en el mismo puerto y muestra la transición a `err-disable` y después a `down`. La dirección se ha ocultado. Falta documentar la recuperación del equipo autorizado y el contador posterior.

![Relacionar el evento con el estado de la interfaz](images/verification/port-event.png)

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- |
| Equipos autorizados | | | |
| Direcciones aprendidas | | | |
| Contador de infracciones | | | |
| Estado de interfaz | | | |

Un teléfono y una computadora en el mismo puerto necesitan una referencia distinta a la de una estación sola. Anota también los equipos de virtualización autorizados.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/26-x/configuration_guide/sec/b_26x_sec_9400_cg/port_security.html)

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.
