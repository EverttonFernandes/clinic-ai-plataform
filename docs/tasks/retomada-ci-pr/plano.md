# Correção de retomada da CI de PR mesclado

Objetivo: permitir coleta da associação PR/SHA/workflow quando a REST devolve
`pull_requests: []` após merge. Não iniciar CT-002 nem marcar CT-001 Done neste PR.
Executor: `/root/ct002_execucao`, gpt-6-astra/medium. Base: `ba668be`.
Skills: Ralph Loop, desenvolvimento coeso e git-operator; revisão Sol separada.

## Plano anterior ao código

Adicionar fallback somente para associação REST vazia, consultando GraphQL read-only:
PR solicitado → headRefOid → último commit oid → check suite → workflowRun.databaseId.
Exigir SHA do commit igual ao head verificado, branch e SHA real do run correspondentes,
sem paginação incompleta. Conservar evento pull_request, caminho/identidade do workflow,
última tentativa e conclusão success. Associação REST explícita errada nunca usa fallback.
Escopo: coletor e seus contratos, documentação desta manutenção. Não alterar critérios,
política de modelos, validade dos receipts ou aplicação/Compose.

## Cenários BDD

- Dado PR mesclado com associações REST vazias, quando checks do último commit apontam
  os runs e SHA/branch correspondem, então pr_ci e human_review coletam prova real.
- Dado PR/SHA/commit divergente, paginação incompleta ou run ausente dos checks,
  quando coletado, então falha sem emitir aprovação.
- Dado associação REST explícita a outro PR ou SHA, quando checks contêm o run,
  então o fallback não sobrepõe a divergência e o gate falha.
- Dado rerun falho, outro evento/caminho/branch/SHA, quando usado fallback,
  então o gate continua falhando.

## Validação prevista

Red funcional pela CLI com Git/gh controlados na fronteira externa (não prova GitHub real).
Green e regressão completa dos contratos, pois coletor governa conclusão/dependências.
Consulta read-only GitHub real separada, revisão de coesão e revisão Sol; CI push/PR.
Merge humano desta correção é pré-requisito para retomar fechamento CT-001 e CT-002.

## Evidências e coesão

Red: `python3 -B -m unittest discover -s scripts/tests -p test_pr_evidence.py -v`
retornou 19 testes / 1 falha na CLI pr_ci, pela associação REST ausente. Green do mesmo
comando: 19 testes OK em 28.0s. Logs privados `.git/harness/retomada-ci-{red,green}.log`.
Consulta real `python3 -B scripts/pr_evidence.py docs/tasks/CT-001/plano.md pr` retornou
exit0, PR1/head `f35b19d8720a2d3c6f6a5e3ae7c6c44bf92c7cd6`, runs PR `42088675015`
e `42088675066` success. Não emitiu receipt de conclusão nem alterou gates CT-001.

Coesão: leitura GraphQL isolada numa função de associação; decisão de workflow permanece
em validate_runs. CLI e testes existentes preservados; fixtures representam a fronteira
GitHub, declaradamente controlada. Sem refatoração ampla. Regra não presume sucesso
pelo rollup: usa apenas identidade do run, e REST continua exigindo sucesso/evento/path.
Fallback recusa SHA sintético sem associação REST explícita; paginação incompleta falha
fechada. Essas limitações são intencionais, sem permitir evidência ambígua.

Regressão completa, revisão independente e CI: em execução/PENDING. CT-001 permanece
sem conclusão validada; CT-002 não iniciada. Alterações operacionais de ownership/tracking
CT-001 ficam locais, fora do commit desta correção.

Regressão concluída: `python3 -B -m unittest discover -s scripts/tests -v`, exit0,
63 testes em 40.840s (`.git/harness/retomada-ci-regressao.log`). Documentação do coletor
atualizada para distinguir REST GET e query GraphQL de leitura, sem mutations.

Revisão Sol independente APPROVED local em `revisao.md`, com hashes dos quatro arquivos
revisados. Risco menor de falso PENDING por indisponibilidade GraphQL explicitado no
parecer; não permite aprovação indevida. Nenhuma alteração de código após o parecer.
