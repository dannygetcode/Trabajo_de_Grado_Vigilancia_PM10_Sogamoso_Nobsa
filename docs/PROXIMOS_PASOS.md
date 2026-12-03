# Próximos pasos

Lista corta y en orden para retomar el trabajo. El detalle está en `docs/ESTADO.md`; esta página solo dice qué sigue y quién lo hace. Actualizarla al cerrar cada paso.

Última actualización: 2026-12-03, al aplicar las correcciones del Word.

## Dónde estamos

- **Documento:** Capítulos I a III corregidos y coherentes con el repositorio (ADR-0001 a 0003). Falta el Capítulo IV, las conclusiones y el resumen.
- **Repositorio:** Sprint 0 construido y fusionado en `main` (PR #1). Esqueleto de los tres contenedores, compose, CI y `render.yaml` listos. CI corre en verde en GitHub; `docs/ESTADO.md` todavía no registra las URL de la nube, así que se asume que las cuentas no están creadas.
- **Siguiente sprint:** Sprint 1 (HU-01 a HU-15 y HU-60): reloj virtual, autenticación, ingesta y simulador.

## 1. Cerrar el Sprint 0 (autor, una sesión corta)

1. Revisar el Word corregido, en especial las Figuras 42, 43 y 46 y el texto de 3.6.7. Quitar el resaltado amarillo del título 3.6.7 si ya no hace falta.
2. Regenerar la base de conocimiento en tu equipo y subir el resultado:
   `python tools/docx_a_conocimiento.py docs/archivos/Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa.docx`
   El diff de `docs/tesis/` debería ser solo de formato; si cambia texto, manda el Word.
3. Validar con la asesora las prioridades del backlog y las decisiones de los tres ADR (llevar `docs/correcciones_documento.md`, sección Estado).
4. Confirmar que el compose levanta: `docker compose -f infra/docker-compose.yml up` y abrir <http://localhost:8080> (los tres servicios en línea).
5. Crear las cuentas gratuitas de Neon, Render y Brevo con `docs/manuales/despliegue.md` y anotar las URL públicas en `docs/ESTADO.md`. Comprobar que ninguna pide tarjeta.
6. Crear los Issues desde `docs/backlog.md` (un Issue por historia, etiqueta por sprint).

## 2. Sprint 1 (Opus implementa, Fable revisa)

Orden fijado por los planes; una rama por historia y PR a `main`, commits `HU-xx: ...`.

1. Reloj y planificador: sección 8 de `docs/planes/reloj-virtual.md` (HU-01, HU-02, HU-03).
2. Autenticación: sección 9 de `docs/planes/autenticacion.md` (HU-04, HU-05). La protección de rutas va antes que cualquier ruta de negocio.
3. `db/11_roles_servicios.sql` (HU-06): un rol por servicio, rol `SIMULADOR` y `consultar_red` para `COORDINADOR`. Ya está descrito en 3.6.9 del Word.
4. Ingesta (HU-07 a HU-10) con el contrato `docs/api/ingesta.yaml`.
5. Simulador (HU-11 a HU-15) con `docs/api/simulador.yaml`.
6. HU-60: núcleo con varios servicios en un contenedor sin mezclarlos.
7. Fable revisa el diff de HU-03, HU-04, HU-13 y HU-60.

## 3. Antes del Sprint 2 (Fable)

- `docs/planes/validacion.md`: umbrales de cambio brusco y comparación entre estaciones (HU-18), con los cuantiles del perfil de datos.
- Contratos de revisión, configuración y disparos del planificador.

## 4. Documento, en paralelo a los sprints

- Capítulo IV (corrección 25): escribirlo por sprint, con lo que se construye y se prueba. Cada sprint deja una subsección: qué historias se cerraron, pruebas y evidencia (CI en verde, capturas, métricas).
- Al final: conclusiones, resumen y abstract, y revisar la numeración de figuras y tablas.
- Cada vez que el Word cambie: regenerar `docs/tesis/` y anotar en `docs/ESTADO.md`.

## Decisiones abiertas que bloquean más adelante

| Decisión | Se necesita en | Dónde se decide |
|---|---|---|
| Algoritmo del modelo y método del intervalo | Sprint 4 | `docs/planes/pronostico.md` |
| Cómo demostrar una declaratoria (ningún promedio histórico llega a 155 µg/m³) | Sprint 3 | `docs/planes/normativo.md` |
| Zona horaria de los datos IDEAM (BOMBEROS y SENA van una hora detrás) | Sprints 2 y 4 | `docs/planes/validacion.md` |
