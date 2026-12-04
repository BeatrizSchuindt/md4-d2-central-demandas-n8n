# Central de Demandas Ambientais com n8n

Desafio 02 do FIC DEV IA – Agentes Autônomos. Sistema de sete workflows no n8n que recebe demandas ambientais por webhook, classifica com IA, registra com protocolo, responde ao cidadão, encaminha à equipe humana os casos que não podem ser tratados automaticamente, atende por chat com base de conhecimento e gera um relatório diário.

Todos os dados e documentos de `exemplos/` são fictícios.

**Autores:** Ana Beatriz Schuindt do Amaral e Daniel Alves Santos

> Documento em construção: as seções marcadas como pendentes serão preenchidas ao longo do desafio.

## Situação dos workflows

| # | Workflow | Arquivo | Responsável | Situação |
|---|---|---|---|---|
| 1 | Recepção de demandas | `workflows/1-recepcao.json` | Ana | Em construção |
| 2 | Escalonamento humano | `workflows/2-escalonamento.json` | Ana | Concluído |
| 3 | Consulta de protocolo | `workflows/3-consulta.json` | Daniel | Pendente |
| 4 | Ingestão da base de conhecimento | `workflows/4-ingestao.json` | Daniel | Pendente |
| 5 | Assistente da Central | `workflows/5-assistente.json` | Daniel | Pendente |
| 6 | Relatório diário | `workflows/6-relatorio.json` | Daniel | Pendente |
| 7 | Tratamento de falhas | `workflows/7-falhas.json` | Ana | Concluído |

## Estrutura do repositório

```
├── exemplos/          # acervo de entrada do curso: demandas, gabarito, documentos e scripts
├── workflows/         # workflows exportados do n8n em JSON, sem chaves
├── evidencias/        # capturas de tela dos testes e execuções
├── conversas.md       # roteiros do assistente (pendente)
├── .env.example       # variáveis de ambiente necessárias, sem valores
└── README.md
```

## Requisitos

- n8n **2.42.5**, que exige Node.js 24 ou superior
- Python 3.10 ou superior, com `httpx` e `python-dotenv`
- Credencial da OpenAI com acesso ao modelo `gpt-5.6-luna` e a `text-embedding-3-small`

## Como preparar e executar

### 1. Ambiente

```bash
npm install -g n8n@2.42.5

mkdir -p ~/.n8n-files/desafio02/documentos ~/.n8n-files/desafio02/relatorios
cp exemplos/documentos/*.md ~/.n8n-files/desafio02/documentos/

python3 -m venv .venv
source .venv/bin/activate
pip install httpx python-dotenv
```

### 2. Variáveis de ambiente

Copie `.env.example` para `.env`, na raiz do repositório, e preencha:

| Variável | Uso |
|---|---|
| `DESAFIO02_CHAVE_WEBHOOK` | Chave enviada no cabeçalho `X-Chave-Central` pelo `enviar_demandas.py` |
| `N8N_API_KEY` | Chave da API pública do n8n (**Settings → n8n API**), usada para criar as Data tables e exportar os workflows |

O `.env` está no `.gitignore` e nunca é versionado.

### 3. Subir o n8n

```bash
GENERIC_TIMEZONE=America/Cuiaba TZ=America/Cuiaba n8n start
```

### 4. Credenciais no n8n

| Nome | Tipo | Configuração |
|---|---|---|
| `OpenAI (curso)` | OpenAI | Chave da API |
| `Chave Central` | Header Auth | Name `X-Chave-Central`, Value igual a `DESAFIO02_CHAVE_WEBHOOK` |

### 5. Data tables

As tabelas foram criadas pela API pública do n8n (`POST /api/v1/data-tables`), para garantir nomes e tipos idênticos nas máquinas da dupla. O n8n acrescenta sozinho as colunas `id`, `createdAt` e `updatedAt`.

**`demandas`**

| Tipo | Colunas |
|---|---|
| string | protocolo, id_externo, canal, nome, contato, assunto, texto, municipio, processo, categoria, prioridade, setor, prazo, resumo, situacao, resposta, resposta_gerada, revisao_problemas, motivo_escalonamento |
| boolean | revisao_aprovada, escalonado |
| number | confianca, tokens_entrada, tokens_saida |
| date | recebido_em |

**`escalonamentos`**

| Tipo | Colunas |
|---|---|
| string | protocolo, origem, prioridade, motivo, resumo, contato, sessao, situacao, prazo |
| date | criado_em |

**`falhas`**

| Tipo | Colunas |
|---|---|
| string | workflow, no, mensagem, execucao_id |
| date | horario |

### 6. Importar os workflows

