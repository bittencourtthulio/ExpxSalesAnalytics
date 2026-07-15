---
description: Pesquisa na internet software houses dentro do ICP da ExpX e retorna até 5 novos prospects nunca mapeados, mantendo histórico anti-duplicação.
argument-hint: [foco opcional] (ex.: "ERP para varejo", "Sul do Brasil") — deixe vazio para busca aberta
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, Glob
---

Pesquise na internet **software houses brasileiras dentro do ICP da ExpX** e devolva **até 5
prospects novos** (que nunca foram mapeados antes). Foco opcional desta rodada: **$ARGUMENTS**

Todo o conteúdo é escrito em **português do Brasil**.

## Contexto obrigatório

**Leia [`Company.md`](../../Company.md) ANTES de buscar.** O ICP é o filtro de tudo aqui:

- **Software house brasileira**, na maioria com produto central **ERP** (ou sistema de gestão
  vertical/segmentado).
- **Fatura até no máximo R$ 10M/ano** — empresa pequena a média, time enxuto, frequentemente
  liderada pelo próprio fundador (técnico de origem).
- **Descarte** quem está fora: grandes ERPs (TOTVS, SAP, Senior, Sankhya e afins), consultorias
  que só revendem/implementam ERP de terceiros, agências de software sob demanda sem produto
  próprio, e empresas claramente acima de R$ 10M/ano.

## Passos (crie um todo por item)

1. **Ler o histórico de mapeados.** Se `prospeccao/mapeados.csv` existir, leia-o inteiro — é a
   lista anti-duplicação. Cada linha já mapeada NÃO pode voltar. Se a pasta/arquivo não existir,
   esta é a primeira rodada (histórico vazio). Guarde o conjunto de domínios e nomes já vistos.

2. **Buscar candidatos** com WebSearch (faça 3-6 buscas variando os termos, incorporando o foco
   de `$ARGUMENTS` se houver). Exemplos de queries:
   - `"software house" ERP <segmento> Brasil`
   - `sistema de gestão ERP para <nicho> empresa desenvolvedora`
   - `software house ERP <região/estado>`
   - variações por vertical: construção, varejo, agro, saúde, logística, contabilidade etc.

   Busque **empresas com produto ERP próprio e porte pequeno/médio**. Priorize nichos verticais —
   é onde vive o ICP.

3. **Filtrar contra o ICP e o histórico.** Para cada candidato:
   - Confirme (com uma busca/WebFetch rápido no site quando necessário) que é software house com
     produto ERP próprio e que **aparenta** faturar até R$ 10M/ano (time pequeno, produto de nicho,
     sem sinais de grande porte). Na dúvida de porte, prefira incluir e **sinalizar a incerteza**.
   - **Remova qualquer um já presente** no `mapeados.csv` (compare por domínio raiz — sem `www`,
     sem protocolo — e por nome). Deduplique também dentro da própria rodada.
   - Pare quando tiver **5 novos válidos** (ou menos, se a busca não render — nunca invente para
     completar 5).

4. **Coletar dados básicos** de cada prospect novo. Faça WebFetch da home só se precisar confirmar.
   Para cada um, capture **apenas o essencial**:
   - **Nome** da empresa
   - **Site** (domínio)
   - **Descrição** curta (1 frase: o que faz / qual ERP / nicho)
   - **Um contato**: e-mail, telefone/WhatsApp, LinkedIn ou Instagram — o que estiver público.
     Se nada for público, `não informado`.

5. **Gravar no histórico.** Garanta que `prospeccao/` existe (`mkdir -p prospeccao`). Se o CSV
   ainda não existir, crie-o com o cabeçalho abaixo. **Anexe** (append, nunca sobrescreva) uma
   linha por prospect novo:

   ```
   data,slug,nome,site,descricao,contato,foco_busca,fonte
   ```

   - `data` = data de hoje (`YYYY-MM-DD`).
   - `slug` = convenção do `CLAUDE.md` (minúsculas, sem acento, espaços→hífen; base no domínio).
   - Campos com vírgula devem ir entre aspas duplas para não quebrar o CSV.
   - `fonte` = URL de onde veio o candidato.

6. **Resumir ao usuário** os novos prospects desta rodada numa tabela markdown
   (Nome · Site · Descrição · Contato), diga quantos já havia no histórico e link clicável para
   [`prospeccao/mapeados.csv`](../../prospeccao/mapeados.csv). Se vieram menos de 5, explique por quê
   (histórico já cobriu / poucos candidatos dentro do ICP).

## Regras

- **Nunca repita** um prospect já no `mapeados.csv`. O histórico é a fonte de verdade da
  deduplicação — na dúvida se dois registros são a mesma empresa, trate como o mesmo (não duplique).
- **Dados básicos apenas.** Não faça briefing completo aqui — isso é papel do
  [`/criar-cliente`](criar-cliente.md). O objetivo desta rodada é *descobrir e enfileirar* prospects.
- **Não invente.** Contato/porte que a pesquisa não confirmou → `não informado`. Distinga o que é
  fato pesquisado do que é hipótese de porte.
- **Máximo 5 por rodada.** Se encontrar mais candidatos válidos, mapeie 5 e mencione que há mais
  para a próxima rodada.
- Para preparar a reunião de um prospect mapeado aqui, o usuário roda `/criar-cliente <site>`.
