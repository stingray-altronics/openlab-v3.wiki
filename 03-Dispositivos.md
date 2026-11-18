# 3. Configurar AM102 y LT22222

## 3.1. AM102: configuración con ToolBox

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

## 3.2. LT22222: preparación por cable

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

7.  Conservar los datos para registrarlo en Datacake en el paso 5; sólo después del registro ejecutar `ATZ` para reiniciar y comenzar el join.

**Antes de continuar: Si un comando devuelve error, revisar su sintaxis en el manual correspondiente a su firmware antes de continuar. No sustituir la plantilla por la de LT-22222-LA u otro modelo sólo porque tenga nombre similar.**

**Comprobación: Configuración releída: AU915, segunda subbanda y Clase C. Las claves del dispositivo deben coincidir con las introducidas en Datacake.**
