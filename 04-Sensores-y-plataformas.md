# 4. Sensores y plataformas

## 4.1. AM102: configuración con ToolBox

1.  Abrir Milesight ToolBox en un teléfono con NFC habilitado. Leer el AM102 acercando el teléfono al sensor y comprobar modelo y firmware. Autenticarse con la contraseña del equipo.

2.  En **Settings \> Network**, comprobar OTAA y AU915. Si el modelo no permite esa región, verificar la variante regional del dispositivo en su etiqueta y manual antes de continuar.

3.  Copiar digitalmente DevEUI, AppEUI/JoinEUI y AppKey propios. Seleccionar canales 8–15 / segunda subbanda y escribir la configuración por NFC.

4.  Revisar **Reporting Interval** en los ajustes generales; configurar 1 minuto (60 segundos), respetando la unidad que muestre la aplicación. Volver a leer para confirmar que se guardó.

5.  Dar de alta el sensor por uno de los dos métodos siguientes. Después activarlo o reiniciarlo desde ToolBox para iniciar la incorporación.

### Opción A: alta manual en el NS local

En la web UG56 abrir **Network Server \> Device \> Add**. Usar un nombre por empresa, seleccionar la aplicación local y OTAA, pegar DevEUI y AppKey y completar AppEUI/JoinEUI si lo solicita. Conservar Clase A y asignar el codec AM102. Guardar y verificar el DevEUI del registro creado. No cambiar las claves del equipo sólo para registrarlo.

### Opción B: ToolBox Batch Join

Requiere la función compatible: UG56 con firmware 56.0.0.9 o posterior, ToolBox 2.1.5 o posterior, NS local habilitado y AP Wi-Fi del gateway disponible.

1.  En **Join Network** o **More \> Batch Join**, pulsar **Add**, elegir NFC y leer el sensor. Revisar los datos OTAA.

2.  Pulsar **Connect**, conectar el teléfono al AP del UG56 y volver a ToolBox.

3.  Seleccionar el dispositivo y usar **Send to Gateway**; consultar **Join Status**. En el NS revisar aplicación, DevEUI y codec del registro creado. No duplicar el alta manual.

### Comprobar después de conectar el AM102

Filtrar **Network Server \> Packets** por su DevEUI. Confirmar join y un uplink reciente con temperatura, humedad y batería en el objeto decodificado. Un registro enviado por ToolBox no demuestra todavía comunicación por radio. **Comprobación: AM102 incorporado al NS local con datos decodificados. Si sólo aparece base64 en `data`, revisar codec antes de importar el flujo.**

## 4.2. Crear el gateway lógico en ThingsBoard

1.  Abrir <https://altronics.app/pwa> con su cuenta y permisos para crear dispositivos. Entrar en **Devices** (o **Entities \> Devices**, según el menú disponible).

2.  Añadir un dispositivo con nombre de empresa y UG56. Habilitar **Is gateway**: este gateway lógico publicará las mediciones de varios AM102 mediante la Gateway API.

3.  Abrir sus credenciales y copiar el **Access Token** del gateway. Se utilizará como usuario del broker MQTT de ThingsBoard. No usar la contraseña de acceso a la web.

4.  Tras configurar Node-RED, buscar el dispositivo hijo `AM102-<DEV_EUI>` (DevEUI en mayúsculas) y abrir su **Latest telemetry**. Las mediciones pertenecen al hijo, no al gateway.

## 4.3. Qué hace el flujo incluido

