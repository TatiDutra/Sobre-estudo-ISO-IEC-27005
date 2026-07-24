# Sobre-estudo-ISO-IEC-27005
# ISO/IEC 27005: da versão 2018 para 2022 — o que mudou na gestão de riscos de segurança da informação

> **TL;DR:** a ISO/IEC 27005 não teve uma revisão em 2026. A versão vigente é a **ISO/IEC 27005:2022** (no Brasil, ABNT NBR ISO/IEC 27005:2023), que substituiu a versão de 2018 (ABNT NBR ISO/IEC 27005:2019). Em 2026 quem foi atualizada foi a **ISO/IEC 27000**, o documento de visão geral e vocabulário da família 27000 — não a 27005 em si. Este post compara as duas versões da 27005 e explica por que a mudança importa na prática.

## Por que este comparativo

Estudando para a transição de carreira para segurança da informação, usei a **ABNT NBR ISO/IEC 27005:2019** (tradução da ISO/IEC 27005:2018) como material de base para entender o processo de gestão de riscos de SI. Ao pesquisar se havia atualizações mais recentes, descobri que a norma já foi revisada — e que a versão de 2022 muda conceitos importantes o suficiente para merecer um registro comparativo.

Isso é especialmente relevante para quem, como eu, está mapeando conhecimento de GRC (Governança, Risco e Compliance) para instituições financeiras, onde ISO 27005, ISO 31000 e a Resolução BACEN nº 4.893 andam juntas.

## Linha do tempo real da norma

| Ano | Documento | Observação |
|---|---|---|
| 2008 | ISO/IEC 27005:2008 | 1ª edição |
| 2011 | ISO/IEC 27005:2011 | 2ª edição |
| 2018 | ISO/IEC 27005:2018 | 3ª edição (a que embasa a ABNT NBR ISO/IEC 27005:**2019**) |
| 2022 (out) | ISO/IEC 27005:2022 | 4ª edição (a que embasa a ABNT NBR ISO/IEC 27005:**2023**) |
| 2026 | — | **Nenhuma revisão da 27005 em si.** Quem foi atualizada foi a **ISO/IEC 27000:2026** (visão geral/vocabulário da família), refletindo mudanças já feitas em outras normas da família (27001:2022, 27002:2022 etc.) |

## Comparativo direto: 2018 vs. 2022

| Aspecto | ISO/IEC 27005:2018 (ABNT 2019) | ISO/IEC 27005:2022 (ABNT 2023) |
|---|---|---|
| **Título** | *Tecnologia da informação — Técnicas de segurança — Gestão de riscos de segurança da informação* | *Segurança da informação, segurança cibernética e proteção da privacidade — Orientações para gestão de riscos de segurança da informação* |
| **Alinhamento normativo** | ISO 31000:2009 | ISO 31000:**2018** + ISO/IEC 27001:**2022** |
| **Terminologia central** | "impacto" | "**consequência**" (para consistência com ISO 31000:2018) |
| **Estrutura das cláusulas** | Estrutura própria da 27005 | Reorganizada para espelhar a estrutura da **ISO/IEC 27001** |
| **Identificação de riscos** | Baseada em **ativos** (ativo → ameaça → vulnerabilidade → consequência) | Contrasta abordagem baseada em **ativos** com abordagem baseada em **eventos** |
| **Conceito-chave de risco** | "**Cenário de incidente**" (ameaça explorando vulnerabilidade) | "**Cenário de risco**" (sequência/combinação de eventos da causa até a consequência indesejada) |
| **Aceitação do risco** | Cláusula 10 dedicada, com saída formal "lista de riscos aceitos" | Cláusula 10 **removida**; virou ponto de decisão dentro do processo (cláusula 8.6.3 — aceitação do risco residual) |
| **Critério de gatilho** | Não existia | **Adicionado** a cada cláusula — orienta quando iniciar uma atividade, concluir uma etapa ou atualizar o processo |
| **Documentação** | Diretrizes dispersas ao longo do texto | Novo componente dedicado (cláusula 10.4.2) especificando requisitos de documentação |
| **Anexos** | Múltiplos anexos temáticos (A: escopo/limites; B: ativos e impacto; C: ameaças comuns; D: vulnerabilidades; E: abordagens de avaliação; F: restrições de tratamento) | Consolidados em um **único Anexo A** — técnicas de apoio ao processo de avaliação de riscos |
| **Prescrição de método** | Não prescritiva, mas com exemplos extensos (matrizes, escalas 0–8, questionários) | Mantém a não-prescritividade, com abordagem mais enxuta e focada em princípios |

