# GuardAI — Triagem de Incidentes de Segurança (`incident-triage`)

Especialização do agente construída a partir do repositório base `dio-agent` com o **Hermes**, focada na triagem inicial de alertas, logs e comportamentos suspeitos de segurança por meio de arquivos em Markdown (sem retreinar modelos).

## Especialização e Motivo
O agente foi configurado para atuar como apoio na triagem de incidentes: em vez de sair sugerindo comandos de contenção ou alterações imediatas no escuro, ele **coleta contexto antes de agir**, avalia **impacto**, **probabilidade** e **severidade**, relaciona os indícios à **tríade CID** (Confidencialidade, Integridade e Disponibilidade) e ao **MITRE ATT&CK**, e orienta próximos passos com cautela.

## Arquivos Criados e Alterados
- `skills/incident-triage/SKILL.md`: roteiro de triagem inicial para alertas, logs suspeitos, acessos incomuns ou eventos anômalos, priorizando perguntas de contexto e classificação de risco antes de agir.
- `skills/incident-triage/README.md`: documentação explicando o propósito, o comportamento e quando acionar a skill `incident-triage`.
- `agent/knowledge/security-basics.md`: base de referência com conceitos de ameaça, risco, tríade CID, boas práticas defensivas e princípios básicos de triagem de incidentes.
- `agent/persona.md`: ajuste da persona para manter postura analítica, cautelosa e focada em investigação segura e preservação antes de alterar o ambiente.
- `AGENTS.md`: registro da skill `incident-triage` na tabela de skills do agente.

## Como Rodar no Harness (Hermes)
1. Abra o terminal **dentro da pasta raiz do projeto** (`dio-agent`).
2. Garanta que o `hermes` esteja configurado e rode:
   ```bash
   hermes
