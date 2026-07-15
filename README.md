# ExpxSalesAnalytics

Harness de agentes (Claude Code) para análise de reuniões de vendas do time comercial da ExpX.

Não há aplicação em código: este projeto é uma estrutura de **skills**, **subagents** e
**commands** que o Claude opera sob demanda. A partir do caminho de uma ata/transcrição de
reunião, ele executa um fluxo padronizado e grava os resultados em pastas versionadas por
entidade (cliente e vendedor).

> Todo conteúdo — instruções, skills, perfis e análises — é escrito em **português do Brasil**.

## O que o harness faz

A partir de uma ata de reunião, produz três coisas:

1. **Ingestão da ata** — leitura do arquivo e extração de metadados (data, participantes,
   empresa-cliente, quem é vendedor, estágio do negócio).
2. **Perfil do cliente e das pessoas** — quem é a empresa, cada pessoa, papel, dores, objeções,
   sinais de compra e poder de decisão, estruturado em **GPCT/BANT**.
3. **Análise de performance do vendedor** — avaliação da atuação do vendedor contra um rubric de
   vendas consultivas, com evidências da transcrição e recomendações.

O conhecimento é cumulativo: cada cliente e cada vendedor tem um `perfil.md` vivo, enriquecido a
cada nova reunião, além de um registro imutável por reunião.

## Como usar

Informe ao Claude o caminho de um arquivo de ata:

> "Analisa a reunião em `transcricoes/2026-07-14-acme.txt`"

Isso dispara a skill **`analisar-reuniao`**, que orquestra o fluxo completo.

Fluxos de preparação:

- **`/criar-cliente <site>`** — pesquisa a empresa na internet e gera `clientes/<slug>/briefing.md`
  (material de pré-reunião).
- **`/prospectar [foco]`** — busca software houses dentro do ICP e devolve até 5 prospects novos.

Fluxo natural: `/prospectar` → `/criar-cliente <site>` → `analisar-reuniao`.

## Estrutura

```
CLAUDE.md                          # instruções do harness (leia primeiro)
Company.md                         # quem é a ExpX, ICP, portfólio, pilares
.claude/
  commands/                        # /prospectar, /criar-cliente
  skills/analisar-reuniao/         # orquestra o fluxo completo
  agents/                          # subagents: mapeador-cliente, analista-vendedor
clientes/                          # (dados — não versionado) perfis e reuniões por cliente
vendedores/                        # (dados — não versionado) performance por vendedor
prospeccao/                        # (dados — não versionado) histórico anti-duplicação
transcricoes/                      # (dados — não versionado) atas brutas
```

As pastas de dados (`clientes/`, `vendedores/`, `prospeccao/`, `transcricoes/`) são mantidas
vazias no repositório via `.gitkeep` e ignoradas pelo `.gitignore` — nenhum dado de cliente,
vendedor, prospect ou transcrição é versionado.

## Requisitos

- [Claude Code](https://claude.com/claude-code) com acesso às skills, agents e commands em `.claude/`.
