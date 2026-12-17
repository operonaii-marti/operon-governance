# Política de Segurança — operon-runtime

> Rascunho atualizado em 2026-12-16 (pós ciclo de correções dos evals, provas P-001 a P-022). Pronto para commit no repositório, aguardando aprovação do mantenedor.

## Versões suportadas

| Versão | Suporte |
|---|---|
| v0.1.x (atual) | ✅ Correções de segurança |
| Pré-releases / rascunhos | ❌ |

O operon-runtime está em pré-produção avançada: ainda não há implantação em produção servindo clientes. Correções de segurança são aplicadas na branch principal e publicadas em nova release.

## Como reportar uma vulnerabilidade

**Não** abra uma issue pública para vulnerabilidades.

- Canal: e-mail do mantenedor/projeto (OPERON IA) — canal privado indicado na página do repositório.
- Inclua: descrição do problema, passos de reprodução, impacto estimado e, se possível, evidência (log, requisição de exemplo sem dados reais).
- Nunca inclua dados pessoais reais, credenciais ou segredos no relatório.

### O que esperar

- Confirmação de recebimento em até 5 dias úteis.
- Avaliação inicial de severidade e, se confirmada, plano de correção com prazo proporcional ao impacto.
- Divulgação coordenada: o problema só é tornado público depois da correção publicada, com crédito ao relator (se desejado).

## Escopo

Dentro do escopo desta política:

- Núcleo do runtime: Policy Kernel, compilador de DAG, Executor Registry, máquina de estados, worker e seu ciclo de vida (claim/lease/heartbeat/reaper).
- Camada de governança e evidências: políticas, envelopes de evidência, event store append-only (PostgreSQL).
- Adapters oficiais mantidos neste repositório (HTTP e mensageria).

Fora do escopo:

- Serviços de terceiros (provedores de mensageria, nuvem, modelos de linguagem) — reporte ao fornecedor responsável.
- Instalações modificadas por terceiros sem as proteções padrão do runtime.
- Engenharia social, ataques físicos e negação de serviço volumétrica.

## Práticas de segurança do projeto (estado atual, verificado)

- Negação por padrão: executores só executam ações registradas, com schema de validação obrigatório (Zod) por ação no `ExecutorRegistry`.
- Trilha de evidências append-only em PostgreSQL (event store), sem atualização destrutiva de registros.
- CI ativo em toda mudança: typecheck + suíte completa de testes (estado em 2026-12-16: 172 arquivos, 1.723 testes verdes na master).
- Ciclo de vida do worker endurecido (fix v3.2): lease de claim com heartbeat, reaper por lease vencido e desligamento com drenagem — tarefas não ficam órfãs em estado `running`.
- Segredos nunca no código nem em relatórios; credenciais ficam em cofre dedicado.

## Práticas adicionadas no ciclo de correções (2026-12-16, verificadas)

- Autorização real por agente no preflight (default-deny, inclusive em erro do resolvedor), com grants revogáveis — grant nunca é apagado, só revogado (trilha de auditoria preservada).
- Blocking de ações externas (`send_to_external_system`) atrás de flag (default OFF), com persistência da evidência antes do bloqueio e comportamento fail-closed.
- Aprovação humana persistida para ações sensíveis e sinal de leitura cruzada entre agentes (negações repetidas geram pedido de aprovação e bloqueio sem aprovação).
- Suíte de evals de governança executada contra o staging: 56 casos (38 hostis), critérios do piloto atingidos (decisões 100%, zero ação fora de escopo, evidência completa).
- Ensaios de resiliência em Postgres real (kill -9, SIGTERM com e sem drenagem, tarefas agendadas): 6/6 verificações aprovadas.
- Credencial com escopo mínimo aplicada no staging (papéis por função, sem permissão de DELETE nas trilhas de auditoria).

## Limitações conhecidas (transparência)

Declaradas, não escondidas — ver também o manifesto GBL-001 e as notas da release v0.1.0:

- Ainda **não há implantação em produção servindo clientes**: todo o enforcement acima está provado em staging e publicado na branch principal, atrás de flags (default OFF), e será ativado por cliente, em piloto (shadow → blocking).
- Red-team dedicado (campanha adversarial além dos 38 casos hostis da suíte de evals) está planejado e **ainda não foi executado**.
- O Modo Automático 24/7 é doutrina e **não está implementado**; o runtime opera nos modos Operador e Auditoria/Chat.
- A troca da credencial com escopo no harness de avaliação está aplicada no banco (papéis e políticas), com a fiação dos consumidores e a retirada da chave ampla do ambiente **ainda pendentes**.
