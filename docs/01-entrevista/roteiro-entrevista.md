---
id: DOC-ENT-01
titulo: Roteiro Estruturado de Entrevista com o Cliente
dono: analista-negocios
status: aprovado
versao: 1.0
revisores: [product-owner, scrum-master, infosec]
origem: []
atualizado: 2026-12-14
---

# Roteiro de Entrevista com o Cliente

## Como usar

- **Sessão 1 (90 min):** só as perguntas marcadas **★** de todos os temas. O objetivo é a visão ampla e o mapa de incertezas, não o detalhe.
- **Sessões 2+ (60 min cada):** aprofunde os temas com mais `INC` abertas, usando as perguntas sem ★ e as sondagens (↳).
- **Uma pergunta por vez.** Peça exemplos concretos ("me conte a última vez que isso aconteceu"). Evite perguntas que sugerem a resposta.
- **Registre literalmente** frases importantes do cliente, entre aspas.
- "Não sei" é uma resposta válida: registre como `INC` com o nome de quem pode responder.
- Cada pergunta tem um código (`NEG-01`). No registro, a resposta recebe o ID `ENT-S<sessão>-<código>`, ex.: `ENT-S01-NEG-01`.
- A coluna **Alimenta** indica quais agentes usam a resposta.

---

## 0. Abertura (5–10 min)

| Código | Roteiro |
|---|---|
| ABR-01 ★ | Apresentar o método: "Vamos documentar tudo antes de construir. Você vai validar cada decisão importante." |
| ABR-02 ★ | **Consentimento:** "Podemos gravar/transcrever esta conversa só para fins de documentação? A gravação fica fora do repositório e é apagada em __ dias." Registrar sim/não. |
| ABR-03 ★ | Confirmar participantes, papéis e quem **aprova** a documentação do lado do cliente. |
| ABR-04 | Combinar o canal para perguntas assíncronas (questionário) e o prazo de resposta. |

## 1. Negócio e objetivos — `NEG` · Alimenta: PO, BA

| Código | Pergunta | Por que importa |
|---|---|---|
| NEG-01 ★ | Em uma frase: que problema este sistema resolve e para quem? | Define a visão do produto |
| NEG-02 ★ | O que acontece hoje se nada for construído? Quanto isso custa (tempo, dinheiro, risco)? | Dimensiona valor e urgência |
| NEG-03 ★ | Como vocês saberão, daqui a 6 meses, que o projeto deu certo? Que número muda? | Vira `OBJ` com métrica |
| NEG-04 | Quem patrocina o projeto e quem decide em caso de conflito de prioridade? | Governança de decisões |
| NEG-05 | Há concorrentes ou soluções que vocês já testaram? O que funcionou e o que não funcionou? | Evita repetir erros |
| NEG-06 | Existe modelo de receita ou de custo associado (assinatura, taxa por uso, interno)? | Regras de cobrança, escopo |
| ↳ | *Sondagem:* "Se só uma coisa pudesse ficar pronta no primeiro mês, qual seria?" | Núcleo do MVP |

## 2. Usuários e partes interessadas — `USU` · Alimenta: UX, PO, InfoSec

| Código | Pergunta | Por que importa |
|---|---|---|
| USU-01 ★ | Quais tipos de pessoa vão usar o sistema? Quantas de cada tipo, aproximadamente? | Personas e perfis de acesso |
| USU-02 ★ | Para cada tipo: o que ele precisa conseguir fazer sem pedir ajuda? | Histórias de usuário |
| USU-03 | Qual a familiaridade dessas pessoas com tecnologia? Onde e em que dispositivo elas trabalham? | UX, responsividade, mobile |
| USU-04 | Há usuários com necessidades de acessibilidade (visão, audição, motora, cognitiva)? | Requisitos de acessibilidade |
| USU-05 | Quem **não** deve ter acesso a quê? | Autorização (RBAC/ABAC) |
| USU-06 | Há pessoas afetadas pelo sistema que não o usam (ex.: titulares de dados, fiscalização)? | Stakeholders ocultos, LGPD |

## 3. Processos e fluxos — `PRC` · Alimenta: BA, UX

| Código | Pergunta | Por que importa |
|---|---|---|
| PRC-01 ★ | Descreva, passo a passo, como o trabalho é feito hoje, do início ao fim. | Processo AS-IS |
| PRC-02 ★ | Onde esse processo mais trava, atrasa ou gera retrabalho? | Dores → prioridades |
| PRC-03 | Que planilhas, sistemas, papéis ou mensagens são usados hoje em cada passo? | Migração, integrações |
| PRC-04 | Como deveria funcionar no cenário ideal? | Processo TO-BE |
| PRC-05 | Há aprovações, assinaturas ou etapas que dependem de outra área? | Fluxos de aprovação, notificações |
| PRC-06 | Há variações sazonais (picos de demanda, fechamento de mês)? | Capacidade, RNF |

