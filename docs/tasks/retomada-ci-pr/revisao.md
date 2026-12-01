# Revisão independente — correção da coleta após merge

Parecer: **APPROVED para a correção local**, no snapshot revisado.
Revisor somente leitura: `/root/ct002_execucao/revisao_fix_ci`, modelo explicitamente
selecionado `gpt-6-sol`; effort não exposto. Executor: `/root/ct002_execucao`,
`gpt-6-astra`/`medium`. Base `ba668be`. CI e aceite humano são etapas posteriores.

O fallback associa os IDs dos runs aos checks do último commit do PR e ainda exige SHA,
branch, evento, workflow e conclusão válidos. Uma associação REST explícita divergente
continua bloqueando o gate.

| Cenário do plano | Evidência |
| --- | --- |
| PR mesclado com associações REST vazias | Teste pr_ci e human_review verde; consulta real read-only PR1 retornou runs 42088675066 e 42088675015 success. |
| PR, HEAD, commit, paginação ou run divergente | Testes negativos rejeitam cada caso. |
| Associação REST explícita a outro PR | Teste rejeita fallback. |
| Run com falha ou identidade divergente | Rejeita conclusão falha, outro evento, caminho, branch e SHA. |

Red: 19 testes, uma falha no cenário esperado. Green: 19 testes OK. Regressão: 63 testes
OK. As duas atualizações documentais sobre GraphQL somente leitura foram revisadas;
não alteram os gates.

Risco menor não bloqueante: pr_evidence.py consulta GraphQL quando qualquer run PR tem
associação vazia. Se os runs necessários já estiverem associados via REST e GraphQL
estiver indisponível, pode retornar PENDING desnecessariamente. Não aprova indevidamente.

A consulta real comprovou modo pr; human_review real não foi executado, nem receipt
CT-001 emitido nesta revisão. A ordem plano antes do código consta no plano, mas seu
histórico inicial não é verificável pelo arquivo atual que recebeu evidências depois.

## Snapshot dos arquivos revisados
ceac834df8f24c6be1798af29153d2e6d742af9e62de04752678cd4167debca3  scripts/pr_evidence.py
c69e5ee7d8a39541d49c7ef9d3da7970a31430078659eaf40f2b9e5cf19cd592  scripts/tests/test_pr_evidence.py
32a1e3183668b0d0bf0c05e62295d76ed69a6dffd31e7ede7af2a268689f0b0c  .agents/rules/story-delivery.md
2f9a6a1c873cb4c05a3250ffadd338757cd5a0f3b2ab708ab534b93e05584efb  docs/spec-driven-development/harness.md