Archivo: [OpenLab-v3-AM102-uplinks.json](https://raw.githubusercontent.com/stingray-altronics/openlab-v3/main/flows/OpenLab-v3-AM102-uplinks.json). Se importa en Node-RED instalado en el UG56 y utiliza el nodo nativo Milesight LoRa Input y nodos estándar de Node-RED.

    LoRa Input -> AM102 a ThingsBoard -> MQTT Out
                             |                  |
                             +-> Debug          +-> ThingsBoard

LoRa Input  
Recibe uplinks del NS embebido; con DevEUI vacío permite recibir todos sus dispositivos.

Function  
Valida identidad, toma las mediciones numéricas del objeto decodificado y prepara la telemetría por dispositivo para la Gateway API.

MQTT Out  
Publica en ThingsBoard con QoS 1 y sin retener el mensaje.

Debug y Catch  
Muestran la telemetría preparada, motivos de omisión o errores de procesamiento.

MQTT permite que un emisor publique datos en una dirección lógica llamada *topic*. El broker entrega esos mensajes a los clientes suscritos. Aquí LoRa Input recibe directamente del NS embebido y MQTT Out publica en ThingsBoard; no se configura un broker MQTT local en el flujo.

JSON expresa los datos mediante pares nombre/valor, por ejemplo `{"temperature":25.3}`. Las comillas identifican nombres y textos; `25.3` es un número, mientras que `"25.3"` es texto. El flujo conserva sólo números válidos.

## 4.4. Importar y configurar el flujo

1.  Abrir Node-RED desde la web del UG56. En el menú, elegir **Import**, seleccionar el archivo JSON incluido en el paquete e importar en una pestaña nueva. Configurar antes de pulsar Deploy.

2.  Abrir **AM102 - uplinks del NS local** (LoRa Input). Dejar DevEUI vacío para recibir todos los equipos del NS; no escribir `+`. Mantener el NS embebido habilitado y el codec AM102 asignado. No configurar aplicación ni topic en este nodo.

3.  Abrir **ThingsBoard - editar token** y editar su broker. Servidor `altronics.app`, puerto `8883`, MQTT 3.1.1, TLS habilitado. En Security pegar el token del gateway lógico como usuario; dejar password vacío.

4.  Abrir la configuración TLS. Para la conexión a altronics.app utilizada en esta guía, no cargar certificado ni clave de cliente y mantener desmarcada la verificación del certificado del servidor. El nombre de servidor es `altronics.app`. Esta opción cifra el tráfico, pero no verifica la identidad del servidor.

5.  Mantener el topic de salida `v1/gateway/telemetry`, QoS 1 y Retain desactivado. Guardar los nodos y pulsar **Deploy**.

6.  Revisar que MQTT Out muestra conexión con ThingsBoard. Esperar el siguiente reporte del AM102 y abrir la pestaña Debug.

**Comprobación: Aparece telemetría preparada en Debug y una lectura con la misma hora en Latest telemetry de ThingsBoard. Debug por sí solo no confirma entrega a la nube.**

Las credenciales no están incluidas en el flujo. Para añadir otro AM102, registrarlo y asignar su codec en el NS local. El mismo flujo y token publican sus datos bajo `AM102-<DEV_EUI>`, sin duplicar nodos. El nombre usa el DevEUI en mayúsculas y permanece estable al cambiar de aplicación. La recepción de todos los equipos no identifica el modelo: otro equipo con los mismos campos decodificados también puede pasar el filtro.

## 4.5. Lecturas, históricos y dashboard ThingsBoard

**Referencia de acceso local (no utilizada por este flujo):** broker `127.0.0.1:1883`, sin TLS. En **Security**, introducir usuario `USUARIO_LOCAL` y contraseña `CLAVE_LOCAL`.

LoRa Input debe proporcionar `msg.object` como objeto o como texto JSON válido. La función toma `temperature`, `humidity` y `battery`; omite campos ausentes, texto y valores no finitos. Los ceros son válidos. La función utiliza `msg.deveui` o `msg.devEUI` como identidad; acepta `msg.eui` como alias. No decodifica el payload base64. Si falta object, activar el Debug completo de LoRa Input y revisar el codec del NS.

Ejemplo ilustrativo de un mensaje listo para ThingsBoard:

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

**Comprobación: Temperatura y humedad de su AM102 visibles en ThingsBoard; fecha de actualización coherente con el último uplink.**

## 4.6. LT22222: preparación por cable

1.  Comprobar modelo **LT-22222-L**, antena y variante AU915. Alimentar con 7–24 VCC en VIN/GND y conectar el cable de programación adecuado al PC. No conectar cargas a las salidas.

2.  Identificar el puerto COM. Abrir el terminal a 9600 baudios y autenticarse con la contraseña de consola del equipo. Usar el cable USB–TTL y el conector de programación compatibles con el LT; no usar una interfaz RS-232 directa.

3.  Consultar versión y configuración:

        AT+VER
        AT+CFG
        AT+DEUI=?
        AT+APPEUI=?

4.  Verificar AU915; seleccionar una subbanda no cambia una variante US915 a AU915. Conservar las claves propias suministradas con el equipo o leerlas de su configuración de forma privada.

5.  Configurar segunda subbanda:

        AT+CHE=2

6.  Consultar `AT+TDC=?`. El intervalo se expresa en milisegundos; `AT+TDC=60000` corresponde a 60 segundos. Aplicar `AT+TDC=60000` para la práctica y releer `AT+CFG`.

7.  Registrar el equipo en Datacake como se indica en la página siguiente; después ejecutar `ATZ` para reiniciar y comenzar el join.

**Antes de continuar: Si un comando devuelve error, revisar su sintaxis en el manual correspondiente a su firmware antes de continuar. No sustituir la plantilla por la de LT-22222-LA u otro modelo sólo porque tenga nombre similar.**

**Comprobación: Configuración releída: AU915, segunda subbanda y Clase C. Las claves del dispositivo deben coincidir con las introducidas en Datacake.**

## 4.7. Dar de alta el LT con la plantilla Datacake

La plantilla es creada y mantenida por Datacake para el equipo Dragino LT-22222-L.

1.  En el workspace, ir a **Devices \> Add Device**. Seleccionar **LoRaWAN**.

2.  En Product, elegir **New Product from template**, filtrar el fabricante **Dragino** y buscar `lt`. Seleccionar **Dragino LT-22222-L Controller**, comprobar el modelo exacto y pulsar Next. Si no está disponible, comprobar el catálogo y la compatibilidad del modelo con el soporte de Datacake antes de continuar con este recorrido.

3.  Elegir **Datacake LNS** como servidor de red. No seleccionar una integración TTN ni Milesight en este recorrido.

4.  Introducir nombre, DevEUI, AppEUI/JoinEUI y AppKey reales. Seleccionar la frecuencia AU915 / FSB 2 para Latinoamérica y comprobar que el plan coincide con el gateway. Revisar Clase C en la configuración LoRaWAN; si no aparece en esta pantalla, comprobarla después del alta. Revisar todo antes de confirmar el alta.

5.  En el paso Plan, revisar las condiciones del plan elegido antes de confirmar. Completar el asistente y abrir la configuración del dispositivo. Verificar que la plantilla, el NS y los parámetros son los esperados. Reiniciar ahora el LT con `ATZ`.

6.  Revisar la actividad del NS y esperar la incorporación y el primer uplink. Comprobar que la plantilla genera campos y que su dashboard presenta datos recientes. No basta con que el gateway figure online.

**Lecturas de estado:** identificar en la plantilla los campos que correspondan a relés. Los nombres pueden diferir de los usados por el decoder del taller anterior. No instalar ese decoder en el NS local para este LT.

| Canal  | Campo de plantilla | Estado recibido |
|:-------|:-------------------|:----------------|
| Relé 1 | *Por completar*    | *Por completar* |
| Relé 2 | *Por completar*    | *Por completar* |

**Comprobación: LT incorporado en Datacake, con datos decodificados por su plantilla. El AM102 sigue registrado únicamente en el NS local.**

### Asistente Datacake: conectividad y plantilla

![device lorawan](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-lorawan.png)

**1. All Devices \> Add Device.** Seleccionar LoRaWAN y pulsar Next.

![device template](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-template.png)

**2. Product.** New Product from template, fabricante Dragino, búsqueda lt y plantilla Dragino LT-22222-L Controller. Pulsar Next.

### Asistente Datacake: servidor y datos OTAA

![device ns](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-ns.png)

**3. Network Server.** Seleccionar Datacake LNS (Automatic Setup).

![device keys](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-keys.png)

**4. Devices.** Introducir DevEUI, Name, AppEUI y AppKey de su LT. La columna Frequency continúa a la derecha: desplazar horizontalmente si queda oculta. Elegir AU915 / FSB 2 para Latinoamérica.

La captura muestra los campos vacíos. Complete los datos del equipo y continúe con Next; revise el paso Plan antes de finalizar. No confundir el DevEUI del LT con el Gateway EUI.

### Verificar datos y controles del LT

![device radio](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-radio.png)

**5. LoRaWAN \> Overview.** Comprobar uplinks recientes, señal y gateway receptor. Los valores de esta captura son ilustrativos.

![device debug](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-debug.png)

**6. Debug.** Received webhook data from datacakelns indica recepción; Recorded measurements from payload decoder indica que se registraron mediciones decodificadas.

![device dashboard](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-dashboard.png)

**7. Dashboard.** Relay 1 Control y Relay 2 Control envían acciones; Relay Output Status muestra estados reportados. All Relays On/Off actúa sobre ambos relés.

La plantilla fue creada por Datacake. Aunque la captura también muestra indicadores Digital Output, esas salidas no se utilizan en este taller. La posición de un interruptor no sustituye la comprobación del indicador físico del relé y un uplink posterior.

## 4.8. Control desde la plantilla y evidencias

Comparar los comandos de relé de la plantilla con la sección de downlinks del manual de su LT. Verificar canal, bytes, FPort y compatibilidad de firmware antes de enviarlos. No se presupone que todas las plantillas incluyan los mismos botones o comandos.

1.  Abrir el LT en Datacake y revisar su pestaña **Downlinks** y los controles disponibles en el dashboard. Seleccionar el comando preparado para un canal.

2.  Comprobar canal, acción, FPort y parámetros antes de usar **Send Downlink** o el botón asociado. No usar FPort 85 del AM102 por analogía.

3.  Observar el indicador correspondiente del LT. Esperar luego un uplink de estado y comparar el campo decodificado. Un aviso de envío o de cola no confirma por sí solo la ejecución.

4.  Repetir con el estado contrario y con los otros canales comprobados. Al terminar, desactivar ambos relés; comprobar los indicadores y el último reporte.

Esta práctica usa sólo los relés y sus indicadores, sin cargas externas. Si falta un control compatible en la plantilla, completar telemetría y registrar el pendiente; no añadir comandos arbitrarios durante el ejercicio.

| Prueba | Orden enviada   | Indicador observado | Uplink posterior |
|:-------|:----------------|:--------------------|:-----------------|
| Relé 1 | *Por completar* | *Por completar*     | *Por completar*  |
| Relé 2 | *Por completar* | *Por completar*     | *Por completar*  |

**Evidencias de cierre:**

- UG56 conectado a Milesight Development Platform.

- Un reporte AM102 coincidente en NS local, Debug y ThingsBoard.

- Un reporte LT decodificado en Datacake.

- Indicador y estado posterior coherentes en las pruebas de control.

- Explicar qué equipo administra cada NS y por qué el LT no pasa por Node-RED:

*Anote su explicación.*

No incluir claves OTAA, tokens ni contraseñas en las capturas de evidencia.

## 4.9. Diagnóstico rápido

| Síntoma | Comprobación siguiente |
|:---|:---|
| UG56 no abre | Alimentación, IP y red del PC; probar acceso por el AP. |
| Milesight offline | Internet, DNS, hora, SN, cuenta y gestión habilitada. |
| AM102 no ingresa | Región y canales coincidentes, OTAA, DevEUI y claves en el NS local. |
| Uplink sin objeto | Codec AM102 asignado; el flujo no interpreta base64. |
| LoRa Input sin datos | NS embebido habilitado, sensor incorporado y DevEUI del nodo vacío o correcto. |
| Entrada sin object | Codec AM102 asignado en el NS; revisar el Debug completo y esperar otro uplink. |
| Mensaje omitido | Leer motivo en Debug: identidad, falta de mediciones numéricas, paquete retained o history. |
| ThingsBoard desconectado | Internet, DNS, puerto 8883, TLS y token del gateway lógico como usuario. |
| Debug con datos, TB vacío | Token del gateway e Is gateway, Latest telemetry del hijo AM102-DevEUI y ventana temporal/hora. |
| Datacake gateway offline | Gateway EUI, servidor/puertos del workspace, salida UDP y destino Semtech habilitado. |
| LT no ingresa | AU915/segunda subbanda, claves y Clase C coherentes; reiniciar tras el alta. |
| LT recibe datos sin campos | Modelo de plantilla, firmware y formato de payload compatibles. |
| Control no cambia salida | Comando y puerto verificados, sesión activa, Clase C, indicador y uplink nuevo. |

**Antes de cambiar algo:** identificar la última etapa que sí funciona. Si el NS no recibe el uplink, editar ThingsBoard no resolverá el enlace de radio. Si el indicador cambia pero el dashboard no, comprobar primero la fecha del último estado recibido.

## 4.10. Referencias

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
