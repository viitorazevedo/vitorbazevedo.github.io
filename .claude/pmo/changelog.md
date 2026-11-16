# Changelog do projeto (governança)

Registro de eventos relevantes de gestão do site: publicações, auditorias de consistência
rodadas e o que encontraram, e decisões de projeto que não ficam óbvias só olhando o `git log`
(ex: "decidimos não usar mais a categoria X", "adiada a migração de assets/css/style.css").
Mantido pelo agente `pmo`; entradas mais recentes no topo.

Formato de cada entrada: `## YYYY-MM-DD — título curto`, seguido de 1-3 linhas de contexto.

---

## 2026-11-16 — Auditoria de consistência (nada a corrigir)

Nav, sitemap (5 URLs), cards vs `blog/*.html` (2/2), contador (`2`), rodapé (2026 em todas as
páginas) e links/imagens internos: tudo consistente. Charge PNG referenciada no post de
facilitação; o SVG em `assets/images` é só fonte, não referenciado (intencional). Backlog: só o
post "Como estruturar um backlog" pendente (Em rascunho).

## 2026-11-12 — Links para a ACK Consultoria (backlinking)

Card "Consultoria para Empresas" em Atuação, item no Contato, link no rodapé de todas as páginas
(e no template de post), link no author-box dos posts e `worksFor` no JSON-LD da home. Decisão:
o link vai só do site pessoal para a ACK; o site da ACK não cita o nome pessoal.

## 2026-09-29 — Publicação: Lições de facilitação ágil em times distribuídos

Post publicado em `blog/licoes-facilitacao-agil-times-distribuidos.html` (categoria Agilidade).
Rascunho herdado de uma sessão anterior (texto já calibrado na voz do autor), então pulou o
`writer` — passou por `editor` (sem alterações necessárias) e `seo-optimizer` (ajustou H1 e meta
description), depois o autor revisou e editou o corpo manualmente antes do `publisher` gerar o
HTML final. `blog.html` e `sitemap.xml` atualizados; rascunho removido após publicação.

## 2026-08-27 — Criação da skill site-pessoal e do pipeline de agentes

Estruturada a skill `site-pessoal` (fluxo de post/portfólio/deploy), depois dividida em
subagentes especializados (`writer`, `editor`, `seo-optimizer`, `publisher`) com perfil de voz do
autor mapeado a partir de correções reais em posts anteriores. Backlog inicial de conteúdo
populado com o post já publicado e dois rascunhos herdados de uma sessão anterior (backlog e
facilitação ágil), ainda não publicados neste site.
