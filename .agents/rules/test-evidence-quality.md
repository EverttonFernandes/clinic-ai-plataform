---
name: test-evidence-quality
description: "Distinguir evidência funcional real de simulação e escolher testes por impacto."
applies_when:
  - "conforme condição da tarefa"
progressive_disclosure:
  - Ler nome, descrição e condições antes do corpo.
  - Abrir apenas o detalhe necessário ao estado da tarefa.
  - Consultar complementos somente se a condição se aplicar.
conditional_details:
  - if: "selecionar testes"
    then: "rastrear consumidores e risco antes dos comandos"
  - else_if: "declarar PASS"
    then: "exigir execução, ambiente, revisão e efeito verificável"
  - else: "ambiente ou acesso ausente"
    then: "registrar PENDING; N/A somente para inaplicabilidade"
---

# Evidências e testes

- Testar comportamento, autorização e efeito persistido; status HTTP sozinho é insuficiente.
- Funcional acessa processo HTTP separado; integração de banco usa PostgreSQL/pgvector/Redis reais.
- Dobrar somente a fronteira externa necessária. Provider controlado não prova qualidade de LLM real,
  assinatura local não prova WhatsApp externo e fake de KMS não prova criptografia de produção.
- Fixtures sintéticas, namespace/banco/storage de teste próprios e cleanup limitado a esses recursos.
- Concorrência exige chamadas realmente sobrepostas e inspeção do estado final.
- Mudança em cache/fingerprint, retrieval ou roteamento de IA exige comparar o comportamento
  com a [matriz de cache](../../docs/spec-driven-development/testes.md#matriz-de-cache-e-eficiência-rf-11-d-19):
  false hit/false miss, autorização e versão, chamadas evitadas/adicionadas e custo líquido.
  Revisor reprova vazamento ou resposta indevida mesmo se hit rate, latência ou custo melhorarem.
- Provar rota por efeito observável e contadores independentes: tarefa determinística não
  aciona IA, exact hit não gera embedding, miss semântico só reutiliza vetor compatível.
  Relatório inclui custo/tokens por tarefa concluída e falhas cobradas; camada opcional
  desligada é decisão registrada, não execução PASS de um teste que não rodou.
- Mudança de observabilidade ou de rota exige confrontar correlação e motivos sanitizados
  com contadores reais, resultado/erro e auditoria durável conforme a
  [matriz RNF-07](../../docs/spec-driven-development/testes.md#matriz-de-observabilidade-rnf-07).
  Inspecionar também exportação, canários sintéticos e overhead; span ausente por sampling
  não prova ausência de chamada, nem trace verde substitui custo ou efeito real.
- Selecionar testes alterados e consumidores afetados; ampliar para suíte integrada por risco transversal.
- Cobertura pode revelar lacunas, sem meta percentual arbitrária ou testes que repetem o código.
- Não apagar assertion, mascarar erro, ignorar teste ou alterar spec para obter verde.
- Revisar também os testes: uma falha real no comportamento deve fazer a suíte falhar.
  Cobrir negativos/fronteiras relevantes, autorização, rollback/idempotência e estado final;
  não aprovar teste só porque o nome corresponde ao critério. Unitários focam regras/decisões;
  integração exercita contratos reais; funcionais provam jornadas e efeitos de ponta a ponta.
- Refatorar fixtures, duplicação ou acoplamento que escondam defeitos, preservando a força
  das assertions. Falha controlada/mutação dirigida pode demonstrar detecção quando houver dúvida;
  não impor ferramenta de mutation testing ou cobertura arbitrária a toda história.
- Registrar comando, ambiente, revisão/diff e resultado; PASS, FAIL e PENDING são distintos.

Consultar [estratégia](../../docs/spec-driven-development/testes.md) e
[template de entrega](../../docs/entregas/TEMPLATE.md). Não fabricar relatórios ou screenshots.
