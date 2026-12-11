# 04 — Cobertura e Quality Gate

Limite sugerido: 900 palavras. Cada seção de candidato deve citar ao menos um `RUN-...` e um `GATE-...` dele.

## Regras e estados do Gate

O Quality Gate (`config_version = 1`) avalia **seis regras**:
1. **Defeitos críticos:** lista de defeitos críticos abertos deve estar vazia (`0` abertos).
2. **Testes obrigatórios:** todos os 10 casos obrigatórios (`T-...`) devem estar na revisão atual e aprovados (`10/10 passed`).
3. **Cobertura:** denominador real `> 0` e percentual de linhas cobertas **≥ 80,00%** no escopo medido (`loja.domain, loja.services`).
4. **Correções declaradas:** quando o candidato declara correções, o mesmo caso de teste deve falhar no cenário original (`cenario-alfa`) e passar no cenário de referência (`cenario-beta`).
5. **Risco predito:** todo módulo alterado deve ter escore estritamente **< 0,80** (`score >= 0,80` bloqueia).
6. **Integridade das evidências:** candidato, cenário, revisões, execução e artefato de modelo devem ser compatíveis.

**Estados finais do Gate:**
- `APROVADO`: todas as regras aplicáveis foram aprovadas.
- `BLOQUEADO`: há pelo menos uma violação conhecida (reprovada), mesmo que existam lacunas adicionais (`BLOQUEADO` prevalece).
- `EVIDENCIAS_INSUFICIENTES`: não há violação conhecida, mas existe ao menos uma regra com evidência ausente.

**Status possíveis por regra:** `aprovada` (critério atendido com evidência), `reprovada` (critério violado com evidência), `ausente` (`missing`, falta dado suficiente para avaliar — nunca equivale a aprovada) e `não aplicável` (`na`, a regra não se aplica ao candidato, ex.: candidato sem correções declaradas).

## Candidatos

### CAND-A

- Execução completa (RUN-...): `RUN-54795a347b644e2483d783b38af0adf6` · Cobertura (linhas cobertas/consideradas e %): `129/145` linhas (`84,42%`) em `loja.domain, loja.services`
- Avaliação do Gate (GATE-...) e estado final: `GATE-e291df1c447e41059196189e6e9e8273` — **`APROVADO`**
- Regras determinantes e por quê: todas as 6 regras foram aprovadas (`pass`): nenhum defeito crítico aberto; `10/10` testes obrigatórios aprovados; cobertura `84,42% >= 80,00%`; `5` correções declaradas (`BUG-001` a `BUG-005`) reproduzidas e verificadas com o mesmo caso; risco predito abaixo de `0,80` (`cupons = 0,091647`, `carrinho = 0,091647`); e integridade compatível.

### CAND-B

- Execução completa (RUN-...): `RUN-3aed1dbd14e94c4eb652666e2d9b9ac4` · Cobertura (linhas cobertas/consideradas e %): `122/145` linhas (`78,89%`) em `loja.domain, loja.services`
- Avaliação do Gate (GATE-...) e estado final: `GATE-930071b993f04365b8b012f6b0253da7` — **`BLOQUEADO`**
- Regras determinantes e por quê: reprovado (`fail`) em **4 regras**: (1) *Defeitos críticos* (`BUG-003` aberto); (2) *Testes obrigatórios* (5 reprovados: `T-CUP-EXPIRADO`, `T-CUP-PERCENTUAL`, `T-EST-LIMITE`, `T-PED-IDEMPOTENCIA`, `T-PED-RECALCULO`); (3) *Cobertura* (`78,89% < 80,00%`); e (4) *Risco predito* (`cupons`, `carrinho`, `estoque` e `checkout` todos com `0,978231 >= 0,80`). *Correções declaradas* ficou `não aplicável` (`na`) porque não declara correções, e *Integridade* passou.

### CAND-C

- Execução completa (RUN-...): `RUN-5bb59db8f3dc46d88ecd6333834ee41d` · Cobertura (linhas cobertas/consideradas e %): `129/145` linhas (`84,42%`) em `loja.domain, loja.services`
- Avaliação do Gate (GATE-...) e estado final: `GATE-863625d0bb774db4a8ad3a5a60fc45ac` — **`BLOQUEADO`**
- Regras determinantes e por quê: reprovado (`fail`) especificamente em **Risco predito**, pois o módulo alterado `checkout` apresentou escore `0,999724 >= 0,80`. As demais 5 regras passaram (`pass`: zero defeitos críticos abertos, `10/10` testes obrigatórios aprovados, cobertura `84,42% >= 80,00%`, `5` correções verificadas e integridade compatível).

## Cobertura: o que o número diz e o que não diz

A cobertura medida pelo aplicativo considera exclusivamente o escopo de domínio e serviços (`loja.domain, loja.services`, total de 145 linhas consideradas). Ela difere de ferramentas externas de cobertura que podem medir o projeto inteiro (rotas, interface, testes) e gerar percentuais incompatíveis com o limiar do Gate (`>= 80%`). Além disso, cobertura alta indica apenas que as linhas foram **executadas**, mas **não prova a qualidade do oráculo**: se o `expected` de um teste for fraco ou copiado da implementação, a linha será marcada como coberta mesmo sem validar corretamente a regra de negócio.

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset (GATE-..., do arquivo `evidencias_pos_reset.json`): `GATE-06f0b6b2ed384f6b8b5e9db3a9b0f60d` — **`EVIDENCIAS_INSUFICIENTES`** (logo após o reset, sem execuções); depois, após rodar apenas `CAND-A` (`RUN-cadf5ead9b4f4dc6b4b96352520e8dab`), `GATE-3e49cffe34a745cfbba6b242aabb90a4` permaneceu em **`EVIDENCIAS_INSUFICIENTES`**.
- Regras com evidência ausente e o que faltava: em `GATE-06f0b6b2ed384f6b8b5e9db3a9b0f60d`, ficaram `missing`: **Testes obrigatórios** (sem execução completa compatível), **Cobertura** (cobertura real ausente), **Correções declaradas** (sem comparação pertinente para `BUG-001` a `BUG-005`) e **Integridade das evidencias** (execução completa ausente). Em `GATE-3e49cffe34a745cfbba6b242aabb90a4`, restou `missing` apenas **Correções declaradas**, pois faltava a execução completa no cenário original (`CAND-B` / `cenario-alfa`) para comparar os 5 bugs declarados.
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: **`ausente` (`missing`)** significa que a regra se aplica ao candidato, mas não há dado suficiente para julgá-la (por isso nunca equivale a `aprovado`, `0%` ou `100%`, levando a `EVIDENCIAS_INSUFICIENTES` quando não há violação). Já **`não aplicável` (`na`)** indica que a regra não incide sobre aquele candidato (como *Correções declaradas* no `CAND-B`, que não declara correções).
- Ação que supriu a evidência e novo estado: primeiro foi executada a suíte obrigatória completa no `CAND-A` (`RUN-cadf5ead9b4f4dc6b4b96352520e8dab`, `10/10` aprovados, `84,42%`), suprindo testes obrigatórios, cobertura e integridade; em seguida foi executada a suíte obrigatória completa no `CAND-B` (`RUN-a2d87ef4c31d4f5c9aff4f4ec065365a`, `5` aprovados e `5` reprovados, `78,89%`), suprindo a comparação de *Correções declaradas*. Ao reavaliar o `CAND-A` (`GATE-42306e351891437fa0a6da929f104140`), o estado final voltou para **`APROVADO`**.
