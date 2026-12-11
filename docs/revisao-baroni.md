# Revisão — comentários do Baroni (TCC v6)

Base: `TCC_I___Felipe_Evangelista_Cassimiro___V_6 (1).pdf`. O fonte LaTeX/Word não está no repositório; os textos abaixo são prontos para colar.

Decisões tomadas pelo autor:
- Resumo/Abstract recebem as frases de conclusão indicadas pelo Baroni.
- Resultados passam a ter **5 parágrafos** para todas as QPs juntas; não há mais subseções por QP.
- Tabelas e detalhamento saem para um **único Apêndice B**: "Detalhamento do tratamento de dados das questões de pesquisa".
- Limiar de aceitação: **98%**.

## 1. Ledger dos comentários

| # | Pág. | Trecho | Comentário do Baroni | Como foi resolvido | Status |
|---|---|---|---|---|---|
| 1 | 1 | Resumo / Abstract | "Poderia escrever uma frase mais sobre os resultados do trabalho?" | Frases de resultado em 1.1 | Texto pronto |
| 2 | 12 | Seção 4.5, 1º parágrafo | "Quebrar em dois parágrafos." | Divisão em 2.2 | Texto pronto |
| 3 | 12 | "Subseções 5.1 a 5.3" | Riscado sobre "5.3" | Seção de resultados sem subseções (2.3) | Texto pronto |
| 4 | 13 | Título "5.2. Tratamento da Base de Dados" | Risco sobre o título | Título removido; tratamento passa ao parágrafo 1 de 2.3 | Texto pronto |
| 5 | 14 | Entre "não valor inválido." e "5.3" | Marca na margem | **Não identificado** (ver seção 3) | Pendente |
| 6 | 14 | Início de 5.4 (QP1) | "Resumir aqui os achados e levar o restante para o apêndice." | Parágrafo 2 de 2.3 e Apêndice B | Texto pronto |
| 7 | 16 | Entre "não fixava." e "As demais divergências" | Seta juntando os dois parágrafos | Parágrafos unidos no parágrafo 2 | Texto pronto |
| 8 | 16 | Tabela 7 | "Resumir os achados. Levar o excesso de números para o apêndice." | Parágrafo 3 de 2.3; Tabela 7 vai ao Apêndice B | Texto pronto |
| 9 | 18 | Início de 5.6 (QP3) | "fazer o mesmo." | Parágrafo 5 de 2.3; números vão ao Apêndice B | Texto pronto |
| 10 | 19 | "Jamil et al. [Jamil et al. 2025]" | "duplicado" | Citação corrigida (2.4) | Texto pronto |
| 11 | 20 | "experimento ocorreu o oposto" | Marca de barra entre "experimento" e "ocorreu" | **Não identificado** (ver seção 3) | Pendente |
| 12 | 20 | "Xu et al. [Xue et al. 2026]" | "duplicado." | Citação corrigida (2.4) | Texto pronto |
| 13 | 20 | "Ruimeng Li et al. [Li et al. 2026]" | "Duplicado." | Citação corrigida (2.4) | Texto pronto |
| 14 | 21 | "determinística e três" | Marca de barra | **Não identificado** (ver seção 3) | Pendente |
| 15 | 21 | Conclusão, "Não se confirmou, porém..." | "Acredito que esta frase poderia aparecer no resumo." | Frases no Resumo e no Abstract (1.1) | Texto pronto |

## 1.1. Resumo e Abstract (comentários 1 e 15)

**Resumo.** Substituir a última frase do parágrafo ("Os resultados indicam que a aceitação funcional não dispensa a revisão do código antes do uso em produção.") pelo texto abaixo. A substituição evita repetir a mesma ideia duas vezes.

> Não se confirmou, porém, a incidência esperada de *code smells* e de problemas de manutenibilidade. Para a prática, os resultados indicam que os agentes de codificação avaliados produzem pipelines ETL corretos a partir de uma especificação detalhada, mas que a aceitação funcional não dispensa a revisão do código, a análise estática e a revisão de segurança antes do uso em produção.

**Abstract.** Substituir a última frase ("The results indicate that functional acceptance does not replace code review before production use.") por:

> However, the expected incidence of code smells and maintainability problems was not confirmed. In practice, the results indicate that the evaluated coding agents produce correct ETL pipelines from a detailed specification, but functional acceptance does not replace code review, static analysis and security review before production use.

