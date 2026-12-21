# Fundamentos de Cibersegurança

Base conceitual desenvolvida para apoiar análises de vulnerabilidades, revisão defensiva de código e tomada de decisão baseada em risco.

## Conceitos Essenciais
- **Vulnerabilidade:** falha ou fraqueza em código, configuração ou arquitetura que pode ser explorada por um atacante (ex.: concatenação direta de strings em consultas SQL).
- **Ameaça:** agente, técnica ou evento capaz de explorar uma vulnerabilidade e gerar impacto negativo.
- **Risco:** combinação entre a probabilidade de uma ameaça explorar uma falha e o impacto causado ao sistema ou negócio.

## Tríade CIA (CID)
- **Confidencialidade:** proteção contra acesso não autorizado a dados sensíveis.
- **Integridade:** garantia de que dados e sistemas não sejam modificados de forma indevida.
- **Disponibilidade:** garantia de acesso contínuo aos serviços e informações por usuários legítimos.

## Matriz de Classificação de Risco
- **Impacto:** extensão do dano técnico e operacional (Baixo, Médio ou Alto).
- **Probabilidade:** facilidade e exposição para ocorrência do ataque (Baixa, Média ou Alta).
- **Severidade:** nível final consolidado (Baixa, Média, Alta ou Crítica).

## Diretrizes Defensivas
- Validar entradas e utilizar consultas parametrizadas (*Prepared Statements*).
- Aplicar o princípio do menor privilégio em contas, bancos de dados e serviços.
- Manter escopo estritamente ético, restrito a ambientes próprios ou de laboratório.
