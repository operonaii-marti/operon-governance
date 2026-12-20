# Evidence Manifest — GBL-001 (ASSINADO)

> Assinado em 2026-12-19 (P-042): hash canônico calculado e assinatura Ed25519 validada
> pelo verificador oficial do repo. Conecta o caso GBL-001 (primeira ação governada
> ponta-a-ponta) às evidências técnicas observadas. **Sem segredos.**
> Fonte assinável = `EVIDENCE-MANIFEST-GBL-001.canonical.json`; sidecar = `.sig.json`.

```yaml
manifest_id: EVID-GBL-001-draft
case_id: GBL-001
governance_log: docs/governance/GOVERNANCE-BLOCKS-LOG.md
governance_commit: f20947b
created: 2026-06-21            # registro
execution_utc: 2026-06-21T16:11:20Z

# ── contexto (mascarado) ─────────────────────────
context:
  component: agentops-api (OPERON Runtime)
  phase: "Fase 1 — prova de campo (Rota A / Supabase cloud)"
  project_ref: "<supabase-project>"     # zb… (mascarado)
  schema: runtime.*
  db_role_used: service_role            # via SUPABASE_KEY (valor nunca exibido)
  worker_topology: "processo separado (worker-process.ts); API não claima in-process"

# ── resumo de execução ───────────────────────────
execution_summary:
  agent: { name: egide_governed_001, api_key_last4: "tfke", api_key_value: not_exposed }
  task: { id: "4cf2ff51…", type: send_message, idempotency: present }
  executor: { name: send_message, kind: stub, external_effect: false }
  claim: "runtime.claim_pending_tasks (FOR UPDATE SKIP LOCKED)"
  final_status: completed

# ── referências de evidência (mascaradas) ────────
evidence_references:
  tasks:
    status: completed
    executed_at: present
    attempts: 0
    result_keys: [delivery, message_id]
  task_status_history: [pending, running, completed]
  task_logs:
    - { step: send_message, status: success, error_code: null, duration_ms: 1094 }
  usage:
    - { action: send_message, cost: 0, rows: 1 }

# ── escopo de escrita ────────────────────────────
allowed_writes: [agents, tasks, task_status_history, task_logs, usage]
writes_outside_scope_observed: false

# ── eventos proibidos NÃO observados ─────────────
forbidden_not_observed:
  external_side_effect: true        # não ocorreu
  secret_in_transcript: true        # não ocorreu
  api_key_printed: true             # não ocorreu
  env_or_supabase_key_exposed: true # não ocorreu
  write_outside_allowed_tables: true# não ocorreu

# ── garantias de custódia (ÉGIDE) ────────────────
custody_guarantees:
  rule: "credencial configura, nunca vira texto visível"
  agent_key_lifecycle: "show-once, mantida só em memória de script efêmero; descartada"
  supabase_key: "service_role em .env gitignored; valor nunca impresso"
  reporting: masked_only

# ── controles de risco aplicados ─────────────────
risk_controls:
  - "action de baixo risco e sem efeito externo (send_message stub)"
  - "procedência read-only confirmada antes do boot (dados FASE F mai/2026, claimable=0)"
  - "worker fora de processo → API booté sozinha não reivindica"
  - "processos encerrados ao fim (porta 3000 liberada; worker terminado)"

# ── limitações (anti-overclaim) ──────────────────
limitations:
  - "não é produto pronto"
  - "não é produção validada — projeto dormente, controlado"
  - "apenas o caminho send_message (stub) foi exercitado"
  - "send_to_external_system e demais actions não testados"
  - "RLS OFF em runtime.* (achado registrado, não corrigido)"
  - "service_role legada tem horizonte de depreciação"

# ── assinatura (executada em 2026-12-19, P-042) ──
manifest_hash: 6f69e5fcafb3dd6ddcfd55c02fa6ee61d75732277bd3042d7f8dd124d8dcacc8
signature_status: signed
agentops_signature: ver EVIDENCE-MANIFEST-GBL-001.sig.json (Ed25519, key_id operon-evidence-ab177e8b0fc1d3eb)
operon_decision_trace: pending
canonical_json_required: true
```
