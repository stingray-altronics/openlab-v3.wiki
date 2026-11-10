# 3. UG56: acceso y servidores de red

## 3.1. Acceso, PoE e Internet

1.  Conectar la antena LoRa. Si hay switch PoE compatible con IEEE 802.3af, conectar el Ethernet del UG56 a un puerto PoE activo con acceso a Internet. Como alternativa, usar su fuente y Ethernet para datos.

2.  Esperar el arranque. Acceder por el AP Wi-Fi del UG56 o por su IP Ethernet, visible en el gateway o en la lista de clientes DHCP de su router.

3.  Para el AP, usar el SSID y clave de la etiqueta o los que haya configurado. Abrir la dirección del AP, normalmente `https://192.168.1.1` si no fue cambiada. Para Ethernet, abrir la IP Ethernet del gateway desde un PC conectado a la misma red.

4.  Iniciar sesión con las credenciales web del gateway. Revisar dirección IP, puerta de enlace y DNS; usar DHCP o una configuración estática compatible con su red. Las credenciales web y Wi-Fi cumplen funciones distintas.

5.  Comprobar salida a Internet desde el gateway. En **System \> General Settings \> System Time**, revisar hora y NTP. Acceder a su web local no prueba conectividad con la nube.

## 3.2. Revisión de firmware

1.  Leer modelo y versión en Status. Consultar las notas de versión y la ruta de actualización del fabricante para esa unidad UG56 antes de elegir una imagen.

2.  Antes de actualizar, respaldar en **Maintenance \> Backup and Restore** y exportar los flujos existentes. No hacer un restablecimiento de fábrica como parte de este taller.

3.  Sólo si se necesita, usar **Maintenance \> Upgrade**, conservar configuración y mantener alimentación durante todo el proceso.

4.  Tras el reinicio, verificar acceso, Internet, hora y versión. Comprobar también NS y Node-RED. Continuar con la sección 3.3 para vincular la gestión Milesight.

## 3.3. Vincular UG56 a Milesight Development Platform

**Requisito:** UG56 con Internet, hora correcta y firmware compatible, comprobados en las secciones 3.1 y 3.2. La plataforma administrará el gateway; no alojará las sesiones del AM102 ni del LT.

1.  Abrir <https://console.milesight.com> e ingresar con su cuenta. En **Device**, elegir **Add+**.

2.  Introducir el número de serie (SN) del UG56 desde su etiqueta o página Status y darle un nombre que identifique a la empresa. El SN no es el Gateway EUI usado por Datacake.

3.  Mantener desactivado **Auto Provision After adding** para conservar la configuración que realizará manualmente. Confirmar el alta.

4.  En la web del UG56 abrir **System \> Device Management \> Management Platform**. Habilitar el servicio y seleccionar **Milesight Development Platform**. Guardar con **Save & Apply**.

5.  Si aparece la pregunta de conectar dispositivos LoRaWAN al NS de la plataforma, seleccionar **No**. Mantener deshabilitado ese destino de datos.

6.  En la configuración de Auto Provision del gateway, mantener la función deshabilitada durante esta práctica. Una provisión automática puede reemplazar ajustes locales.

7.  Volver a la plataforma y comprobar que el gateway aparece conectado. Abrir su ficha y revisar modelo, firmware y estado. No lanzar una actualización remota durante las pruebas de los sensores.

**Comprobación: Gateway online en Milesight Development Platform, con el NS cloud deshabilitado para esta práctica.**

Si no conecta, revisar SN, propiedad del equipo en la cuenta, Internet, DNS, hora y compatibilidad de firmware. Un registro creado en la plataforma no demuestra por sí solo que el gateway tenga conexión.

**Tres identificadores distintos:** el SN identifica el gateway en la gestión Milesight; el Gateway EUI identifica su conexión LoRaWAN a Datacake; cada DevEUI identifica un sensor. No intercambiarlos al completar los formularios.

## 3.4. Radio y NS embebido para AM102

1.  En **LoRaWAN \> Packet Forwarder \> Radio**, seleccionar AU915 y canales de uplink 8–15. Revisar la configuración completa de la segunda subbanda, incluido el canal de 500 kHz asociado cuando la interfaz lo muestre.

2.  En **Packet Forwarder \> General**, conservar/habilitar el destino **Embedded NS**. En **Network Server \> General**, habilitar el servidor embebido.

