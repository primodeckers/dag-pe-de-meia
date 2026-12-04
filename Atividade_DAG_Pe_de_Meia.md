# Atividade do módulo 1

Disciplina: Avaliação de Políticas Públicas com Dados, Mestrado Profissional em Administração Pública (IDP), 2026

Grupo:

- Alexandre Ferreira Ponte

- Elisangela Andrade Rocha Osorio

- Renê Estevam Deckers

Data: 4 de dezembro de 2026

## 1. Política pública escolhida

Programa Pé-de-Meia (Lei nº 14.818/2024, regulamentada pelo Decreto nº 11.901/2024), com foco no Incentivo-Enem.

Elegíveis (Decreto, art. 3º, caput): estudantes de baixa renda, regularmente matriculados no ensino médio das redes públicas, com idade entre 14 e 24 anos, em famílias inscritas no CadÚnico.

Incentivo-Enem (art. 4º, IV e § 5º): R$ 200,00 no total, concedido uma única vez ao estudante matriculado no 3º ano, com participação comprovada no Enem e certificado de conclusão do ensino médio.

Pergunta do projeto: no ENEM 2024, primeira edição com o Incentivo-Enem, o número de concluintes do ensino médio inscritos cresceu mais nas regiões mais expostas ao Pé-de-Meia do que o número de inscritos não elegíveis (egressos) das mesmas regiões?

Tratamento: exposição ao programa, medida pela dose (famílias do Bolsa Família em dez/2023 ÷ domicílios do Censo 2022). O desfecho deste DAG é o número de concluintes inscritos no ENEM em 2024, em logaritmo, por Região Geográfica Imediata. Presença, retenção e redação são desfechos secundários do artigo e ficam fora deste diagrama. Unidade de análise: Região Geográfica Imediata × grupo de inscritos (concluintes, egressos, cursando) × ano, de 2017 a 2025, sem 2020 e 2021, com 2024 como ano pós principal. O desenho principal é de diferença tripla (concluintes contra egressos na mesma região e ano).

## 2. DAG

![DAG da inscrição de concluintes no ENEM em 2024, com faixas para condições pré-tratamento, caminhos causais e seleção](figuras/dag-inscricoes-faixas.svg)

As faixas azul, verde e coral distinguem condições pré-tratamento, caminhos causais e seleção. Na figura revisada, o desfecho é a inscrição de concluintes. O contorno tracejado indica a hipótese de demanda local prévia pelo ENEM, que pode influenciar as inscrições e a escolha das sedes. As setas representam hipóteses do exercício.

[Baixar em PNG](figuras/dag-inscricoes-faixas.png) · [Consultar a figura original](Atividade_DAG_Pe_de_Meia_DAG.png)

| Papel | Variável | Por que está nesse papel | Dado do projeto |
| --- | --- | --- | --- |
| Tratamento | Exposição regional ao Pé-de-Meia (dose) | A razão entre famílias do Bolsa Família em dezembro de 2023 e domicílios do Censo 2022 aproxima o alcance potencial do programa em cada região. | `dose_municipio.csv` |
| Desfecho | Número de concluintes inscritos no ENEM em 2024 | A contagem usa a situação de conclusão declarada na inscrição e é agregada por Região Imediata. | `inscritos_conclusao_municipio_ano.csv` |
| Confundidor | Renda da população | A pobreza local influencia a cobertura do Bolsa Família e as condições de inscrição dos estudantes. | A renda declarada pelos inscritos é um indicador parcial da estrutura socioeconômica regional. |
| Confundidor | Porte da região | A população e o número de domicílios se relacionam com a dose, com o número de possíveis concluintes e com a oferta de locais de prova. | População e domicílios de 2022 em `dose_municipio.csv`. |
| Confundidor | Região (UF e macrorregião) | Diferenças territoriais podem influenciar tanto a cobertura do programa quanto as inscrições. | `regioes_imediatas.csv` e identificação da UF. |
| Covariável pré-tratamento | Nível e tendência das inscrições antes de 2024 | O histórico reflete condições regionais e ajuda a caracterizar a trajetória das inscrições. O DAG não atribui a ele uma seta para a dose. | Contagens de inscritos por situação de conclusão nas edições anteriores. |
| Mediadores | Alcance efetivo do programa, permanência e matrículas na etapa final | O programa pode favorecer a permanência até a etapa final, alterando o número de estudantes em condições de se inscrever. | Pagamentos do Pé-de-Meia e matrículas do Censo Escolar. |
| Mediador | Isenção da taxa de inscrição | Se a participação no programa facilitar a obtenção da isenção, a redução do custo pode favorecer a inscrição. Outros grupos também podiam pedir isenção. | Mecanismo discutido no artigo, sem medida direta no projeto. |
| Variável não observada | Demanda local prévia pelo ENEM | Supomos que o interesse local pelo exame, anterior à escolha das sedes, possa influenciar essa escolha e as inscrições posteriores. | Hipótese do exercício, sem medida direta. |
| Colisor | Ser município de aplicação do ENEM | Nesse nó chegam duas setas, uma do porte e outra da demanda local prévia. | Os microdados identificam o município de aplicação. A regra de escolha das sedes não foi verificada. |

