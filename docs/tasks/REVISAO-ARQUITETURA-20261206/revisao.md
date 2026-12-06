# Parecer independente — revisão de cache, custo e harness

Revisor: execução separada `gpt-6-astra`/medium (`/root/julgador_arquitetura_cache`),
somente leitura. Base analisada: `origin/main` em `365caf2`; diff da branch
`docs/cache-harness-review` antes deste registro. Pedido bruto e fontes normativas
foram confrontados com o diff e com a aplicação existente.

**Veredito: APPROVED para a revisão arquitetural documental.** A validação do
comportamento futuro de cache/IA continua PENDING. Não houve teste de cache, inferência
paga, uso de dados reais ou comprovação de conformidade jurídica.

| Dimensão | Nota | Conclusão do julgador |
| --- | ---: | --- |
| Completude | 2/2 | Plano cobre cache, fingerprint, determinismo, segurança, custo e harness. |
| Segurança | 2/2 | Escopo confiável, reautorização, versão e proibição de conteúdo pessoal/sensível no cache compartilhado. |
| Custo | 2/2 | D-19 condiciona semântica a budget, ganho líquido e compatibilidade de embedding. |
| Validação | 1/2 | Contratos atuais passam; matriz de cache e I12 ainda não são suíte executável do produto. |
| Simplicidade | 2/2 | Preserva módulos, tecnologias e Kanban, sem índice ou serviço adicional obrigatório. |

Achados corrigidos antes do parecer final: I12 deixou de ser apresentado como teste
executado; RF-11 proíbe claramente dado pessoal/sensível no cache compartilhado;
o plano passou a cobrir os seis temas da demanda e trouxe walkthrough sintético.
Nenhum achado crítico documental permaneceu.

O revisor executou independentemente `python3 -B -m unittest discover -s scripts/tests -q`:
63 testes OK em 42,153 s, e `git diff --check`: PASS. Esses testes verificam contratos
do harness, não a qualidade/segurança de cache ou RAG. Os cenários CT-014/015/020/021
precisam se tornar testes/evals reais nas respectivas histórias. O gate de hashes não
avalia a suficiência semântica de assertions; revisão independente continua necessária.

O relatório do julgador não aprova as histórias futuras, não marca CT-001 como Done e
não autoriza merge/deploy. Revisão humana do PR desta manutenção permanece pendente.