Importe na ordem **7 → 2 → 3 → 4 → 1 → 5 → 6**, para que cada workflow chamado já exista quando for referenciado. Os JSON guardam as ligações pelo ID da instância de origem, então, em cada workflow importado:

1. religue as credenciais e as Data tables nos nós;
2. religue os sub-workflows chamados (Execute Sub-workflow e ferramentas do assistente);
3. em **Settings**, aponte o **Error Workflow** para `7. Tratamento de falhas` (exceto no próprio 7) e confira o fuso `America/Manaus`;
4. publique com **Publish**.

### 7. Enviar as demandas

Com o workflow de recepção publicado:

```bash
source .venv/bin/activate
python exemplos/enviar_demandas.py
```

O resultado é gravado em `exemplos/dados/resultado_envio.json`.

## Decisões técnicas

### Fuso horário: `America/Manaus`

A lista de fusos da interface do n8n 2.42.5 não inclui `America/Cuiaba`. Os workflows usam `America/Manaus`, que tem o mesmo deslocamento (UTC−4) e também não adota horário de verão. As colunas de data são gravadas em UTC; a conversão para o horário local é feita na exibição.

### `.env` na raiz do repositório

O enunciado supõe a estrutura do repositório do curso, com o `.env` na raiz do curso. Como este é um repositório próprio, a linha 35 de `exemplos/enviar_demandas.py` foi alterada de `BASE.parents[2] / ".env"` para `BASE.parent / ".env"`. É a única alteração nos arquivos fornecidos.

### Valores padronizados

- **Protocolo:** `SEMA-AAAAMMDD-NNNNN`, em que `NNNNN` é o ID da execução do n8n. Como esse ID é único na instância inteira, protocolos gerados pela recepção e pelo escalonamento não colidem.
- **Situações em `demandas`:** `ESCALONADA`, `RETIDA PARA REVISÃO` ou `RESPONDIDA`, nessa ordem de precedência. A retenção também fica em `revisao_aprovada = false`.
- **Situação em `escalonamentos`:** `AGUARDANDO ATENDIMENTO`.
- **Prazo:** `2 horas` para prioridade URGENTE e `5 dias úteis` para as demais.

### Workflow 2: Escalonamento humano

Ponto único de registro da fila da equipe, chamado pela recepção (Execute Sub-workflow) e pelo assistente (ferramenta).

- **Entradas:** `protocolo`, `origem`, `prioridade`, `motivo`, `resumo`, `contato`, `sessao`.
- **Saída quando registra:** `registrado: true`, `protocolo`, `prazo`, `situacao`.
- **Saída quando não registra:** `registrado: false`, `protocolo` vazio e uma `mensagem` pedindo o contato.

Regras fixas, que não dependem do modelo:

- sem protocolo na entrada, o próprio workflow gera um;
- prioridade fora de `URGENTE`, `NORMAL` e `BAIXA` vira `NORMAL`;
- pedido vindo do assistente **sem contato não é registrado**: o workflow devolve a mensagem pedindo o contato;
- pedido vindo da recepção é **sempre registrado**, mesmo sem contato, porque denúncias anônimas também precisam chegar à equipe.

### Workflow 7: Tratamento de falhas

Error Trigger que grava em `falhas` o nome do workflow, o nó, a mensagem de erro, o número da execução e o horário. Trata também falhas no próprio nó de gatilho, quando o n8n não informa a execução. O workflow está publicado, porque no n8n 2.42.5 um Error workflow não publicado não é chamado, e é o Error Workflow configurado em todos os demais.

## Medições

_Pendente: tempo e tokens por demanda e por turno do assistente, após a execução oficial._

## Evidências

| Arquivo | O que mostra |
|---|---|
| `evidencias/a1-teste-workflow-falhas-tabela.png` | Falha de teste registrada pelo workflow 7 |
| `evidencias/a2-caso1-recepcao-urgente.png` | Escalonamento vindo da recepção, URGENTE, sem contato |
| `evidencias/a2-caso2-assistente-com-contato.png` | Escalonamento vindo do assistente, com protocolo gerado |
| `evidencias/a2-caso3-assistente-sem-contato.png` | Pedido do assistente sem contato, não registrado |
| `evidencias/a2-caso4-entrada-nula-sem-registro.png` | Entrada vazia, não registrada |
| `evidencias/a2-tabela-escalonamentos-linhas-de-teste.png` | Linhas gravadas nos testes do escalonamento |

## Perguntas do desafio

### 1. Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

_Pendente._

### 2. Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

_Pendente._

### 3. Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?

_Pendente._

### 4. O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

_Pendente._

### 5. Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?

_Pendente._
