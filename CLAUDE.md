# ExpxSalesAnalytics

Harness de agentes para análise de reuniões de vendas do time comercial da ExpX.

Você (Claude) recebe o caminho de uma ata/transcrição de reunião, executa um fluxo
padronizado de análise e grava os resultados em pastas versionadas por entidade.
**Não há aplicação em código** — este projeto é uma estrutura de skills e subagents
que você opera sob demanda.

Todo conteúdo — instruções, skills, perfis e análises — é escrito em **português do Brasil**.

> **SEMPRE leia [`Company.md`](Company.md) ANTES de qualquer ação** (ingestão de ata,
> mapeamento de cliente, análise de vendedor ou criação de briefing). Ele define quem é a
> ExpX, nosso ICP (software houses de ERP que faturam até R$ 10M/ano), o portfólio e os 6
> pilares — todo julgamento de vendas precisa desse contexto para ancorar GPCT/BANT no porte
> e na realidade do cliente.

---

## O que este harness faz

A partir de uma ata de reunião, produzimos três coisas:

1. **Ingestão da ata** — leitura do arquivo e extração de metadados (data, participantes,
   empresa-cliente, quem é vendedor, estágio do negócio).
2. **Perfil do cliente e das pessoas envolvidas** — quem é a empresa, cada pessoa, seu papel,
   dores, objeções, sinais de compra e poder de decisão, estruturado em **GPCT/BANT**.
3. **Análise de performance do vendedor** — avaliação da atuação do vendedor naquela reunião
   contra um rubric de vendas consultivas, com evidências da transcrição e recomendações.

O conhecimento é **cumulativo**: cada cliente e cada vendedor tem um `perfil.md` vivo que é
enriquecido a cada nova reunião analisada, além de um registro imutável por reunião.

---

## Como usar

O usuário informa o caminho de um arquivo de ata. Exemplo:

> "Analisa a reunião em `transcricoes/2026-07-14-acme.txt`"

Ao receber isso, invoque a skill **`analisar-reuniao`** (via a ferramenta Skill). Ela orquestra
o fluxo completo. Se o usuário não passar caminho, peça o caminho do arquivo — nunca invente
o conteúdo de uma ata.

**Para preparar uma reunião**, o usuário roda o command **`/criar-cliente <site>`**, que pesquisa
a empresa na internet e gera `clientes/<slug>/briefing.md` (visão geral, sinais de negócio e
hipóteses GPCT/BANT). O briefing é o material de pré-reunião; a `analisar-reuniao` é o pós-reunião.

**Para descobrir prospects novos**, o usuário roda o command **`/prospectar [foco]`**, que busca na
internet software houses dentro do ICP e devolve **até 5 prospects nunca mapeados** (dados básicos:
site, descrição, contato). O histórico anti-duplicação fica em `prospeccao/mapeados.csv` — nenhum
prospect já mapeado volta. O fluxo natural é: `/prospectar` (descobre) → `/criar-cliente <site>`
(aprofunda em briefing) → `analisar-reuniao` (pós-reunião).

---

## Estrutura de pastas

```
CLAUDE.md
.claude/
  commands/
    prospectar.md                # /prospectar [foco]: descobre até 5 software houses novas do ICP
    criar-cliente.md             # /criar-cliente <site>: pesquisa e gera briefing
  skills/
    analisar-reuniao/SKILL.md    # orquestra o fluxo completo
  agents/
    mapeador-cliente.md          # subagent: perfil de cliente e pessoas
    analista-vendedor.md         # subagent: performance do vendedor
clientes/
  <slug-cliente>/
    briefing.md                  # pesquisa pré-reunião (via /criar-cliente)
    perfil.md                    # perfil vivo, atualizado a cada reunião
    reunioes/
      YYYY-MM-DD-<slug>.md       # análise imutável daquela reunião
vendedores/
  <slug-vendedor>/
    perfil.md                    # perfil vivo: evolução de performance
    reunioes/
      YYYY-MM-DD-<cliente>.md    # avaliação daquela reunião
prospeccao/
  mapeados.csv                   # histórico append-only de prospects já descobertos (anti-duplicação)
transcricoes/                    # (opcional) atas brutas, se guardadas aqui
```

Cada reunião gera **dois** registros de reunião — um em `clientes/` e um em `vendedores/` —
porque servem a leituras diferentes (o cliente e a performance do vendedor).

### Convenção de slugs

- **Slug** = nome em minúsculas, sem acento, espaços viram hífen. Ex.: "Acme Ltda" → `acme-ltda`;
  "João Silva" → `joao-silva`.
- Antes de criar uma pasta nova, **liste `clientes/` e `vendedores/`** para reaproveitar um slug
  existente em vez de duplicar a mesma entidade com grafia diferente. Na dúvida sobre qual
  entidade é, pergunte ao usuário.
- Data no formato `YYYY-MM-DD`. Use a data da reunião (extraída da ata), não a data de hoje.
  Se a ata não tiver data, pergunte ao usuário.

---

## O fluxo (o que a skill executa)

1. **Ler a ata** no caminho informado.
2. **Extrair metadados** e identificar as entidades: empresa-cliente, cada pessoa e seu papel,
   e qual participante é o vendedor da ExpX. Se algo for ambíguo (ex.: quem é o vendedor),
   pergunte antes de prosseguir.
3. **Resolver slugs** de cliente e vendedor contra as pastas existentes.
4. **Disparar dois subagents em paralelo** (são independentes):
   - `mapeador-cliente` → perfil do cliente e das pessoas.
   - `analista-vendedor` → performance do vendedor.