## 3. Variáveis a controlar e justificativa pelo DAG

Para estudar o **efeito total da exposição regional sobre as inscrições**, controlaríamos pela **renda da população**, pelo **porte da região** e pela **localização regional (UF)**. No DAG proposto, cada variável é uma causa comum da dose e do desfecho. Os três caminhos diretos de confundimento são:

- Dose ← Renda → Inscrições
- Dose ← Porte → Inscrições
- Dose ← Região → Inscrições

Ajustar pelos três fatores bloqueia também os caminhos que passam pelo histórico de inscrições. Esse histórico pode ajudar a examinar se concluintes e egressos já seguiam trajetórias diferentes antes de 2024. Pelo grafo, ele não é necessário para completar esse conjunto de ajuste. A justificativa vale sob as hipóteses do DAG. O artigo usa uma diferença tripla, com efeitos fixos, para fazer a comparação empírica.

**Deixaríamos os mediadores fora do ajuste.** O alcance efetivo do programa, a permanência, as matrículas na etapa final e a isenção da taxa são caminhos pelos quais a exposição pode influenciar a inscrição. Ajustar por eles bloquearia parte do efeito total que se deseja estudar.

**Também deixaríamos o município de aplicação fora do ajuste.** No trecho **Porte → Município de aplicação ← Demanda local prévia**, o município de aplicação é um colisor. Se analisássemos somente municípios-sede, poderíamos induzir uma associação entre porte e demanda prévia. Sem ajuste pelo porte, isso abriria o caminho **Dose ← Porte → Município de aplicação ← Demanda local prévia → Inscrições**. No artigo, agregar municípios em Regiões Imediatas atenua a diferença entre local de residência e local de prova. Essa agregação, por si só, não demonstra que a seleção das sedes esteja resolvida.

### Hipóteses e limites

As setas são hipóteses do grupo. A dose mede também pobreza local: um choque de 2024 concentrado nas regiões mais pobres seria confundido com o efeito do programa. A diferença tripla absorve o que é comum aos grupos de uma região, mas não uma tendência que difira entre concluintes e egressos.

Os testes de pré-tendências rejeitam a hipótese no desenho principal e o placebo de 2019 é significativo. A leitura causal depende de não ter havido outro choque de 2024 específico para concluintes nas regiões mais expostas.

SUTVA. A interferência entre municípios (estudantes fazem a prova no município-polo) é mitigada pela unidade Região Imediata. O valor do incentivo é nacional e uniforme. Em 2025, a inscrição dos concluintes da rede pública veio pré-preenchida; por isso 2024 é o ano pós principal.

Idade e rede de ensino determinam a elegibilidade individual (Decreto, art. 3º), mas ficam fora do DAG porque a unidade é a região. O projeto usa a idade em análises de heterogeneidade e as matrículas do Censo Escolar. O campo de escola do ENEM não é usado, por causa da quebra de medição em 2024, e a situação de conclusão é autodeclarada.

Isenção da taxa. Em 2024, os participantes do Pé-de-Meia puderam pedir isenção da taxa de inscrição ao Inep, além de outros grupos (como estudantes da 3ª série de escola pública). Como o efeito estimado reúne o incentivo e esse canal, ele não separa o Incentivo-Enem da isenção. Também não está estabelecido se a isenção ampliou o público isento ou apenas nomeou um grupo já alcançado por outros critérios.

O decreto não fixa o limite de renda de "baixa renda"; a definição usada nas análises por renda deve citar a norma correspondente.

## Declaração de uso de inteligência artificial

Foi utilizada a ferramenta de inteligência artificial generativa Claude (Anthropic) na elaboração do texto desta atividade e como auxílio na análise, conforme a Política de Uso de IA na Pós-Graduação Stricto Sensu do IDP. O Codex auxiliou na revisão do diagrama e na adequação deste Markdown à figura revisada. A responsabilidade pelo conteúdo, pelas escolhas e pelas conclusões é do grupo.

Fontes: Decreto nº 11.901/2024; INEP/Agência Gov, Beneficiados do Pé-de-Meia podem fazer o Enem de graça (18/04/2024); repositório do grupo: github.com/pontealexandre/Artigo_Politicas_Publicas (pré-projeto, Seções 6 e 7, em docs/; dados em data/processed).
