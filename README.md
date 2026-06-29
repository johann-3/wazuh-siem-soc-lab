#laboratorio de monitoreo y ciberdefensa activacon wazuh

##Descripcion del proyecto
este proyecto consistio en el despliegue local de un entorno SIEM/XDR de nivel empresarial utilizando wazuh sobre un sistema operativo ubuntu el objetivo principal fue configurar el agente de monitoreo interno y validar la recoleccion, indexacion y alertas de eventos criticos de seguridad del sistema 

##Tecnlogias y Herramientas Utilizadas
* **SIEM/XDR:** Wazuh(all in one local installation)
*  **sistema operativo:** ubuntu linux
*  **consola de analisis:** opensearch / kibana (modulo discover)
*  **hardware:** HP EliteBook 840 G1

##ataque simulado: fuerza bruta / Escalacion de privilegios invalida
para probar la capacidad defensiva y de deteccion del SIEM, se simulo un ataque interno de ingenieria social o fuerza bruta. un usuario local intento cambiar sus privilegios de manera repetida hacia el usuario administrador ('roo') introduciendo credenciales erroneas de forma consecutiva a traves de la terminal publica del sistema 

##Analisis del incidente (evidencia tecnica)
como analista SOC de guardia, se procedio a mitigar el ruido viual, aislar los filtros de la consola y analizar el log crudo indexado. los hallazgos criticos detectados en el camppo 'full log' fueron:
* **Host afectado** johann169-HP-EliteBook-840-G1
* **evento registrado:** 'Failed su for root'(fallo critico de autenticacion del sistema)
* **severidad:** Evento de auditoria de seguridad interna de alta prioridad

* (Nota: en la carpeta de este repositorio se adjunta el archivo completo de evidencias en formato CSV extraido directamente de la base de datos del SIEM)
