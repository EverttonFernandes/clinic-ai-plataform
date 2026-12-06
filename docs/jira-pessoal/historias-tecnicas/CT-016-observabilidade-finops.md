# CT-016 — Observabilidade e FinOps de ponta a ponta

Marco: M5. Tipo: técnica.
Estado e prioridade: somente no [Kanban oficial](../KANBAN-OFICIAL.md).

## Resultado esperado

Explicar cada atendimento, seu custo e suas falhas sem registrar dados sensíveis em excesso.

## Vínculos e dependências

- Requisitos: `RNF-07`, `RNF-03`, `RNF-08` — [especificação](../../../spec.md).
- Dependências: [CT-015](../historias-tecnicas/CT-015-evals-offline.md).
- Referências: [decisões](../../spec-driven-development/decisoes.md), [testes](../../spec-driven-development/testes.md) e [ambientes/CI](../../spec-driven-development/ambientes-e-cicd.md).

## Escopo e critérios de aceite

- [ ] Propagar correlationId/traces de edge a agent/tools/serviços/dados/providers.
- [ ] Correlação básica nasce com os fluxos anteriores; esta história consolida a inspeção. Registrar D-18 avaliando OpenTelemetry/Langfuse por custo, recursos, acesso, retenção e mascaramento na origem. Não exigir SaaS, cluster ou stack de observabilidade adicional para o laboratório.
- [ ] Correlacionar jobs e tentativas assíncronas; exportação falha sem impedir a jornada autorizada nem suspender budget/auditoria duráveis. Buffers/retries de telemetria têm limites; indisponibilidade fica identificável localmente.
- [ ] Métricas de latência/erros/throughput/cache hit, passos/chamadas/chunks-scores/retries-fallback/evals.
- [ ] Usage por tenant/ator/feature/agent, custo estimado/confirmado e alertas/bloqueios.
- [ ] Logs minimizados; IDs em traces controlados, não labels de alta cardinalidade; sem texto clínico/prompts completos por padrão.
- [ ] Definir limiares e responsáveis de D-16 para chamadas repetitivas, rejeições, retries, crescimento/idade da fila e consumo anômalo por tenant; alerta não substitui bloqueio determinístico e não expõe conteúdo privado.
- [ ] Demonstrar entrada → resposta/erro com correlationId e, quando habilitado, traceId/spanId propagados entre módulos, tools, provider e jobs/tentativas. Sampling não apaga contadores de chamadas nem a correlação mínima de erro; cabeçalho externo não concede identidade.
- [ ] Distinguir logs operacionais, traces, métricas agregadas e auditoria durável; provar sanitização na origem/exportação, controle de acesso e política D-04 para retenção/exclusão/cópias. Calibrar níveis, sampling, cardinalidade, buffers e overhead/custo da telemetria sem degradar a jornada ou criar armazenamento ilimitado.
- [ ] Explicar por motivo categórico rota determinística/IA, bypass/hit/miss/rejeição do cache, política/fingerprint versionados, validade da fonte, escrita/expiração/invalidação e embedding gerado/reaproveitado. Evals rotulam false hit/false miss. Se D-19 ativar cache semântico, expor só classe, versão, faixa de similaridade/distância, threshold e validação da intenção/fonte. Não registrar pergunta, vetor, fingerprint bruto ou resposta; camada desabilitada não recebe hit ou PASS fictício.
- [ ] Medir latência por etapa realmente percorrida, chamadas de embedding/LLM independentes da decisão de cache, tokens e custo por tarefa de negócio concluída e falha cobrada. Relatar retries/fallbacks, processamento redundante, bloqueios, timeouts e custo incerto. Comparar com baseline para afirmar economia; hit rate sozinho ou exclusão de tentativas malsucedidas não prova redução de custo. Segmentar por classe/tenant sem IDs ou texto sensível em labels.

## Cenários BDD de aceitação

Os cenários abaixo são especificação, ainda não são testes executados.

