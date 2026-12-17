# OPERON — Governança de agentes de IA

**OPERON não vale porque faz IA. OPERON vale porque controla o que a IA pode fazer.**

O OPERON é um runtime de execução governada: a camada que fica entre agentes de IA e os sistemas reais da empresa, decidindo — por política, com autorização registrada e evidência auditável — o que cada agente pode ou não pode fazer.

Este repositório é a **vitrine pública de prova** da OPERON. Ele não contém o código do runtime (que é fechado e proprietário): contém os documentos de governança e os resultados medidos que sustentam o que afirmamos.

## O que você encontra aqui

- **[GBL-001 — Manifesto de Governança](GBL-001-manifesto-governanca.md)** — os princípios inegociáveis do runtime e o estado real de implementação de cada compromisso, assinado pelo fundador/CTO.
- **[SECURITY.md](SECURITY.md)** — política de segurança e como reportar uma vulnerabilidade de forma privada.
- **[Pacote de Auditoria LGPD](pacote-auditoria-lgpd.md)** — como o runtime produz, sob demanda, o pacote de evidências de governança mapeado aos artigos aplicáveis da LGPD (prestação de contas, registro de operações, segurança).
- **[PROVAS.md](PROVAS.md)** — o registro público de provas: suíte adversarial de governança 56/56, rodada do Modo Automático governado 12/12, credencial com escopo e rotação de chave-mestra.

## A tese em uma página

Agentes de IA conectados a sistemas reais executam ações com efeito no mundo. Sem uma camada de controle, ninguém responde às perguntas básicas: **quem autorizou esta ação? Ela estava dentro do escopo? Onde está a prova?**

O OPERON responde às três, por construção:

- **Negação por padrão** — o que não está explicitamente permitido, está proibido.
- **Menor privilégio** — cada agente recebe só as ações, os dados e o tempo da sua tarefa.
- **Evidência antes de confiança** — toda decisão relevante vira registro em trilha append-only, verificável depois.
- **Humano no comando do irreversível** — ação de alto risco exige aprovação humana explícita.
- **Falha segura** — na dúvida ou no erro, o sistema para em estado conhecido, com parada imediata disponível.

## Pilotos

A OPERON valida o runtime com empresas parceiras em **piloto shadow de 14 dias**: observação governada primeiro, bloqueio assistido depois, critérios escritos antes — sem custo, como parceria de validação.

Contato: **operonaii@gmail.com** · GitHub: [@operonaii-marti](https://github.com/operonaii-marti)

---

© 2026 OPERON IA. Documentos publicados para avaliação e auditoria; todos os direitos reservados. O runtime OPERON é software proprietário e não faz parte deste repositório.
