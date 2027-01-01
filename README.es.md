[English](README.md) &nbsp; / &nbsp; **Español**

# MAC Flooding · Tabla de direcciones y Port Security

La tabla de la VLAN 1 tenía tres direcciones dinámicas en la primera lectura y 23 442 en la segunda. A continuación se muestra el cambio de la tabla, la configuración del puerto Gi0/1 y el registro que explica por qué se deshabilitó el enlace.

> Práctica en una red virtual aislada. Las capturas y los resultados pertenecen al laboratorio original. Los identificadores se han omitido en los ejemplos que los contenían.

## Objetivo del laboratorio

Observar el crecimiento de la tabla de direcciones MAC de un conmutador de capa 2. Después de aplicar Port Security, buscar una violación registrada en el mismo puerto al que se asignó el límite.

## Topología de laboratorio

El diagrama identifica el puerto que se siguió desde la configuración hasta los eventos de la consola. Se omiten los datos identificativos de la imagen original.

```text
Kali (eth0) ----- Gi0/1 [SW-1]
                          |
                        VLAN 1
```

| Elemento | Qué se revisó |
| --- | --- |
| VLAN 1 | Recuento de direcciones dinámicas y estáticas. |
| Gi0/1 | Modo de acceso, máximo permitido y acción ante una violación. |
| Consola del switch | Causa registrada y transición de estado de la interfaz. |

## Flujo del laboratorio

### 1. Estado inicial del switch

Antes de iniciar el ataque, se verifica el conteo de entradas MAC en el switch:

```cisco
show mac address-table count
```

![VLAN 1 con tres direcciones dinámicas y ninguna estática](images/mac_table_before_attack.png)

El encabezado `Mac Entries for Vlan 1` delimita la lectura. En la primera captura, `Dynamic Address Count` y `Total Mac Addresses` muestran el mismo valor porque el contador de direcciones estáticas está en cero.

### 2. Verificación del incremento de direcciones MAC

Luego de iniciar el ataque, el switch muestra un aumento significativo en el conteo de direcciones MAC dinámicas aprendidas:

```cisco
show mac address-table count
```

![Recuento de 23 442 direcciones dinámicas en la misma VLAN](images/mac_table_after_attack.png)

| Campo | Primera lectura | Segunda lectura |
| --- | --- | --- |
| `Dynamic Address Count` | 3 | 23442 |
| `Static Address Count` | 0 | 0 |
| `Total Mac Addresses` | 3 | 23442 |

La diferencia es de 23 439 entradas dinámicas. Las dos capturas permiten calcular la variación, pero no el ritmo de aprendizaje por segundo ni el tiempo exacto que duró el evento.

La línea `Total Mac Address Space Available` se muestra aparte del contador de la VLAN. Para saber si la tabla se agotó habría que comprobar la capacidad efectiva del equipo y la evolución de las entradas.

### 3. Aplicación de la contramedida

En el puerto conectado a Kali se configura **Port Security** con un máximo de una dirección MAC, aprendizaje sticky y acción de violación en modo shutdown:

```cisco
enable
configure terminal
interface gigabitEthernet0/1
description HACIA-KALI-ATACANTE
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
switchport port-security mac-address sticky
exit
end
write memory
```

![Configuración de Port Security en GigabitEthernet0/1 e inicio del guardado en el switch](images/mitigation_port_security.png)

En la configuración de `GigabitEthernet0/1` identifiqué el máximo de una dirección y la acción `shutdown`. Antes de interpretar el registro, anoté ambos valores junto al nombre de la interfaz.

## Contramedida aplicada

La mitigación utilizada en este laboratorio fue **Port Security** sobre el puerto del atacante. Los elementos clave fueron:

- `switchport mode access` configura el puerto para un equipo de acceso.
- `switchport port-security maximum 1`: permite solo una MAC en el puerto.
- `switchport port-security mac-address sticky` conserva la dirección segura aprendida. Su identidad se compara con el inventario del equipo autorizado.
- `switchport port-security violation shutdown` deja la interfaz en estado de error cuando se produce una violación.

El máximo de una dirección corresponde al diseño de esta práctica. La cantidad de entradas de toda la VLAN y el límite de una sola interfaz son magnitudes diferentes.

## Evidencia de la violación de seguridad

### 4. Leer el registro del switch

Consulta propuesta en los apuntes para revisar el registro. La captura recoge los mensajes del switch.

```cisco
show logging
```

![Mensajes de Port Security en Gi0/1 y cambio de estado del enlace](images/verification/port-event.png)

El registro identifica `PSECURE_VIOLATION` en el mismo puerto y muestra la transición a `err-disable` y después a `down`. La dirección se ha ocultado. Falta documentar la recuperación del equipo autorizado y el contador posterior.

### 5. Ordenar los eventos

| Hora de la consola | Mensaje | Qué permite comprobar |
| --- | --- | --- |
| 21:21:47.229 | `ERR_DISABLE` | El switch identifica una violación de seguridad en Gi0/1. |
| 21:21:47.234 | `PSECURE_VIOLATION` | Se registra el puerto afectado. La MAC está oculta. |
| 21:21:48.235 | `LINEPROTO` | El protocolo de línea pasa a `down`. |
| 21:21:49.252 | `LINK` | La interfaz aparece en estado `down`. |

## Conclusión

El incremento se observó en el contador de la VLAN 1. La respuesta de Port Security se comprobó después en el registro de Gi0/1. La última captura acredita la deshabilitación del puerto. Para completar la recuperación falta documentar el retorno del dispositivo autorizado y una lectura posterior de los contadores.

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- | --- |
| Equipos autorizados | | | |
| Direcciones aprendidas | | | |
| Contador de infracciones | | | |
| Estado de interfaz | | | |

Un teléfono y una computadora en el mismo puerto necesitan una referencia distinta a la de una estación sola. Anota también los equipos de virtualización autorizados.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/26-x/configuration_guide/sec/b_26x_sec_9400_cg/port_security.html)

---

[Licencia MIT](LICENSE) · [Traducción al español](docs/LICENSE.es.md)
