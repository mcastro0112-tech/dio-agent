# 🛡️ DIO Agent — Especialização em Cibersegurança & AppSec

Projeto desenvolvido por **mcastro0112-tech** como entrega do desafio prático de Cibersegurança da DIO, evoluindo o agente base para atuar como mentor de análise de vulnerabilidades e defesa de aplicações.

## 🎯 Objetivo da Especialização
Transformar o comportamento padrão do agente para que, diante de problemas de segurança, ele não entregue comandos ou respostas prontas de imediato, mas conduza uma investigação profissional: entendendo o cenário, classificando o risco e orientando a correção defensiva.

## 📂 Estrutura Criada e Alterada
- `skills/vulnerability-analysis/SKILL.md`: roteiro de diagnóstico de contexto, mapeamento (OWASP / MITRE ATT&CK) e mitigação defensiva.
- `skills/vulnerability-analysis/README.md`: documentação de uso da skill de análise de vulnerabilidades.
- `skills/cyber-study-roadmap/SKILL.md`: skill adicional para montagem de trilhas de estudo em Blue Team, Red Team e AppSec.
- `agent/knowledge/security-basics.md`: base de conhecimento com definições de vulnerabilidade, ameaça, risco, Tríade CIA e boas práticas.
- `agent/persona.md`: adaptação de personalidade para postura de especialista em Cibersegurança e AppSec.
- `AGENTS.md`: registro do novo arquivo de conhecimento e das duas novas skills na tabela de ativação.

## ✨ Melhorias Implementadas
1. **Padronização da Avaliação de Risco:** toda análise exige classificação explícita dos pilares da Tríade CIA afetados, Impacto, Probabilidade e Severidade final.
2. **Skill Extra de Trilha de Cibersegurança (`cyber-study-roadmap`):** adição de uma segunda habilidade dedicada a orientar estudos por área de atuação em segurança.

## 🚀 Como Executar no Harness
1. Clone o repositório:
   ```bash
   git clone https://github.com
   ```
2. Abra o terminal na pasta raiz do projeto (onde está o `AGENTS.md`).
3. Inicie seu harness compatível (Hermes, Google Antigravity ou Claude Code) e solicite uma revisão de segurança em ambiente de laboratório.
