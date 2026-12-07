# 01 — Dados e indicadores

Limite sugerido: 900 palavras. Cite o identificador `data/raw/module_versions.csv` da sua preparação de dados (tela *Dados*).

## 1. Problemas encontrados nos dados brutos e decisão de tratamento

Identificador da preparação: DATA-56a62d8482c94ee29284670cecdac662

| Problema | Onde observei | Quantidade | Decisão (preservar, corrigir, marcar) e justificativa |
|---|---|---|---|
| Duplicate record ids: 10 registros duplicados | Tela Dados e `data/raw/module_versions.csv` | 10 (~0,99% das 1.010 linhas) | Corrigir (deduplicar): remover duplicatas exatas mantendo um único registro por `record_id` para evitar dupla contagem em churn, frequência e defeitos, preservando o arquivo bruto intacto. |
| Missing churn (`churn_lines` ausente) | Tela Dados e `data/raw/module_versions.csv` | 12 (1,2% dos 1.000 registros únicos) | Corrigir e marcar (`churn_imputed = True`): imputar o valor ausente sem descartar a versão do módulo e sinalizar o registro imputado para manter rastreabilidade e transparência na análise. |
| Inconsistent defect links (vínculos inconsistentes) | Tela Dados e `data/raw/module_versions.csv` | 6 (0,6% dos 1.000 registros únicos) | Preservar e marcar (`link_consistent = False` / `fix_verified = False`): manter os dados originais sem criar vínculo artificial entre defeito e teste, sinalizando a inconsistência para não contar como correção verificada. |
| Declared fixes without test (correções declaradas sem teste) | Tela Dados e `data/raw/module_versions.csv` | 41 (4,1% dos 1.000 registros únicos) | Preservar e marcar (`fix_verified = False`): manter `declared_fix = True` no histórico, mas marcar como não verificada por falta de `linked_test`, evitando tratar afirmação sem evidência como correção comprovada. |

## 2. As quatro leituras do módulo atribuído

Módulo: cupons · Janela: versões 1 a 20. Calculado a partir da tela Métricas e conferido nos arquivos data/raw/module_versions.csv e data/treated/module_versions.csv.

### Leitura 1 — Churn

- Valor bruto:  4.957 · Valor tratado: 4.763 (diferença de 194 linhas pela duplicata SIM-MV-1202 na versão 12)
- O que significa: soma de linhas adicionadas e removidas no módulo cupons nas versões 1 a 20, sem dupla contagem.
- O que NÃO significa: perda de clientes, quantidade de commits nem prova direta de que o código tem defeito.

### Leitura 2 — Frequência de mudanças

- Valor: Valor bruto: 101 · Valor tratado: 97 (diferença de 4 commits pela duplicata SIM-MV-1202 na versão 12)
- O que significa: quantidade de commits distintos registrados no módulo cupons ao longo das versões 1 a 20
- O que NÃO significa: volume de linhas alteradas (churn) nem gravidade das mudanças.

### Leitura 3 — Defeitos

- Valor: 5 (SIM-DEF-0402, SIM-DEF-0602, SIM-DEF-1002, SIM-DEF-1302, SIM-DEF-1402)
- O que significa: contagem absoluta de rótulos de defeito na versão seguinte (defect_next_version = 1) do módulo cupons na janela de 1 a 20.
- O que NÃO significa: densidade ou taxa de defeitos por linha/commit, nem garantia de que não existam defeitos não detectados.

### Leitura 4 — Correção declarada × correção verificada

- Declaradas: 2 · Verificadas: 2 (SIM-MV-0602 com SIM-TEST-0602 e SIM-MV-1002 com SIM-TEST-1002)
- O que significa: no módulo cupons, as 2 correções declaradas (declared_fix = True) possuem defeito e teste vinculados de forma coerente (fix_verified = True).
- O que NÃO significa: que toda correção declarada no repositório em geral seja verificada (no conjunto completo há 41 declaradas sem teste e 6 vínculos inconsistentes), nem que um teste vinculado garanta ausência de regressão em outros cenários.

## 3. Como as leituras se relacionam sem se confundirem

Churn alto e alta frequência de mudanças indicam intensa atividade de alteração no código, o que aumenta a exposição a risco, mas não permite concluir automaticamente que houve mais defeitos. Da mesma forma, uma contagem absoluta de defeitos não mede densidade de falhas nem substitui a verificação por testes. O tratamento dos dados (deduplicação e marcação de inconsistências) apenas torna os indicadores consistentes para análise, sem alterar a realidade do histórico do sistema. Por fim, separar correção declarada de correção verificada evita tratar afirmações sem vínculo de teste como evidência comprovada.
