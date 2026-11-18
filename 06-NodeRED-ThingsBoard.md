# 6. Node-RED hacia ThingsBoard

## 6.1. Crear el gateway lógico en ThingsBoard

1.  Abrir <https://altronics.app/pwa> con su cuenta y permisos para crear dispositivos. Entrar en **Devices** (o **Entities \> Devices**, según el menú disponible).

2.  Añadir un dispositivo con nombre de empresa y UG56. Habilitar **Is gateway**: este gateway lógico publicará las mediciones de varios AM102 mediante la Gateway API.

3.  Abrir sus credenciales y copiar el **Access Token** del gateway. Se utilizará como usuario del broker MQTT de ThingsBoard. No usar la contraseña de acceso a la web.

4.  Tras configurar Node-RED, buscar el dispositivo hijo `<deviceName>-<DEV_EUI>` (DevEUI en mayúsculas) y abrir su **Latest telemetry**. Las mediciones pertenecen al hijo, no al gateway.

## 6.2. Qué hace el flujo incluido

Archivo: [OpenLab-v3-AM102-uplinks.json](https://raw.githubusercontent.com/stingray-altronics/openlab-v3/main/flows/OpenLab-v3-AM102-uplinks.json). Se importa en Node-RED instalado en el UG56 y utiliza el nodo nativo Milesight LoRa Input y nodos estándar de Node-RED.

    LoRa Input -> Uplinks a ThingsBoard -> MQTT Out
                             |                  |
                             +-> Debug          +-> ThingsBoard

LoRa Input  
Recibe uplinks del NS embebido; con DevEUI vacío permite recibir todos sus dispositivos.

Function  
Valida identidad, toma las mediciones escalares del objeto decodificado y prepara la telemetría por dispositivo para la Gateway API.

MQTT Out  
Publica en ThingsBoard con QoS 1 y sin retener el mensaje.

Debug y Catch  
Muestran la telemetría preparada, motivos de omisión o errores de procesamiento.

MQTT permite que un emisor publique datos en una dirección lógica llamada *topic*. El broker entrega esos mensajes a los clientes suscritos. Aquí LoRa Input recibe directamente del NS embebido y MQTT Out publica en ThingsBoard; no se configura un broker MQTT local en el flujo.

JSON expresa los datos mediante pares nombre/valor, por ejemplo `{"temperature":25.3}`. Las comillas identifican nombres y textos; `25.3` es un número, mientras que `"25.3"` es texto. El flujo conserva números finitos, texto y booleanos sin convertir sus tipos.

## 6.3. Importar y configurar el flujo

1.  Abrir Node-RED desde la web del UG56. En el menú, elegir **Import**, seleccionar el archivo JSON incluido en el paquete e importar en una pestaña nueva. Configurar antes de pulsar Deploy.

2.  Abrir **Uplinks del NS local** (LoRa Input). Dejar DevEUI vacío para recibir todos los equipos del NS; no escribir `+`. Mantener el NS embebido habilitado y el codec AM102 asignado. No configurar aplicación ni topic en este nodo.

3.  Abrir **ThingsBoard - editar token** y editar su broker. Servidor `altronics.app`, puerto `8883`, MQTT 3.1.1, TLS habilitado. En Security pegar el token del gateway lógico como usuario; dejar password vacío.

4.  Abrir la configuración TLS. Para la conexión a altronics.app utilizada en esta guía, no cargar certificado ni clave de cliente y mantener desmarcada la verificación del certificado del servidor. El nombre de servidor es `altronics.app`. Esta opción cifra el tráfico, pero no verifica la identidad del servidor.

5.  Mantener el topic de salida `v1/gateway/telemetry`, QoS 1 y Retain desactivado. Guardar los nodos y pulsar **Deploy**.

6.  Revisar que MQTT Out muestra conexión con ThingsBoard. Esperar el siguiente reporte del AM102 y abrir la pestaña Debug.

Las credenciales no están incluidas en el flujo. Cada equipo se identifica con deviceName de msg.object y el DevEUI completo en mayúsculas (ejemplo: CT101-0102030405060708). Se acepta DeviceName como alias; sin nombre se usa LoRaWAN. Cambiar el nombre crea otro hijo en ThingsBoard; el historial anterior no se migra. Registrar cada equipo y su codec en el NS; no duplicar el flujo.

## 6.4. Lecturas, históricos y dashboard ThingsBoard

**Referencia de acceso local (no utilizada por este flujo):** broker `127.0.0.1:1883`, sin TLS. En **Security**, introducir usuario `USUARIO_LOCAL` y contraseña `CLAVE_LOCAL`.

LoRa Input debe proporcionar msg.object como objeto o texto JSON válido. El formateador publica todos los campos escalares de msg.object: números finitos, booleanos y texto, conservando sus nombres y tipos. Excluye identificadores y campos conocidos de credenciales; omite null, objetos y arreglos. Revisar el decoder para no incluir secretos en otros campos. DevEUI debe ser hexadecimal de 16 caracteres, en el mensaje o en object; alias contradictorios se rechazan. No decodifica base64. Los paquetes con history se omiten completos.

Ejemplo con deviceName igual a AM102, listo para ThingsBoard:

    {
      "AM102-0102030405060708": [{
        "ts": 1793188800000,
        "values": {"temperature": 25.3, "humidity": 39,
                   "battery": 99}
      }]
    }

`ts` es tiempo Unix en milisegundos. Se utiliza `time` o `gatewayTime` si contiene una fecha válida con zona horaria; si falta, se usa la hora de recepción de Node-RED. Por eso hay que sincronizar la hora del gateway.

**Históricos:** cualquier paquete con `history` en el mensaje o en `object` se omite completo y se envía a diagnóstico, incluso si también contiene mediciones. Así no se presenta una lectura recuperada como actual. Esta edición no realiza importación histórica, almacenamiento persistente ni recuperación garantizada durante cortes de Internet. QoS 1 tampoco elimina por sí solo posibles duplicados.

**Crear una vista sencilla en ThingsBoard:**

1.  En **Dashboards**, crear un dashboard y entrar en edición.

2.  Crear un alias de entidad que seleccione el dispositivo AM102 de su empresa. Añadir un widget de último valor para `temperature` y otro para `humidity`.

3.  Elegir el alias como fuente y añadir las claves desde la telemetría disponible. Indicar unidades: grados Celsius y porcentaje. Opcionalmente añadir batería y una gráfica de temperatura.

4.  Guardar y esperar otro reporte. Comparar con Latest telemetry y con el NS. La pantalla del sensor puede refrescarse a un ritmo distinto del uplink.

**Evidencias de cierre:**

- UG56 conectado a Milesight Development Platform.

- Un reporte AM102 coincidente en NS local, Debug y ThingsBoard.

- Un reporte LT decodificado en Datacake.

- Indicador y estado posterior coherentes en las pruebas de control.

- Explicar qué equipo administra cada NS y por qué el LT no pasa por Node-RED:

*Anote su explicación.*

No incluir claves OTAA, tokens ni contraseñas en las capturas de evidencia.

# Diagnóstico rápido

| Síntoma | Comprobación siguiente |
|:---|:---|
| UG56 no abre | Alimentación, IP y red del PC; probar acceso por el AP. |
| Milesight offline | Internet, DNS, hora, SN, cuenta y gestión habilitada. |
| AM102 no ingresa | Región y canales coincidentes, OTAA, DevEUI y claves en el NS local. |
| Uplink sin objeto | Codec AM102 asignado; el flujo no interpreta base64. |
| LoRa Input sin datos | NS embebido habilitado, sensor incorporado y DevEUI del nodo vacío o correcto. |
| Entrada sin object | Codec AM102 asignado en el NS; revisar el Debug completo y esperar otro uplink. |
| Mensaje omitido | Leer motivo en Debug: identidad, falta de mediciones escalares, paquete retained o history. |
| ThingsBoard desconectado | Internet, DNS, puerto 8883, TLS y token del gateway lógico como usuario. |
| Debug con datos, TB vacío | Token del gateway e Is gateway, Latest telemetry del hijo deviceName-DevEUI y ventana temporal/hora. |
| Datacake gateway offline | Gateway EUI, servidor/puertos del workspace, salida UDP y destino Semtech habilitado. |
| LT no ingresa | AU915/segunda subbanda, claves y Clase C coherentes; reiniciar tras el alta. |
| LT recibe datos sin campos | Modelo de plantilla, firmware y formato de payload compatibles. |
| Control no cambia salida | Comando y puerto verificados, sesión activa, Clase C, indicador y uplink nuevo. |

**Antes de cambiar algo:** identificar la última etapa que sí funciona. Si el NS no recibe el uplink, editar ThingsBoard no resolverá el enlace de radio. Si el indicador cambia pero el dashboard no, comprobar primero la fecha del último estado recibido.

# Referencias

Las rutas de menú pueden variar entre revisiones. Consultar el manual correspondiente al firmware instalado. El material se elaboró el 29 de octubre de 2026; compruebe el funcionamiento con sus propias cuentas y equipos mediante las evidencias de cada ejercicio.

1.  [Milesight UG56 User Guide](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf): acceso, múltiples destinos, NS embebido, VPN y gestión.

2.  [Milesight: conectar un gateway a Development Platform](https://support.milesight-iot.com/support/solutions/articles/73000643575-connect-milesight-gateway-to-milesight-development-platform).

3.  [Milesight ToolBox App User Guide](https://resource.milesight.com/milesight/iot/document/milesight-toolbox-app-user-guide-en.pdf): NFC y Batch Join.

4.  [Dragino LT-22222-L User Manual](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/): consola, alimentación, radio y salidas.

5.  [Datacake: NS integrado y regiones disponibles](https://datacake.co/lorawan-network-server).

6.  [Datacake: registrar gateways](https://docs.datacake.de/datacake-lns/gateways).

7.  [Datacake: dispositivos y plantillas](https://docs.datacake.de/datacake-lns/devices).

8.  [Datacake: downlinks y envío de comandos](https://docs.datacake.de/lorawan/downlinks).

9.  [ThingsBoard MQTT Gateway API](https://thingsboard.io/docs/reference/gateway-api/telemetry/): autenticación y telemetría.
