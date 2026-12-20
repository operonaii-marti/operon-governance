# KEYS — Chaves públicas de assinatura de evidências OPERON

> Só chaves PÚBLICAS. A chave privada nunca entra no repo (custódia ÉGIDE, ver KCR-002).

| key_id | Algoritmo | Fingerprint SHA-256 (SPKI DER) | Criada | Escopo | Status |
|---|---|---|---|---|---|
| operon-evidence-ab177e8b0fc1d3eb | Ed25519 | `ab177e8b0fc1d3eb3fa7081dacce50526dc64e27ff2487acaca3f827d7641e11` | 2026-12-19 | Assinatura de Evidence Manifests (ex.: GBL-001) | ativa |

- Arquivo da pública: `docs/evidence/keys/operon-evidence-pub.ed25519` (PEM SPKI).
- Verificação offline: `scripts/evidence/verify-manifest.ts` com esta pública + o `.sig.json` do manifesto.
- Rotação/revogação: registrar nova linha aqui e no registro de custódia; nunca apagar o histórico.