## 2. Textos revisados

### 2.1. Frase de abertura da seção 5

> Esta seção apresenta os resultados da pesquisa. O primeiro parágrafo descreve o tratamento da base de dados, etapas 1 e 2 do método (Figura 1), que originou o gabarito de saída usado como critério de corretude. Os resultados das soluções geradas pelos modelos seguem nos parágrafos seguintes, organizados pelas questões de pesquisa QP1 a QP3. O detalhamento e as tabelas estão no Apêndice B.

Nota: se o fonte ainda tiver a subseção 5.1 de coleta, mantenha-a e cite "Seção 5.1" no lugar de "O primeiro parágrafo".

### 2.2. Divisão de parágrafo da seção 4.5 (comentário 2)

**Parágrafo 1** (termina em "...devem ser lidos como indicativos."):

> Para cada métrica, foi reportada a mediana por configuração; as contagens de ocorrências foram reportadas pelo total das três gerações. Por modelo, foram reportados também a média e o desvio padrão das seis gerações. Como há poucas gerações por configuração e não se pode presumir normalidade, as diferenças foram avaliadas por testes não paramétricos sobre as 18 gerações da condição completa, agrupadas por modelo (3 por modelo) e por porte (6 por porte: entrada, intermediário e maior capacidade; Subseção 4.2): Kruskal-Wallis, seguido do teste de Dunn com correção de Bonferroni, ao nível de significância de 5%. Na corretude, os testes foram aplicados separadamente à primeira solução avaliada e à última; nas métricas estruturais, à solução final. Com três gerações por grupo, os valores-*p* do teste de Kruskal-Wallis vêm da aproximação qui-quadrado, pouco precisa em amostras tão pequenas, e devem ser lidos como indicativos.

**Parágrafo 2** (novo):

> A QP3 foi avaliada pelo teste de Mann-Whitney entre as condições completa e *zero-shot* (18 gerações em cada), tendo como análise principal, na corretude, a primeira solução avaliada, pois a última passou por *re-prompting* nas duas condições, o que dilui o efeito do *prompt*. Os intervalos de confiança de 95% do delta de Cliff foram obtidos por reamostragem (*bootstrap*) das gerações, com 10.000 réplicas e sem preservar o agrupamento por modelo. Fora do desenho original, e em caráter exploratório, as métricas também foram comparadas entre os provedores. A ausência de significância estatística não indica ausência de diferença. Os *prompts*, o código do gabarito, o *script* de comparação, a configuração do SonarQube e as soluções geradas estão disponíveis em https://github.com/FelipeECass/analise-qualidade-etl-ia.

Nota: o texto original mistura bootstrap e discussão da QP3. Reordenei para cada parágrafo tratar de um assunto; confira a ordem no fonte.

### 2.3. Resultados em 5 parágrafos (comentários 3, 4, 6, 8 e 9)

Esta seção substitui todo o conteúdo de resultados. Os parágrafos detalhados removidos vão para o Apêndice B (seção 2.5).

**Parágrafo 1 — processamento**

> Aplicado aos 27 arquivos, o tratamento leu 7.760.505 linhas e não rejeitou nenhuma por falta de chave. Foram removidas 291.514 emissões duplicadas, e o banco final ficou com 7.468.991 emissões e 904.265 estações. O gabarito de saída foi construído a partir desse processamento.

**Parágrafo 2 — QP1, corretude**

