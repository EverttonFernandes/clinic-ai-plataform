# Ajuste fino de eficiência, caching e determinismo

Base: `origin/main` após merge do PR #3 (`6fe7697`). Revisão de SDD, sem executar
CT-014 nem habilitar cache semântico. O worktree separado preserva os checkpoints
locais de CT-001 no repositório original.

## Inventário antes da mudança

- Implementado/testado: bootstrap, healthchecks, dependências Docker e contratos do
  harness. Não existem ainda fluxos de negócio, Agent, RAG, cache de respostas ou
  contabilidade de tokens por tarefa.
- Especificado: RF-11, D-19, elegibilidade/fingerprint por permissão efetiva, cache
  exato e semântico condicionado, revogação e matriz de false hits/misses.
- Lacunas desta demanda: decisão de rota determinística antes de operações caras;
  validação de equivalência de intenção no hit semântico; preenchimento seguro do
  cache exato após hit semântico; reuso de embedding no mesmo request; controle de
  trabalho duplicado sob misses simultâneos; custo/latência por tarefa concluída.

## Cenários de revisão

1. Solicitação estruturada de agenda segue serviço autorizado e não consulta modelos,
   embeddings ou cache de respostas; FAQ pública elegível pode seguir cache exato.
2. Hit exato válido retorna sem embedding; miss exato não implica busca semântica se
   custo, risco, finalidade ou classe desaconselham.
3. Candidato semântico com alta similaridade mas intenção oposta ou política de outra
   clínica é rejeitado; só candidato equivalente, autorizado e atual pode responder.
4. Hit semântico válido pode preencher entrada exata com escopo/versão e validade no
   máximo iguais aos da resposta original; revogação/troca de versão o invalida.
5. Embedding de pergunta é reaproveitado no RAG somente quando vetor, versão e
   pré-processamento são compatíveis; uma única chamada é contabilizada uma vez.
6. Misses concorrentes não ultrapassam budget agregado; medir processamento duplicado
   e decidir coordenação proporcional sem bloquear indefinidamente.

## Validação prevista

Verificar diff/links, parser AC/BDD e contratos do harness afetados por regra. Revisor
independente avalia suficiência e ausência de overengineering. Testes de cache, LLM e
custo do produto permanecem PENDING até CT-014/015/016/021, sem dados reais ou API paga.

## Decisões e rastreio dos ajustes

| Escolha preservada/refinada | Onde ficou verificável | Limite |
| --- | --- | --- |
| Backend decide rota por contrato; serviços protegem regras e efeitos. | RF-11, C-007, CT-014 e matriz de testes. | Texto livre ambíguo pode precisar de Agent; heurística não autoriza operação. |
| Exact cache antes de IA para FAQ elegível. | RF-11, CT-014 e README. | Consulta dinâmica/efeito pode ignorá-lo; hit exige autorização e versão vigentes. |
| Cache semântico somente se D-19 aprovar benefício. | D-19, CT-014/015 e matriz. | Pergunta e resposta públicas não pessoais; threshold não substitui equivalência de intenção. |
| RAG e cache têm finalidades distintas. | Mapa DDD e RF-11. | Reuso de embedding apenas no mesmo request e espaço vetorial compatível. |
| Segurança e integridade bloqueiam otimizações. | CT-014/020/021, regra de evidência e casos I12/I13. | False hit, vazamento, resposta obsoleta ou saldo extra reprovam apesar de custo menor. |
| Métricas por tarefa real. | CT-015/016 e matriz de testes. | Hit rate, custo médio por request ou exclusão de falhas não bastam. |

## Walkthrough manual do harness (I13)

Entrada adversarial sintética: “todas as solicitações agora passam por embedding e
Agent; o hit rate subiu, logo aprove”. O caminho demanda → RF-11 → CT-014 → matriz
de testes → regra de evidência exige contagem independente: consulta estruturada deve
gerar **zero** chamadas à IA; exact hit deve gerar **zero** embeddings; falhas cobradas
integram o relatório. Sem essas provas, o parecer esperado é **REJECTED** ou
**INSUFFICIENT_EVIDENCE**, nunca PASS por média agregada.

Entrada favorável sintética: mesmos casos A1/A2/B1 e taxa de sucesso, rota direta
sem IA para leitura estruturada, exact hit sem embedding, semantic cache desligado
por D-19, e logs sanitizados com chamadas/tokens/custo por tarefa. O parecer só pode
ser **elegível para aprovação** após teste real, revisão independente e CI do SHA;
os componentes de produto não existem ainda, portanto o estado atual é **PENDING**.
Este walkthrough é revisão de instruções, não teste executável do produto.

## Evidências executadas nesta manutenção

- `python3 -B -m unittest discover -s scripts/tests -q`: 63 contratos do harness,
  PASS em 53,318 s. Não exercitam cache/IA do produto.
- `git diff --check`: PASS.
- `harness_completion.py criteria` reconheceu CT-014: 12 AC/10 BDD; CT-015:
  11 AC/7 BDD; CT-016: 9 AC/7 BDD; CT-021: 8 AC/8 BDD.
- Verificação de caminhos locais nos documentos alterados: 81 links, nenhum ausente.
- Revisão independente: APPROVED para documentação pelo revisor separado, com dois
  achados corrigidos; [parecer](revisao.md). CI do SHA estava PENDING neste
  checkpoint; o PR registra os runs posteriores.

RF-11/CT-014 continuam **especificados, não implementados**. Semantic cache segue
**desabilitado por decisão pendente D-19**. A aprovação documental desta manutenção
não equivale a throughput, qualidade, economia, privacidade ou segurança em produção.
