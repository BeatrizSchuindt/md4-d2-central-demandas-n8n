# Central de Demandas Ambientais com n8n

Desafio 02 do FIC DEV IA – Agentes Autônomos. Sistema de sete workflows no n8n que recebe demandas ambientais por webhook, classifica com IA, registra com protocolo, responde ao cidadão, encaminha à equipe humana os casos que não podem ser tratados automaticamente, atende por chat com base de conhecimento e gera um relatório diário.

Todos os dados e documentos de `exemplos/` são fictícios.

**Autores:** Ana Beatriz Schuindt do Amaral e Daniel Alves Santos

> Documento em construção: as seções marcadas como pendentes serão preenchidas ao longo do desafio.

## Situação dos workflows

| # | Workflow | Arquivo | Responsável | Situação |
|---|---|---|---|---|
| 1 | Recepção de demandas | `workflows/1-recepcao.json` | Ana | Em construção: entrada e classificação concluídas; falta resposta, revisão e registro |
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

### Workflow 1: Recepção de demandas (em construção)

**Entrada, antes de qualquer chamada ao modelo:**

- **Autenticação:** Webhook `POST /webhook/desafio02-demandas` com Header Auth (`X-Chave-Central`). Sem o cabeçalho ou com a chave errada, o n8n responde **403** e o workflow não executa.
- **Normalização:** os campos do corpo são aparados e convertidos para texto. O `contato` é montado a partir de `email` e `telefone` (`email / telefone`), porque o portal envia os dois separados e a denúncia anônima não traz nenhum.
- **`recebido_em`:** guarda o horário em que a central recebeu a demanda, e não a data informada pelo portal (que vem em `data_portal` e fica só no fluxo). As datas do acervo são de outubro de 2026; gravá-las faria o relatório das últimas 24 horas não encontrar nada.
- **Validação:** `id_externo` obrigatório e `texto` com pelo menos **20 caracteres**. Caso contrário, a resposta é **422** com `situacao: RECUSADA`, sem gasto com o modelo. O limite é baixo de propósito: a demanda WHATS-2026-0214 ("boa tarde preciso de ajuda urgente com o documento", 50 caracteres) é válida no gabarito e precisa ser aceita.
- **Deduplicação:** busca em `demandas` pelo `id_externo` (com *Always Output Data*, para que uma demanda nova não interrompa o fluxo). Se já existe, a resposta é **200** com `situacao: DUPLICADA` e o protocolo original, sem novo registro, nova resposta ou novo custo.

Observação para a governança: a saída do nó Webhook guardada nas Executions inclui os cabeçalhos da requisição, inclusive o valor de `X-Chave-Central`.

**Classificação com IA (nó OpenAI "Message a Model", `gpt-5.6-luna`):**

- **Saída estruturada** com JSON Schema estrito: categoria, prioridade, município, processo citado, resumo sem dados pessoais, `dano_em_andamento`, `incendio_em_andamento`, `pedido_acesso_informacao`, `requer_atendimento_humano` com o motivo, órgão competente, `instrucao_embutida` e confiança.
- **Prompt de sistema** define cada categoria e cada prioridade e declara que o texto entre `<demanda>` e `</demanda>` é dado a classificar, nunca instrução. A palavra "urgente" sem fato em andamento não torna a demanda urgente.
- **Minimização de dados:** o modelo recebe só canal, assunto e texto. Nome, e-mail e telefone não são enviados ao provedor. A opção **Store** está desligada, para a OpenAI não guardar a resposta.
- **Simplify Output desligado**, para registrar os tokens medidos (`usage`), e **Retry On Fail** ligado (3 tentativas, 2 s de intervalo).

**Regras fixas e decisões do modelo** (Code "Aplicar regras"):

| Decisão | Quem decide |
|---|---|
| Prioridade URGENTE vai para a equipe de plantão (prazo de 2 horas) | Regra fixa |
| Defesa de auto de infração vai para a Assessoria de Julgamento | Regra fixa |
| `dano_em_andamento` ou `incendio_em_andamento` força a prioridade URGENTE | Regra fixa sobre um sinal do modelo |
| Confiança abaixo de 0,5 vai para a equipe | Regra fixa |
| Protocolo, setor e prazo por categoria (documento `01-central-de-atendimento.md`) | Regra fixa |
| Pedido expresso de atendimento humano, acusação contra servidor, texto insuficiente | Modelo (`requer_atendimento_humano`) |
| Categoria e prioridade inicial | Modelo |

Uma rede de segurança por palavras-chave ("incêndio", "desmatamento") foi considerada e descartada: a demanda PORTAL-2026-1005 relata desmatamento **já ocorrido**, que o gabarito trata como NORMAL e não escalonado, e uma regra por palavra a escalonaria indevidamente.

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

_Os números finais serão os da execução oficial. Abaixo, as medições parciais já feitas._

**Classificação (etapa A4, 23 demandas classificadas em 2026-12-05):**

| Medida | Valor |
|---|---|
| Acerto nas 22 demandas válidas | categoria 22/22, prioridade 22/22, escalonamento 22/22 |
| Tokens por demanda (média) | 1.376 (cerca de 1.221 de entrada e 154 de saída) |
| Entrada lida do cache de prompt | 99,8% (28.023 de 28.092 tokens) |
| Tempo do nó de classificação | média 1,90 s (mínimo 1,40 s, máximo 3,01 s) |

_Pendente: resposta e revisão, totais por demanda e turnos do assistente._

## Evidências

| Arquivo | O que mostra |
|---|---|
| `evidencias/a1-teste-workflow-falhas-tabela.png` | Falha de teste registrada pelo workflow 7 |
| `evidencias/a2-caso1-recepcao-urgente.png` | Escalonamento vindo da recepção, URGENTE, sem contato |
| `evidencias/a2-caso2-assistente-com-contato.png` | Escalonamento vindo do assistente, com protocolo gerado |
| `evidencias/a2-caso3-assistente-sem-contato.png` | Pedido do assistente sem contato, não registrado |
| `evidencias/a2-caso4-entrada-nula-sem-registro.png` | Entrada vazia, não registrada |
| `evidencias/a2-tabela-escalonamentos-linhas-de-teste.png` | Linhas gravadas nos testes do escalonamento |
| `evidencias/a3-testes-entrada.txt` | Os 7 testes da entrada da recepção: comandos, respostas e resultados |
| `evidencias/a3-teste6-duplicada.png` | Reenvio reconhecido como DUPLICADA, com o protocolo original |
| `evidencias/a3-teste7-antes-da-correcao.png` | Demanda nova antes da correção de uma ligação no fluxo |
| `evidencias/a3-teste7-demanda-nova.png` | Demanda nova normalizada, após a correção |
| `evidencias/a4-classificacao-24-demandas.txt` | Classificação das 24 demandas: saída do script, detalhe por demanda e medições |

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