5. **Gravar os arquivos**: análise da reunião (imutável) em ambos os lados + atualizar os dois
   `perfil.md` vivos.
6. **Resumir ao usuário** o essencial: 3-5 destaques do cliente e a nota geral + top gaps do
   vendedor, com links para os arquivos gerados.

---

## Rubric de performance do vendedor (GPCT/BANT)

Cada reunião é avaliada nestas dimensões. Para cada uma: **nota de 1 a 5**, **evidência**
(trecho ou paráfrase da ata) e **recomendação** acionável.

| Dimensão | O que avalia |
|---|---|
| **Rapport & abertura** | Conexão inicial, agenda definida, tom da reunião |
| **Descoberta** | Qualidade e profundidade das perguntas sobre a realidade do cliente |
| **Goals (metas)** | Explorou os objetivos de negócio do cliente? |
| **Plans (planos)** | Entendeu como o cliente pretende atingir essas metas hoje? |
| **Challenges (desafios)** | Identificou os obstáculos/dores que travam o cliente? |
| **Timeline (prazo)** | Qualificou urgência e janela de decisão? |
| **Budget (orçamento)** | Endereçou capacidade/disposição de investir? |
| **Authority (autoridade)** | Mapeou quem decide e quem influencia? |
| **Need (necessidade)** | Conectou a dor a uma necessidade real e priorizada? |
| **Escuta vs. fala** | Proporção de fala; deixou o cliente conduzir a conversa? |
| **Tratamento de objeções** | Reconheceu e endereçou resistências sem atropelar? |
| **Proposta de valor** | Ligou a solução às dores/metas reais, não a features soltas |
| **Próximos passos** | Fechou um compromisso claro, datado e com responsável? |

**Nota geral** = média das dimensões, arredondada a uma casa decimal, mais um veredito em uma
frase. Sempre ancore notas em **evidência da ata** — nunca elogie ou critique sem trecho que
sustente. Se uma dimensão não teve espaço na reunião (ex.: primeira call, sem falar de budget),
marque como **N/A** e não penalize a média.

---

## Princípios de análise

- **Evidência antes de julgamento.** Toda nota ou afirmação sobre uma pessoa vem acompanhada de
  um trecho ou paráfrase da ata. Sem evidência, não afirme.
- **Não invente.** Se a ata não diz o cargo de alguém, o orçamento ou o prazo, registre como
  "não informado" — não deduza.
- **Perfil vivo acumula, não sobrescreve.** Ao atualizar um `perfil.md`, incorpore o novo
  aprendizado preservando o histórico; anote quando uma informação mudou entre reuniões.
- **Construtivo com o vendedor.** A análise de performance serve para desenvolver o vendedor:
  aponte gaps com recomendações práticas, não só a nota.
- **Ata é confidencial.** Não envie conteúdo de atas para serviços externos sem o usuário pedir.

---

## Templates dos arquivos gerados

### `clientes/<slug>/perfil.md`

```markdown
# Cliente: <Nome da Empresa>

- **Segmento / porte:** …
- **Primeira reunião:** YYYY-MM-DD · **Última:** YYYY-MM-DD · **Nº de reuniões:** N
- **Estágio do negócio:** (prospecção / descoberta / proposta / negociação / fechado / perdido)

## Pessoas envolvidas
| Nome | Cargo | Papel na decisão | Notas |
|---|---|---|---|
| … | … | (decisor / influenciador / usuário / gatekeeper) | … |

## GPCT/BANT (consolidado)
- **Goals:** …
- **Plans:** …
- **Challenges / dores:** …
- **Timeline:** …
- **Budget:** …
- **Authority:** …
- **Need:** …

## Objeções recorrentes
- …

## Sinais de compra
- …

## Histórico de reuniões
- [YYYY-MM-DD](reunioes/YYYY-MM-DD-<slug>.md) — resumo em uma linha
```

### `clientes/<slug>/reunioes/YYYY-MM-DD-<slug>.md`

```markdown
# Reunião <Cliente> — YYYY-MM-DD

- **Fonte:** `<caminho da ata>`
- **Participantes:** …
- **Vendedor:** <nome>

## Resumo
…

## GPCT/BANT observado nesta reunião
- **Goals / Plans / Challenges / Timeline:** …
- **Budget / Authority / Need:** …

## Objeções levantadas
…

## Sinais de compra / risco
…

## Próximos passos acordados
…
```

### `vendedores/<slug>/perfil.md`

```markdown
# Vendedor: <Nome>

- **Reuniões analisadas:** N · **Nota média (histórica):** X.X

## Evolução da nota
| Data | Cliente | Nota | Link |
|---|---|---|---|
| YYYY-MM-DD | … | X.X | [ver](reunioes/YYYY-MM-DD-<cliente>.md) |

## Pontos fortes recorrentes
- …

## Gaps recorrentes (foco de desenvolvimento)
- …

## Recomendações em aberto
- …
```

### `vendedores/<slug>/reunioes/YYYY-MM-DD-<cliente>.md`

```markdown
# Avaliação — <Vendedor> · <Cliente> · YYYY-MM-DD

- **Fonte:** `<caminho da ata>`
- **Nota geral:** X.X — <veredito em uma frase>

## Notas por dimensão
| Dimensão | Nota | Evidência | Recomendação |
|---|---|---|---|
| Rapport & abertura | n/5 | … | … |
| Descoberta | n/5 | … | … |
| … | … | … | … |

## Top 3 pontos fortes
1. …

## Top 3 gaps
1. …
```
