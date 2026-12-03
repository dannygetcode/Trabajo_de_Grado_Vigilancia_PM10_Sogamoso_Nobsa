# SVCA · Vigilancia de la calidad del aire y pronóstico de PM10

**Corredor industrial Sogamoso-Nobsa, Boyacá (Colombia)**

[![CI](https://github.com/dannygetcode/Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa/actions/workflows/ci.yml/badge.svg)](https://github.com/dannygetcode/Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa/actions/workflows/ci.yml)
![Python 3.13](https://img.shields.io/badge/python-3.13-1F3864)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-1F3864)
![Estado](https://img.shields.io/badge/estado-Sprint%201-7F7F7F)

Software web que recibe las mediciones horarias de la red de monitoreo, valida el dato sin alterar el valor crudo, evalúa los niveles de la Resolución 2254 de 2017 y emite un pronóstico diario de PM10 con intervalo de predicción.

| | |
|---|---|
| Trabajo de grado | *Software Web de Vigilancia de la Calidad del Aire y Pronóstico de Material Particulado PM10 en el Corredor Industrial Sogamoso-Nobsa, Boyacá* |
| Programa | Ingeniería de Software, Universidad Manuela Beltrán (UMB) |
| Autor | Daniel Fernando Barragán Chía |
| Directora | Olga Lucía Roa Bohórquez, Mg. en Ingeniería de Sistemas y Computación |
| Metodología | Scrum (sprints de dos semanas) y CRISP-DM para el modelo |
| Estado | Sprint 0 cerrado. Sprint 1 en preparación ([próximos pasos](docs/PROXIMOS_PASOS.md)) |

## Contenido

1. [Problema y alcance](#problema-y-alcance)
2. [Funcionalidades](#funcionalidades)
3. [Arquitectura](#arquitectura)
4. [Tecnologías](#tecnologías)
5. [Inicio rápido](#inicio-rápido)
6. [Desarrollo y pruebas](#desarrollo-y-pruebas)
7. [Despliegue](#despliegue)
8. [Datos](#datos)
9. [Estructura del repositorio](#estructura-del-repositorio)
10. [Documentación](#documentación)
11. [Plan de trabajo](#plan-de-trabajo)
12. [Convenciones](#convenciones)

## Problema y alcance

La red de Corpoboyacá publica sus resultados en informes estáticos que resumen periodos ya cerrados. Esos informes no incluyen pronósticos ni la evaluación horaria de los niveles de prevención, alerta y emergencia del artículo 11 de la Resolución 2254 de 2017. El conjunto abierto del IDEAM tiene además más de veinte meses de rezago para las estaciones del corredor.

El SVCA procesa los datos de forma continua. Sin acceso a las estaciones en tiempo real, un **simulador** reproduce los históricos del IDEAM con un **reloj virtual** e inyecta fallas controladas. Así se mide la detección de las reglas de validación y se reproduce un año de datos en menos de 30 minutos (RNF-11).

## Funcionalidades

| Área | Qué hace | Requisitos |
|---|---|---|
| Ingesta | Recibe lotes horarios por API y conserva el valor crudo inmutable | RF-01, RF-04 |
| Calidad del dato | Valida rango físico, mantenimiento, valor repetido, cambio brusco y comparación entre estaciones. El técnico revisa los datos sospechosos con justificación y auditoría | RF-02, RF-03 |
| Normativo | Calcula promedios móviles de 24 h con representatividad del 75 %, evalúa los niveles cada hora y propone la declaratoria al coordinador | RF-05 a RF-07 |
| Pronóstico | Emite cada día un pronóstico a 24 h con intervalo y categoría del ICA, y lo compara con el valor observado | RF-08, RF-09 |
| Difusión | Notifica por correo a salud y gestión del riesgo, genera el informe mensual en PDF, exporta los datos validados y publica una vista ciudadana | RF-10 a RF-13 |
| Administración | Gestiona usuarios, roles, estaciones, variables, parámetros normativos y contactos | RF-14, RF-15 |
| Simulación | Reproduce los históricos con reloj virtual e inyecta fallas | RF-16 |

El detalle de los 16 RF y los 20 RNF está en la sección 3.6.1 del documento ([`docs/tesis/03-6-1`](docs/tesis/03-6-1_requerimientos-funcionales-y-no-funcionales.md)). La relación de cada RF con su caso de uso, proceso, carpeta, tabla y sprint está en [`docs/TRAZABILIDAD.md`](docs/TRAZABILIDAD.md).

## Arquitectura

El sistema tiene siete servicios con responsabilidad acotada y contrato OpenAPI propio (RNF-09). Son el reloj, el planificador, la ingesta y validación, el servicio normativo, el pronóstico, las notificaciones e informes y el simulador de estaciones. Se empaquetan en **tres contenedores** porque ningún plan gratuito permanente aloja siete contenedores encendidos ([ADR-0001](docs/adr/0001-arquitectura-de-servicios.md)).

| Contenedor | Servicios | Por qué va aparte |
|---|---|---|
| `nucleo` | Reloj, planificador, ingesta y validación, normativo, notificaciones e informes | Procesos de cada hora que se coordinan con el reloj |
| `pronostico` | Pronóstico diario | Puede detenerse sin afectar al resto (RNF-15) |
| `simulador` | Simulador de estaciones | Fuente de datos sustituible por una real (RNF-04) |

```mermaid
flowchart LR
  U([Navegador]) -- HTTPS --> W[Sitio estático<br/>web interna y vista pública]
  U -- "HTTPS + CORS" --> N
  U -- "HTTPS + CORS" --> P
  subgraph Plataforma de contenedores
    N[nucleo<br/>reloj · planificador · ingesta<br/>normativo · notificaciones]
    P[pronostico]
    S[simulador]
  end
  S -- "HTTPS: lotes y reloj" --> N
  N -- "HTTPS: pronóstico diario" --> P
  P -- "HTTPS: propuesta" --> N
  N & P & S -- "SQL con TLS" --> D[(PostgreSQL 16<br/>esquema svca)]
  N -- "HTTPS (API)" --> C[Servicio de correo]
  P -- HTTPS --> R[Repositorio de modelos<br/>GitHub Releases + SHA-256]
  G[Integración continua] -- "pruebas, despliegue y copias" --> D
```

Cuatro reglas sostienen el diseño y CI las comprueba en cada cambio.

- **Servicio no es contenedor.** Los servicios nunca se importan entre sí y se hablan por su contrato HTTP, también dentro de `nucleo`. Solo `servicios/nucleo/` compone. import-linter lo verifica.
- **Un escritor por tabla.** Todos comparten PostgreSQL 16, pero cada servicio se conecta con un rol propio que solo escribe sus tablas. Ningún rol puede modificar ni borrar `registro_auditoria` (RNF-18).
- **La hora la da el reloj.** Ningún servicio usa la hora del sistema. Una regla de ruff prohíbe `datetime.now()` y similares. La única excepción es el vencimiento de las sesiones.
- **El dato crudo es inmutable.** Un disparador impide modificar `medicion.valor_crudo` (RF-04) y la vista `v_medicion_valida` entrega el dato corregido cuando hay revisión.

Los diagramas del documento están en [`docs/diagramas/`](docs/diagramas/), entre ellos el de componentes ([Figura 42](docs/diagramas/fig-42-diagrama-de-componentes.png)) y el de distribución ([Figura 43](docs/diagramas/fig-43-diagrama-de-distribucion.png)).

## Tecnologías

| Capa | Elección |
|---|---|
| Servicios | Python 3.13, FastAPI, SQLAlchemy Core con psycopg 3, httpx |
| Modelo | scikit-learn, con partición temporal y pruebas de fuga de información (RNF-02) |
| Base de datos | PostgreSQL 16, scripts SQL numerados en `db/` aplicados por `tools/db_aplicar.py` |
| Web | React 19, TypeScript, Vite 6 |
| Seguridad | JWT RS256 emitido por la ingesta y verificado en cada API (RNF-05) |
| Calidad | pytest, ruff, mypy estricto, import-linter, ESLint, Vitest |
| Entorno | uv (workspace de nueve paquetes), Docker y un único `docker-compose.yml` (RNF-20) |
| Nube gratuita | Render (contenedores y sitio estático), Neon (PostgreSQL), Brevo (correo por API), GitHub Actions y GitHub Releases |

Las razones de cada elección están en [ADR-0002](docs/adr/0002-stack.md) y [ADR-0003](docs/adr/0003-despliegue-gratuito.md).

## Inicio rápido

Solo se necesita Docker con Compose.

```bash
git clone https://github.com/dannygetcode/Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa.git
cd Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa
docker compose -f infra/docker-compose.yml up --build
```

No hace falta archivo `.env`, porque los valores por defecto sirven en local.

| Servicio | Dirección |
|---|---|
| Web | <http://localhost:8080> |
| API de `nucleo` | <http://localhost:8000/ingesta/docs>, y `/reloj/docs`, `/normativo/docs` y `/notificaciones/docs` |
| API de `pronostico` | <http://localhost:8001/docs> |
| API de `simulador` | <http://localhost:8002/docs> |
| Correo de pruebas (Mailpit) | <http://localhost:8025> |

El compose levanta PostgreSQL, aplica los scripts de `db/`, arranca los tres contenedores, la web y el servidor que captura los correos sin enviarlos.

## Desarrollo y pruebas

Para trabajar sin contenedores se necesitan [uv](https://docs.astral.sh/uv/) y Node 22 LTS.

```bash
uv sync                                    # entorno de Python con los nueve paquetes
uv run ruff check . && uv run mypy && uv run lint-imports
uv run pytest -m unitaria                  # rápidas, sin base de datos
uv run pytest -m integracion               # requiere SVCA_PRUEBAS_DB_URL (ver tests/conftest.py)

cd web && npm ci && npm run lint && npm test && npm run build
```

Cada PR pasa por estos trabajos de [`ci.yml`](.github/workflows/ci.yml).

| Trabajo | Qué comprueba |
|---|---|
| `calidad` | ruff, formato, mypy, contratos de import-linter y validez de los OpenAPI |
| `pruebas` | Pruebas unitarias y de integración contra PostgreSQL 16, con cobertura |
| `web` | ESLint, TypeScript, Vitest y construcción |
| `compose` | Levanta el sistema completo y corre las pruebas de humo, también con `pronostico` detenido (RNF-15) |
| `migrar` | Aplica `db/` a la base de la nube, solo en `main` |

## Despliegue

El despliegue usa planes gratuitos permanentes. Los contenedores se suspenden sin tráfico y se reactivan con la primera petición, así que la nube es un entorno de demostración. Los requisitos de desempeño (RNF-01, RNF-10 y RNF-11) se verifican en el compose local, que es el entorno de referencia.

- Definición de los servicios en [`infra/render.yaml`](infra/render.yaml).
- Paso a paso para crear las cuentas en [`docs/manuales/despliegue.md`](docs/manuales/despliegue.md).
- Prueba de humo diaria contra las URL públicas en [`humo-nube.yml`](.github/workflows/humo-nube.yml).
- En la nube todo correo se redirige a un único buzón de prueba, de modo que el sistema nunca escribe a las entidades reales.

## Datos

La fuente es el conjunto *Calidad del aire en Colombia* del IDEAM en datos.gov.co (`g4t8-zkc3`), de 2020 a 2024, para cinco estaciones de Corpoboyacá (UPTC, El Recreo, SENA, Nazareth-JAC y Bomberos). La estación MOVIL KOICA (31828) se excluye porque sus coordenadas la ubican en Tunja. El perfil de calidad está en [`docs/datos/perfil_calidad.md`](docs/datos/perfil_calidad.md).

Los datos crudos, los datos procesados y los modelos `.joblib` no se versionan. Se regeneran con estas órdenes.

```bash
python tools/filtrar_ideam.py <export_nacional.csv> data/raw/ideam_corredor.csv
python tools/perfil_datos.py
```

## Estructura del repositorio

Sigue la Tabla 19 del documento.

| Carpeta | Contenido | Sprint |
|---|---|---|
| `db/` | Scripts SQL 01 a 12 del esquema, datos iniciales, roles por servicio y archivo de informes | 0, 1 y 5 |
| `docs/` | Documento, ADR, contratos OpenAPI, backlog, planes, manuales y perfil de datos | Todos |
| `simulador/reloj/` | Reloj virtual (se ejecuta en `nucleo`) | 1 |
| `simulador/estaciones/` | Simulador de estaciones y escenarios de fallas (contenedor propio) | 1 |
| `servicios/comun/` | Cliente del reloj, verificación de tokens y formato de errores | 1 |
| `servicios/nucleo/` | Composición de los servicios del contenedor principal | 1 |
| `servicios/planificador/` | Planificador común de los procesos periódicos | 2 |
| `servicios/ingesta/` | Ingesta, validación, revisión, sesiones y administración de la red | 1 y 2 |
| `servicios/normativo/` | Promedios, evaluación normativa y declaratorias | 3 |
| `servicios/pronostico/` | Entrenamiento, versiones del modelo y pronóstico diario | 4 |
| `servicios/notificaciones/` | Correos, informes en PDF y contactos | 5 |
| `web/` | Interfaz interna y vista pública | 2 a 5 |
| `infra/` | Dockerfiles, `docker-compose.yml` y `render.yaml` | 0 a 6 |
| `tests/` | Pruebas unitarias, de integración, de arquitectura, de humo y de fuga temporal | Todos |
| `tools/` | Herramientas de datos, de la base de datos y de llaves | Todos |
| `.github/` | Integración continua y copias de seguridad | Todos |

Cada servicio separa `domain/` (sin dependencias externas), `application/` (casos de uso), `infrastructure/` (base de datos, HTTP, modelo) y `api/`. Las dependencias apuntan hacia `domain`.

## Documentación

| Documento | Para qué sirve |
|---|---|
| [`docs/PROXIMOS_PASOS.md`](docs/PROXIMOS_PASOS.md) | Qué sigue, en orden y con responsable |
| [`docs/ESTADO.md`](docs/ESTADO.md) | Avance del sprint, decisiones y desviaciones respecto al documento |
| [`docs/backlog.md`](docs/backlog.md) | 60 historias de usuario con criterios de aceptación |
| [`docs/TRAZABILIDAD.md`](docs/TRAZABILIDAD.md) | RF, caso de uso, proceso, carpeta, tablas y sprint |
| [`docs/adr/`](docs/adr/) | Decisiones de arquitectura (servicios, stack y despliegue) |
| [`docs/api/`](docs/api/) | Contratos OpenAPI 3.1 de cada servicio |
| [`docs/planes/`](docs/planes/) | Planes técnicos por tema (reloj virtual, autenticación) |
| [`docs/MAPA.md`](docs/MAPA.md) y [`docs/tesis/`](docs/tesis/) | Texto del documento por secciones, generado desde el Word |
| [`docs/correcciones_documento.md`](docs/correcciones_documento.md) | Correcciones aplicadas al Word y su motivo |

El Word de [`docs/archivos/`](docs/archivos/) es la fuente de verdad del diseño. Cuando cambia, `docs/tesis/` se regenera con `python tools/docx_a_conocimiento.py docs/archivos/Trabajo_de_Grado_Vigilancia_PM10_Sogamoso_Nobsa.docx`.

## Plan de trabajo

| Sprint | Objetivo | Estado |
|---|---|---|
| 0 | Entorno, perfil de datos, backlog, ADR y esqueleto desplegable | Cerrado |
| 1 | Reloj virtual, autenticación, ingesta y simulador | Siguiente |
| 2 | Validación automática, revisión manual y planificador | Pendiente |
| 3 | Agregación, evaluación normativa y declaratorias | Pendiente |
| 4 | Modelo de pronóstico y tablero de desempeño | Pendiente |
| 5 | Notificaciones, informe mensual, exportación y vista pública | Pendiente |
| 6 | Pruebas, usabilidad (SUS), manuales y despliegue verificado | Pendiente |

## Convenciones

- Una rama por historia de usuario y PR a `main`. CI debe quedar en verde antes de integrar.
- Mensajes de commit en español que referencian la historia, por ejemplo `HU-07: ingesta acepta lotes horarios`.
- Toda variable nueva del modelo lleva una prueba de fuga temporal (RNF-02).
- Si el código se aparta del documento, se registra en `docs/ESTADO.md` o en un ADR.
- No se suben datos crudos, modelos `.joblib`, llaves ni archivos `.env`.

El repositorio todavía no declara una licencia de uso.
