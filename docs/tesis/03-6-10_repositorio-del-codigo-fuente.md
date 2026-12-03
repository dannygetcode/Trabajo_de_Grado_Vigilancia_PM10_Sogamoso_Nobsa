<!-- Generado por tools/docx_a_conocimiento.py desde el .docx. No editar a mano: editar el Word y regenerar. -->

### 3.6.10 Repositorio del código fuente

El código fuente se aloja en un repositorio público de GitHub, disponible en https://github.com/dannygetcode/Trabajo\_de\_Grado\_Vigilancia\_PM10\_Sogamoso\_Nobsa. Cada sprint se integra en la rama principal mediante solicitudes de cambio, y los mensajes de confirmación hacen referencia a la historia de usuario correspondiente, de modo que el historial sirve como registro de los eventos de Scrum. La Tabla 19 presenta la estructura de carpetas. Los scripts de la base de datos y las fuentes de los diagramas de esta sección se publican en las carpetas db y docs, y los servicios se incorporan a medida que se cierra el sprint que los implementa.

**Tabla** **19.** *Estructura del repositorio (se encuentra en construcción a la entrega de este informe)*

|                           |                                                                                              |            |
| ------------------------- | -------------------------------------------------------------------------------------------- | ---------- |
| **Carpeta**               | **Contenido**                                                                                | **Sprint** |
| db/ | Scripts SQL 01 a 12 del esquema, datos iniciales, roles por servicio y archivo de informes | 0, 1 y 5 |
| docs/ | Documento del trabajo de grado, fuentes de los diagramas UML y manuales técnico y de usuario | Todos |
| simulador/ | Dos paquetes: reloj/, el reloj virtual que se ejecuta en el contenedor núcleo, y estaciones/, el simulador de estaciones con sus escenarios de fallas, en su propio contenedor | 1 |
| servicios/comun/ | Código compartido: cliente del reloj, verificación de tokens y formato de errores | 1 |
| servicios/nucleo/ | Composición de los servicios que se ejecutan en el contenedor principal | 1 |
| servicios/planificador/ | Planificador común de los procesos periódicos | 2 |
| servicios/ingesta/ | Servicio de ingesta y validación con su cola de revisión | 1 y 2 |
| servicios/normativo/ | Agregación, evaluación normativa y declaratorias | 3 |
| servicios/pronostico/ | Entrenamiento con CRISP-DM, registro de versiones y pronóstico diario | 4 |
| servicios/notificaciones/ | Correos e informes en PDF | 5 |
| web/ | Interfaz web interna y vista pública | 2 a 5 |
| infra/ | Archivos de contenedores y de orquestación | 0 a 6 |
| tests/ | Pruebas automatizadas unitarias, de integración y de fuga temporal | Todos |
| tools/ | Herramientas de datos, de la base de datos y de llaves | Todos |
| .github/ | Integración continua y copias de seguridad | Todos |

Fuente: Elaboración propia.
