# 1. El laboratorio y la jornada

## 1.1. Objetivos y recorridos

Cada empresa trabaja con su kit y hasta dos integrantes. Al finalizar podrá comprobar un uplink del AM102 en el gateway y en ThingsBoard, y un uplink del LT22222 en Datacake. Sólo se usan los relés del LT; sus controles se ensayan con sus indicadores incorporados, comparando los comandos de la plantilla con el manual y el firmware de su equipo antes de enviarlos.

**LNS** significa *LoRaWAN Network Server*. En esta guía lo llamaremos **servidor de red o NS**, como en la interfaz de Milesight. El gateway recibe las tramas por radio; el NS gestiona la incorporación y las sesiones de los dispositivos. Una plataforma de aplicación presenta las mediciones al usuario.

AM102 → UG56 (NS embebido) → Node-RED → ThingsBoard.

LT22222 → UG56 (Semtech UDP) → Datacake (NS + plantilla).

Milesight Development Platform se usa para administrar el UG56. No se activa su NS cloud en esta práctica. El AM102 se registra sólo en el NS local; el LT22222, sólo en Datacake. El reenvío múltiple puede entregar tramas a ambos NS, pero cada uno procesa las sesiones de sus propios dispositivos.

**Alcance del flujo:** sólo uplinks del AM102, sin Dashboard de Node-RED, sin RPC y sin comandos hacia los sensores. El join OTAA y las respuestas del protocolo LoRaWAN siguen funcionando normalmente; “sólo uplinks” se refiere a esta aplicación Node-RED.

**Orden práctico:** configurar gateway y radio, registrar cada equipo, comprobar su join y primer uplink, y finalmente comprobar la plataforma de destino. En Lab 1 no se abre el kit ni se configura ningún UG56.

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
| 14:45–15:45 | Lab 3: AM102, flujo de uplinks y visualización en ThingsBoard. |
| 15:45–16:15 | Descanso y café. |
| 16:15–17:30 | Lab 4: LT22222 en Datacake, plantilla y controles verificados. |
| 17:30–17:40 | Evidencias, conclusiones y cierre. |

## 1.3. Datos de la empresa

Empresa: *Por completar*

Participante 1: *Por completar*

Participante 2 (opcional): *Por completar*

Fecha: *Por completar*

**Antes de continuar: Compruebe la combinación UG56 + dos NS y los controles de la plantilla Datacake con sus propias cuentas y firmware siguiendo las verificaciones de esta guía. No sustituya AU915 por US915 si su cuenta no muestra la región necesaria.**