## 4. Funcionalidades e escopo — `ESC` · Alimenta: PO, QA

| Código | Pergunta | Por que importa |
|---|---|---|
| ESC-01 ★ | Liste tudo o que o sistema precisa fazer. (Depois classificamos.) | Backlog bruto |
| ESC-02 ★ | Desta lista, o que é **indispensável** para a primeira versão ir ao ar? | MVP (MoSCoW: Must) |
| ESC-03 ★ | O que **explicitamente não** faz parte da primeira versão? | Fora de escopo, evita expansão |
| ESC-04 | Para cada item indispensável: como você testaria, na prática, que ele está pronto? | Critérios de aceite |
| ESC-05 | Há relatórios, exportações ou painéis necessários? Quem os lê e com que frequência? | RF de relatórios |
| ESC-06 | O sistema precisa enviar notificações (e-mail, SMS, push, WhatsApp)? Em que eventos? | Eventos, integrações |

## 5. Regras de negócio e exceções — `REG` · Alimenta: BA, Back-end, QA

| Código | Pergunta | Por que importa |
|---|---|---|
| REG-01 ★ | Quais regras **nunca** podem ser violadas? (limites, prazos, cálculos, aprovações) | `RN` críticas |
| REG-02 ★ | Que cálculos o sistema faz? Pode me dar um exemplo com números reais (fictícios)? | RN com exemplo testável |
| REG-03 | O que acontece quando algo dá errado (pagamento recusado, documento faltando, prazo vencido)? | Fluxos de exceção |
| REG-04 | Existem exceções às regras? Quem pode autorizar uma exceção? | Permissões especiais, auditoria |
| REG-05 | Há termos que vocês usam no dia a dia que um estranho não entenderia? | **Glossário** |
| REG-06 | Alguma regra muda com frequência (tabela de preços, alíquotas)? Quem a altera? | Parametrização vs. regra fixa |

## 6. Dados — `DAD` · Alimenta: DBA, InfoSec, Back-end

| Código | Pergunta | Por que importa |
|---|---|---|
| DAD-01 ★ | Quais informações o sistema precisa guardar? (pessoas, pedidos, documentos…) | Entidades |
| DAD-02 ★ | Alguma dessas informações identifica pessoas? Há dados sensíveis (saúde, biometria, religião, menores de idade, financeiros)? | Classificação LGPD |
| DAD-03 | Qual o volume esperado: quantos registros por dia/mês? E em 3 anos? | Dimensionamento, índices |
| DAD-04 | Por quanto tempo cada informação precisa ser guardada? Há obrigação legal? | Retenção e descarte |
| DAD-05 | Existem dados antigos a migrar? Em que formato e qual a qualidade? | Plano de migração |
| DAD-06 | Quem é a fonte oficial de cada dado (este sistema ou outro)? | Fonte da verdade, integrações |
| DAD-07 | Que histórico precisa ser mantido (quem alterou o quê e quando)? | Auditoria, versionamento |

## 7. Integrações — `INT` · Alimenta: Back-end, Full-Stack, Infra, InfoSec

| Código | Pergunta | Por que importa |
|---|---|---|
| INT-01 ★ | Com quais sistemas externos este precisa conversar? (ERP, pagamentos, governo, e-mail…) | Mapa de integrações |
| INT-02 | Para cada um: quem é o dono, há documentação/API, ambiente de testes, custo? | Viabilidade, contratos |
| INT-03 | A troca precisa ser em tempo real ou pode ser periódica (lote)? | Síncrono vs. assíncrono |
| INT-04 | O que fazer se o sistema externo estiver fora do ar? | Resiliência, filas, fallback |
| INT-05 | Há login único (SSO), Gov.br, Google/Microsoft? | Autenticação |

## 8. Experiência e interface — `UXI` · Alimenta: UX, UI, Front-end

| Código | Pergunta | Por que importa |
|---|---|---|
| UXI-01 ★ | Há identidade visual (logo, cores, fontes, manual de marca)? | Design system |
| UXI-02 | Que sistemas ou apps vocês acham fáceis de usar? O que eles têm de bom? | Referências |
| UXI-03 | Quais são as 3 tarefas mais frequentes? Quanto tempo deveriam levar? | Priorização de fluxos, usabilidade |
| UXI-04 | Idiomas, fusos horários, moedas e formatos de data necessários? | i18n |
| UXI-05 | Há exigência de acessibilidade (WCAG 2.2 AA, eMAG para governo)? | Critérios de aceite de acessibilidade |

