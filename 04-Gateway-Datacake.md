# 4. Añadir el UG56 como gateway en Datacake

## 4.1. Datacake: registrar el gateway

1.  Abrir <https://app.datacake.de>, acceder al workspace y entrar en **Gateways \> Add LoRaWAN Gateway**.

2.  Dar un nombre al UG56 y pegar su **Gateway EUI** obtenido de la interfaz LoRaWAN del gateway. En **Frequency**, seleccionar **Australia 915-928 MHz, FSB 2 (for Latin America)**: AU915, segunda subbanda, canales 8–15.

3.  Crear el registro y copiar el protocolo, dirección de servidor y puertos que muestre Datacake. No copiar el servidor europeo de una captura de ejemplo.

**Antes de continuar: Si no aparece AU915 o el plan no coincide con canales 8–15, no seleccionar otra región: comprobar la configuración regional del workspace y consultar el soporte de Datacake si AU915 no está disponible. La oferta actual de Datacake incluye AU915, pero sus tutoriales antiguos muestran otras regiones.**

### Registro y estado del gateway en Datacake

![gateway-region](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/gateway-region.png)

**1. Gateways \> Add LoRaWAN Gateway.** Mantener Datacake LNS, introducir nombre y Gateway EUI, elegir la frecuencia indicada y pulsar Create Gateway.

![gateway-online](https://raw.githubusercontent.com/wiki/stingray-altronics/openlab-v3/assets/datacake/gateway-online.png)

**2. Status.** Después de configurar el destino Semtech en el UG56, comprobar Online y actividad reciente. Los contadores de la imagen son sólo un ejemplo.

## 4.2. Mantener ambos destinos en el UG56

1.  En **Packet Forwarder \> General**, añadir un destino **Semtech** para Datacake, usando la dirección y puertos obtenidos en el paso anterior.

2.  Mantener habilitado **Embedded NS**. Habilitar el destino Semtech y guardar. No cambiar la radio a otra región para este segundo destino: ambos comparten la misma recepción LoRa.

3.  Revisar el estado de los destinos y el estado del gateway en Datacake. La actualización de estado en la nube puede tardar; comprobar de nuevo después de aproximadamente un minuto.

4.  Registrar cada sensor en su NS y verificar un join y un uplink nuevo siguiendo los pasos 3 y 5. Después comprobar que el AM102 sigue enviando al NS local mientras el LT aparece en Datacake.

El manual UG56 admite múltiples destinos con **Semtech + Embedded NS**. No utilizar Basics Station como sustituto en esta combinación sin comprobar primero sus restricciones. La configuración de filtros y retransmisión también puede estar limitada al habilitar varios destinos.
