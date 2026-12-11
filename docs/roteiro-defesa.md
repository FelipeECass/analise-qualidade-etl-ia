# Roteiro de defesa — 15 minutos

Apresentação: `TCC_Apresentacao_ajustada.pptx` (24 slides, 16 na apresentação + 4 de apêndice).

**Ordem real de exibição:** a apresentação não segue a numeração dos arquivos. A sequência é:
1 → 21 → 2 → 22 → 23 → 3 → 4 → 24 → 5 → 6 → … → 15 → 16 (Obrigado) → apêndice 17–20.
Confira no modo apresentação antes de ensaiar.

## Tempo

| Bloco | Slides | Tempo |
|---|---|---|
| Abertura e contexto | 1, 21, 2, 23 | ~2:20 |
| Método e base | 3, 4, (24) | ~1:30 |
| QP1 — corretude | 5, 6, 7 | ~2:50 |
| QP2 — qualidade estrutural | 8, 9, 10, 11 | ~2:00 |
| QP3 — técnicas de prompt | 12 | ~0:50 |
| Síntese, limitações, conclusões | (13), 14, 15, 16 | ~2:50 |
| **Total** | | **~12:00 sem opcionais; ~13:20 com todos** |

Se o ensaio passar de 14 min, corte os slides opcionais: 22, 24 e 13.

---

## 1. Título — slide 1 (20 s)

> Boa [manhã/tarde]. Meu nome é Felipe Evangelista Cassimiro. Meu trabalho analisa a qualidade do código ETL gerado por ferramentas de inteligência artificial. Meu orientador é o professor Rodrigo Baroni de Carvalho.

## 2. ETL — slide 21 (50 s)

> ETL é extrair, transformar e carregar. Todo banco de dados e todo data warehouse depende dele. Se a transformação erra, o erro se propaga para todas as consultas e análises. A pergunta do trabalho é: o código que a IA escreve para isso é confiável?

## 3. Problema e objetivo — slide 2 (50 s)

> O problema é saber se ferramentas de IA geram ETL em C# que seja, ao mesmo tempo, funcionalmente correto e estruturalmente íntegro com dados reais. Avaliei seis modelos, três da Anthropic e três da OpenAI, todos no mesmo nível de esforço de raciocínio, com os mesmos requisitos e a mesma base.

## 4. Questões de pesquisa — slide 23 (40 s)

> Três questões. QP1: as soluções reproduzem o gabarito, e quantas iterações isso exige? QP2: como se compara a qualidade estrutural entre modelos? QP3: as técnicas de prompt melhoram o resultado frente ao zero-shot? Minha hipótese era que as soluções acertariam, mas com problemas de manutenibilidade e confiabilidade.

## 5. Base conceitual — slide 22 (30 s, opcional)

> Três eixos: LLMs como agentes que escrevem, executam e corrigem código; engenharia de prompt com Role Designation, Chain-of-Thought e Few-shot; e qualidade de código medida pelo SonarQube.

## 6. Método — slide 3 (45 s)

> O agente gera o ETL em C#. Executo sobre os dados da Anatel. O Comparador confronta o resultado com um gabarito que construí. Abaixo de 98%, o agente corrige. São 6 modelos × 2 prompts × 3 gerações, ou seja, 36 soluções. Treze execuções foram descartadas e refeitas do zero: seis por esgotarem 20 iterações e sete por causas operacionais.

## 7. Base e tratamento — slide 4 (40 s)

> A base são 27 arquivos, um por UF. Lemos 7,76 milhões de linhas e nenhuma foi rejeitada por falta de chave. Removi 291 mil emissões duplicadas. O banco final tem 7,47 milhões de emissões e 904 mil estações. Um dado importante: 69% das emissões não têm tecnologia de telefonia celular. É rádio de órgãos públicos, energia e indústria.

## 8. Modelo de dados — slide 24 (20 s, opcional)

> Duas tabelas: estação, com a chave (UF, fistel, número da estação), e emissão, com 33 colunas. Uma estação tem muitas emissões.

## 9. QP1, resultado — slide 5 (50 s)

> Todas as 36 soluções atingiram o critério de 98% em no máximo três iterações. Dez reproduziram o gabarito sem nenhuma divergência. A taxa de acerto final ficou acima de 99,8%, e o pior caso errou 12.670 linhas em 7,47 milhões.

*Atenção: diga "acima de 99,8%" até confirmar o valor. Veja a seção de checagens abaixo.*

## 10. QP1, aceitação na primeira solução — slide 6 (30 s)

> Na primeira solução, 29 das 36 já foram aceitas. Opus, Sol e Terra passaram de primeira nas seis gerações. Luna e Sonnet, no zero-shot, precisaram de mais correções.

## 11. QP1, o achado central — slide 7 (1 min 10 s)

