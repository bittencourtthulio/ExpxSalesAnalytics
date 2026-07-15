---
description: Recebe o site de um cliente, pesquisa a empresa na internet e cria/atualiza o briefing.md na pasta do cliente.
argument-hint: <site-do-cliente> (ex.: acme.com ou https://acme.com)
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, Glob
---

Crie um briefing completo do cliente cujo site é: **$ARGUMENTS**

Se `$ARGUMENTS` estiver vazio, peça o site do cliente antes de continuar. Todo o conteúdo é
escrito em **português do Brasil**. Leia o `CLAUDE.md` do projeto para as convenções de slug.

## Passos (crie um todo por item)

1. **Derivar o slug** a partir do domínio do site: remova protocolo/`www`, pegue o nome antes do
   primeiro ponto e aplique a convenção de slug do CLAUDE.md. Ex.: `https://www.acme-ltda.com.br`
   → `acme-ltda`. Liste `clientes/` e, se já existir pasta parecida, **reaproveite-a** (na dúvida
   sobre qual cliente é, pergunte).

2. **Ler o site do cliente** com WebFetch (home + páginas óbvias como "sobre", "produtos",
   "soluções", "clientes"). Extraia: o que a empresa faz, setor, porte, produtos/serviços,
   mercado-alvo, proposta de valor e presença geográfica.

3. **Pesquisar sinais de negócio** com WebSearch: notícias recentes, rodadas de investimento,
   crescimento, contratações, expansão, prêmios, mudanças de liderança — gatilhos de venda.
   Faça 2-4 buscas com o nome da empresa + termos como "notícias", "investimento", "expansão".

4. **Formular hipóteses GPCT/BANT + ângulo ExpX:** com base na pesquisa, infira possíveis metas
   (Goals), desafios (Challenges) e dores, e aponte onde a ExpX pode ajudar. Deixe explícito que
   são **hipóteses a validar na reunião**, não fatos.

5. **Gravar** `clientes/<slug>/briefing.md` no template abaixo. Se já existir um briefing,
   **atualize acumulando** — preserve o que continua válido, sinalize o que mudou, não sobrescreva
   às cegas.

6. **Resumir ao usuário:** 3-5 destaques + link markdown clicável para o arquivo.

## Regras

- **Cite as fontes:** cada afirmação relevante traz a URL de onde veio (rodapé "Fontes").
- **Não invente.** Dado que a pesquisa não confirmou → "não informado". Distinga claramente
  **fato pesquisado** de **hipótese inferida**.
- Se o site exigir JS/login e o WebFetch falhar, tente o `browser-harness` como último recurso.

## Template — `clientes/<slug>/briefing.md`

```markdown
# Briefing: <Nome da Empresa>

- **Site:** <url> · **Slug:** <slug>
- **Briefing criado em:** <data> · **Última atualização:** <data>

## Visão geral da empresa
- **O que faz / setor:** …
- **Porte / presença:** …
- **Produtos / serviços:** …
- **Mercado-alvo:** …
- **Proposta de valor:** …
- **Decisores públicos (se encontrados):** …

## Sinais de negócio / notícias
- … (com data e fonte) — por que é um gatilho de venda

## Hipóteses GPCT/BANT + ângulo ExpX  *(a validar na reunião)*
- **Goals (hipótese):** …
- **Challenges / dores (hipótese):** …
- **Timeline / urgência (hipótese):** …
- **Onde a ExpX pode ajudar:** …

## Fontes
- <url> — o que embasou
```