> Na QP1, foram analisadas 36 gerações (seis modelos, duas condições de *prompt* e três gerações por combinação). Todas atingiram o critério de aceitação de 98% em no máximo três iterações, e 29 delas já na primeira solução avaliada. A taxa de acerto final foi de pelo menos 99,84%, e dez soluções reproduziram o gabarito integralmente. As divergências residuais concentraram-se em empates de arredondamento de *duplex_mhz*, erros de ponto flutuante acumulado em *largura_banda_khz* e *latitude*/*longitude*, busca de *operadora* dentro de outras palavras e acentos não removidos em *endereco*. Esses defeitos permaneceram em soluções aceitas, porque o critério de 98% os absorveu. Além das 36 gerações, 13 execuções foram descartadas e refeitas do zero (6 por esgotarem as 20 iterações e 7 por causas operacionais), e não entram nas contagens.

**Parágrafo 3 — QP2, manutenibilidade e bugs**

> Na QP2, as soluções finais variaram de 81 a 763 linhas de código (NCLOC). Na condição completa, tamanho e complexidade diferiram entre os modelos (Kruskal-Wallis, *p* ≤ 0,026 para NCLOC e complexidades) e variaram com o porte. Vinte e cinco das 36 soluções não apresentaram *code smells*, e todas receberam nota A de manutenibilidade. Foram encontrados *bugs* em 15 soluções, a maioria pela regra S3903 (organização do código), concentrados nos modelos de um provedor.

**Parágrafo 4 — QP2, segurança, tratamento de erros e custo**

> Vulnerabilidades apareceram em 35 soluções, sobretudo por consultas SQL montadas dinamicamente (S2077) e expressões regulares sem tempo limite (S6444). A nota de segurança foi A em uma solução, B em dez e C em 25. Todas as 36 soluções tinham blocos *try/catch*, dos quais 38 de 53 *catch* eram genéricos, prática que as regras de exceção ativas no perfil não sinalizam. O custo estimado a preços de lista das 36 gerações foi de US$ 15,47, com custo médio por geração maior no Opus 5.5 (US$ 1,11) e menor no GPT-6 Luna (US$ 0,03).

**Parágrafo 5 — QP3, efeito das técnicas de prompt**

> Na QP3, a condição completa não diferiu significativamente da *zero-shot* na corretude: a primeira solução foi aceita em 16 das 18 gerações da condição completa e em 13 das 18 da *zero-shot* (*p* = 0,40), e a taxa de acerto da primeira solução também não diferiu (Mann-Whitney, *p* = 1,00). Na qualidade estrutural, o *prompt* completo produziu código com maior Complexidade Ciclomática (mediana de 156,5 contra 130,5; *p* = 0,019), distribuída em mais métodos, e não em métodos mais complexos. Assim, com a mesma especificação funcional, as técnicas de *prompt* não trouxeram ganho detectável com 18 gerações por condição.

### 2.4. Citações duplicadas (comentários 10, 12, 13)

Sete ocorrências no formato "Autor et al. [Autor et al. ANO]". Trocar pelo formato único "Autor et al. (ANO)" ou pelo `\citeonline` do template:

| Ocorrência | Página | Corrigir para |
|---|---|---|
| Jamil et al. [Jamil et al. 2025] | 19 | Jamil et al. (2025) |
| Xue et al. [Xue et al. 2026] (2x) | 20 | Xue et al. (2026) |
| Li et al. [Li et al. 2026] (3x) | 20, 21 | Li et al. (2026) |
| Umre et al. [Umre et al. 2026] | 20 | Umre et al. (2026) |

No fonte, buscar `et al. \[` ou `\cite`.

### 2.5. Apêndice B — Detalhamento do tratamento de dados das questões de pesquisa

Único apêndice novo. Conteúdo:
- Tabela 4 (linhas processadas nos 27 arquivos).
- Tabela 5 (correção funcional por modelo e iteração) e o detalhamento por solução e por modelo das divergências residuais.
- Tabela 7 completa (NCLOC, CC, CCog, *Smells*, *Bugs*, Vuln. e Conf. C), com os valores H e *p* de Kruskal-Wallis e de Dunn.
- Testes da QP3: delta de Cliff com intervalos de confiança, medianas de NCLOC, Complexidade Cognitiva e tokens, teste do sinal bilateral, medianas de métodos e de tokens de saída.
- Detalhes das 13 execuções descartadas, por motivo.

Nota: as tabelas de Apêndice A (A.1 a A.6) são sobre a base de dados e ficam como estão.

## 3. Pontos que ainda precisam de você

1. **Marcas sem leitura segura** (comentários 5, 11, 14): nas páginas 14, 20 e 21, as marcas ficam entre palavras ou antes de um título. Confirme o sentido com o Baroni.
2. **Verificar no fonte**: o texto foi escrito a partir do PDF. Confira as referências cruzadas (Tabela 5, Tabela 7, Seção 5.x e Apêndice B) e a numeração das tabelas depois da remoção das subseções.
3. **Mudança de numeração**: sem subseções, a seção 5 vira um bloco único. Verifique citações do tipo "Subseção 5.x" no restante do texto.

## 4. Próximo passo

Envie o fonte (`.tex` ou `.docx`) ou diga onde ele está. Com o fonte, aplico as seções 1.1, 2.2, 2.3, 2.4 e 2.5 diretamente e regenero o PDF para conferência.
