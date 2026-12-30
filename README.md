# Proyecto 05 — Wazuh SIEM

## Implementación de un sistema de monitoreo y análisis de eventos de seguridad

## Descripción del proyecto

Este proyecto consiste en la implementación de un entorno de monitoreo de seguridad utilizando **Wazuh SIEM**, con un servidor Ubuntu Server y un endpoint Windows 10.

El objetivo fue centralizar registros, monitorear eventos de seguridad, analizar alertas y practicar tareas de detección e investigación inicial de incidentes.

## Tecnologías utilizadas

- Wazuh SIEM 4.14.11
- Ubuntu Server 24.04.5 LTS
- Windows 10 Pro
- Oracle VirtualBox
- Wazuh Agent
- Windows Event Logs
- SSH

## Arquitectura del laboratorio

El entorno está compuesto por:

- **Servidor SIEM:** Ubuntu Server con Wazuh Manager, Indexer y Dashboard.
- **Endpoint monitoreado:** Windows 10 Pro con Wazuh Agent.
- **Virtualización:** Oracle VirtualBox.

El agente Windows recopila eventos del sistema y los envía al servidor Wazuh para su análisis y clasificación.

## Actividades realizadas

- Instalación y configuración del servidor Wazuh.
- Implementación de los componentes Manager, Indexer y Dashboard.
- Instalación y registro de un agente Windows 10.
- Verificación del estado de conexión del agente.
- Recopilación de eventos de los canales Application, Security y System.
- Búsqueda y filtrado de alertas en Wazuh Dashboard.
- Análisis de eventos de autenticación exitosos y fallidos.
- Identificación de reglas, niveles de severidad y datos asociados.
- Ejecución de pruebas controladas para validar la detección de eventos.

## Eventos analizados

| Event ID | Descripción | Regla Wazuh | Nivel |
|---|---|---|---|
| 4624 | Inicio de sesión exitoso | 60118 | 3 |
| 4625 | Inicio de sesión fallido | 60122 | 5 |
| Error de aplicación Windows | Evento de error en Application | 60602 | 9 |

### Análisis del evento 4624

Se identificó un inicio de sesión exitoso en Windows. Se revisó la regla 60118 y la información asociada al evento para comprender cómo Wazuh clasifica los accesos legítimos.

### Análisis del evento 4625

Se analizaron intentos fallidos de autenticación asociados a la regla 60122.

Durante la investigación se identificaron dos intentos dirigidos a una cuenta inexistente (`guest`), con tipo de inicio de sesión de red y una dirección IP de origen coincidente con la interfaz Wi-Fi del propio endpoint.

Los códigos de estado indicaron credenciales no válidas y una cuenta inexistente. No se obtuvo información suficiente para identificar el proceso de origen ni para confirmar un compromiso del sistema.

### Análisis del evento 60602

Se generó un evento de error controlado en el registro Application de Windows para comprobar la recopilación y clasificación de eventos.

Wazuh detectó el evento mediante la regla 60602, correspondiente a errores de aplicaciones Windows, con nivel de severidad 9.

## Resultados y aprendizajes

- Se implementó un entorno SIEM funcional.
- Se integró correctamente un endpoint Windows 10.
- Se verificó la recopilación de eventos de seguridad y aplicaciones.
- Se practicó la búsqueda y el filtrado de alertas.
- Se analizaron eventos de autenticación y errores de aplicaciones.
- Se interpretaron reglas y niveles de severidad de Wazuh.
- Se realizó una investigación inicial de eventos sospechosos, diferenciando indicios de evidencia confirmada.

## Estructura del proyecto

proyecto-05-wazuh-siem/
├── analisis/
│   ├── analisis_evento_autenticacion_60122.odt
│   └── informe_wazuh_siem.md.odt
├── evidencias/
│   ├── 05_eventos_autenticacion_4624_4625.png.jpg
│   ├── 06_agente_windows_estado_active.png.jpg
│   ├── 07_servicios_wazuh_activos.png.jpg
│   └── 08_eventos_error_application_regla_60602.png.jpg
└── README.md

## Evidencias

La carpeta `evidencias/` contiene capturas de pantalla que documentan:

1. Eventos de autenticación exitosos y fallidos.
2. Estado activo del agente Windows.
3. Estado de los servicios de Wazuh.
4. Detección de un error de aplicación mediante la regla 60602.

El informe técnico de la carpeta `analisis/` documenta la investigación del evento de autenticación fallida.

## Conclusión

Este laboratorio permitió adquirir experiencia práctica en la implementación y operación básica de una herramienta SIEM, la integración de endpoints Windows y el análisis de eventos de seguridad.

El proyecto forma parte de mi formación práctica en ciberseguridad, con especial interés en monitoreo, detección de amenazas y análisis inicial de incidentes (SOC / Blue Team).

**Nota:** todos los eventos de prueba fueron generados en un entorno de laboratorio controlado. Los hallazgos no constituyen evidencia de un incidente real.