## O que isso significa na prática

**1. "Cenário de incidente" → "cenário de risco" não é só semântica.**
Na versão 2018, o raciocínio é reativo: primeiro existe uma ameaça, ela explora uma vulnerabilidade, e daí vem a consequência. Na versão 2022, o "cenário de risco" é definido de forma mais ampla como qualquer sequência de eventos que leva de uma causa a uma consequência indesejada — o que abre espaço para métodos de identificação de risco baseados em eventos (ex.: cenários de ataque, falhas de processo, eventos de terceiros), não só no par ameaça/vulnerabilidade sobre um ativo específico. Isso aproxima a 27005 de abordagens como NIST CSF e de metodologias de threat modeling mais modernas.

**2. Aceitação do risco deixou de ser uma etapa isolada.**
Na 2019/2018, a cláusula 10 tratava a aceitação do risco como uma atividade formal e separada, com saída documental própria ("lista de riscos aceitos com justificativa"). Na 2022, isso vira um ponto de decisão dentro do próprio ciclo de tratamento do risco — reflete uma visão mais integrada e iterativa do processo, coerente com o ciclo contínuo da ISO 31000:2018.

**3. Alinhamento estrutural com a 27001:2022 facilita auditoria e certificação.**
Como a estrutura de cláusulas da 27005:2022 agora espelha a 27001:2022, fica mais direto mapear os requisitos de gestão de riscos (cláusulas 6.1.2 e 6.1.3 da 27001) às orientações correspondentes da 27005 — reduz atrito na hora de montar evidências para auditoria de SGSI.

**4. O "critério de gatilho" é um ganho prático subestimado.**
Ter, em cada cláusula, uma indicação explícita de *quando* iniciar, concluir ou atualizar uma atividade ajuda times de sustentação/NOC (como o meu) a operacionalizar o processo sem depender só de interpretação — reduz ambiguidade em ambientes onde o processo de gestão de riscos precisa conviver com rotina de INC/REQ.

## E o que aconteceu na ISO/IEC 27000:2026?

Vale registrar porque gera confusão: a **ISO/IEC 27000:2026** não é uma revisão da 27005. É o documento de **visão geral e vocabulário** de toda a família 27000, atualizado para:

- Refletir mudanças já publicadas em normas como 27001:2022 e 27002:2022 (por exemplo, a remoção dos "objetivos de controle" do Anexo A da 27001, que passou a tratar os controles como "controles de referência")
- Reorganizar a categorização das normas da família por função (especificação do SGSI, controles candidatos, cumprimento de requisitos do SGSI, uso do SGSI, avaliação de controles, avaliação de conformidade)
- Modernizar terminologia geral de segurança da informação, cibersegurança e resiliência

Ou seja: quem estuda a família 27000 hoje deve usar a 27000:2026 como mapa de vocabulário, mas para gestão de riscos especificamente, a referência técnica continua sendo a **27005:2022 / ABNT NBR ISO/IEC 27005:2023**.

## Referências

- ABNT NBR ISO/IEC 27005:2019 (base deste comparativo, ativo/ameaça/vulnerabilidade)
- ISO/IEC 27005:2022 — *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*
- ABNT NBR ISO/IEC 27005:2023 (tradução brasileira da versão 2022)
- ISO/IEC 27000:2026 — visão geral e vocabulário atualizado da família 27000
- ISO 31000:2018 — *Risk management — Guidelines*

---

*Post feito como parte da minha trilha de estudos em Cybersecurity/GRC, conectando teoria de normas com prática de sustentação de sistemas críticos.*
