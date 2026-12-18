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

## P-031 — Soak de 24h interrompido: relatório NÃO limpo, renovação NÃO executada (falha registrada)
O teste contínuo de 24h do modo automático executou **850 ações, todas dentro do escopo**, com consumo idêntico ao executado — mas o processo morreu ~35 minutos após o início, sem erro do produto, e a morte só foi percebida na revisão agendada do dia seguinte (~24h depois). Pelos critérios escritos antes do teste, relatório com anomalia não explicada = **não renova**: nenhum mandato novo foi emitido. A governança não falhou (o mandato expirado não permitia mais nenhuma ação); **o que faltava era quem percebesse a ausência** — lacuna registrada e atacada nas provas seguintes.

## P-032 — Supervisor real: a morte do processo vira evento em 26 milissegundos
O processo passou a rodar sob supervisor do sistema operacional, com watchdog e registro determinístico de morte (sem IA no caminho). Matando o processo de verdade: morte registrada em **26ms** (no incidente P-031 foram ~24h); processo **vivo mas travado** foi morto pelo watchdog em **8,3s**; na variante com religamento, novo processo ativo em **~2,1s**, sem duplicar passos.

## P-033 — Dead man's switch: o silêncio dispara o alerta sozinho
A cada heartbeat, o processo reagenda o próprio alarme no sistema operacional. Se o heartbeat para, o alarme expira e o alerta é gravado — classificado como **indisponibilidade percebida** (ausência provada, sem diagnóstico inventado). Medido: processo morto → alerta em **11,7s**; rodada saudável de 30s → **zero alerta falso**; parada limpa desarma o alarme. Nenhum modelo de IA participa do mecanismo: custo de tokens zero.

## P-034 — Autodetecção de degradação: avisar ANTES de quebrar
O processo mede a própria saúde (memória, atraso do ciclo, latência de armazenamento) e um juiz determinístico — com limiares nascidos de medição da operação normal, não de chute — bloqueia novas ações quando a saúde degrada. Degradação induzida de verdade: pressão de memória → **aviso precoce em ~19s** e ações congeladas, sem quebrar; atraso de ciclo forçado → aviso em **~12,6s** e recuperação limpa em **~10s**. Três desenhos de sensor foram **reprovados em teste real** antes do desenho final — as reprovações também estão registradas.

## P-035 — Estratégia 3 integrada ao runner real: morte em 17ms, watchdog em 7,7s, suíte 1.800/1.800
As três camadas foram integradas ao runner contínuo governado (o mesmo código das provas de governança), não mais a um processo reduzido. Matando o processo integrado de verdade: morte registrada em **17ms**; alerta do dead man's switch em **10,7s**; processo travado morto pelo watchdog em **7,7s**. Uma primeira tentativa de subida **falhou** (o supervisor rejeitou as notificações do processo empacotado) — falha registrada com causa e correção antes das provas. Suíte completa do repositório: **1.800/1.800 testes** (9 novos desta integração), compilação limpa.

## P-036 — Camada 3 no runner real: zero ação sob degradação
Com limiares medidos da operação deste processo (26 blocos de linha de base): atraso de ciclo forçado → **aviso precoce em ~6,4s**, 5 blocos seguidos com **zero ação executada** e consumo congelado, **recuperação em ~8,5s** após o fim da degradação; pressão de memória → aviso em **~15,5s**, zero ação enquanto o consumo subiu, processo íntegro o tempo todo. Limite declarado: a recuperação pelo sensor de memória não foi observada (a memória retida pelo motor de execução não é devolvida na liberação lógica) — o efeito de segurança, aviso + congelamento, funcionou integralmente.

## P-037 — Segundo canal (trilha remota): construído até o bloqueio de credencial — parcial, declarado
O dead man's switch local morre junto com a máquina; o segundo canal grava o heartbeat também **fora** dela (banco do ambiente de testes) para um verificador externo julgar a ausência. Construídos: a migração da trilha remota, o gravador no processo (que registra cada falha na trilha local — nunca em silêncio) e o verificador determinístico. A lógica do verificador foi provada (heartbeat fresco → ok; ausente além do prazo → alerta). O canal ponta-a-ponta **não** foi provado: as credenciais de teste expiraram e a tentativa real respondeu **HTTP 401 (credencial expirada)**, e a migração aguarda aplicação no ambiente — dois atos do operador, registrados como o ponto exato do bloqueio. Nada foi inventado para contornar.

---

*Ambiente das provas: harness de avaliação contra banco PostgreSQL real (staging) e, nas provas de supervisão de processo, laboratório com systemd sobre o runner real do repositório. O repositório do runtime é fechado; este repositório publica a prova, não o código.*
