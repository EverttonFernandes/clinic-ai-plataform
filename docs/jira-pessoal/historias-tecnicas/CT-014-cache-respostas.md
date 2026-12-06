# CT-014 — Cache autorizado antes do Agent

Marco: M4. Tipo: técnica.
Estado e prioridade: somente no [Kanban oficial](../KANBAN-OFICIAL.md).

## Resultado esperado

Evitar novas chamadas de IA em respostas reutilizáveis sem misturar pacientes/contextos.

## Vínculos e dependências

- Requisitos: `RF-11`, `RF-07`, `RNF-01`, `RNF-03` — [especificação](../../../spec.md).
- Dependências: [C-009](../historias/C-009-faq-com-fontes.md).
- Referências: [decisões](../../spec-driven-development/decisoes.md), [testes](../../spec-driven-development/testes.md) e [ambientes/CI](../../spec-driven-development/ambientes-e-cicd.md).

## Escopo e critérios de aceite

- [ ] Implementar answer-cache e shared-answer-cache separados, namespaced e com TTLs próprios.
- [ ] Incluir contexto/permissões/versão na identidade da entrada e autorizar cada hit.
- [ ] Shared cache contém somente conteúdo não pessoal; confirmação de write não é resposta reutilizável.
- [ ] Invalidar/versionar após atualização documental ou de permissão; cache de agenda opcional respeita commit.
- [ ] Hit não preenche state perdido nem recupera intenção/confirmação expirada; expiração/invalidação do cache não apaga state válido ou controles de consumo.
- [ ] Definir elegibilidade e fingerprint por classe de resposta no backend: mesmo conteúdo público da clínica pode ser compartilhado entre papéis autorizados; conteúdo interno exige capacidade efetiva vigente; conteúdo pessoal exige paciente autorizado. Incluir somente contexto que muda a resposta, permissão necessária, escopo e versão; não usar role nominal ou sessionId indiscriminadamente, nem normalizar diferenças de sentido.
- [ ] Implementar cache-aside com consulta exata após autenticação/autorização/limites; hit reautoriza e evita Agent/RAG/LLM, miss segue fluxo apropriado e grava apenas resposta elegível concluída. Efeitos, confirmação de reserva, informação volátil e resposta sem suporte não viram FAQ compartilhada.
- [ ] Resolver D-19 por evidência antes de habilitar cache semântico. Se avaliado, começar só com pergunta e conteúdo público não pessoais, fazer embedding somente após miss exato e reserva de budget; restringir candidatos ao mesmo escopo autorizado, medir threshold/versionamento, false hit/false miss e custo líquido com corpus sintético. Se não houver prova suficiente, manter desabilitado e registrar a decisão.
- [ ] Sob atualização/revogação concorrente, escrita atrasada não ressuscita versão antiga; falha do Redis ou miss massivo não contorna quotas/budget nem usa conteúdo de outro escopo como fallback.
- [ ] Comprovar que requests explicitamente estruturados de leitura dinâmica ou ação seguem serviço determinístico sem lookup semântico, embedding ou Agent; pedido em linguagem livre pode usar Agent para propor tool, mas o efeito permanece no serviço e nunca é confirmado por cache. FAQ elegível consulta exact cache antes de qualquer embedding. O miss não obriga a percorrer todas as camadas.
- [ ] Se D-19 aprovar cache semântico, tratar similaridade apenas como seleção de candidato: validar equivalência de intenção/parâmetros, fonte e permissão atuais. Hit válido pode preencher exact cache com escopo/versão e expiração não maiores que os da entrada de origem; provar invalidação das duas entradas. Sem prova, manter a camada desligada.
- [ ] Medir misses concorrentes por chave/escopo e chamadas redundantes. Manter admissão e budget agregados; escolher coordenação com prazo somente se a medição justificar, sem lock prolongado durante LLM ou efeito transacional. Falha/timeout da coordenação não duplica saldo ou aceita resposta obsoleta.

## Cenários BDD de aceitação

Os cenários abaixo são especificação, ainda não são testes executados.

```gherkin
Funcionalidade: Cache autorizado antes do Agent

  Cenário: FAQ repetida
    Dado que uma resposta não pessoal elegível já está no cache válido
    Quando o usuário repete pergunta com contexto compatível
    Então responde sem Agent/RAG/LLM e incrementa somente os contadores aplicáveis ao request

  Cenário: Contexto diferente
    Dado que o mesmo texto ocorre para outro paciente ou permissões revogadas
    Quando o cache é consultado
    Então não retorna conteúdo pessoal ou obsoleto indevidamente

  Cenário: Documento atualizado
    Dado que a versão documental ativa foi substituída
    Quando a pergunta anterior é refeita
    Então a resposta antiga não é reutilizada como se fosse vigente

  Cenário: Cache remanescente após expiração de state
    Dado que a sessão expirou mas existe uma resposta elegível no cache
    Quando chega uma mensagem de confirmação que depende da intenção perdida
    Então o cache não restaura parâmetros nem confirmação e nenhuma reserva é criada

  Cenário: Resposta pública entre papéis
    Dado que atores sintéticos com rótulos de paciente, médico e administrador têm acesso vigente à mesma política pública da clínica
    Quando fazem a mesma pergunta com contexto que não altera a resposta
    Então podem reutilizar a entrada pública sem chamada nova à IA e sem ampliar permissão sobre conteúdo interno

  Cenário: False hit entre clínicas
    Dado que duas clínicas têm políticas distintas com perguntas muito semelhantes
    Quando uma entrada da outra clínica aparece como candidata ao lookup
    Então ela não é servida, mesmo se a futura busca semântica lhe atribuir distância favorável

  Cenário: Revogação durante preenchimento
    Dado que a geração começou com versão documental ou permissão que foi revogada
    Quando a resposta tardia tenta preencher o cache e depois ocorre um novo lookup
    Então ela não ressuscita a versão antiga nem é servida após a revogação

  Cenário: Embedding não obrigatório
    Dado um hit exato autorizado ou um miss sem budget para embedding
    Quando o fluxo de cache é executado
    Então não chama o modelo de embedding nem libera uma resposta sem autorização

  Cenário: Rota determinística ignora cache de respostas
    Dado que o paciente consulta um horário dinâmico por contrato estruturado autorizado
    Quando a requisição é despachada
    Então o serviço de agenda responde do dado oficial sem Agent, embedding ou busca de resposta em cache

  Cenário: Cache indisponível sob carga
    Dado que o Redis falha enquanto várias perguntas elegíveis chegam
    Quando o backend decide se admite processamento caro
    Então nenhum request ultrapassa quota/budget nem recebe conteúdo obsoleto de outro escopo
```

## Validação e conclusão

Funcionais HTTP com contagem independente de chamadas ao provider/retrieval e verificação dos namespaces Redis.

Registrar Red pelo motivo correto antes de implementar comportamento; depois Green,
revisão de coesão e regressão dos consumidores afetados. Complementar unitários das regras
críticas sem duplicar mecanicamente os funcionais. Não apresentar simulação como integração real.

Plano/evidências: usar [template de tarefa](../../tasks/TEMPLATE.md).
Entrega: usar [template de entrega](../../entregas/TEMPLATE.md).
A história só entra em Done com critérios satisfeitos e evidências executadas; gates não
executados ficam PENDING. Não fazer deploy, chamadas pagas ou contatos externos implicitamente.
