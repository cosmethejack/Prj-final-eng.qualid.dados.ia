# 05 — Decisão de release

Limite sugerido: 700 palavras. Toda afirmação cita um identificador (`RUN-`, `GATE-`, `DATA-`) ou um valor das telas.

## Recomendação

| Candidato | Recomendação (liberar / bloquear / liberar com condições) | Evidência principal (ID) |
|---|---|---|
| CAND-A | **Liberar** | `GATE-e291df1c447e41059196189e6e9e8273` (`APROVADO`), `RUN-54795a347b644e2483d783b38af0adf6` |
| CAND-B | **Bloquear** | `GATE-930071b993f04365b8b012f6b0253da7` (`BLOQUEADO`), `RUN-3aed1dbd14e94c4eb652666e2d9b9ac4` |
| CAND-C | **Bloquear** | `GATE-863625d0bb774db4a8ad3a5a60fc45ac` (`BLOQUEADO`), `RUN-5bb59db8f3dc46d88ecd6333834ee41d` |

**Candidato recomendado para a release (ou "nenhum"):** **`CAND-A`**

## Justificativa baseada em evidências

Com base na preparação de dados (`DATA-56a62d8482c94ee29284670cecdac662`), nos escores do modelo `risk-logreg-v1` e nas avaliações do Quality Gate:

- **`CAND-A` (Liberar):** Único candidato aprovado no Gate (`GATE-e291df1c447e41059196189e6e9e8273`, reconfirmado pós-reset em `GATE-42306e351891437fa0a6da929f104140`). Atendeu às 6 regras: zero defeitos críticos abertos, `10/10` testes obrigatórios aprovados em `RUN-54795a347b644e2483d783b38af0adf6`, cobertura de `84,42%` (`129/145` linhas, acima do limiar de `80%`), `5` correções declaradas (`BUG-001` a `BUG-005`) verificadas, e risco predito abaixo de `0,80` (`cupons = 0,091647`, `carrinho = 0,091647`). Também passou nos 2 casos próprios (`IA-EST-001-LIMITE` e `IA-CAT-001-INATIVO`) em `RUN-c1b95b804189447ebe97edabedbd3a1a`.
- **`CAND-B` (Bloquear):** Reprovado no Gate (`GATE-930071b993f04365b8b012f6b0253da7`) em 4 regras: defeito crítico aberto (`BUG-003`), `5/10` testes obrigatórios reprovados em `RUN-3aed1dbd14e94c4eb652666e2d9b9ac4` (`T-CUP-EXPIRADO`, `T-CUP-PERCENTUAL`, `T-EST-LIMITE`, `T-PED-IDEMPOTENCIA`, `T-PED-RECALCULO`), cobertura insuficiente (`122/145 = 78,89% < 80%`) e risco predito `0,978231 >= 0,80` nos 4 módulos alterados.
- **`CAND-C` (Bloquear):** Embora tenha passado nos `10/10` obrigatórios (`RUN-5bb59db8f3dc46d88ecd6333834ee41d`, `84,42%`), nos 2 casos de IA (`RUN-25b9fa6e2e014dbc9c5fd2150bfe8b38`) e nas `5` correções declaradas, foi bloqueado no Gate (`GATE-863625d0bb774db4a8ad3a5a60fc45ac`) por risco predito no módulo `checkout` (`0,999724 >= 0,80`).

## Riscos residuais

- **Lacuna de cobertura:** mesmo no `CAND-A`, `16` das `145` linhas de `loja.domain, loja.services` (`15,58%`) não foram executadas.
- **Limitação do modelo de risco:** `risk-logreg-v1` teve `recall = 0,5714` e `21` falsos negativos no teste final (`metadata.json`), portanto o escore `0,091647` em `cupons` e `carrinho` não garante ausência de defeito.
- **Risco de casos não testados:** os `10` obrigatórios e os `2` casos de IA (`REQ-EST-001`, `REQ-CAT-001`) não esgotam combinações de borda (ex.: cupom + múltiplas falhas de pagamento + concorrência de estoque).
- **Histórico com declarações sem teste:** em `DATA-56a62d8482c94ee29284670cecdac662` havia `41` correções declaradas sem teste e `6` vínculos inconsistentes no histórico geral, exigindo disciplina contínua de verificação.

## Limitações da análise

Os dados e execuções são **inteiramente sintéticos** (`seed 20260615`), insuficientes para validar uso em produção. A cobertura medida restringe-se a `loja.domain, loja.services`, não avaliando interface web, banco de dados sob concorrência real ou desempenho/carga. Os casos de teste cobrem apenas um subconjunto de entradas fictícias (`SKU-CAFE`, instante fixo `15/06/2026 12:00`, pagamento simulado), e o escore do modelo é uma estimativa não calibrada que não prova causalidade.

## Pendências antes de uma release real

1. Executar testes de integração ponta a ponta (UI, persistência e gateway de pagamento real em homologação).
2. Rodar testes de carga e concorrência para validar idempotência (`REQ-PED-002`) e reserva de estoque (`REQ-EST-001`) sob acesso simultâneo.
3. Ampliar testes unitários/funcionais para cobrir as `16` linhas restantes do domínio/serviços.
4. Validar controles de segurança, privacidade e conformidade com a LGPD sobre dados reais antes de ir a produção.
