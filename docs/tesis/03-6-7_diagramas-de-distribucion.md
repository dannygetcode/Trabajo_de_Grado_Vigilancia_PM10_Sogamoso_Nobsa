<!-- Generado por tools/docx_a_conocimiento.py desde el .docx. No editar a mano: editar el Word y regenerar. -->

### 3.6.7 Diagramas de Distribución

El diagrama de distribución muestra los nodos donde se ejecuta el sistema y cómo se comunican. Los usuarios internos y los ciudadanos entran desde el navegador, por HTTPS. La interfaz web interna y la vista pública se publican como un sitio estático y, desde el navegador, consumen las interfaces de programación de los servicios. Los servicios de la Figura 42 se empaquetan en tres contenedores que corren en una plataforma de contenedores del proveedor de nube (RNF-08). El contenedor núcleo agrupa el servicio de reloj, el planificador, la ingesta y validación, el servicio normativo y el de notificaciones e informes. Los otros dos contienen el servicio de pronóstico y el simulador de estaciones. Lo que se agrupa son procesos y no responsabilidades, porque cada servicio conserva la que se describe en la sección 3.6.6. El simulador envía los lotes a la interfaz de recepción por HTTPS, igual que lo haría una fuente de datos real.

La base de datos PostgreSQL se aloja en un servicio gestionado y los tres contenedores se conectan a ella por SQL cifrado con TLS. El repositorio de modelos es el almacén de versiones publicadas del repositorio de código (GitHub Releases). El servicio de pronóstico descarga de allí el artefacto de la versión activa y verifica su resumen SHA-256 antes de cargarlo. La integración continua ejecuta las pruebas, despliega cada cambio que las supera, hace la copia de seguridad diaria de la base y la restaura cada semana en un entorno de prueba. En el entorno local, el servicio de notificaciones envía los correos por SMTP a un servidor de pruebas que los captura sin entregarlos a nadie. En la nube los envía por la interfaz HTTPS de un servicio de correo, con todos los mensajes redirigidos a un único buzón de prueba. Así se verifican las notificaciones del RF-10 sin escribir a las entidades reales.

El despliegue usa planes gratuitos permanentes. Los contenedores se suspenden cuando no reciben tráfico y se reactivan con la primera petición, por lo que el entorno en la nube es de demostración y los requisitos de desempeño (RNF-01, RNF-10 y RNF-11) se verifican en el entorno de referencia local, que levanta el sistema completo con el archivo de orquestación (RNF-20). La Figura 43 presenta el diagrama.

**Figura** **43.** *Diagrama de distribución*

![Diagrama de distribución](../diagramas/fig-43-diagrama-de-distribucion.png)

Fuente: Elaboración propia.
