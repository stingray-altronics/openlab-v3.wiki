# 5. Añadir LT22222 a Datacake y probar relés

## 5.1. Dar de alta el LT con la plantilla Datacake

La plantilla es creada y mantenida por Datacake para el equipo Dragino LT-22222-L.

1.  En el workspace, ir a **Devices \> Add Device**. Seleccionar **LoRaWAN**.

2.  En Product, elegir **New Product from template**, filtrar el fabricante **Dragino** y buscar `lt`. Seleccionar **Dragino LT-22222-L Controller**, comprobar el modelo exacto y pulsar Next. Si no está disponible, comprobar el catálogo y la compatibilidad del modelo con el soporte de Datacake antes de continuar con este recorrido.

3.  Elegir **Datacake LNS** como servidor de red. No seleccionar una integración TTN ni Milesight en este recorrido.

4.  Introducir nombre, DevEUI, AppEUI/JoinEUI y AppKey reales. Seleccionar la frecuencia AU915 / FSB 2 para Latinoamérica y comprobar que el plan coincide con el gateway. Revisar Clase C en la configuración LoRaWAN; si no aparece en esta pantalla, comprobarla después del alta. Revisar todo antes de confirmar el alta.

5.  Completar el asistente y abrir la configuración del dispositivo. Verificar que la plantilla, el NS y los parámetros son los esperados. Reiniciar ahora el LT con `ATZ`.

6.  Revisar la actividad del NS y esperar la incorporación y el primer uplink. Comprobar que la plantilla genera campos y que su dashboard presenta datos recientes.

**Lecturas de estado:** identificar en la plantilla los campos que correspondan a relés. Los nombres pueden diferir de los usados por el decoder del taller anterior. No instalar ese decoder en el NS local para este LT.

| Canal  | Campo de plantilla | Estado recibido |
|:-------|:-------------------|:----------------|
| Relé 1 | *Por completar*    | *Por completar* |
| Relé 2 | *Por completar*    | *Por completar* |

### Asistente Datacake: conectividad y plantilla

![device-lorawan](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-lorawan.png)

**1. All Devices \> Add Device.** Seleccionar LoRaWAN y pulsar Next.

![device-template](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-template.png)

**2. Product.** New Product from template, fabricante Dragino, búsqueda lt y plantilla Dragino LT-22222-L Controller. Pulsar Next.

### Asistente Datacake: servidor y datos OTAA

![device-ns](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-ns.png)

**3. Network Server.** Seleccionar Datacake LNS (Automatic Setup).

![device-keys](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-keys.png)

**4. Devices.** Introducir DevEUI, Name, AppEUI y AppKey de su LT. La columna Frequency continúa a la derecha: desplazar horizontalmente si queda oculta. Elegir AU915 / FSB 2 para Latinoamérica.

La captura muestra los campos vacíos. Complete los datos del equipo y continúe con Next; revise el paso Plan antes de finalizar. No confundir el DevEUI del LT con el Gateway EUI.

### Verificar datos y controles del LT

![device-radio](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-radio.png)

**5. LoRaWAN \> Overview.** Comprobar uplinks recientes, señal y gateway receptor. Los valores de esta captura son ilustrativos.

![device-debug](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-debug.png)

**6. Debug.** Received webhook data from datacakelns indica recepción; Recorded measurements from payload decoder indica que se registraron mediciones decodificadas.

![device-dashboard](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/device-dashboard.png)

**7. Dashboard.** Relay 1 Control y Relay 2 Control envían acciones; Relay Output Status muestra estados reportados. All Relays On/Off actúa sobre ambos relés.

La plantilla fue creada por Datacake. Aunque la captura también muestra indicadores Digital Output, esas salidas no se utilizan en este taller. La posición de un interruptor no sustituye la comprobación del indicador físico del relé y un uplink posterior.

## 5.2. Control desde la plantilla y evidencias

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
