# Qwick Logistics — laboratorio de infraestructura y seguridad

Qwick Logistics es un laboratorio educativo que recorre la construcción y evolución de una infraestructura empresarial: servicios de dominio y archivos, segmentación de red, control de privilegios y monitorización con Wazuh.

El proyecto utiliza una empresa logística ficticia como hilo conductor. Cada versión introduce nuevas necesidades y documenta las decisiones de diseño, la implementación, las pruebas y las limitaciones encontradas. La empresa, su plantilla y el incidente que motiva las mejoras de seguridad forman parte del escenario; las pruebas técnicas se realizaron en el laboratorio.

## Evolución del laboratorio

| Versión | Objetivo | Trabajo documentado |
| --- | --- | --- |
| V1.0 | Fundación de la infraestructura | Active Directory, DNS, DHCP, servidor de archivos, grupos y permisos. |
| V1.1 | Seguridad básica y segmentación | VLAN, routing y ACL en Packet Tracer; restricciones de administración y permisos de archivos en Hyper-V. |
| V1.2 | Monitorización y detección | Despliegue de Wazuh, recogida de eventos Windows, separación de privilegios IT, acceso SOC de lectura e investigación de un intento controlado de inicio de sesión. |

## Guía de lectura

Las bitácoras explican el proceso seguido, incluidos los errores, las correcciones y el resultado de las pruebas. Se recomienda leerlas en este orden:

1. [V1.0 — Fundación de la infraestructura](bitacoras/Bitacora_V1_0_publica.pdf).
2. [V1.1 — Seguridad básica y segmentación](bitacoras/Bitacora_V1_1_publica.pdf).
3. [V1.2, Parte I — Diseño y despliegue inicial](bitacoras/Bitacora_V1_2_Parte_I_publica.pdf).
4. [V1.2, Parte II — Ajustes y validación](bitacoras/Bitacora_V1_2_Parte_II_publica.pdf).

La Parte I de V1.2 presenta el diseño y la implantación inicial. La Parte II reúne los ajustes, la batería de pruebas y el balance de resultados.

## Entornos de trabajo

El laboratorio combina dos entornos complementarios:

| Entorno | Función |
| --- | --- |
| Cisco Packet Tracer | Representación de la red segmentada, routing, ACL y pruebas de conectividad entre zonas. |
| Hyper-V | Ejecución de los servicios Windows, Active Directory, permisos, GPO y Wazuh en máquinas virtuales. |

La red real de Hyper-V es plana (`192.168.10.0/24`). La segmentación por VLAN corresponde al modelo de Packet Tracer. Las bitácoras distinguen las pruebas de red simuladas de las comprobaciones realizadas sobre servicios reales.

En V1.2 se utilizó Wazuh 4.14.10 con manager, indexer y dashboard en un servidor Ubuntu. Se revisó la recepción de eventos de cuatro agentes Windows: SRV-DC01, PC-Admin-01, SRV-FS y MOZOS-ALMACEN. Las pruebas se realizaron por turnos para ajustarse a los recursos del host.

## Archivos de red

La carpeta `red/` conserva los escenarios en formato `.pkt`, que se abren con Cisco Packet Tracer. Los estados anteriores y posteriores permiten seguir los cambios descritos en las bitácoras.

| Archivo | Etapa |
| --- | --- |
| [Red_V1.0.pkt](red/V1.0/Red_V1.0.pkt) | Red inicial de V1.0. |
| [Red_V1.1_preAudit.pkt](red/V1.1/Red_V1.1_preAudit.pkt) | V1.1 antes de la auditoría. |
| [Red_V1.1_postAudit.pkt](red/V1.1/Red_V1.1_postAudit.pkt) | V1.1 después de la auditoría. |
| [Red_V1.2_preMod.pkt](red/V1.2/Red_V1.2_preMod.pkt) | V1.2 antes de las modificaciones de red. |
| [Red_V1.2_postMod.pkt](red/V1.2/Red_V1.2_postMod.pkt) | V1.2 después de las modificaciones de red. |

## Evidencias de V1.2

La carpeta [`evidencias/Wazuh_V1_2/`](evidencias/Wazuh_V1_2/) contiene seis exportaciones JSON de alertas de Wazuh utilizadas en las pruebas. Conservan los campos originales de cada alerta (agente, regla, identificador y registro del evento de Windows, marca de tiempo y mensaje), de modo que pueden contrastarse con las capturas de la bitácora.

