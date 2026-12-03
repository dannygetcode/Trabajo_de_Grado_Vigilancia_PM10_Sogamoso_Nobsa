<!-- Generado por tools/docx_a_conocimiento.py desde el .docx. No editar a mano: editar el Word y regenerar. -->

### 3.2.1 Metodología ágil

Se adopta Scrum con sprints de dos semanas (Schwaber & Sutherland, 2020). Como el proyecto lo desarrolla un solo autor, los roles se adaptan. La asesora del trabajo de grado actúa como representante del dueño del producto y valida las prioridades del backlog, y el autor hace de desarrollador y de facilitador del proceso. Los artefactos son el backlog del producto, el backlog de cada sprint y el incremento funcional que se obtiene al cierre de cada iteración. El backlog del producto está formado por historias de usuario que salen de los requerimientos de la sección 3.6.1. Los eventos quedan registrados en un tablero de tareas y en el historial del repositorio descrito en la sección 3.6.10. La planeación de los sprints se presenta en la Tabla 5. El plan tiene un sprint de preparación, el Sprint 0, y seis sprints de construcción. Las decisiones de arquitectura se registran como ADR (registros de decisiones de arquitectura) en la carpeta docs/adr del repositorio, y cada una explica el contexto, la decisión tomada y sus consecuencias.

**Tabla** **5.** *Planeación de sprints*

|            |                                                                         |                                                                                |
| ---------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Sprint** | **Objetivo**                                                            | **Entregable**                                                                 |
| 0          | Preparar el entorno, analizar los datos y construir el backlog          | Perfil de calidad de los datos, backlog priorizado, repositorio configurado, decisiones de arquitectura registradas y esqueleto desplegado |
| 1          | Implementar el modelo de datos, la ingesta y el simulador de estaciones | API de ingesta operando con datos reproducidos y reloj virtual                 |
| 2          | Implementar la validación automática y la revisión manual               | Reglas de validación, cola de revisión y auditoría de cambios                  |
| 3          | Implementar la agregación y la evaluación normativa                     | Promedios móviles, evaluación de los artículos 11 y 12 y flujo de declaratoria |
| 4          | Entrenar, evaluar e integrar el modelo de pronóstico                    | Servicio de pronóstico diario y tablero de desempeño                           |
| 5          | Implementar notificaciones, informe, exportación y vista pública        | Correos de prueba, informe mensual en PDF y página pública del ICA             |
| 6          | Ejecutar pruebas, evaluar usabilidad y desplegar                        | Informe de pruebas, resultados SUS, manuales y despliegue verificado y endurecido         |

Fuente: Elaboración propia.