> Aqui está o achado que considero mais importante. Dezoito soluções arredondam o duplex por ponto flutuante e erram cerca de 5 mil linhas, ou 0,07% da base. Esse erro cabe no limiar de 98%, e a solução foi aceita. Ou seja: aceitação funcional não é o mesmo que correção. O limiar de 98% absorve erros sistemáticos, e isso é uma limitação do meu critério.

## 12. QP2, tamanho e complexidade — slide 8 (30 s)

> As soluções variam de 81 a 763 linhas de código. Haiku e Opus escrevem os programas maiores. Luna e Terra, os menores. Na condição completa, a diferença entre modelos é estatisticamente significativa, mas com três gerações por grupo os valores-p são indicativos.

## 13. QP2, smells e bugs — slide 9 (40 s)

> Vinte e cinco das 36 soluções não têm nenhum code smell, e todas têm nota A de manutenibilidade. A incidência de smells que eu esperava não se confirmou. Já bugs aparecem em 15 soluções, e 12 delas são de modelos da OpenAI.

## 14. QP2, segurança e tratamento de erros — slide 10 (50 s)

> Aqui está o contraponto. Encontrei 141 vulnerabilidades em 35 das 36 soluções, sobretudo SQL montado dinamicamente e expressões regulares sem tempo limite. Todas têm try/catch, mas 38 dos 53 catch são genéricos, e o perfil de regras que usei no SonarQube não sinaliza isso.

## 15. Custo — slide 11 (20 s)

> As 36 gerações custaram US$ 15,47 a preços de lista. A média por geração vai de US$ 0,03, no Luna, a US$ 1,11, no Opus.

## 16. QP3, técnicas de prompt — slide 12 (50 s)

> A condição completa não superou o zero-shot. Na primeira solução, foram 16 de 18 aceitas contra 13 de 18, com p = 0,40. A complexidade total foi maior, mas distribuída em mais métodos, não em métodos mais complexos. Com 18 gerações por condição, não detectei ganho. Ausência de significância não prova ausência de efeito.

## 17. Síntese — slide 13 (30 s, opcional)

> Em resumo: corretude alta, mas com o limiar escondendo o erro de duplex. Manutenibilidade boa, segurança fraca, custo que varia cerca de 40 vezes entre modelos, e nenhum ganho do prompt completo.

## 18. Limitações — slide 14 (1 min 30 s)

> Quero ser franco sobre o que este estudo não consegue concluir. Usei três gerações por configuração, então os testes têm baixo poder. O limiar de 98% aceita defeitos sistemáticos. Descartei 13 execuções e as refiz, então o 36 de 36 não inclui essas falhas. O perfil Sonar way pode subestimar segurança e robustez. E é uma tarefa, uma base, com 69% de emissões fora da telefonia celular. A generalização é limitada a ETLs desse tipo.

## 19. Conclusões — slide 15 (50 s)

> Três conclusões. Primeira: com especificação detalhada, os seis modelos geraram ETLs corretos, com 36 de 36 aceitos. Segunda: aceitação funcional não dispensa revisão de código, análise estática e revisão de segurança, já que 35 de 36 soluções têm vulnerabilidades. Terceira: o prompt completo não trouxe ganho detectável, e a incidência de code smells não se confirmou. Em produção, a revisão humana continua necessária.

## 20. Obrigado — slide 16 (5 s)

> Muito obrigado. Estou à disposição para as perguntas.

---

## Checagens antes da defesa

1. **Taxa de acerto mínima.** Os slides 5, 13 e 15 dizem "99,84%". A tabela do apêndice (slide 17) mostra 99,85% como menor valor por modelo (Luna). Além disso, 12.670 divergências em 7.468.991 emissões dão 99,83% de acerto. Confirme o número no Comparador e use o mesmo valor em todos os slides.
2. **Porte.** O objetivo (iii) e a hipótese (slide 23) falam em comparar e em variação "com o porte do modelo", mas nenhum slide mostra resultado por porte. Esteja pronto para explicar como o TCC define porte e o que os dados mostram, ou tire a menção da hipótese.
3. **Notas do orador.** O slide 16 tem nas notas: "Respostas prontas: por que 98%?". Prepare essa resposta (veja abaixo).
4. **Ensaio cronometrado.** Ensaie com cronômetro. Se passar de 14 min, use os cortes indicados no início.

## Perguntas prováveis

- **Por que 98%?** Responda com honestidade: é um limiar de tolerância escolhido para aceitar pequenas divergências, e ele não distingue erros sistemáticos, como o de duplex. Admita isso e diga que um critério por campo, ou tolerância zero nos campos derivados, seria mais rigoroso. Não invente justificativa que não está no texto.
- **Por que só três gerações?** Custo e tempo de execução. Isso reduz o poder estatístico, e é por isso que os valores-p são indicativos.
- **Por que uma tarefa e uma base só?** Foco no ETL da Anatel. A generalização é limitada, como está no slide 14.
- **O custo é real?** É estimado a preços de lista de 14/11/2026, a partir dos tokens registrados. Não considera descontos, cache ou lote.
