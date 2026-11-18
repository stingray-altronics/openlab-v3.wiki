# 1. Arquitectura y preparación del taller

## 1.1. Objetivos y recorridos

Cada empresa trabaja con su kit y hasta dos integrantes. Al finalizar podrá comprobar un uplink del AM102 en el gateway y en ThingsBoard, y un uplink del LT22222 en Datacake. Sólo se usan los relés del LT; sus controles se ensayan con sus indicadores incorporados, comparando los comandos de la plantilla con el manual y el firmware de su equipo antes de enviarlos.

**LNS** significa *LoRaWAN Network Server*. En esta guía lo llamaremos **servidor de red o NS**, como en la interfaz de Milesight. El gateway recibe las tramas por radio; el NS gestiona la incorporación y las sesiones de los dispositivos. Una plataforma de aplicación presenta las mediciones al usuario.

![arquitectura-v3](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/arquitectura-v3.png)

Milesight Development Platform se usa para administrar el UG56. No se activa su NS cloud en esta práctica. El AM102 se registra sólo en el NS local; el LT22222, sólo en Datacake. El reenvío múltiple puede entregar tramas a ambos NS, pero cada uno procesa las sesiones de sus propios dispositivos.

**Alcance del flujo:** uplinks genéricos (AM102 en esta práctica), sin Dashboard de Node-RED, sin RPC y sin comandos hacia los sensores. El join OTAA y las respuestas del protocolo LoRaWAN siguen funcionando normalmente; “sólo uplinks” se refiere a esta aplicación Node-RED.

**Orden práctico:** configurar UG56, gestión Milesight y VPN; configurar AM102 y registrarlo en el NS local; configurar sólo el LT; añadir gateway y LT a Datacake, probar relés y finalizar con Node-RED hacia ThingsBoard. En Lab 1 no se abre el kit ni se configura ningún UG56.

## 1.2. Programa del día

| Horario | Actividad |
|:---|:---|
| 08:45–09:00 | Inicio, claves de acceso y cuentas de las plataformas. |
| 09:00–10:15 | Lab 1: teoría, arquitectura y parámetros regionales. |
| 10:15–10:30 | Recarga: café, Game IOTK y espacio Teltonika. |
| 10:30–10:45 | Demostración 1: medición IoT y NB-IoT en la nube. |
| 10:45–13:00 | Lab 2: kits, UG56, Internet, gestión Milesight y registro de equipos. |
| 13:00–14:30 | Almuerzo. |
| 14:30–14:45 | Demostración 2: ThingsBoard Energy. |
| 14:45–15:45 | Lab 3: gateway y LT22222 en Datacake; prueba de relés. |
| 15:45–16:15 | Descanso y café. |
| 16:15–17:30 | Lab 4: Node-RED, uplinks y visualización en ThingsBoard. |
| 17:30–17:40 | Evidencias, conclusiones y cierre. |

## 1.3. Datos de la empresa

Empresa: *Por completar*

Participante 1: *Por completar*

Participante 2 (opcional): *Por completar*

Fecha: *Por completar*

**Antes de continuar: Compruebe la combinación UG56 + dos NS y los controles de la plantilla Datacake con sus propias cuentas y firmware siguiendo las verificaciones de esta guía. No sustituya AU915 por US915 si su cuenta no muestra la región necesaria.**

## 1.4. Abrir e identificar el kit en Lab 2

Prepare su UG56, antenas, alimentación, Ethernet, AM102 y LT22222, además de un PC con terminal serie, el cable USB–TTL/programación compatible y un teléfono NFC con ToolBox. Conecte las antenas antes de energizar. El LT se prueba sin cargas ni circuitos externos conectados a sus salidas.

Necesita Internet, acceso a las cuentas ThingsBoard, Datacake y Milesight Development Platform, credenciales de sus equipos, claves OTAA y el archivo de flujo incluido en el paquete. Utilice sus propios accesos.

| Dato                            | Valor                           |
|:--------------------------------|:--------------------------------|
| IP web del UG56                 | *Por completar*                 |
| Firmware UG56                   | *Por completar*                 |
| Servidor UDP Datacake / puertos | *Por completar*                 |
| ThingsBoard web                 | <https://altronics.app/pwa>     |
| MQTT ThingsBoard                | `altronics.app:8883`            |
| Plan y canales                  | AU915 / 8–15 (segunda subbanda) |
| Clase AM102 / LT22222           | A / C                           |

| Equipo  | DevEUI          | Registro      |
|:--------|:----------------|:--------------|
| AM102   | *Por completar* | NS local UG56 |
| LT22222 | *Por completar* | NS Datacake   |

**Comprobación: Kit identificado y ficha iniciada. Continúe con acceso e Internet en la sección 2.1; después continúe con firmware y gestión Milesight en las secciones 2.2 y 2.3.**
