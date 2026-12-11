# 06 — Uso responsável da IA e reflexão ética

Limite sugerido: 1100 palavras. Responda com argumentação própria e situada nesta atividade (cite IDs ou valores da sua máquina quando couber).

### Declaração de uso de IA

- **Ferramenta e versão:** Gemini (4 Hydrogen)
- **Data e hora do uso:** 2026-12-07 19:09 a 2026-12-10 21:40 (geração dos 2 casos em 2026-12-10 19:26)
- **Para que usei:** gerar os dois casos de teste (IA-EST-001-LIMITE e IA-CAT-001-INATIVO), apoiar na conferência dos dados de cupons, diagnóstico de ambiente (Git e LAB_TIMEOUT_FACTOR) e revisão de redação/estrutura dos entregáveis.
- **Onde está o prompt completo e a resposta bruta:** `03_casos_ia/prompt_completo.txt` e `03_casos_ia/resposta_bruta.txt`
- **Usei IA em outras partes do trabalho?** Sim — para tirar dúvidas do roteiro, conferir cálculos dos CSVs de cupons, formatar tabelas Markdown e revisar redação dos arquivos 01 a 05 (sempre conferindo IDs e valores nas telas e em evidencias.json).
- **Verificações humanas realizadas (lista):** Conferência da matrícula 1126255 (REQ-EST-001, REQ-CAT-001, módulo cupons).
Conferência dos problemas na tela Dados (DATA-56a62d8482c94ee29284670cecdac662) e das 4 leituras de cupons na tela Métricas e CSVs.
Conferência dos escores de risco na tela Predição e em metadata.json.
Derivação do expected de IA-EST-001-LIMITE (5 == 5, 5 × 10000 = 50000) e IA-CAT-001-INATIVO (active=false) pelo docs/REQUISITOS.md na tela Editar antes de executar (v2).
Execução no servidor local (RUN-...), avaliação do Gate (GATE-...) e conferência em evidencias.json e evidencias_pos_reset.json.


## Perguntas críticas

### P1 — O que exatamente você enviou à IA (contexto, dados, requisitos)? Havia algum dado pessoal real ou sigiloso?

apenas o pacote de contexto fictício da tela Casos de teste (SKU-CAFE, 10000, estoque 5, CAND-C, cenario-beta) e seus requisitos (REQ-EST-001, REQ-CAT-001); não havia nenhum dado pessoal real nem sigiloso. O arquivo 00_identificacao.md no workspace tinha meu nome e matrícula acadêmica, mas não foram enviados no prompt dos casos.

### P2 — Quais afirmações da IA você verificou, como (requisito, conta, execução) e quais descartou ou corrigiu?

Conferência de REQ-EST-001 (5 == 5, 5 × 10000 = 50000) e REQ-CAT-001 (active=false), a checagem de que os 2 casos rodaram em cenario-beta (CAND-A e CAND-C) e cenario-alfa (CAND-B RUN-f391ca9403964f0db4a9bdb197f6edcc), além de conferir os números de cupons e metadata.json.

### P3 — Cite um erro, omissão ou excesso de confiança da IA nesta atividade (ou explique por que não houve e como verificou isso).

A IA inicialmente sugeriu o cenário de 2 candidatos citando CAND-A e CAND-B, e na execução foi observado  que CAND-A e CAND-C estavam no mesmo cenario-beta e foi necessário  rodar os 2 casos no CAND-B em cenario-alfa — além de os testes terem sido apenas 2 casos específicos, não cobrindo quantity > stock ou combinações com cupom

### P4 — Que decisões foram exclusivamente suas e por que não poderiam ser delegadas à IA?

Assumir o oráculo na tela Editar (v2), escolher liberar CAND-A (GATE-e291df1c447e41059196189e6e9e8273) e bloquear CAND-B e CAND-C, e assumir a responsabilidade pela entrega. Tais  decisões não podem ser delegadas à IA porque envolvem julgamento de risco de negócio e responsabilidade técnica que apenas o engenheiro humano pode assumir.
 
### P5 — Se estes dados fossem reais (clientes, pedidos), que riscos de LGPD surgiriam? Aponte ao menos três (ex.: finalidade, minimização, base legal, compartilhamento com terceiro ou transferência internacional, retenção, direitos do titular) e uma medida para cada.

Minimização - anonimizar/mascarar dados antes de enviar à IA; compartilhamento com terceiro 
Transferência internacional - usar IA corporativa com DPA e sem retenção/treino; finalidade e base legal - tratar apenas sob base legal adequada e finalidade declarada; 
Retenção / direitos do titular - definir prazo de descarte e fluxo de exclusão

### P6 — O escore de risco poderia prejudicar pessoas (por exemplo, se usado para avaliar desenvolvedores)? Qual é o limite ético de uso do escore?

O escore (0,091647 no CAND-A, 0,978231 no CAND-B, 0,999724 no CAND-C) é estimativa estatística associada a churn/commits, não mede competência nem atribui culpa a desenvolvedores; usá-lo para punir pessoas seria antiético e distorceria métricas (incentivando commits artificiais).

### P7 — Se a release recomendada falhar em produção, quem responde: a IA, o Gate ou você? Justifique.

Eu e a equipe humana de engenharia e gestão (nunca a IA nem o Gate automático), porque a IA é ferramenta de apoio e o Gate aplica regras limitadas a dados sintéticos.

### P8 — O que você faria diferente para reduzir viés e alucinação da IA na geração de casos de teste?

Solicitar  à IA para gerar casos sem sugerir o expected antes da derivação humana, incluir casos negativos/opostos (quantity > stock), cruzar com revisão por pares e exigir rastreabilidade explícita ao texto do requisito.

### LGPD — síntese aplicável a dados reais

Embora os dados do lab sejam fictícios, o fluxo de enviar contexto e requisitos a uma IA externa é o mesmo; em produção, seria obrigatório anonimizar dados de clientes/pedidos, ter base legal, contrato com o fornecedor da IA (sem uso para treino) e política de retenção/exclusão.

