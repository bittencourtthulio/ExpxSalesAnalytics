---
name: analisar-reuniao
description: Use quando o usuário passar o caminho de uma ata/transcrição de reunião de vendas para analisar. Orquestra ingestão da ata, mapeamento do cliente e das pessoas (GPCT/BANT) e análise de performance do vendedor, gravando os resultados em clientes/ e vendedores/.
---

# Analisar reunião de vendas

Orquestra a análise completa de uma reunião de vendas a partir do caminho de uma ata.
Leia o `CLAUDE.md` do projeto para as convenções de pastas, slugs e os templates dos arquivos.

## Checklist (crie um todo por item e execute em ordem)

1. **Ler a ata** no caminho informado pelo usuário. Se não houver caminho, peça-o — nunca invente o conteúdo.
2. **Extrair metadados e entidades:** data da reunião, empresa-cliente, cada pessoa + papel, e qual participante é o vendedor da ExpX. Se algo essencial for ambíguo (quem é o vendedor, a data, quem é o cliente), **pergunte antes de prosseguir**.
3. **Resolver slugs:** liste `clientes/` e `vendedores/` e reutilize slugs existentes; só crie pasta nova para entidade genuinamente nova. Aplique a convenção de slug do CLAUDE.md.
4. **Disparar dois subagents em paralelo** (mesma mensagem, duas tool calls — são independentes):
   - `mapeador-cliente` — passe o caminho da ata, os slugs resolvidos e o perfil atual do cliente (se existir).
   - `analista-vendedor` — passe o caminho da ata, os slugs resolvidos e o perfil atual do vendedor (se existir).
   Cada subagent retorna o conteúdo dos arquivos a gravar (ele não escreve; você grava).
5. **Gravar os arquivos** conforme os templates do CLAUDE.md:
   - `clientes/<slug>/reunioes/YYYY-MM-DD-<slug>.md` (imutável)
   - `clientes/<slug>/perfil.md` (atualizado, acumulando histórico)
   - `vendedores/<slug>/reunioes/YYYY-MM-DD-<cliente>.md` (imutável)
   - `vendedores/<slug>/perfil.md` (atualizado, acumulando histórico)
6. **Resumir ao usuário:** 3-5 destaques do cliente + a nota geral e os top gaps do vendedor, com links markdown clicáveis para os quatro arquivos.

## Regras

- **Evidência antes de julgamento** e **não inventar** dados ausentes ("não informado").
- Ao atualizar um `perfil.md`, **acumule** — preserve o histórico e sinalize o que mudou entre reuniões; não sobrescreva o passado.
- Se um perfil já existe, leia-o antes de passar ao subagent, para que a atualização seja incremental.