## 9. Plataformas e mobile — `PLT` · Alimenta: Mobile, Front-end, Infra

| Código | Pergunta | Por que importa |
|---|---|---|
| PLT-01 ★ | O uso será em computador, celular ou ambos? Precisa de app instalável ou basta o navegador? | Define se o agente Mobile se aplica |
| PLT-02 | Se houver app: iOS, Android ou ambos? Versões mínimas? Distribuição pública ou interna? | Requisitos de plataforma |
| PLT-03 | O usuário fica sem internet em algum momento do trabalho? O que ele precisa fazer offline? | Offline, sincronização |
| PLT-04 | O app precisa de câmera, localização, notificações, biometria? | Permissões |

## 10. Segurança, privacidade e compliance — `SEG` · Alimenta: InfoSec, DBA, Infra

| Código | Pergunta | Por que importa |
|---|---|---|
| SEG-01 ★ | Que normas ou leis se aplicam? (LGPD, normas do setor, PCI-DSS, contratos com clientes) | Compliance |
| SEG-02 ★ | Qual seria o pior incidente possível (vazamento, fraude, indisponibilidade)? | Priorização de ameaças |
| SEG-03 | Há um encarregado de dados (DPO)? Política de privacidade existente? | LGPD, governança |
| SEG-04 | Exigências de autenticação: senha, MFA, expiração de sessão? | `RS` de autenticação |
| SEG-05 | Precisa de trilha de auditoria? Por quanto tempo? Quem consulta? | Logs, retenção |
| SEG-06 | Os dados podem ficar fora do Brasil? Há restrição de nuvem ou fornecedor? | Residência de dados, infra |

## 11. Operação e requisitos não funcionais — `OPE` · Alimenta: Infra, Full-Stack, QA

| Código | Pergunta | Por que importa |
|---|---|---|
| OPE-01 ★ | Em que horários o sistema precisa estar disponível? Quanto tempo fora do ar é aceitável? | SLA/SLO |
| OPE-02 | Quantos usuários simultâneos no pico? | Capacidade, testes de carga |
| OPE-03 | Qual tempo de resposta é aceitável para as telas principais? | `RNF` de desempenho |
| OPE-04 | Quem vai operar e dar suporte depois de entregue? Há equipe de TI? | Operação, observabilidade |
| OPE-05 | Há preferência ou restrição de nuvem/hospedagem (AWS, Azure, GCP, on-premise)? | Arquitetura de infra |
| OPE-06 | Se perdermos os dados de ontem, qual o impacto? E da última hora? | RPO/RTO, backup |

## 12. Prazos, orçamento e restrições — `RES` · Alimenta: PO, SM, Infra

| Código | Pergunta | Por que importa |
|---|---|---|
| RES-01 ★ | Há uma data obrigatória? O que a torna obrigatória? | Restrição real vs. desejada |
| RES-02 ★ | Qual a faixa de orçamento para construção **e** para operação mensal? | Escolhas de arquitetura |
| RES-03 | Há tecnologias obrigatórias ou proibidas pela empresa? | Restrições de stack |
| RES-04 | Quem do lado de vocês terá tempo para validar documentos e testar? Quantas horas por semana? | Capacidade de validação |

## 13. Critérios de sucesso e aceite — `ACE` · Alimenta: PO, QA

| Código | Pergunta | Por que importa |
|---|---|---|
| ACE-01 ★ | Quem dá o "aceite" final da entrega e com base em quê? | Processo de aceite |
| ACE-02 | Que cenário, se falhar na demonstração, faria você **recusar** a entrega? | Cenários críticos de teste |
| ACE-03 | Haverá período de testes com usuários reais (piloto)? | Estratégia de QA, implantação |

## 14. Encerramento (5–10 min)

| Código | Roteiro |
|---|---|
| ENC-01 ★ | Ler em voz alta as **premissas** assumidas na sessão e pedir confirmação. |
| ENC-02 ★ | "Tem algo que não perguntamos e deveríamos saber?" |
| ENC-03 ★ | Combinar a próxima sessão e/ou o envio do questionário assíncrono, com prazo. |

---

## Anexo — perguntas que geram mais retrabalho quando esquecidas
1. Quem aprova (ABR-03) e quem decide conflitos (NEG-04).
2. O que **não** está no escopo (ESC-03).
3. Exemplo numérico de cada cálculo (REG-02).
4. Dados pessoais e sensíveis (DAD-02).
5. Comportamento quando uma integração falha (INT-04).
