[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# free-open-source-seo-tools

[![Licença: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Uma lista curada e verificada de ferramentas gratuitas e de código aberto
para tarefas específicas de SEO, organizada por **tarefa**, não por marca.
Para cada tarefa você encontra o tipo de recurso que software pago de SEO
costuma oferecer, as opções de código aberto que cobrem essa tarefa, a
licença de cada uma (conferida no repositório oficial), a forma (linha de
comando, biblioteca, aplicação web), o último release ou commit que vimos
e uma observação honesta sobre o que cada opção não faz.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença CC BY 4.0. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

O objetivo é simples: se você buscou uma alternativa grátis ou de código
aberto a uma ferramenta paga de SEO, esta lista mostra qual ferramenta
aberta cobre qual trabalho, e onde ficam as lacunas. Nenhuma ferramenta
daqui substitui uma suíte paga inteira. Cada uma cobre uma ou poucas
tarefas.

## Resumo rápido

| | |
|---|---|
| O que é | Lista curada de ferramentas de SEO gratuitas e de código aberto, organizada por tarefa |
| Para quem é | Quem procura uma alternativa gratuita ou de código aberto a uma ferramenta de SEO paga |
| Problema que resolve | Saber qual ferramenta aberta cobre cada tarefa de SEO e onde estão as lacunas |
| O que inclui | Rastreamento e auditoria técnica, links internos, validação de dados estruturados, análise do Search Console, análise de logs, crawlers de IA, Core Web Vitals |
| Idioma do conteúdo | Português do Brasil, com versões em inglês e espanhol |
| Superfícies relacionadas | Google Search Console |
| Limitações | A lista é curada, não exaustiva, e atividade recente mostra que o projeto está vivo, não que serve para o seu caso |
| Licença | CC BY 4.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Tarefas em resumo](#tarefas-em-resumo)
- [Rastreamento e auditoria técnica](#rastreamento-e-auditoria-técnica)
- [Links internos](#links-internos)
- [Conteúdo duplicado e quase duplicado](#conteúdo-duplicado-e-quase-duplicado)
- [Sitemaps e lastmod](#sitemaps-e-lastmod)
- [robots.txt](#robotstxt)
- [Validação de dados estruturados](#validação-de-dados-estruturados)
- [Análise do Search Console e canibalização](#análise-do-search-console-e-canibalização)
- [Análise de logs](#análise-de-logs)
- [Robôs de IA](#robôs-de-ia)
- [Velocidade e Core Web Vitals](#velocidade-e-core-web-vitals)
- [hreflang](#hreflang)
- [Redirecionamentos e links quebrados](#redirecionamentos-e-links-quebrados)
- [Análise de palavra-chave e n-gramas](#análise-de-palavra-chave-e-n-gramas)
- [Snippet na SERP](#snippet-na-serp)
- [Validade do HTML e estrutura de headings](#validade-do-html-e-estrutura-de-headings)
- [Open Graph e prévias em redes sociais](#open-graph-e-prévias-em-redes-sociais)
- [Significância de teste A/B](#significância-de-teste-ab)
- [Prontidão para busca com IA e llms.txt](#prontidão-para-busca-com-ia-e-llmstxt)
- [Como escolher](#como-escolher)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Método](#método)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Tarefas em resumo

| Tarefa | Recurso típico de ferramenta paga | Opções de código aberto nesta lista |
|---|---|---|
| Rastreamento e auditoria técnica | Rastreador de auditoria de site das suítes comerciais (por exemplo Screaming Frog SEO Spider, Sitebulb ou os módulos de auditoria de site do Semrush e do Ahrefs) | 10 |
| Links internos | Relatórios de links internos dentro de um rastreador de auditoria | 3 |
| Conteúdo duplicado | Relatórios de páginas duplicadas e quase duplicadas dentro de um rastreador de auditoria | 3 |
| Sitemaps e lastmod | Rastreamento do sitemap e relatório de problemas nele | 3 |
| robots.txt | Testador de robots.txt e relatório de URLs bloqueadas | 3 |
| Validação de dados estruturados | Relatórios de dados estruturados dentro de um rastreador de auditoria | 7 |
| Search Console e canibalização | Painéis e relatórios de canibalização construídos sobre dados do Search Console | 3 |
| Análise de logs | Analisadores de log vendidos como aplicativo à parte (por exemplo Screaming Frog Log File Analyser) | 4 |
| Robôs de IA | Acompanhamento de robôs de IA e checagem de robots.txt para agentes de IA | 4 |
| Velocidade e Core Web Vitals | Monitoramento de velocidade e relatórios de desempenho agendados | 5 |
| hreflang | Relatórios de hreflang dentro de um rastreador de auditoria | 2 |
| Redirecionamentos e links quebrados | Relatórios de links quebrados e de cadeias de redirecionamento | 4 |
| Palavra-chave e n-gramas | Extração de palavras-chave e frequência de termos em ferramentas de conteúdo | 5 |
| Snippet na SERP | Prévia de título e meta description com aviso de corte | 2 |
| HTML e headings | Checagens de HTML e de headings na página | 2 |
| Open Graph e redes sociais | Checagem de prévias em redes sociais | 2 |
| Significância de teste A/B | Calculadoras de significância das plataformas de experimentação | 4 |
| Prontidão para IA e llms.txt | Checagens de visibilidade e de prontidão para IA | 8 |

Uma ferramenta pode aparecer em mais de uma tarefa. A lista tem 60
ferramentas distintas: 43 de terceiros e 17 do autor desta lista,
marcadas como "do autor" nas tabelas.

## Rastreamento e auditoria técnica

Recurso típico de ferramenta paga: um rastreador (desktop ou na nuvem) que
busca todas as URLs do site e relata códigos de status, títulos, meta
tags, canonicals, diretivas e sinais parecidos de cada página.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Aplicação web (Go, MySQL) | commit 2026 | Ferramenta de auditoria de SEO que relata links quebrados, redirecionamentos, meta tags ausentes ou duplicadas e ordem de headings por gravidade. Hospedar por conta própria exige Docker e banco de dados. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | Rastreia sites (sobre o Scrapy) e devolve uma tabela com os elementos de cada página, além de funções para sitemaps, robots.txt e logs. O trabalho é em Python ou notebook; não há relatório de auditoria pronto. |
| [python-seo-analyzer](https://github.com/sethblack/python-seo-analyzer) | BSD-3-Clause | CLI, biblioteca Python | commit 2026 | Rastreia um site e aponta problemas comuns da página, com contagem de palavras. A análise opcional por LLM exige chave de API de terceiro. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, interface web (Node.js) | release 2026 | Roda o Lighthouse em todas as páginas que encontra e mostra o resultado em uma interface só. Mede só dado de laboratório, e site grande demora. |
| [Scrapy](https://github.com/scrapy/scrapy) | BSD-3-Clause | Framework Python | release 2026 | Framework de rastreamento maduro. Entrega o rastreador, não as checagens de SEO: as regras são suas. |
| [Crawlee](https://github.com/apify/crawlee) | Apache-2.0 | Biblioteca Node.js | commit 2026 | Biblioteca de rastreamento com modo HTTP simples e modo navegador headless, útil para site que renderiza com JavaScript. Também é framework, não relatório de SEO. |
| [Katana](https://github.com/projectdiscovery/katana) | MIT | CLI (Go) | release 2026 | Rastreador rápido que lista URLs, inclusive as encontradas em JavaScript. Vem da área de reconhecimento de segurança e não confere sinais de SEO. |
| [Apache Nutch](https://github.com/apache/nutch) | Apache-2.0 | Rastreador Java | release 2026 | Rastreador feito para rastreamentos muito grandes. Instalação e operação são pesadas para auditar um site só. |
| [Apache StormCrawler](https://github.com/apache/stormcrawler) | Apache-2.0 | Rastreador Java | release 2026 | Rastreamento contínuo e distribuído sobre o Apache Storm. Feito para infraestrutura de rastreamento, não para auditoria rápida. |
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (do autor) | MIT | CLI (Python) | commit 2026 | Rastreia um host e relata problemas de link interno. Não executa JavaScript. |

## Links internos

Recurso típico de ferramenta paga: contagem de links de entrada e de
saída, páginas órfãs, profundidade de rastreamento e relatórios de texto
âncora dentro de um rastreador de auditoria.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit) (do autor) | MIT | CLI (Python) | commit 2026 | Monta o grafo de links internos e relata páginas órfãs, páginas com poucos links de entrada e problemas de âncora. Não renderiza JavaScript, e a detecção do conteúdo principal é heurística. |
| [NetworkX](https://github.com/networkx/networkx) | BSD-3-Clause | Biblioteca Python | release 2026 | Análise de grafos (PageRank, centralidade, caminhos mínimos) sobre um grafo de links exportado de qualquer rastreador. Não rastreia. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | A saída do rastreamento traz os links de cada página, que você transforma em lista de arestas. A análise fica com você. |

## Conteúdo duplicado e quase duplicado

Recurso típico de ferramenta paga: relatórios de páginas duplicadas e
quase duplicadas com percentual de semelhança.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [sitemap-similarity-check](https://github.com/LucasFerrazSEO/sitemap-similarity-check) (do autor) | MIT | CLI (Python) | commit 2026 | Lê um sitemap, baixa as páginas e mede a semelhança página contra página e por seção. Parte do sitemap, então página fora dele não entra na comparação. |
| [datasketch](https://github.com/ekzhu/datasketch) | MIT | Biblioteca Python | release 2026 | MinHash e LSH para achar quase duplicados em escala. Você fornece o texto e escreve o fluxo. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, biblioteca Python | release 2026 | Extrai o texto principal da página sem menu e rodapé, o que deixa qualquer comparação de duplicidade mais justa. Extrai; não compara. |

## Sitemaps e lastmod

Recurso típico de ferramenta paga: rastreamento do sitemap, URLs do
sitemap que não são indexáveis e páginas que faltam nele.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit) (do autor) | MIT | CLI (Python) | commit 2026 | Confere se as datas de `<lastmod>` são plausíveis e se as URLs listadas deveriam estar no sitemap. Lê o que o servidor devolve e não tem como saber o histórico real de edição da página. |
| [ultimate-sitemap-parser](https://github.com/GateNLP/ultimate-sitemap-parser) | GPL-3.0 | Biblioteca Python | release 2026 | Descobre e lê árvores inteiras de sitemap, inclusive índices de sitemap. Só leitura, sem regras de auditoria. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | `sitemap_to_df` transforma um sitemap (ou um índice de sitemaps) em tabela. As checagens ficam por sua conta. |

## robots.txt

Recurso típico de ferramenta paga: testador de robots.txt que diz se uma
URL está liberada para um user agent.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [google/robotstxt](https://github.com/google/robotstxt) | Apache-2.0 | Biblioteca C++ | commit 2026 | O parser e verificador de robots.txt que o Google publicou em código aberto. Precisa ser compilado; responde liberado ou bloqueado e nada além disso. |
| [Protego](https://github.com/scrapy/protego) | BSD-3-Clause | Biblioteca Python | release 2026 | Parser de robots.txt em Python puro, o mesmo que o Scrapy usa. Só biblioteca. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (do autor) | MIT | Dados em JSON e CLI (Python) | commit 2026 | Confere um robots.txt contra uma lista versionada de robôs de IA. Cobre só agentes de IA, não as regras gerais. |

## Validação de dados estruturados

Recurso típico de ferramenta paga: extração de JSON-LD, Microdata e RDFa
de cada página rastreada, com erros e avisos de validação.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [extruct](https://github.com/scrapinghub/extruct) | BSD-3-Clause | Biblioteca Python | commit 2026 | Extrai JSON-LD, Microdata, RDFa e Open Graph do HTML. Extrai; não confere os requisitos de resultado enriquecido do Google. |
| [Structured Data Linter](https://github.com/structured-data/linter) | Unlicense | Aplicação web (Ruby) | commit 2025 | Confere marcação schema.org contra o vocabulário. Ritmo de lançamento mais lento que o das outras ferramentas daqui. |
| [PyLD](https://github.com/digitalbazaar/pyld) | BSD-3-Clause | Biblioteca Python | release 2026 | Processador de JSON-LD (expand, compact, flatten), útil para pegar contexto ou grafo quebrado. Não conhece regra de buscador. |
| [schema-dts](https://github.com/google/schema-dts) | Apache-2.0 | Tipos TypeScript | release 2026 | Tipos do schema.org para TypeScript, para que o JSON-LD escrito em código seja conferido na compilação. Evita erro na escrita; não audita página publicada. |
| [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) (do autor) | MIT | CLI (Python) | commit 2026 | Confere a integridade de um `@graph` JSON-LD: `@id` ausente ou duplicado, referência a nó que não existe e nó isolado. Não valida vocabulário. |
| [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) (do autor) | MIT | CLI (Python) | commit 2026 | Compara as perguntas visíveis do FAQ com o JSON-LD `FAQPage` nos dois sentidos. Um tipo de schema só. |
| [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) (do autor) | MIT | CLI (Python) | commit 2026 | Audita os links `sameAs` das entidades Organization e Person e confere se cada URL de perfil ainda responde. Algumas redes sociais bloqueiam requisição automatizada, o que pode aparecer como falha falsa. |

O Schema Markup Validator (validator.schema.org) e o Teste de
pesquisa aprimorada do Google são de uso gratuito, mas são serviços, não código
aberto, e por isso ficam fora do escopo desta lista.

## Análise do Search Console e canibalização

Recurso típico de ferramenta paga: painéis sobre os dados do Search
Console, com recortes por consulta e por página, e relatórios de
canibalização de palavra-chave.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder) (do autor) | MIT | CLI (Python) | commit 2026 | Lê uma exportação do Search Console com consulta e página juntas e lista as consultas em que duas ou mais URLs competem. Herda as lacunas do Search Console, como as consultas anonimizadas. |
| [google-searchconsole](https://github.com/joshcarty/google-searchconsole) | MIT | Biblioteca Python | release 2025 | Camada sobre a API do Search Console que devolve os dados prontos para análise. Exige conta Google com acesso à propriedade (gratuita). |
| [searchConsoleR](https://github.com/MarkEdmondson1234/searchConsoleR) | MIT | Pacote R | commit 2026 | Acesso à API do Search Console pelo R. Mesma exigência de conta. |

## Análise de logs

Recurso típico de ferramenta paga: um analisador de logs que mostra quais
URLs os robôs de busca pediram, com que frequência e com que código de
status.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, interface no terminal, relatório HTML (C) | release 2026 | Analisador de logs web geral e rápido, com visão ao vivo no terminal e relatório HTML. Não foi feito em torno de robôs de busca ou de IA, então o filtro de user agent é seu. |
| [lnav](https://github.com/tstack/lnav) | BSD-2-Clause | Interface no terminal (C++) | release 2026 | Navega e consulta logs com SQL no terminal. Uso geral, sem relatório de SEO. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | `logs_to_df` transforma logs em tabela e `reverse_dns_lookup` ajuda a confirmar se um robô é quem diz ser. A análise acontece no seu código. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (do autor) | MIT | CLI (Python) | commit 2026 | Conta os acessos de cada robô de IA conhecido em logs Apache ou Nginx no formato combined. Identifica o robô pelo user agent, que pode ser falsificado. |

## Robôs de IA

Recurso típico de ferramenta paga: acompanhamento dos robôs de busca e de
treinamento de IA e checagem de quais agentes de IA o site libera.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) | MIT | Lista comunitária com robots.txt e trechos de configuração de servidor | release 2026 | Lista mantida de agentes de IA, orientada a bloqueio. Bloquear ou liberar cada robô é decisão sua. |
| [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) (do autor) | MIT | Dados em JSON e CLI (Python) | commit 2026 | Lista versionada de robôs de busca e de treinamento de IA, com checagem de robots.txt contra ela. A lista precisa de atualização periódica, como toda lista de robôs. |
| [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) (do autor) | MIT | CLI (Python) | commit 2026 | Mostra quais robôs de IA de fato visitaram, a partir dos seus logs. Exige acesso ao log do servidor. |
| [GoAccess](https://github.com/allinurl/goaccess) | MIT | CLI, interface no terminal, relatório HTML (C) | release 2026 | Visão geral do log em que o tráfego de robôs de IA pode ser filtrado por user agent. Esta lista não presume que ele tenha lista própria de robôs de IA. |

## Velocidade e Core Web Vitals

Recurso típico de ferramenta paga: testes de desempenho agendados,
painéis de Core Web Vitals e alertas.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo Node.js, embutido no Chrome DevTools | release 2026 | Auditorias de laboratório de desempenho, acessibilidade, boas práticas e SEO. Dado de laboratório difere do que o usuário real vive. |
| [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) | Apache-2.0 | CLI, servidor (Node.js) | release 2025 | Roda o Lighthouse a cada commit e barra regressões. Só dado de laboratório, e o servidor é você quem hospeda. |
| [web-vitals](https://github.com/GoogleChrome/web-vitals) | Apache-2.0 | Biblioteca JavaScript | release 2026 | Mede os Core Web Vitals no navegador dos usuários reais. Você precisa de um lugar para enviar e guardar os dados. |
| [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) | MIT | CLI, Docker | release 2026 | Teste e monitoramento de desempenho com navegadores, com painéis quando ligado a Graphite ou InfluxDB e Grafana. Mais configuração que uma rodada avulsa do Lighthouse. |
| [Unlighthouse](https://github.com/harlan-zw/unlighthouse) | MIT | CLI, interface web (Node.js) | release 2026 | Lighthouse no site inteiro de uma vez. Mesma ressalva do dado de laboratório. |

## hreflang

Recurso típico de ferramenta paga: relatórios de hreflang com link de
retorno ausente, código inválido e anotações em conflito.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo Node.js | release 2026 | A categoria de SEO inclui uma auditoria de hreflang da página testada. Confere uma página por vez e não verifica o link de retorno entre páginas. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | A saída do rastreamento traz os dados de hreflang de cada página, então você confere os links de retorno do site no seu código. Sem relatório pronto. |

Existe uma lacuna real aqui: não encontramos ferramenta de código aberto
mantida e dedicada à validação de hreflang no site inteiro que atenda aos
critérios desta lista. Sugestões são bem-vindas.

## Redirecionamentos e links quebrados

Recurso típico de ferramenta paga: relatórios de links quebrados, cadeias
e loops de redirecionamento.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [lychee](https://github.com/lycheeverse/lychee) | Apache-2.0 ou MIT | CLI (Rust), GitHub Action | commit 2026 | Verificador de links rápido para sites e arquivos Markdown e HTML, fácil de rodar em CI. Relata o status do link; não mapeia cadeias de redirecionamento. |
| [muffet](https://github.com/raviqqe/muffet) | MIT | CLI (Go) | release 2026 | Confere recursivamente todos os links de um site. Saída focada nos erros. |
| [LinkChecker](https://github.com/linkchecker/linkchecker) | GPL-2.0 | CLI (Python) | commit 2026 | Confere links em documentos web ou em sites inteiros, com vários formatos de saída. Mais lento que as opções compiladas. |
| [SEOnaut](https://github.com/StJudeWasHere/seonaut) | MIT | Aplicação web (Go, MySQL) | commit 2026 | Relata links quebrados e problemas de redirecionamento (temporário, permanente, loop) dentro da auditoria. Exige a instalação própria. |

## Análise de palavra-chave e n-gramas

Recurso típico de ferramenta paga: frequência de termos, extração de
palavras-chave e nota de conteúdo em ferramentas de otimização de
conteúdo.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report) (do autor) | MIT | CLI (Python) | commit 2026 | Densidade e cobertura de uma palavra-chave, com os bigramas e trigramas mais frequentes. Ajustado para as stopwords do português brasileiro. |
| [advertools](https://github.com/eliasdabbas/advertools) | MIT | Biblioteca Python | release 2026 | `word_frequency` conta palavras e expressões, com peso opcional por outra métrica. Sem volume de busca. |
| [KeyBERT](https://github.com/MaartenGr/KeyBERT) | MIT | Biblioteca Python | commit 2026 | Extração de palavras-chave com embeddings. Baixa um modelo de linguagem e não sabe o que as pessoas de fato buscam. |
| [YAKE](https://github.com/INESCTEC/yake) | AGPL-3.0 (também oferece licença comercial) | Biblioteca Python, CLI | release 2026 | Extração de palavras-chave sem supervisão a partir de um documento, em vários idiomas. A AGPL traz obrigações se você a embutir em um serviço de rede. |
| [spaCy](https://github.com/explosion/spaCy) | MIT | Biblioteca Python | release 2026 | Tokenização, lematização e sintagmas nominais, a base para trabalho sério com n-gramas. A análise você constrói. |

Nenhuma dessas ferramentas tem volume de busca. Volume vem de dado dos
buscadores ou de painéis que as ferramentas pagas licenciam ou montam.

## Snippet na SERP

Recurso típico de ferramenta paga: prévia de título e meta description
com aviso de corte.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure) (do autor) | MIT | CLI (Python) | commit 2026 | Estima a largura em pixels de um título e de uma meta description. A tabela de larguras é uma aproximação heurística, não a métrica exata da fonte que o Google usa. |
| [Lighthouse](https://github.com/GoogleChrome/lighthouse) | Apache-2.0 | CLI, módulo Node.js | release 2026 | A categoria de SEO aponta meta description ausente. Não mede tamanho nem corte. |

## Validade do HTML e estrutura de headings

Recurso típico de ferramenta paga: checagens de H1 ausente ou repetido,
ordem de headings e erros de marcação.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint) (do autor) | MIT | CLI (Python) | commit 2026 | Confere a hierarquia de H1 a H6: nível pulado, H1 a mais ou a menos, heading vazio. Um arquivo HTML por vez. |
| [Nu Html Checker (vnu)](https://github.com/validator/validator) | MIT | CLI, serviço web, Java | release 2026 | Valida a marcação HTML contra a especificação. Validade de marcação não é nota de SEO, e uma página válida pode ter um esqueleto de headings ruim. |

## Open Graph e prévias em redes sociais

Recurso típico de ferramenta paga: checagem das tags de Open Graph e dos
cartões de redes sociais.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [og-image-check](https://github.com/LucasFerrazSEO/og-image-check) (do autor) | MIT | CLI (Python) | commit 2026 | Confere se o `og:image` de uma URL existe e mede o tamanho real da imagem. Cada rede social tem cache e regras próprios. |
| [open-graph-scraper](https://github.com/jshemas/openGraphScraper) | MIT | Biblioteca Node.js | commit 2026 | Busca o Open Graph e outros metadados de uma URL. Devolve os dados; as checagens são suas. |

## Significância de teste A/B

Recurso típico de ferramenta paga: calculadoras de significância e
relatórios de experimento nas plataformas de experimentação.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [ab-test-significance](https://github.com/LucasFerrazSEO/ab-test-significance) (do autor) | MIT | CLI (Python) | commit 2026 | Teste z de duas proporções com p-valor e intervalo de confiança. Um desenho de teste só; não roda o experimento. |
| [statsmodels](https://github.com/statsmodels/statsmodels) | BSD-3-Clause | Biblioteca Python | release 2026 | Testes de proporção, análise de poder e muito mais. Exige saber qual teste serve ao seu desenho. |
| [Spotify Confidence](https://github.com/spotify/confidence) | Apache-2.0 | Biblioteca Python | release 2026 | Análise de teste A/B com comparações múltiplas e correções. Biblioteca, não plataforma de teste. |
| [GrowthBook](https://github.com/growthbook/growthbook) | MIT, com diretórios enterprise sob licença separada | Plataforma web (hospedada por você) | release 2026 | Feature flags, experimentos e análise estatística. Modelo open core: alguns recursos ficam em diretórios sob a GrowthBook Enterprise License. |

Teste dividido de SEO em grupos de páginas tem problemas estatísticos
próprios (páginas não são usuários independentes), que nenhuma dessas
ferramentas resolve sozinha.

## Prontidão para busca com IA e llms.txt

Recurso típico de ferramenta paga: notas de visibilidade em IA e
checagens técnicas para buscadores e assistentes com IA.

| Opção de código aberto | Licença | Forma | Última atividade vista | O que cobre e limitação honesta |
|---|---|---|---|---|
| [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) (do autor) | MIT | CLI (Python) | commit 2026 | Nota de 0 a 100 de prontidão técnica para ser lido por buscadores com IA. Não mede se alguma IA cita o site, e não executa JavaScript. |
| [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) (do autor) | MIT | CLI (Python) | commit 2026 | Valida a estrutura de um arquivo `llms.txt` contra a convenção proposta. Não há evidência pública de que todo buscador com IA leia o `llms.txt`. |
| [llms-txt](https://github.com/AnswerDotAI/llms-txt) | Apache-2.0 | Repositório da proposta e módulo Python | release 2026 | O repositório por trás da proposta do `llms.txt`, com um módulo Python para ler o arquivo. É uma proposta, não um padrão adotado por todos os buscadores. |
| [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) (do autor) | MIT | CLI (Python) | commit 2026 | Mostra a página como Markdown limpo, uma aproximação do que um leitor baseado em texto extrai. Cada buscador com IA tem o próprio extrator. |
| [Readability.js](https://github.com/mozilla/readability) | Apache-2.0 | Biblioteca JavaScript | commit 2026 | A biblioteca por trás do modo leitura do Firefox, útil para ver o que um extrator de conteúdo principal mantém. Aproximação da extração por IA, não réplica. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache-2.0 | CLI, biblioteca Python | release 2026 | Extração de conteúdo principal e de metadados. Mesma ressalva de aproximação. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | CLI, biblioteca Python | release 2026 | Converte arquivos e HTML em Markdown para uso com modelos de linguagem. Feito para documentos; não audita página. |
| [Jina Reader](https://github.com/jina-ai/reader) | Apache-2.0 | Serviço que você pode hospedar | commit 2026 | O código por trás de um serviço que converte URL em Markdown. Hospedar dá trabalho; a versão hospedada é um serviço à parte, com termos próprios. |

## Como escolher

Comece pela tarefa, não pela ferramenta que você quer trocar. Se você
precisa de um relatório para o site inteiro e não escreve código, olhe
primeiro o SEOnaut ou o Unlighthouse. Se você trabalha com Python ou
notebooks, o advertools com algumas bibliotecas cobre rastreamento,
sitemaps, robots.txt e logs. Para uma checagem única e repetível (um grafo
JSON-LD, um FAQ, um esqueleto de headings, uma data de sitemap), uma
ferramenta pequena de linha de comando entra com mais facilidade em um
checklist de publicação ou em um CI. Confira a licença antes de embutir
qualquer ferramenta em um produto: GPL e AGPL trazem obrigações que MIT, BSD
e Apache não trazem.

## Perguntas frequentes

**Essas ferramentas são mesmo grátis?**
O código de todas as ferramentas da lista é publicado sob uma licença de
código aberto aprovada pela OSI e pode ser usado sem pagar. Algumas exigem
infraestrutura própria (servidor, banco de dados, Docker), e poucas
oferecem integração opcional com serviço pago, como uma API de LLM. Onde
isso acontece, a tabela avisa.

**Elas substituem as suítes pagas?**
Não. Elas cobrem tarefas específicas. As suítes pagas juntam dados de
terceiros que uma ferramenta aberta rodando na sua máquina não tem, como
índice de backlinks, volume de busca de palavras-chave, histórico de
posições e dados de concorrentes, além de interface, agendamento e
suporte. Uma ferramenta aberta pode fazer muito bem uma dessas tarefas, e
muitas vezes dá mais controle sobre o método. Ela não traz os dados que
uma suíte coleta ou compra.

**Por que as ferramentas do autor estão na lista?**
Porque cobrem tarefas que não encontramos cobertas por outras ferramentas
de código aberto mantidas, ou cobrem de outro jeito. Elas aparecem
marcadas como "do autor" em todas as tabelas e seguem os mesmos critérios
de inclusão das ferramentas de terceiros.

**Usar essas ferramentas melhora minha posição ou faz a IA citar meu site?**
Nenhuma ferramenta pode prometer isso. Elas ajudam a achar e corrigir
problemas técnicos e editoriais. O que buscadores e assistentes com IA
fazem com uma página está fora do controle de qualquer ferramenta.

**Com que frequência a lista é atualizada?**
A data da última conferência está na seção Método. Licença e situação de
manutenção mudam, então confira o repositório antes de adotar uma
ferramenta.

## Limitações

A lista é curada, não completa. "Última atividade vista" é o ano do
release ou commit mais recente que vimos no branch principal na data da
conferência; indica que o projeto está vivo, não que está livre de erro
nem que serve ao seu caso. As observações de limitação são curtas de
propósito e não listam todos os recursos de cada ferramenta. Os recursos
típicos de ferramentas pagas estão descritos em termos genéricos; esta
lista não compara preços nem afirma nada sobre produtos pagos além da
categoria óbvia a que pertencem.

## Método

Uma ferramenta entra na lista só se tudo isto for verdade:

1. **Licença aprovada pela OSI**, conferida no repositório oficial (no
   arquivo de licença, não só no selo). Ferramentas com cláusula extra
   somada a uma licença de código aberto ficam de fora.
2. **Código-fonte público.**
3. **Mantida nos últimos 24 meses**: ao menos um release ou commit no
   branch principal nos 24 meses anteriores à data da conferência.
4. **Sem conta paga obrigatória.** Conta gratuita de uma fonte de dados
   que já é sua (como o Google Search Console) é aceita.
5. **Cobre ao menos uma tarefa de SEO** da lista acima, de um jeito que
   dá para descrever com honestidade.

Última conferência: 2026-09-28. Cada repositório foi aberto ao vivo para
confirmar que existe, o que descreve, a licença e o último release ou
commit.

Exemplos de ferramentas avaliadas e deixadas de fora nessa data: Yellow
Lab Tools (sem commit nos últimos 24 meses), Greenflare (sem commit nos
últimos 24 meses), Schemarama (repositório arquivado) e Crawl4AI (licença
Apache 2.0 com cláusula de atribuição acrescentada, portanto não é uma
licença OSI pura).

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [Ferramentas de SEO e o preço das melhores em 2026](https://lucasferraz.com/blog/melhores-ferramentas-de-seo/) (artigo no lucasferraz.com): ferramentas de SEO por função, o que a versão gratuita cobre e o preço de entrada lido na página oficial.
- [O que é SEO?](https://lucasferrazseo.com/glossario/seo/) (verbete do glossário da Lucas Ferraz SEO): o que é SEO, como o Google indexa e classifica páginas, com exemplos práticos.
- [O que é auditoria de SEO?](https://lucasferrazseo.com/glossario/auditoria-de-seo/) (verbete do glossário da Lucas Ferraz SEO): o que a auditoria de SEO analisa nos pilares técnico, on-page e off-page, quando fazer e como ler o relatório.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler educado de links internos: páginas órfãs, profundidade, âncoras genéricas, nofollow e redirecionamentos.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encontra consultas do Google Search Console divididas entre duas ou mais URLs do site.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que confere a hierarquia de headings: H1 único, sem nível pulado, sem heading vazio.
- [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit): Auditoria da precisão do lastmod do sitemap: datas de build, valores inválidos ou futuros, divergência com a página.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que pontua a prontidão técnica de um site para a busca com IA (llms.txt, bots de IA no robots.txt, schema de entidade).
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificáveis (307 itens) para criar e manter sites, cada item ligado à documentação primária.

## Como contribuir

Sugestões de ferramentas, correções de licença ou de data e avisos de
link quebrado são bem-vindos. Veja o [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md)
para os critérios de inclusão e o formato de uma sugestão.

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

O conteúdo desta lista está licenciado sob
[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt_BR).
Veja o arquivo [LICENSE](LICENSE). Cada ferramenta listada tem a própria
licença, indicada nas tabelas.