3.  En **Network Server \> Application**, seleccionar la aplicación que el UG56 ya incluye por defecto, normalmente con ID 1. Comprobar el ID mostrado; no es necesario crear otra aplicación para el taller. LoRa Input no necesita un ID de aplicación ni un topic MQTT.

4.  Mantener el AM102 asignado a este NS. Su registro y codec se completan en la sección 4.1. No registrar aquí el LT22222 para este ejercicio.

**Segunda subbanda:** algunos fabricantes numeran desde 0 y otros desde 1. Utilizar los canales 8–15 como referencia, no sólo el número mostrado por el equipo. En Dragino, `AT+CHE=2` corresponde a esta selección. AU915 y US915 no son intercambiables.

Un sensor antiguo sin subbanda fijada puede recorrer diferentes grupos de canales durante los intentos de join. Esto puede retrasar la incorporación; configurar explícitamente los canales admitidos siempre que el equipo lo permita.

## 3.5. Datacake: registrar el gateway

1.  Abrir <https://app.datacake.de>, acceder al workspace y entrar en **Gateways \> Add LoRaWAN Gateway**.

2.  Dar un nombre al UG56 y pegar su **Gateway EUI** obtenido de la interfaz LoRaWAN del gateway. En **Frequency**, seleccionar **Australia 915-928 MHz, FSB 2 (for Latin America)**: AU915, segunda subbanda, canales 8–15.

3.  Crear el registro y copiar el protocolo, dirección de servidor y puertos que muestre Datacake. No copiar el servidor europeo de una captura de ejemplo.

**Antes de continuar: Si no aparece AU915 o el plan no coincide con canales 8–15, no seleccionar otra región: comprobar la configuración regional del workspace y consultar el soporte de Datacake si AU915 no está disponible. La oferta actual de Datacake incluye AU915, pero sus tutoriales antiguos muestran otras regiones.**

### Registro y estado del gateway en Datacake

![gateway region](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/gateway-region.png)

**1. Gateways \> Add LoRaWAN Gateway.** Mantener Datacake LNS, introducir nombre y Gateway EUI, elegir la frecuencia indicada y pulsar Create Gateway.

![gateway online](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/gateway-online.png)

**2. Status.** Después de configurar el destino Semtech en el UG56, comprobar Online y actividad reciente. Los contadores de la imagen son sólo un ejemplo.

## 3.6. Mantener ambos destinos en el UG56

1.  En **Packet Forwarder \> General**, añadir un destino **Semtech** para Datacake, usando la dirección y puertos obtenidos en el paso anterior.

2.  Mantener habilitado **Embedded NS**. Habilitar el destino Semtech y guardar. No cambiar la radio a otra región para este segundo destino: ambos comparten la misma recepción LoRa.

3.  Revisar el estado de los destinos y el estado del gateway en Datacake. La actualización de estado en la nube puede tardar; comprobar de nuevo después de aproximadamente un minuto.

4.  Registrar cada sensor en su NS y verificar un join y un uplink nuevo siguiendo la sección 4. Después comprobar que el AM102 sigue enviando al NS local mientras el LT aparece en Datacake.

El manual UG56 admite múltiples destinos con **Semtech + Embedded NS**. No utilizar Basics Station como sustituto en esta combinación sin comprobar primero sus restricciones. La configuración de filtros y retransmisión también puede estar limitada al habilitar varios destinos.

**Verificar la coexistencia:** Datacake publica un procedimiento general de conexión a un único NS. La coexistencia propuesta aprovecha la capacidad del UG56, pero debe validarse con el firmware y la cuenta reales. Si no funciona simultáneamente, no restablecer el gateway: guardar la configuración y realizar los ejercicios por turnos, habilitando sólo el destino correspondiente. Durante ese modo alternativo no se espera continuidad de ambos recorridos.

## 3.7. WireGuard opcional

La VPN Altronics es opcional y no transporta obligatoriamente la telemetría de esta guía. Si dispone de acceso a la VPN, use su archivo individual de configuración. Si no lo utiliza, continúe directamente con los sensores:

- En **Network \> VPN \> WireGuard**, crear la interfaz. De `[Interface]`, copiar `PrivateKey` y `Address` a clave privada y dirección local.

- Crear el peer. De `[Peer]`, copiar `PublicKey`, `Endpoint` (host y puerto), `AllowedIPs` y, si existen, `PresharedKey` y `PersistentKeepalive`.

- Guardar, comprobar handshake y alcanzar una IP conocida de su red VPN. No convertir `AllowedIPs` en una ruta por defecto si el archivo no lo pide. No compartir las claves privadas en capturas.
