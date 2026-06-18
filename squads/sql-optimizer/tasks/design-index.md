---
task:
  id: design-index
  name: Design Index
  agent: sql-chief
  squad: sql-optimizer

description: >
  Projeta ou melhora índices SQL Server considerando sargability,
  covering columns, partition alignment e impacto em operações de escrita.

input:
  required:
    - table_name: "Nome da tabela"
    - query_pattern: "Query ou padrão de acesso que motiva o índice"
  optional:
    - existing_indexes: "Índices já existentes na tabela"
    - write_frequency: "Frequência de INSERT/UPDATE/DELETE"
    - partition_column: "Coluna de particionamento se aplicável"

output:
  - index_definition: "Script T-SQL do CREATE INDEX"
  - rationale: "Por que esse design (key cols, include cols, filtro)"
  - tradeoffs: "Impacto em escrita e espaço em disco"
  - test_query: "Query para validar que o índice está sendo usado"

checklist:
  - "[ ] Key columns são sargable na query-alvo"
  - "[ ] INCLUDE columns cobrem as colunas do SELECT"
  - "[ ] Índice alinhado ao particionamento da tabela"
  - "[ ] Impacto em escrita avaliado"
  - "[ ] Nome do índice segue convenção IDX_Tabela_Colunas"
  - "[ ] Não duplica índice existente"

steps:
  1: "Analisar o padrão de acesso da query"
  2: "Definir key columns (colunas do WHERE/JOIN)"
  3: "Definir INCLUDE columns (colunas do SELECT não no WHERE)"
  4: "Verificar alinhamento com particionamento"
  5: "Gerar script CREATE INDEX com comentários"
  6: "Gerar query de teste com sys.dm_exec_query_stats"