| Archivo | Agente | Evento de Windows | Regla de Wazuh |
| --- | --- | --- | --- |
| [dc_4625_86136_wazuh.json](evidencias/Wazuh_V1_2/dc_4625_86136_wazuh.json) | SRV-DC01 | `4625`, registro `86136`: inicio de sesión rechazado (`0xC000015B`, tipo de inicio 2). | `60122`, nivel 5 |
| [dc_4720_creacion_prueba_siem01.json](evidencias/Wazuh_V1_2/dc_4720_creacion_prueba_siem01.json) | SRV-DC01 | `4720`, registro `50678`: creación de la cuenta temporal `prueba.siem01`. | `60109`, nivel 8 |
| [dc_4726_eliminacion_prueba_siem01.json](evidencias/Wazuh_V1_2/dc_4726_eliminacion_prueba_siem01.json) | SRV-DC01 | `4726`, registro `50709`: eliminación de `prueba.siem01`. | `60111`, nivel 8 |
| [pc_admin_4634_recogida.json](evidencias/Wazuh_V1_2/pc_admin_4634_recogida.json) | PC-Admin-01 | `4634`, registro `69395`: cierre de sesión. | `60137`, nivel 3 |
| [srv_fs_4672_recogida.json](evidencias/Wazuh_V1_2/srv_fs_4672_recogida.json) | SRV-FS | `4672`, registro `2358`: privilegios especiales asignados a un inicio de sesión. | `67028`, nivel 3 |
| [mozos_16384_recogida.json](evidencias/Wazuh_V1_2/mozos_16384_recogida.json) | MOZOS-ALMACEN | `16384`, registro `960`: reprogramación del servicio de protección de software. | `60642`, nivel 3 |

El caso principal es el primero: un intento de inicio de sesión rechazado en el DC. La alerta de Wazuh describe el fallo de forma genérica, como usuario desconocido o contraseña incorrecta, pero el código `0xC000015B` del evento original indica que el rechazo se debió a un tipo de inicio de sesión no concedido. La investigación muestra la importancia de contrastar la alerta con el evento original y el contexto de la prueba.

Los dos archivos `4720` y `4726` documentan la creación y eliminación de una cuenta temporal de prueba. Los otros tres son muestras de eventos recibidos de los demás agentes.

## Alcance y limitaciones

Los resultados corresponden a pruebas concretas de un laboratorio educativo. La recogida por turnos acredita las muestras revisadas, sin demostrar conexión continua y simultánea de los cuatro agentes ni cobertura exhaustiva de los canales de Windows.

En Packet Tracer, la respuesta `RST+ACK` de la prueba TCP 1515 acredita el recorrido de ida y retorno permitido; el registro real de agentes Wazuh se comprueba en Hyper-V. La batería de red es representativa.

Las bitácoras identifican la deuda técnica y las comprobaciones abiertas: continuidad de las evaluaciones de DC y FS, intervalo de bloqueo de oficina, vista Endpoints del SOC, causa histórica del fallo de DNS y mejoras de filtrado y endurecimiento de red. V1.2 incorpora monitorización e investigación manual; la respuesta automática queda como una evolución posterior.

## Autoría y uso de ChatGPT

El autor tomó las decisiones de diseño, ejecutó los cambios y validó los resultados en el laboratorio. ChatGPT se utilizó como apoyo para la redacción y revisión documental, la preparación de consultas y el contraste de resultados. Las sugerencias se contrastaron con el entorno antes de considerarlas evidencia.

| Documento | Redacción y apoyo |
| --- | --- |
| V1.0 | Redactada por el autor. |
| V1.1 | Redactada parcialmente por el autor; durante esta versión comenzó a utilizar la ayuda de ChatGPT. |
| V1.2, Parte I | Redacción asistida por ChatGPT a partir del trabajo y las evidencias del autor. |
| V1.2, Parte II | Redacción asistida por ChatGPT a partir del trabajo y las evidencias del autor. |

## Licencia

Las aportaciones originales de este proyecto se distribuyen bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Se permite compartir y adaptar el material, incluso con fines comerciales, dando crédito, enlazando la licencia e indicando los cambios realizados.

Consulta el [aviso de licencia](LICENSE.md). El software, las marcas y los contenidos de terceros conservan sus propios términos.
