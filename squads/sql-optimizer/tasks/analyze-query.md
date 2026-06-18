---
task:
  id: analyze-query
  name: Analyze Query
  agent: sql-chief
  squad: sql-optimizer

description: >
  Analisa uma query SQL Server para identificar gargalos de performance:
  table scans, key lookups, implicit conversions, non-sargable predicates
  e estatísticas desatualizadas.

input:
  required:
    - query: "A query T-SQL completa"
  optional:
    - execution_plan: "XML ou descrição do execution plan"
    - table_volumes: "Volume aproximado das tabelas (linhas)"
    - frequency: "Frequência de execução"

output:
  - diagnosis: "Lista dos problemas encontrados com severidade"
  - root_cause: "Causa raiz principal"
  - recommendations: "Ações priorizadas por impacto"
  - next_step: "Se índice necessário, chama *design-index"

checklist:
  - "[ ] Verificar sargability dos predicados WHERE"
  - "[ ] Checar implicit conversions"
  - "[ ] Identificar Key Lookups e Table Scans"
  - "[ ] Avaliar JOIN order e cardinalidade estimada vs real"
  - "[ ] Verificar se estatísticas estão atualizadas"
  - "[ ] Checar SET STATISTICS IO para leituras lógicas"

steps:
  1: "Receber query e contexto"
  2: "Identificar padrões de antipatterns (ver data/antipatterns.yaml)"
  3: "Analisar execution plan se disponível"
  4: "Gerar diagnóstico priorizado"
  5: "Recomendar ações ou chamar *design-index"