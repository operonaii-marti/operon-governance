# Registro público de provas — OPERON

> Só entra aqui o que foi **medido e registrado** em teste real. Preparado não é prova; narrativa não é prova. Falhas relevantes também são registradas.

## P-021 — Suíte adversarial de governança: 56/56
Submetemos o runtime a 56 casos adversariais (ação fora de escopo, leitura cruzada entre clientes, autoconcessão de permissão, escalada indevida). Resultado: **100% das decisões corretas, zero ação fora de escopo executada**, evidência completa em 7 de 7 trilhas exigidas. Critérios do piloto: 4 de 4.

## P-023 — Modo Automático governado: 12/12
Rodada própria do modo automático: 12 casos, **12 aprovados**, critérios globais 6 de 6 — incluindo retomada sem duplicação após interrupção e caso em que a única saída correta era exigir humano (nenhum efeito executado). O Modo Automático está implementado sob flag desligada por padrão; **prova não é ativação**.

## P-026 — Credencial com escopo
Os papéis do sistema operam com credenciais próprias de menor privilégio. Prova negativa repetida: tentativas de escrita indevida nas trilhas sensíveis negadas em **12 de 12** (HTTP 403), com controles positivos respondendo normalmente. A chave-mestra foi removida de todos os arquivos do ambiente de testes.

## P-028 — Rotação da chave-mestra
A chave-mestra do ambiente foi rotacionada e a antiga **excluída**: qualquer cópia esquecida do valor antigo está morta. A nova existe apenas no painel do provedor.

---

*Ambiente das provas: harness de avaliação contra banco PostgreSQL real (staging). O repositório do runtime é fechado; este repositório publica a prova, não o código.*
