# GBL-001 — Manifesto de Governança do operon-runtime

**Documento:** GBL-001 · **Versão:** 1.0 — **ASSINADO em 2026-12-16** · **Data:** 2026-12-15
**Emissor:** OPERON IA · **Responsável:** Carlos Alexandre Martins dos Santos (fundador/CTO)
**Substitui:** rascunho não assinado ("unsigned draft") mantido no repositório até esta data.

> Este manifesto declara os compromissos de governança do operon-runtime e o estado real de cada um. Compromisso sem prova é marcado como pendência — nunca como fato.

## 1. Tese

**OPERON não vale porque faz IA. OPERON vale porque controla o que a IA pode fazer.**

O operon-runtime é a camada de governança e execução controlada entre agentes de IA e os sistemas reais das empresas: nenhuma ação relevante de um agente chega a um sistema sem passar por política, autorização, registro e evidência.

## 2. Princípios inegociáveis

1. **Negação por padrão.** O que não está explicitamente permitido, está proibido.
2. **Menor privilégio.** Cada agente só recebe as ações, os dados e o tempo estritamente necessários à sua tarefa.
3. **Nenhuma ação sem política.** Toda execução passa pelo Policy Kernel antes de qualquer efeito externo.
4. **Evidência antes de confiança.** Toda decisão relevante gera registro em trilha append-only, verificável depois.
5. **Humano no comando do irreversível.** Ação de alto risco ou irreversível exige aprovação humana explícita.
6. **Agente não amplia o próprio escopo.** Papel, ferramentas permitidas, limites e critério de parada são definidos fora do agente.
7. **Falha segura.** Na dúvida, em erro ou em desligamento, o sistema para em estado conhecido — nunca "no escuro".

## 3. Estado real de implementação (verificado em 2026-12-15)

| Compromisso | Estado | Evidência |
|---|---|---|
| Policy Kernel + máquina de estados determinística no caminho de execução | Implementado | Código auditado (policy, governance, runner) |
| Executor Registry com schema de validação obrigatório por ação | Implementado e testado | CI v0.1.0: registro sem schema é rejeitado |
| Event store append-only (PostgreSQL) como trilha de evidência | Implementado | Schema e auditoria de código |
| Ciclo de vida do worker sem tarefas órfãs (lease, heartbeat, reaper, drain) | Implementado e testado | Fix v3.2, migration sql/034, CI verde |
| CI obrigatório com suíte completa a cada mudança | Implementado | GitHub Actions; 156 arquivos / 1.601 testes verdes no merge da v0.1.0 |
| Autorização real por agente no preflight (substituir escopo fixo) | **Pendência declarada** | No caminho vivo, `scope_authorized` ainda é fixo; governança majoritariamente consultiva e atrás de flags |
| Modo blocking de governança para ao menos uma classe de ação | **Pendência declarada** | Planejado para staging, após autorização real |
| Ensaios de desligamento abrupto (kill -9/shutdown) em Postgres real | **Pendência declarada** | Dependem do ambiente de staging (Supabase novo) |
| Evals comportamentais (50–100 casos) e red-team (incl. prompt injection) | **Pendência declarada** | Não executados até esta data |
| Pacote de auditoria LGPD gerado sob demanda ("um clique") | **Desenhado; geração automática pendente** | Desenho na v1 do pacote; depende de staging |

## 4. Compromissos operacionais

- **Transparência de estado:** limitações conhecidas são declaradas em `SECURITY.md` e nas notas de cada release.
- **Nada é vendido como pronto sem prova:** piloto com cliente só começa com critérios de sucesso escritos antes (ex.: ≥95% de decisões corretas, zero ação fora do escopo, falso positivo ≤5%).
- **Dados sob governança:** o tratamento de dados pessoais segue a LGPD; o pacote de auditoria (documento irmão deste manifesto) mapeia evidências do runtime aos artigos aplicáveis.
- **Revisão deste manifesto:** a cada release relevante ou mudança de estado dos itens da seção 3, o que ocorrer primeiro.

## 5. Assinatura

Ao assinar, o responsável declara que leu este manifesto, que a seção 3 reflete o estado real do operon-runtime nesta data — incluindo as pendências — e que os princípios da seção 2 regem o desenvolvimento e a venda do produto.

São Paulo/SP, 16 de dezembro de 2026.

_____________________________________________
**Carlos Alexandre Martins dos Santos**
Fundador e CTO — OPERON IA

> **Registro de assinatura:** assinado por declaração expressa do responsável, registrada em conversa com a ASRD (aba OPERON IA — OpenAI) em 2026-12-16 às 07:12 (horário de Brasília), após apresentação do resumo do documento. Registro formal interno da OPERON IA; não constitui assinatura digital certificada (ICP-Brasil/gov.br), que poderá ser feita em etapa separada se exigida por cliente ou parceiro.

---

## Atualização de estado — 2026-12-17

Desde a assinatura, o estado provado avançou (registro em `REGISTRO-DE-PROVAS`):

- **P-021** — Suíte adversarial de governança fechada: 56/56 casos, decisões 100%, zero ação fora de escopo.
- **P-023** — Modo Automático governado: rodada de 12 casos, 12 aprovados, critérios globais 6 de 6; implementação sob flag `AUTO_MODE` default OFF — **prova não é ativação**.
- **P-024** — Publicação do pacote do Modo Automático neste repositório (CI nº 38 verde, 1.778/1.778 testes).
- **P-026** — Credencial com escopo concluída: prova negativa repetida 12/12 com controles positivos; service key removida de todos os arquivos do laboratório.

Os princípios da seção 2 não mudaram. Este adendo registra estado, não altera compromissos.