```gherkin
Funcionalidade: Observabilidade e FinOps de ponta a ponta

  Cenário: Atendimento rastreável
    Dado que uma FAQ percorre cache miss, RAG e geração
    Quando o trace é consultado
    Então mostra etapas, versões, uso e falha quando houver sem conteúdo pessoal desnecessário

  Cenário: Rota curta e decisão de cache explicáveis
    Dado que uma consulta estruturada segue o serviço determinístico e outra FAQ tem hit exato autorizado
    Quando suas evidências sanitizadas são inspecionadas
    Então mostram entrada, motivo da rota e desfecho com a mesma correlação, sem spans fictícios de IA
    E os contadores independentes confirmam zero embeddings/LLM nessas duas jornadas

  Cenário: Cache rejeitado e custo contabilizado
    Dado que uma entrada de cache expirou ou perdeu autorização durante uma tentativa
    Quando a solicitação termina ou falha depois de chamar o provider
    Então o motivo de miss/rejeição e a versão de política são observáveis sem conteúdo ou fingerprint bruto
    E as chamadas, tokens, custo incerto/confirmado e latência real são atribuídos à tarefa

  Cenário: Job, retry e falha correlacionados
    Dado que um evento durável inicia um job e uma tentativa falha antes do reprocessamento
    Quando a jornada e as tentativas são inspecionadas
    Então é possível ligar origem, tentativa, erro e resultado por correlação segura sem duplicar auditoria

  Cenário: Alerta de consumo
    Dado que um tenant aproxima-se do limite configurado
    Quando novas operações consomem o budget
    Então o alerta é emitido e o bloqueio ocorre no teto determinístico

  Cenário: Observabilidade externa indisponível
    Dado que o exportador de telemetria está indisponível e os controles oficiais estão saudáveis
    Quando uma jornada autorizada e um job são executados
    Então a jornada mantém orçamento e auditoria oficiais, a falha de exportação é identificável localmente e não há retry ou buffer ilimitado

  Cenário: Minimização
    Dado que uma requisição contém informação pessoal sintética marcada
    Quando logs, métricas, traces e exportação são coletados
    Então a marca, segredos, prompts, respostas, vetores e fingerprints brutos não aparecem em payloads ou labels

  Cenário: Telemetria limitada sob carga
    Dado que sampling e buffers de exportação têm limites configurados
    Quando há pico de solicitações e o exportador fica lento
    Então métricas agregadas preservam contagens reais, o overhead fica mensurável e a memória/fila permanece limitada

  Cenário: Script repetitivo
    Dado que um script autenticado tenta consumir chamadas além da janela e dos tetos definidos
    Quando os limites são atingidos
    Então novas operações caras são bloqueadas antes do provider e os indicadores/alertas identificam o abuso sem conteúdo pessoal

  Cenário: Pico de misses
    Dado que a taxa de cache miss cresce sem mudança no volume de requests
    Quando métricas de admissão, embeddings, Agent, latência e custo são coletadas
    Então o aumento e os bloqueios ficam visíveis sem conteúdo de pergunta ou paciente nos labels

  Cenário: Custo por tarefa concluída
    Dado que uma FAQ termina com hit e outra falha depois de consumir embedding e geração
    Quando o relatório de uso é calculado
    Então mostra sucesso e custo por tarefa concluída junto de falhas e custo incerto, sem ocultar as tentativas malsucedidas
```

## Validação e conclusão

Integração e inspeção sanitizada de traces/métricas/logs, sem exigir plataforma SaaS adicional.

Registrar Red pelo motivo correto antes de implementar comportamento; depois Green,
revisão de coesão e regressão dos consumidores afetados. Complementar unitários das regras
críticas sem duplicar mecanicamente os funcionais. Não apresentar simulação como integração real.

Plano/evidências: usar [template de tarefa](../../tasks/TEMPLATE.md).
Entrega: usar [template de entrega](../../entregas/TEMPLATE.md).
A história só entra em Done com critérios satisfeitos e evidências executadas; gates não
executados ficam PENDING. Não fazer deploy, chamadas pagas ou contatos externos implicitamente.
