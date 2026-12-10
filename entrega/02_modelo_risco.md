# 02 — Modelo de risco

Limite sugerido: 600 palavras. Todos os números vêm da tela *Predição* ou de `artifacts/model/metadata.json`.

## 1. Corte temporal

O modelo (`risk-logreg-v1`, semente `20260615`) usa divisão estritamente temporal por versões: **treino** nas versões **1–14**, **validação** nas versões **15–17** e **teste final** nas versões **18–20** (`data_cut = 21`, que marca o fim do histórico disponível sem excluir linhas neste conjunto). Não se embaralha o conjunto porque versões posteriores carregam o efeito de mudanças anteriores: embaralhar causaria vazamento de dados do futuro para o passado e inflaria artificialmente as métricas. Nenhuma informação futura pode entrar nos atributos: para uma versão `v`, usam-se apenas variáveis disponíveis no fechamento de `v` (`churn_lines`, `commit_frequency`, `size_loc` e `previous_defects`), enquanto o rótulo (`defect_next_version`) só é conhecido em `v+1`; status de cenário, resultado do Gate e identificadores também ficam de fora.

## 2. Métricas reportadas

| Conjunto | Matriz de confusão (TN, FP / FN, TP)    | Precisão | Recall | F1     |
|----------|-----------------------------------------|----------|--------|--------|
| Validação | 66, 42 / 15, 27                        | 0,3913   | 0,6429 | 0,4865 |
| Teste final | 75, 26 / 21, 28                      | 0,5185   | 0,5714 | 0,5437 |
| Linha de base (classe mais frequente) | 101,0/49,0 | 0,0000   | 0,0000 | 0,0000 |

## 3. Interpretação das métricas

No teste final (150 observações), a **precisão de 0,5185** indica que, entre os 54 alertas de risco emitidos (`28 TP + 26 FP`), 28 realmente tiveram defeito e **26 foram falsos positivos (FP)** (esforço de inspeção extra sem defeito). O **recall de 0,5714** mostra que, dos 49 defeitos reais (`28 TP + 21 FN`), o modelo detectou 28 e deixou passar **21 falsos negativos (FN)** (risco não sinalizado). O **F1 de 0,5437** é a média harmônica entre precisão e recall (e não "taxa de acerto de 54%"). Na **linha de base** (`DummyClassifier` na classe mais frequente, "sem defeito"), precisão, recall e F1 são **0,0** porque ela prevê sempre `0` (`FP = 0, TP = 0`): mesmo acertando 101/150 casos negativos, não identifica nenhum dos 49 defeitos reais, o que mostra que o modelo supera a linha de base ao priorizar casos positivos. Os números do **teste final não foram usados** para treinar, imputar, padronizar ou ajustar limiar/hiperparâmetros para manter uma avaliação imparcial de generalização.

## 4. Escores dos candidatos: estimativa, não certeza nem culpa

| Candidato | Módulos alterados | Escore(s) | Acima do limiar 0,80? |
|---|---|---|---|
| CAND-A | `cupons`, `carrinho` | `cupons`: `0,091647`; `carrinho`: `0,091647` | Não (ambos abaixo do limiar) |
| CAND-B | `cupons`, `carrinho`, `estoque`, `checkout` | `cupons`: `0,978231`; `carrinho`: `0,978231`; `estoque`: `0,978231`; `checkout`: `0,978231` | Sim (todos bloqueiam: `>= 0,80`) |
| CAND-C | `checkout` | `checkout`: `0,999724` | Sim (bloqueia: `>= 0,80`) |

O escore é uma estimativa estatística de prioridade obtida a partir de dados inteiramente sintéticos, não sendo suficiente para validar uso em produção. Ele não representa uma probabilidade calibrada de defeito nem oferece certeza de que um módulo falhará ou estará livre de falhas. As variáveis usadas pelo modelo expressam apenas associação estatística no histórico simulado e não demonstram relação de causalidade. Assim, os escores dos candidatos (`CAND-A` abaixo de `0,80`; `CAND-B` e `CAND-C` acima de `0,80`) devem orientar a priorização de testes e a aplicação do critério de bloqueio no Gate, nunca servir como veredito definitivo ou atribuição de culpa a pessoas ou módulos.
