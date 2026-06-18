# Query Review Checklist — sql-optimizer

Use após otimizar uma query para validação final.

## Correctness
- [ ] Query retorna os mesmos resultados antes e depois da otimização
- [ ] Não há mudança de comportamento com NULLs
- [ ] Transações e isolamento estão corretos

## Performance
- [ ] Nenhum Table Scan em tabelas grandes (> 10k linhas)
- [ ] Nenhum Key Lookup desnecessário
- [ ] Predicados WHERE são sargable
- [ ] Nenhuma implicit conversion no execution plan
- [ ] Leituras lógicas (SET STATISTICS IO) reduziram

## Index Safety
- [ ] Novo índice não duplica existente
- [ ] Impacto em INSERT/UPDATE/DELETE foi avaliado
- [ ] Index foi testado com dados de produção (volume real)

## Maintainability
- [ ] Query está comentada se complexa
- [ ] CTEs usadas para legibilidade quando cabível
- [ ] Sem SELECT * em produção