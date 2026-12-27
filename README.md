# Perdas e eficiência na injeção de EVA

> Projeto de estudo com **dados fictícios** (setembro a novembro de 2026). Os resultados não representam nenhuma fábrica real.

## O problema
A fábrica fictícia Passo Leve quer **95% de aderência** ao plano e **refugo de até 3%**, mas fechou o período com **90,4%** e **3,97%**. O refugo do sistema também não bate com o apontamento.

**Pergunta:** onde estamos perdendo produção e o que fazer primeiro?

## Ferramentas
Power Query (limpeza), DAX (medidas) e Power BI (painel).

## Painel

### Visão geral
![Visão geral](Visao-greal.png)

### Turnos
![Turnos](Turno.png)

### Paradas
![Paradas](Paradas.png)

## Problemas encontrados

### Na base de dados
| Problema | Quantidade | Tratamento |
|---|---|---|
| Linhas duplicadas | 15 (951 para 936) | Removidas |
| Turno escrito de formas diferentes | 90 linhas | Padronizado em A, B e C |
| Motivo de parada vazio | 30 linhas | "Não informado" |
| Refugo apontado vazio | 20 linhas | Fora do cálculo de refugo e divergência |

### Na produção
| Indicador | A | B | C | Geral |
|---|---|---|---|---|
| Aderência | 91,3% | 91,1% | 88,8% | 90,4% |
| Refugo | 3,3% | 3,2% | 5,4% | 4,0% |
| Setup médio (min) | 39 | 39 | 51 | 43 |
| Divergência com o sistema | 7,0% | 7,0% | 16,2% | 11,1% |

## Conclusões
1. **Manutenção corretiva** é o maior motivo de parada, com 43% do tempo. Com falta de material e troca de molde, chega a 77%.
2. **O turno C** tem o maior refugo, o maior setup, a menor aderência e a maior divergência.
3. **Todos os turnos** estão acima da meta de refugo de 3%.

## Ações propostas
| Ação | Responsável | Como medir |
|---|---|---|
| Listar as falhas repetidas e criar um plano de manutenção preventiva | Manutenção | Horas de parada corretiva por mês |
| Conferir o apontamento antes do lançamento no sistema, começando pelo turno C | Líderes de turno | Divergência por semana |
| Levantar e comparar as causas de refugo dos turnos | Coordenadores e líderes | Refugo por turno por mês |

## Limitações
Os dados são simulados, com erros e padrões inseridos de propósito. Eles mostram diferenças entre turnos, mas não explicam as causas. A base não registra o motivo do refugo. Projeto produzido com apoio de IA.
