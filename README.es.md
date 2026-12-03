[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# free-open-source-seo-tools

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Una lista curada y verificada de herramientas gratuitas y de código abierto
para tareas específicas de SEO, organizada por **tarea**, no por marca. Para
cada tarea encontrará el tipo de función que suele ofrecer el software de
SEO de pago, las opciones de código abierto que cubren esa tarea, su
licencia (verificada en el repositorio oficial), su forma (línea de
comandos, biblioteca, aplicación web), la última versión o commit que vimos
y una nota honesta sobre lo que cada opción no hace.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

El objetivo es simple: si buscó una alternativa gratuita o de código abierto
a una herramienta de SEO de pago, esta lista le dice qué herramienta abierta
cubre qué trabajo y dónde están los vacíos. Ninguna de las herramientas de
aquí reemplaza una suite de pago en su conjunto. Cada una cubre una o unas
pocas tareas.

## De un vistazo

| | |
|---|---|
| Qué es | Lista curada de herramientas de SEO gratuitas y de código abierto, organizada por tarea |
| Para quién es | Quienes buscan una alternativa gratuita o de código abierto a una herramienta de SEO de pago |
| Problema que resuelve | Saber qué herramienta abierta cubre cada tarea de SEO y dónde están los vacíos |
| Qué incluye | Rastreo y auditoría técnica, enlaces internos, validación de datos estructurados, análisis de Search Console, análisis de logs, crawlers de IA, Core Web Vitals |
| Idioma del contenido | Español, con versiones en inglés y portugués de Brasil |
| Superficies relacionadas | Google Search Console |
| Limitaciones | La lista es curada, no exhaustiva, y la actividad reciente muestra que el proyecto está vivo, no que sirva para tu caso |
| Licencia | CC BY 4.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Tareas de un vistazo](#tareas-de-un-vistazo)
- [Rastreo del sitio y auditoría técnica](#rastreo-del-sitio-y-auditoría-técnica)
- [Enlaces internos](#enlaces-internos)
- [Contenido duplicado y casi duplicado](#contenido-duplicado-y-casi-duplicado)
- [Sitemaps y lastmod](#sitemaps-y-lastmod)
- [robots.txt](#robotstxt)
- [Validación de datos estructurados](#validación-de-datos-estructurados)
- [Análisis de Search Console y canibalización](#análisis-de-search-console-y-canibalización)
- [Análisis de logs](#análisis-de-logs)
- [Rastreadores de IA](#rastreadores-de-ia)
- [Velocidad de página y Core Web Vitals](#velocidad-de-página-y-core-web-vitals)
- [hreflang](#hreflang)
- [Redirecciones y enlaces rotos](#redirecciones-y-enlaces-rotos)
- [Análisis de palabras clave y n-gramas](#análisis-de-palabras-clave-y-n-gramas)
- [Snippet en la SERP](#snippet-en-la-serp)
- [Validez del HTML y estructura de encabezados](#validez-del-html-y-estructura-de-encabezados)
- [Open Graph y vistas previas en redes sociales](#open-graph-y-vistas-previas-en-redes-sociales)
- [Significancia de pruebas A/B](#significancia-de-pruebas-ab)
- [Preparación para la búsqueda con IA y llms.txt](#preparación-para-la-búsqueda-con-ia-y-llmstxt)
- [Cómo elegir](#cómo-elegir)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Tareas de un vistazo

| Tarea | Función típica de una herramienta de pago | Opciones de código abierto en esta lista |
|---|---|---|
| Rastreo del sitio y auditoría técnica | Rastreador de auditoría de sitios de las suites comerciales (por ejemplo Screaming Frog SEO Spider, Sitebulb o los módulos de auditoría de Semrush y Ahrefs) | 10 |
| Enlaces internos | Informes de enlaces internos dentro de un rastreador de auditoría | 3 |
| Contenido duplicado | Informes de páginas duplicadas y casi duplicadas dentro de un rastreador de auditoría | 3 |
| Sitemaps y lastmod | Rastreo de sitemaps e informes de problemas del sitemap | 3 |
| robots.txt | Probador de robots.txt e informes de URL bloqueadas | 3 |
| Validación de datos estructurados | Informes de datos estructurados dentro de un rastreador de auditoría | 7 |
| Análisis de Search Console y canibalización | Paneles e informes de canibalización basados en datos de Search Console | 3 |
| Análisis de logs | Analizadores de logs independientes (por ejemplo Screaming Frog Log File Analyser) | 4 |
| Rastreadores de IA | Seguimiento de bots de IA y verificación de robots.txt para agentes de IA | 4 |
| Velocidad de página y Core Web Vitals | Monitoreo de velocidad e informes de rendimiento programados | 5 |
| hreflang | Informes de hreflang dentro de un rastreador de auditoría | 2 |
| Redirecciones y enlaces rotos | Informes de enlaces rotos y cadenas de redirección | 4 |
| Análisis de palabras clave y n-gramas | Funciones de extracción de palabras clave y frecuencia de términos de herramientas de contenido | 5 |
| Snippet en la SERP | Vista previa de título y meta description con aviso de truncamiento | 2 |
| Validez del HTML y estructura de encabezados | Verificaciones on-page de HTML y encabezados | 2 |
| Open Graph y vistas previas en redes sociales | Verificaciones de vista previa social | 2 |
| Significancia de pruebas A/B | Calculadoras de significancia de plataformas de experimentación | 4 |
| Preparación para la búsqueda con IA y llms.txt | Verificaciones de visibilidad y preparación para IA | 8 |

Una herramienta puede aparecer en más de una tarea. La lista tiene 60
herramientas distintas: 43 de terceros y 17 del autor de esta lista,
marcadas como "del autor" en las tablas.

## Rastreo del sitio y auditoría técnica

Función típica de una herramienta de pago: un rastreador de escritorio o en
la nube que descarga cada URL de un sitio e informa códigos de estado,
títulos, meta tags, canónicas, directivas y señales on-page similares.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Aplicación web (Go, MySQL) | commit 2026 | Una herramienta de auditoría SEO que informa enlaces rotos, redirecciones, meta tags ausentes o duplicadas y orden de encabezados por gravedad. Alojarla uno mismo requiere Docker y una base de datos. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | Rastrea sitios (sobre Scrapy) y devuelve una tabla con los elementos on-page, además de funciones para sitemaps, robots.txt y logs. Se trabaja en Python o en un notebook; no hay un informe de auditoría listo. |
| [python-seo-analyzer](https://github.com/sethblack/python-seo-analyzer) | BSD-3-Clause | CLI, biblioteca de Python | commit 2026 | Rastrea un sitio y señala problemas on-page comunes, con conteo de palabras. El análisis opcional con LLM requiere una clave de API de un tercero. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, interfaz web (Node.js) | release 2026 | Ejecuta Lighthouse en cada página que encuentra y muestra los resultados en una sola interfaz. Mide solo datos de laboratorio, y un sitio grande tarda mucho. |
| [Scrapy](https://github.com/scrapy/scrapy) | BSD-3-Clause | Framework de Python | release 2026 | Un framework de rastreo maduro. Le da el rastreador, no las verificaciones de SEO: las reglas las escribe usted. |
| [Crawlee](https://github.com/apify/crawlee) | Apache-2.0 | Biblioteca de Node.js | commit 2026 | Biblioteca de rastreo con modos HTTP simple y navegador headless, útil para sitios que se renderizan con JavaScript. También es un framework, no un informe de SEO. |
| [Katana](https://github.com/projectdiscovery/katana) | MIT | CLI (Go) | release 2026 | Un rastreador rápido que lista URL, incluidas las encontradas en JavaScript. Viene del reconocimiento de seguridad y no verifica señales de SEO. |
| [Apache Nutch](https://github.com/apache/nutch) | Apache-2.0 | Rastreador en Java | release 2026 | Un rastreador hecho para rastreos muy grandes. La configuración y la operación son pesadas para auditar un solo sitio. |
| [Apache StormCrawler](https://github.com/apache/stormcrawler) | Apache-2.0 | Rastreador en Java | release 2026 | Rastreo continuo y distribuido sobre Apache Storm. Hecho para infraestructura de rastreo, no para una auditoría rápida. |
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (del autor) | MIT | CLI (Python) | commit 2026 | Rastrea un host e informa problemas de enlaces internos. No ejecuta JavaScript. |

## Enlaces internos

Función típica de una herramienta de pago: conteo de enlaces de entrada y de
salida, páginas huérfanas, profundidad de rastreo e informes de texto ancla
dentro de un rastreador de auditoría.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (del autor) | MIT | CLI (Python) | commit 2026 | Construye el grafo de enlaces internos e informa páginas huérfanas, páginas con pocos enlaces de entrada y problemas de anclas. Sin renderizado de JavaScript, y la detección del contenido principal es heurística. |
| [NetworkX](https://github.com/networkx/networkx) | BSD-3-Clause | Biblioteca de Python | release 2026 | Análisis de grafos (PageRank, centralidad, caminos más cortos) sobre un grafo de enlaces que usted exporta de cualquier rastreador. No rastrea. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | Su salida de rastreo incluye los enlaces de cada página, que puede convertir en una lista de aristas. El análisis queda a su cargo. |

## Contenido duplicado y casi duplicado

Función típica de una herramienta de pago: informes de páginas duplicadas
exactas y casi duplicadas con un porcentaje de similitud.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [sitemap-similarity-check](https://github.com/LucasFerrazSEO/sitemap-similarity-check) (del autor) | MIT | CLI (Python) | commit 2026 | Lee un sitemap, descarga las páginas y mide la similitud página contra página y por sección. Trabaja a partir del sitemap, así que las páginas que no están en él no se comparan. |
| [datasketch](https://github.com/ekzhu/datasketch) | MIT | Biblioteca de Python | release 2026 | MinHash y LSH para encontrar casi duplicados a escala. Usted le da el texto y escribe el pipeline. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, biblioteca de Python | release 2026 | Extrae el texto principal de una página sin menú ni pie, lo que hace más justa cualquier comparación de duplicados. Extrae; no compara. |

## Sitemaps y lastmod

Función típica de una herramienta de pago: rastreo del sitemap, URL del
sitemap que no son indexables y páginas que faltan en el sitemap.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit) (del autor) | MIT | CLI (Python) | commit 2026 | Verifica si las fechas de `<lastmod>` son plausibles y si las URL listadas deben estar en un sitemap. Lee lo que devuelve el servidor y no puede conocer el historial real de edición de una página. |
| [ultimate-sitemap-parser](https://github.com/GateNLP/ultimate-sitemap-parser) | GPL-3.0 | Biblioteca de Python | release 2026 | Descubre y analiza árboles de sitemaps completos, incluidos los índices de sitemaps. Solo análisis, sin reglas de auditoría. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | `sitemap_to_df` convierte un sitemap (o un índice de sitemaps) en una tabla. Las verificaciones las escribe usted. |

## robots.txt

Función típica de una herramienta de pago: un probador de robots.txt que
indica si una URL está permitida para un user agent determinado.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [google/robotstxt](https://github.com/google/robotstxt) | Apache-2.0 | Biblioteca de C++ | commit 2026 | El analizador y comparador de robots.txt que Google publicó como código abierto. Hay que compilarlo; responde permitido o no permitido y nada más. |
| [Protego](https://github.com/scrapy/protego) | BSD-3-Clause | Biblioteca de Python | release 2026 | Un analizador de robots.txt en Python puro, el que usa Scrapy. Solo biblioteca. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (del autor) | MIT | Datos JSON y CLI (Python) | commit 2026 | Verifica un robots.txt contra una lista versionada de bots de IA. Cubre solo agentes de IA, no las reglas generales. |

## Validación de datos estructurados

Función típica de una herramienta de pago: extracción de JSON-LD, Microdata
y RDFa de cada página rastreada, con errores y advertencias de validación.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [extruct](https://github.com/scrapinghub/extruct) | BSD-3-Clause | Biblioteca de Python | commit 2026 | Extrae JSON-LD, Microdata, RDFa y Open Graph del HTML. Extrae; no verifica los requisitos de resultados enriquecidos de Google. |
| [Structured Data Linter](https://github.com/structured-data/linter) | Unlicense | Aplicación web (Ruby) | commit 2025 | Revisa el marcado schema.org contra el vocabulario. Ritmo de versiones más lento que las otras herramientas de aquí. |
| [PyLD](https://github.com/digitalbazaar/pyld) | BSD-3-Clause | Biblioteca de Python | release 2026 | Un procesador de JSON-LD (expand, compact, flatten), útil para detectar un contexto o un grafo roto. No conoce las reglas de los buscadores. |
| [schema-dts](https://github.com/google/schema-dts) | Apache-2.0 | Tipos de TypeScript | release 2026 | Tipos de Schema.org para TypeScript, de modo que el JSON-LD escrito en código se verifica al compilar. Evita errores al escribir; no audita páginas en vivo. |
| [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) (del autor) | MIT | CLI (Python) | commit 2026 | Verifica la integridad de un `@graph` de JSON-LD: `@id` ausente o duplicado, referencias a nodos que no existen y nodos aislados. No valida el vocabulario. |
| [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) (del autor) | MIT | CLI (Python) | commit 2026 | Compara las preguntas frecuentes visibles con el JSON-LD de `FAQPage` en ambas direcciones. Un solo tipo de schema. |
| [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) (del autor) | MIT | CLI (Python) | commit 2026 | Audita los enlaces `sameAs` de las entidades Organization y Person y verifica si cada URL de perfil todavía responde. Algunas redes sociales bloquean las solicitudes automatizadas, lo que puede aparecer como un falso fallo. |

El Schema Markup Validator de validator.schema.org y la Prueba de resultados
enriquecidos de Google son gratuitos, pero son servicios, no código abierto,
así que quedan fuera del alcance de esta lista.

## Análisis de Search Console y canibalización

Función típica de una herramienta de pago: paneles sobre los datos de Search
Console, con desgloses por consulta y página e informes de canibalización de
palabras clave.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder) (del autor) | MIT | CLI (Python) | commit 2026 | Lee una exportación de Search Console con consulta y página juntas y lista las consultas en las que dos o más URL compiten. Hereda los vacíos de Search Console, como las consultas anonimizadas. |
| [google-searchconsole](https://github.com/joshcarty/google-searchconsole) | MIT | Biblioteca de Python | release 2025 | Un wrapper de la API de Search Console que devuelve datos listos para el análisis. Requiere una cuenta de Google con acceso a la propiedad (gratuita). |
| [searchConsoleR](https://github.com/MarkEdmondson1234/searchConsoleR) | MIT | Paquete de R | commit 2026 | Acceso a la API de Search Console desde R. El mismo requisito de cuenta. |

## Análisis de logs

Función típica de una herramienta de pago: un analizador de logs que muestra
qué URL pidieron los bots de los buscadores, con qué frecuencia y con qué
códigos de estado.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, interfaz de terminal, informe HTML (C) | release 2026 | Un analizador rápido de logs web en general, con vista en vivo en la terminal y un informe HTML. No está construido en torno a los bots de búsqueda o de IA, así que usted filtra los user agents. |
| [lnav](https://github.com/tstack/lnav) | BSD-2-Clause | Interfaz de terminal (C++) | release 2026 | Navega y consulta logs con SQL desde la terminal. De uso general, sin informes de SEO. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | `logs_to_df` convierte los logs en una tabla y `reverse_dns_lookup` ayuda a confirmar si un bot es quien dice ser. El análisis se hace en su propio código. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (del autor) | MIT | CLI (Python) | commit 2026 | Cuenta los accesos por bot de IA conocido en logs combinados de Apache o Nginx. Identifica los bots por user agent, que puede falsificarse. |

## Rastreadores de IA

Función típica de una herramienta de pago: seguimiento de los bots de
búsqueda y de entrenamiento de IA y verificación de qué agentes de IA
permite un sitio.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) | MIT | Lista comunitaria con robots.txt y fragmentos para el servidor | release 2026 | Una lista mantenida de agentes de IA, orientada al bloqueo. Bloquear o permitir cada bot es decisión suya. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (del autor) | MIT | Datos JSON y CLI (Python) | commit 2026 | Una lista versionada de bots de búsqueda y de entrenamiento de IA, con una verificación de robots.txt contra ella. La lista necesita actualizaciones periódicas, como cualquier lista de bots. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (del autor) | MIT | CLI (Python) | commit 2026 | Muestra qué bots de IA visitaron realmente el sitio, a partir de sus propios logs. Requiere acceso a los logs del servidor. |
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, interfaz de terminal, informe HTML (C) | release 2026 | Vista general de logs en la que el tráfico de bots de IA puede filtrarse por user agent. Aquí no se supone que tenga una lista propia de bots de IA. |

## Velocidad de página y Core Web Vitals

Función típica de una herramienta de pago: pruebas de rendimiento
programadas, paneles de Core Web Vitals y alertas.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo de Node.js, integrado en Chrome DevTools | release 2026 | Auditorías de laboratorio de rendimiento, accesibilidad, buenas prácticas y SEO. Los datos de laboratorio difieren de lo que viven los usuarios reales. |
| [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) | Apache-2.0 | CLI, servidor (Node.js) | release 2025 | Ejecuta Lighthouse en cada commit y bloquea las regresiones. Solo datos de laboratorio, y el servidor lo aloja usted. |
| [web-vitals](https://github.com/GoogleChrome/web-vitals) | Apache-2.0 | Biblioteca de JavaScript | release 2026 | Mide las Core Web Vitals en el navegador de los usuarios reales. Necesita un lugar donde enviar y guardar los datos. |
| [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) | MIT | CLI, Docker | release 2026 | Pruebas y monitoreo de rendimiento con navegadores, con paneles de Grafana cuando envía métricas a Graphite o InfluxDB. Más configuración que una sola ejecución de Lighthouse. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, interfaz web (Node.js) | release 2026 | Lighthouse para todo el sitio a la vez. La misma salvedad sobre los datos de laboratorio. |

## hreflang

Función típica de una herramienta de pago: informes de hreflang con enlaces
de retorno ausentes, códigos no válidos y anotaciones en conflicto.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo de Node.js | release 2026 | Su categoría de SEO incluye una auditoría de hreflang para la página probada. Verifica una página a la vez y no comprueba los enlaces de retorno entre páginas. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | La salida de rastreo incluye los datos de hreflang de cada página, así que puede verificar los enlaces de retorno en todo el sitio con su propio código. Sin informe listo. |

Aquí hay un vacío real: no encontramos una herramienta de código abierto
mantenida, dedicada a la validación de hreflang en todo el sitio, que cumpla
los criterios de esta lista. Las sugerencias son bienvenidas.

## Redirecciones y enlaces rotos

Función típica de una herramienta de pago: informes de enlaces rotos,
cadenas y bucles de redirección.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [lychee](https://github.com/lycheeverse/lychee) | Apache-2.0 o MIT | CLI (Rust), GitHub Action | commit 2026 | Un verificador de enlaces rápido para sitios y archivos Markdown y HTML, fácil de ejecutar en CI. Informa el estado de los enlaces; no mapea cadenas de redirección. |
| [muffet](https://github.com/raviqqe/muffet) | MIT | CLI (Go) | release 2026 | Verifica de forma recursiva todos los enlaces de un sitio. La salida se centra en los errores. |
| [LinkChecker](https://github.com/linkchecker/linkchecker) | GPL-2.0 | CLI (Python) | commit 2026 | Verifica los enlaces de documentos web o de sitios completos, con varios formatos de salida. Más lento que las opciones compiladas. |
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Aplicación web (Go, MySQL) | commit 2026 | Informa enlaces rotos y problemas de redirección (temporales, permanentes, bucles) dentro de su auditoría. Requiere la instalación alojada por usted. |

## Análisis de palabras clave y n-gramas

Función típica de una herramienta de pago: frecuencia de términos,
extracción de palabras clave y puntuación de contenido en herramientas de
optimización de contenido.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report) (del autor) | MIT | CLI (Python) | commit 2026 | Densidad y cobertura de una palabra clave, más los bigramas y trigramas más frecuentes. Ajustado a las stopwords del portugués de Brasil. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca de Python | release 2026 | `word_frequency` cuenta palabras y frases, opcionalmente ponderadas por otra métrica. Sin volumen de búsqueda. |
| [KeyBERT](https://github.com/MaartenGr/KeyBERT) | MIT | Biblioteca de Python | commit 2026 | Extracción de palabras clave con embeddings. Descarga un modelo de lenguaje y no sabe lo que la gente busca de verdad. |
| [YAKE](https://github.com/INESCTEC/yake) | AGPL-3.0 (también ofrece licencia comercial) | Biblioteca de Python, CLI | release 2026 | Extracción no supervisada de palabras clave de un solo documento, en varios idiomas. La AGPL impone obligaciones si la distribuye dentro de un servicio en red. |
| [spaCy](https://github.com/explosion/spaCy) | MIT | Biblioteca de Python | release 2026 | Tokenización, lematización y sintagmas nominales, la base para un trabajo serio con n-gramas. El análisis lo construye usted. |

Ninguna de estas herramientas tiene datos de volumen de búsqueda. El volumen
viene de datos de los buscadores o de paneles que las herramientas de pago
licencian o construyen.

## Snippet en la SERP

Función típica de una herramienta de pago: vista previa de título y meta
description con aviso de truncamiento.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure) (del autor) | MIT | CLI (Python) | commit 2026 | Estima el ancho en píxeles de un título y de una meta description. La tabla de anchos es una aproximación heurística, no las métricas exactas de la fuente que usa Google. |
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo de Node.js | release 2026 | Su categoría de SEO señala una meta description ausente. No mide la longitud ni el truncamiento. |

## Validez del HTML y estructura de encabezados

Función típica de una herramienta de pago: verificaciones on-page de H1
ausente o múltiple, orden de los encabezados y errores de marcado.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint) (del autor) | MIT | CLI (Python) | commit 2026 | Verifica la jerarquía de H1 a H6: niveles saltados, más o menos H1 de lo esperado, encabezados vacíos. Un archivo HTML a la vez. |
| [Nu Html Checker (vnu)](https://github.com/validator/validator) | MIT | CLI, servicio web, Java | release 2026 | Valida el marcado HTML contra la especificación. La validez del marcado no es una puntuación de SEO, y una página válida puede tener un esquema de encabezados pobre. |

## Open Graph y vistas previas en redes sociales

Función típica de una herramienta de pago: verificación de las etiquetas de
Open Graph y de las tarjetas sociales.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [og-image-check](https://github.com/LucasFerrazSEO/og-image-check) (del autor) | MIT | CLI (Python) | commit 2026 | Verifica si el `og:image` de una URL existe y mide su tamaño real. Cada red social tiene su propia caché y sus propias reglas. |
| [open-graph-scraper](https://github.com/jshemas/openGraphScraper) | MIT | Biblioteca de Node.js | commit 2026 | Obtiene Open Graph y otros metadatos de una URL. Devuelve los datos; las verificaciones son suyas. |

## Significancia de pruebas A/B

Función típica de una herramienta de pago: calculadoras de significancia e
informes de experimentos en plataformas de experimentación.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [ab-test-significance](https://github.com/LucasFerrazSEO/ab-test-significance) (del autor) | MIT | CLI (Python) | commit 2026 | Prueba z de dos proporciones con p-valor e intervalo de confianza. Un solo diseño de prueba; no ejecuta el experimento. |
| [statsmodels](https://github.com/statsmodels/statsmodels) | BSD-3-Clause | Biblioteca de Python | release 2026 | Pruebas de proporciones, análisis de potencia y mucho más. Requiere saber qué prueba corresponde a su diseño. |
| [Spotify Confidence](https://github.com/spotify/confidence) | Apache-2.0 | Biblioteca de Python | release 2026 | Análisis de pruebas A/B con varias comparaciones y correcciones. Una biblioteca, no una plataforma de pruebas. |
| [GrowthBook](https://github.com/growthbook/growthbook) | MIT, con directorios enterprise bajo una licencia aparte | Plataforma web (alojada por usted) | release 2026 | Feature flags, experimentos y análisis estadístico. Open core: algunas funciones están en directorios bajo la GrowthBook Enterprise License. |

Las pruebas divididas de SEO sobre grupos de páginas tienen sus propios
problemas estadísticos (las páginas no son usuarios independientes), que
ninguna de estas herramientas resuelve por sí sola.

## Preparación para la búsqueda con IA y llms.txt

Función típica de una herramienta de pago: puntuaciones de visibilidad en IA
y verificaciones técnicas para buscadores y asistentes de IA.

| Opción de código abierto | Licencia | Forma | Última actividad vista | Qué cubre y limitación honesta |
|---|---|---|---|---|
| [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) (del autor) | MIT | CLI (Python) | commit 2026 | Una puntuación de 0 a 100 de preparación técnica para ser leído por los buscadores con IA. No mide si alguna IA cita el sitio y no ejecuta JavaScript. |
| [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) (del autor) | MIT | CLI (Python) | commit 2026 | Valida la estructura de un archivo `llms.txt` según la convención propuesta. No hay evidencia pública de que todos los motores de IA lean `llms.txt`. |
| [llms-txt](https://github.com/AnswerDotAI/llms-txt) | Apache-2.0 | Repositorio de la propuesta y módulo de Python | release 2026 | El repositorio detrás de la propuesta `llms.txt`, con un módulo de Python para analizar el archivo. Es una propuesta, no un estándar adoptado por todos los motores. |
| [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) (del autor) | MIT | CLI (Python) | commit 2026 | Muestra una página como Markdown limpio, una aproximación de lo que extrae un lector basado en texto. Cada motor de IA tiene su propio extractor. |
| [Readability.js](https://github.com/mozilla/readability) | Apache-2.0 | Biblioteca de JavaScript | commit 2026 | La biblioteca detrás del modo lectura de Firefox, útil para ver qué conserva un extractor de contenido principal. Una aproximación de la extracción por IA, no una réplica. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, biblioteca de Python | release 2026 | Extracción del contenido principal y de metadatos. La misma salvedad sobre la aproximación. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | CLI, biblioteca de Python | release 2026 | Convierte archivos y HTML a Markdown para usarlos con modelos de lenguaje. Hecho para documentos; no es un auditor de páginas. |
| [Jina Reader](https://github.com/jina-ai/reader) | Apache-2.0 | Servicio que se puede alojar | commit 2026 | El código detrás de un servicio lector que convierte URL en Markdown. Alojarlo uno mismo requiere esfuerzo; la versión alojada es un servicio aparte con sus propios términos. |

## Cómo elegir

Empiece por la tarea, no por la herramienta que va a reemplazar. Si necesita
un informe de todo el sitio y no escribe código, mire primero SEOnaut o
Unlighthouse. Si trabaja en Python o en notebooks, advertools más algunas
bibliotecas cubre rastreo, sitemaps, robots.txt y logs. Para una
verificación única y repetible (un grafo JSON-LD, unas preguntas frecuentes,
un esquema de encabezados, una fecha del sitemap), una pequeña herramienta
de línea de comandos es más fácil de incluir en una lista de verificación de
publicación o en CI. Revise la licencia antes de incluir cualquier
herramienta dentro de un producto: GPL y AGPL conllevan obligaciones que
MIT, BSD y Apache no tienen.

## Preguntas frecuentes

**¿Son realmente gratuitas?**
El código de cada herramienta de esta lista está publicado bajo una licencia
de código abierto aprobada por la OSI y puede usarse sin pagar. Algunas
necesitan infraestructura propia (un servidor, una base de datos, Docker), y
unas pocas ofrecen integraciones opcionales con servicios de pago, como una
API de LLM. Cuando es así, la tabla lo indica.

**¿Reemplazan a las suites de pago?**
No. Cubren tareas específicas. Las suites de pago reúnen datos de terceros
que una herramienta local de código abierto no tiene, como un índice de
backlinks, volumen de búsqueda de palabras clave, historial de seguimiento
de posiciones y datos de la competencia, junto con una interfaz,
programación y soporte. Una herramienta abierta puede hacer muy bien una de
esas tareas y a menudo le da más control sobre el método. No trae los datos
que una suite recopila o compra.

**¿Por qué están en la lista las herramientas del autor?**
Porque cubren tareas que no encontramos cubiertas por otras herramientas de
código abierto mantenidas, o las cubren de otra forma. Están marcadas como
"del autor" en todas las tablas y siguen los mismos criterios de inclusión
que las herramientas de terceros.

**¿Usar estas herramientas mejorará mis posiciones o hará que la IA cite mi sitio?**
Ninguna herramienta puede prometerlo. Estas herramientas le ayudan a
encontrar y corregir problemas técnicos y editoriales. Lo que los buscadores
y los asistentes de IA hacen con una página está fuera del control de
cualquier herramienta.

**¿Con qué frecuencia se actualiza esta lista?**
La fecha de la última verificación está en la sección Metodología. Las
licencias y el estado de mantenimiento cambian, así que revise el
repositorio antes de adoptar una herramienta.

## Limitaciones

La lista es curada, no exhaustiva. "Última actividad vista" es el año de la
versión o el commit más reciente que vimos en la rama por defecto al
verificar; indica que el proyecto está vivo, no que esté libre de errores ni
que se ajuste a su caso. Las notas de limitación son breves a propósito y no
listan todas las funciones de cada herramienta. Las funciones típicas de las
herramientas de pago se describen en términos genéricos; esta lista no
compara precios ni afirma nada sobre los productos de pago más allá de la
categoría evidente a la que pertenecen.

## Metodología

Una herramienta entra en la lista solo si se cumple todo lo siguiente:

1. **Licencia aprobada por la OSI**, verificada en el repositorio oficial
   (el archivo de licencia, no solo el badge). Las herramientas con
   cláusulas adicionales agregadas a una licencia de código abierto quedan
   fuera.
2. **Código fuente público.**
3. **Mantenida en los últimos 24 meses**: al menos una versión o un commit
   en la rama por defecto dentro de los 24 meses anteriores a la fecha de
   verificación.
4. **Sin cuenta de pago obligatoria.** Una cuenta gratuita para una fuente
   de datos que ya es suya (como Google Search Console) es aceptable.
5. **Cubre al menos una tarea de SEO** de la lista anterior, de una forma
   que podamos describir con honestidad.

Última verificación: 2026-09-28. Cada repositorio se abrió en vivo para
confirmar que existe, lo que describe, su licencia y su última versión o
commit.

Ejemplos de herramientas consideradas y dejadas fuera en esa fecha: Yellow
Lab Tools (sin commits en los últimos 24 meses), Greenflare (sin commits en
los últimos 24 meses), Schemarama (repositorio archivado) y Crawl4AI
(licencia Apache 2.0 con una cláusula de atribución agregada, por lo que no
es una licencia OSI pura).

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Ferramentas de SEO e o preço das melhores em 2026](https://lucasferraz.com/blog/melhores-ferramentas-de-seo/) (artículo en lucasferraz.com): herramientas de SEO por función, qué cubre la versión gratuita y el precio de entrada leído en la página oficial.
- [O que é SEO?](https://lucasferrazseo.com/glossario/seo/) (entrada del glosario de Lucas Ferraz SEO): qué es el SEO, cómo Google indexa y clasifica las páginas, con ejemplos prácticos.
- [O que é auditoria de SEO?](https://lucasferrazseo.com/glossario/auditoria-de-seo/) (entrada del glosario de Lucas Ferraz SEO): qué analiza una auditoría de SEO en los pilares técnico, on-page y off-page, cuándo hacerla y cómo leer el informe.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler respetuoso de enlaces internos: páginas huérfanas, profundidad, anclas genéricas, nofollow y redirecciones.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit): Auditoría de la precisión del lastmod del sitemap: fechas de compilación, valores inválidos o futuros, diferencias con la página.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificables (307 ítems) para crear y mantener sitios web, cada ítem enlazado a la documentación primaria.

## Cómo contribuir

Las sugerencias de herramientas, las correcciones de licencias o fechas y
los avisos de enlaces rotos son bienvenidos. Consulte
[CONTRIBUTING.md](CONTRIBUTING.md) para ver los criterios de inclusión y el
formato de una sugerencia.

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

El contenido de esta lista está bajo la licencia
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Vea [LICENSE](LICENSE). Cada herramienta listada aquí tiene su propia
licencia, indicada en las tablas.
