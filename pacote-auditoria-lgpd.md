# Pacote de Auditoria LGPD — operon-runtime

**Versão:** 1.1 (desenho + primeira versão documental) · **Data:** 2026-12-15 · **Atualização de estado:** 2026-12-17
**Frente:** especialista_ia_alta_qualidade · **Produto:** operon-runtime v0.1.0

> Regra deste documento: só afirma o que o código faz hoje. Onde o runtime ainda não faz, está escrito **PENDÊNCIA** — o pacote não inventa capacidade.

## 1. O que é o "pacote de um clique"

Sob demanda (um comando/ação do operador), o runtime reúne, para um período e um agente/tenant escolhidos, um **pacote de evidências de governança** que demonstra como as decisões sobre dados pessoais foram tomadas, permitidas ou bloqueadas — a matéria-prima da prestação de contas exigida pela LGPD (art. 6º, X, e art. 50).

**Estado hoje:** o desenho abaixo está completo e os insumos principais existem no código (event store append-only, políticas, envelopes de evidência). **A geração automática do pacote em um clique é PENDÊNCIA** — depende do ambiente de staging (Postgres real) para ser implementada e ensaiada. Até lá, o pacote é montado manualmente a partir das mesmas fontes, com o mesmo conteúdo.

## 2. Conteúdo do pacote

| # | Componente | Fonte no runtime | Estado |
|---|---|---|---|
| 1 | Inventário de agentes e ações permitidas (quem pode fazer o quê) | Agent registry, capability matrix, allowlist | Existe no código |
| 2 | Políticas vigentes no período (versão e hash de cada política aplicada) | Policy Kernel / módulo policy | Existe no código |
| 3 | Registro de decisões: cada ação avaliada, com resultado (permitida, bloqueada, exigiu aprovação humana) e motivo | Event store append-only (PostgreSQL) | Existe no código |
| 4 | Envelopes de evidência por execução: entrada, decisão, ferramenta chamada, resultado | Módulo evidence / observability | Existe no código |
| 5 | Trilha do ciclo de vida das tarefas (claim, lease, heartbeat, conclusão, recuperação) | Worker v3.2 + migration sql/034 | Existe; ensaio em Postgres real é **PENDÊNCIA** (staging) |
| 6 | Registro de aprovações humanas em ações de alto risco | Fluxo de aprovação do runtime | Existe no desenho do código; cobertura por classe de ação é **PENDÊNCIA** (blocking ainda não ligado no caminho vivo) |
| 7 | Relatório de evals e red-team do período | Suíte de evals | Executado — suíte adversarial de governança 56/56 (P-021) e rodada do Modo Automático 12/12 (P-023), registradas como prova |
| 8 | Manifesto de governança assinado (GBL-001) e política de segurança | Documentos do projeto | GBL-001 **assinado em 2026-12-16**; SECURITY.md publicado neste repositório |
| 9 | Registro de incidentes e desligamentos anômalos (reaper, worker_lost) | Event store / logs do worker | Existe no código (eventos de recuperação do v3.2) |

Formato de saída (desenho): pasta/arquivo único com índice, documentos em Markdown/PDF e trilhas em JSON/CSV extraídas do event store, com hash de integridade do pacote.

## 3. Mapeamento para a LGPD

| Artigo LGPD | Exigência | Como o pacote responde | Estado |
|---|---|---|---|
| Art. 6º, I–III (finalidade, adequação, necessidade) | Tratar só o necessário, para fins definidos | Componentes 1–2: ações e políticas delimitam finalidade e escopo por agente | Parcial — depende de a política de cada implantação declarar a finalidade |
| Art. 6º, IV e art. 9º (transparência) | Titular informado sobre o tratamento | Componentes 2–3 mostram quais dados fluem em cada ação | Parcial — o aviso ao titular é da empresa controladora, fora do runtime |
| Art. 6º, VII–VIII (segurança e prevenção) | Medidas técnicas contra acesso indevido e dano | Componentes 1, 3 e 9: negação por padrão, bloqueio registrado, trilha de incidentes | Implementado no desenho do runtime; prova em staging pendente |
| Art. 6º, X (responsabilização e prestação de contas) | Demonstrar as medidas adotadas | O pacote inteiro é a evidência | Desenho pronto; geração automática pendente |
| Art. 37 (registro das operações de tratamento) | Controlador/operador mantêm registro das operações | Componentes 3–5: o event store é o registro operacional contínuo | Existe no código; exportação formatada é parte da geração pendente |
| Art. 38 (RIPD) | Relatório de impacto quando exigido pela ANPD | Componentes 1–3 e 7 alimentam o RIPD | Evals executados (56/56, P-021); completude do RIPD depende da implantação concreta |
| Art. 41 (encarregado/DPO) | Indicação do encarregado | Fora do runtime — é ato da empresa; o pacote registra quem aprovou o quê (comp. 6) | Responsabilidade da implantação |
| Art. 46 (segurança) e art. 49 (sistemas seguros por design) | Medidas técnicas e administrativas; sistemas estruturados p/ segurança | SECURITY.md + componentes 1, 3, 9 | Documentado; ensaios de staging pendentes |
| Art. 48 (comunicação de incidente) | Comunicar ANPD e titulares em incidente relevante | Componente 9 dá a linha do tempo do incidente a partir da trilha | Trilha existe; processo de comunicação é da empresa |
| Art. 50 (boas práticas e governança) | Regras de boas práticas e governança | GBL-001 (comp. 8) + este pacote | GBL-001 aguarda assinatura |

## 4. O que o pacote NÃO é

- Não é certificação LGPD nem parecer jurídico — é evidência técnica de governança para apoiar o controlador, seu encarregado e seus auditores.
- Não cobre processos fora do runtime (coleta, avisos de privacidade, bases legais contratuais) — esses são da empresa que implanta.
- Enquanto durarem as pendências da seção 2, nenhum material comercial pode apresentar o pacote como "gerado automaticamente" ou os evals como executados.

## 5. Próximos passos (ordem do roteiro aprovado)

1. Staging com Postgres real → implementar a geração automática do pacote e ensaiar (incl. kill -9/shutdown).
2. Ligar autorização real no preflight e blocking de uma classe → componente 6 completo.
3. Evals 50–100 casos + red-team → componente 7 passa a existir.
4. Assinatura do GBL-001 → componente 8 completo.
