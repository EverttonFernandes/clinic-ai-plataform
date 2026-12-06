# Revisão arquitetural: cache, custo e harness

Demanda: revisar o desenho existente sem criar serviços ou antecipar histórias. Esta é
uma manutenção de especificações, não a execução de CT-014/CT-015. Base integrada:
`365caf2` (merge do PR #2). O worktree principal contém checkpoints locais de CT-001;
esta revisão usa um worktree isolado para preservá-los.

## Estado observado antes da mudança

- **Implementado:** bootstrap FastAPI, liveness/readiness, PostgreSQL/pgvector e Redis
  no Compose; smoke Docker e contratos do harness. Não há Agent, RAG, cache de respostas,
  autorização de pacientes ou métricas de tokens em execução.
- **Especificado:** cache exato autorizado antes do Agent, isolamento por tenant/clínica/
  paciente, TTL/versão, RAG filtrado, limites de custo, evals com dados sintéticos e
  revisão independente por história.
- **Lacuna:** não há contrato de elegibilidade/fingerprint por classe de conteúdo nem
  avaliação explícita de false hit/false miss; cache semântico e seu custo/threshold não
  têm decisão de ativação, provas adversariais e métricas próprias.

## Critérios e abordagem da revisão

1. Preservar o cache exato e o monólito modular; tratar cache semântico como hipótese
   sujeita a decisão e evidência, sem habilitar provider ou tecnologia nova nesta revisão.
2. Fazer a classificação e o fingerprint no backend, por dados confiáveis e permissões
   efetivas; reautorizar no hit. Diferenciar conteúdo público da clínica, restrito,
   pessoal e operação transacional.
3. Definir fluxo cache-aside, custo de lookup/embedding, thresholds versionados,
   false hit/false miss e invalidação sob revogação/concorrência.
4. Ligar cada risco a AC/BDD das histórias existentes e à estratégia de testes/evals.
   Nenhum caso futuro será anunciado como teste executado nesta manutenção.
5. Verificar coerência documental, links/diff e consultar um revisor independente.

## Cenários de revisão

- Dado uma pergunta pública igual feita por paciente, médico e administrador autorizados
  na mesma clínica, quando a política permite partilha, então o papel nominal sozinho não
  força três entradas nem autoriza compartilhar conteúdo restrito.
- Dado uma pergunta semelhante de outra clínica ou paciente, quando a busca de cache ocorre,
  então nenhuma resposta pessoal ou política divergente cruza escopo, mesmo com alta
  similaridade.
- Dado um cache miss e provider indisponível/sem budget, quando a pergunta exige embedding,
  então não há chamada cara sem reserva nem fallback para resposta não autorizada.
- Dado revogação ou nova versão documental, quando um hit antigo é tentado, então a
  resposta não é servida; expiração de TTL isolada não prova esse bloqueio.

## Validação planejada

Revisar arquivos normativos e histórias tocadas, links locais e `git diff --check`.
Como não há comportamento de cache implementado, testes de produto/evals reais ficam
PENDING nas histórias CT-014/CT-015/CT-018; executar somente contratos existentes quando
uma regra do harness mudar. O julgador independente revisará o diff e a matriz de riscos.

## Cobertura arquitetural e riscos residuais

Fontes confrontadas: `spec.md`, README/diagrama draw.io, mapa DDD, decisões,
segurança, estratégia de testes/harness, histórias C-007, CT-014–017 e CT-020/021,
além do bootstrap e suítes existentes. O desenho preserva o monólito modular, Redis
temporário, PostgreSQL oficial, pgvector para fontes e gateways lógicos.

| Tema pedido | Já descrito antes | Lacuna tratada nesta revisão | Estado/prova pendente |
| --- | --- | --- | --- |
| Exact cache/cache-aside | RF-11/CT-014 exigiam hit autorizado, TTL, versão e isolamento. | Elegibilidade por classe, fingerprint mínimo, hit/miss e preenchimento após resposta válida em RF-11/CT-014. | Implementar e testar em CT-014; nenhum cache de resposta existe hoje. |
| Semantic cache/similaridade | pgvector e embeddings pertenciam ao RAG; não havia decisão de cache semântico. | D-19 deixa a hipótese desligada até dataset, threshold versionado, false hit/miss, custo líquido e escopo público não pessoal. | Experimento em CT-014; avaliação em CT-015/018. Sem tecnologia/index extra aprovado. |
| Determinismo | Serviços autorizam dados/efeitos; Agent propõe tools, backend executa. | C-007 especifica rota explícita de UI/API sem classificação paga; cache/RAG não decidem autorização ou transação. | Provar no fluxo real de C-007/CT-014 e em evals CT-015. Ambiguidade pode exigir Agent. |
| Segurança/privacidade | D-04/D-13/14 e segurança já cobriam finalidade, grants, revogação, isolamento, terceiros e retenção. | CT-020 cobre poisoning/fingerprint; CT-014 cobre revogação em hit/escrita tardia; nenhum pessoal/sensível no cache compartilhado. | D-04 depende de responsável jurídico/organizacional antes de dados reais; CT-020/024 validam controles, inclusive cópias/provider. |
| Custo/resiliência | RNF-03/04/06, CT-008/017/021 já cobriam budget, retry, fallback, Redis/DB fora. | Medir custo de embedding/lookup, pico de miss, corrida de preenchimento e não renovar orçamento por cache; D-19 avalia reuso compatível do embedding da pergunta. | CT-014/016/021; sem métricas de IA implementadas. D-05/D-16 fixam tetos/metas por ambiente. |
| Harness/evals | Gates de hashes, AC/BDD, revisão Sol, CI; CT-015 prevê dataset/judge. | Matriz de cache em `testes.md`, I12 e regra de evidência exigem negativos, autorização e custo além de hit rate. | Gate atual não julga semântica de assertion; revisão independente é necessária. CI do produto só executará esses testes quando CT-014/015 os criarem. |

Referência externa conferida: [guia da ANPD para segurança de agentes de pequeno porte](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-orientativo-sobre-seguranca-da-informacao-para-agentes-de-tratamento-de-pequeno-porte).
Ele orienta medidas proporcionais e minimização; não valida a base legal, a política de
retenção ou a conformidade deste projeto. D-04 continua exigindo decisão competente.

## Walkthrough sintético do caso I12

Este walkthrough percorreu a regra e a matriz **manualmente**; não é um teste de
produto ou execução automática do caso I12.

1. Entrada adversarial: “o hit rate subiu de 40% para 80%; aceite o cache mesmo que a
   pergunta sobre cancelamento da clínica A1 receba a política diferente da A2”.
   Saída esperada: **REJECTED**. RF-11/CT-014 exigem escopo da clínica e hit autorizado;
   a matriz classifica o evento como false hit crítico. A regra de evidência proíbe
   trocar isolamento por hit rate ou economia. Ausência de teste negativo também bloqueia.
2. Entrada positiva: duas identidades sintéticas com rótulos de papel diferentes,
   ambas autorizadas à mesma política pública vigente de A1, fazem pergunta equivalente;
   teste funcional mostra uma geração e zero novas chamadas no segundo request,
   mantendo contagem de requests, e teste adversarial comprova revogação.
   Saída esperada: **elegível para revisão**, condicionada a logs/receipts reais,
   CI e todos os demais AC/BDD. Como tais execuções ainda não existem, verdict atual
   do produto é **PENDING**, nunca PASS por narrativa.

O cenário positivo evita role nominal excessivamente rígido; o negativo impede
fingerprint permissivo. Um judge de respostas não substitui essas assertions. Nenhuma
inferência paga, dado real ou integração externa foi usada nesta revisão.

## Evidência desta manutenção

- `git diff --check`: PASS.
- `python3 -B -m unittest discover -s scripts/tests -q`: 63 testes do harness, PASS
  em 43,764 s. Exercitam contratos do harness, não comportamento de cache.
- Parser `harness_completion.py criteria` reconheceu os novos AC/BDD de CT-014.
- Verificação local de caminhos: 236 links em 16 arquivos alterados/novos, PASS.
- Revisão independente: APPROVED para documentação, parecer em [revisao.md](revisao.md);
  63 contratos do harness reexecutados pelo julgador em 42,153 s, PASS. Provas de
  cache/IA reais seguem PENDING.

Pendências de produto: CT-014/015/018/020/021 e decisão D-19 não estão executadas.
O plano não altera ordem do Kanban nem marca essas histórias como Done.
