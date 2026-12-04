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

Incentivo-Enem (art. 4o, IV e § 5º): R$ 200,00 no total, concedido uma única vez ao estudante matriculado no 3º ano, com participação comprovada no Enem e certificado de conclusão do ensino médio.

Pergunta do projeto: no ENEM 2024, primeira edição com o Incentivo-Enem, o número de concluintes do ensino médio inscritos cresceu mais nas regiões mais expostas ao Pé-de-Meia do que o número de inscritos não elegíveis (egressos) das mesmas regiões?

Tratamento: exposição ao programa, medida pela dose (famílias do Bolsa Família em dez/2023 ÷ domicílios do Censo 2022). Desfecho: inscrição e participação no ENEM. Unidade de análise: Região Geográfica Imediata × grupo de inscritos (concluintes, egressos, cursando) × ano, de 2017 a 2025, sem 2020 e 2021, com 2024 como ano pós principal. O desenho principal é de diferença tripla (concluintes contra egressos na mesma região e ano).

## 2. DAG

![DAG da inscrição de concluintes no ENEM em 2024, com faixas para condições pré-tratamento, caminhos causais e seleção](figuras/dag-inscricoes-faixas.svg)

As faixas azul, verde e coral distinguem condições pré-tratamento, caminhos causais e seleção. Na figura revisada, o desfecho é a inscrição de concluintes. O contorno tracejado indica a hipótese de demanda local prévia pelo ENEM, que pode influenciar as inscrições e a escolha das sedes. A tabela abaixo e a seção 3 preservam a formulação da atividade original.

[Baixar em PNG](figuras/dag-inscricoes-faixas.png) · [Consultar a figura original](Atividade_DAG_Pe_de_Meia_DAG.png)

| Papel | Variável | Por que está nesse papel | Dado do projeto |
| --- | --- | --- | --- |
| Tratamento | Dose: famílias do Bolsa Família em dez/2023 ÷ domicílios | Mede a exposição de cada região ao programa; foi medida antes de ele existir. | `dose_municipio.csv` |
| Desfecho | Inscrição e participação no ENEM | Principal: inscritos por situação de conclusão, em log. Secundários: presença integral, retenção entre os dias e redação em branco ou anulada. | `inscritos_conclusao_municipio_ano.csv`; `enem_municipio_ano.csv` |
| Confundidor | Renda da população (estrutura socioeconômica) | A pobreza local determina a cobertura do Bolsa Família (a dose) e também o desfecho. A dose mede em parte pobreza. | Inscritos por faixa de renda declarada (`inscritos_conclusao_renda_municipio_ano.csv.gz`) |
| Confundidor | Porte da região (população, domicílios) | Afeta a dose, o tamanho do desfecho e se o município aplica o ENEM. | `dose_municipio.csv` (população e domicílios de 2022) |
| Confundidor | Região (UF e macrorregião) | Afeta a cobertura do Bolsa Família e a participação no ENEM. | `regioes_imediatas.csv`; UF em `enem_municipio_ano.csv` |
| Controle (proxy) | Nível e tendência de Y antes de 2024 | Resulta dos confundidores e afeta o desfecho; não causa a dose. Entra como covariável porque aproxima o efeito dos confundidores sobre Y. | `enem_municipio_ano.csv`, 2017 a 2023 |
| Mediadores | Beneficiários efetivos; permanência e matrículas; composição dos inscritos | Estão no caminho do programa até o desfecho: o incentivo muda quem permanece na escola e quem se inscreve. | `pe_de_meia_pagamentos_municipio.csv.gz`; `censo_escolar_matriculas_em_municipio.csv`; `composicao_inscritos_municipio.csv` |
| Mediador | Isenção da taxa de inscrição do ENEM 2024 para participantes do Pé-de-Meia, mediante pedido | Reduz o custo de se inscrever por uma via diferente do Incentivo-Enem (R$ 200): decorre de a pessoa ser participante do programa, portanto da exposição, e afeta a inscrição. Outros grupos também tinham direito à isenção, independentemente do programa. | Sem variável nos dados do projeto; citada no texto do artigo (INEP, 2024), como um dos canais possíveis |
| Colisor | Ser município de aplicação do ENEM | Depende do porte e da demanda pelo exame, que é o desfecho. | Municípios com aplicação em `enem_municipio_ano.csv` |

## 3. Variáveis a controlar e justificativa pelo DAG

Controlar: renda da população, porte da região e região (UF). Cada uma abre um caminho de porta dos fundos entre a dose e o desfecho:

Dose ← Renda → Desfecho

Dose ← Porte → Desfecho

Dose ← Região → Desfecho

O nível e a tendência de Y antes de 2024 entram como covariáveis (escore de propensão e diferença em diferenças com dose). Como não causam a dose, não são confundidores por si; a ameaça que resta é a tendência diferencial entre concluintes e egressos correlacionada com a dose. Na diferença tripla, o que é comum aos dois grupos de uma região em um ano é absorvido pelos efeitos fixos de região × ano.

| Conjunto de controles | Caminhos de fundo bloqueados? |
| --- | --- |
| Nenhum | Não |
| Apenas renda | Não |
| Renda e porte (sem região) | Não: resta Dose ← Região → Desfecho |
| Renda, porte e região | Sim |
| Os três mais nível e tendência pré-2024 de Y | Sim |
| Renda e região, condicionando em município de aplicação (sem porte) | Não: o colisor abre Dose ← Porte → Município de aplicação ← Desfecho |

### Não controlar

Mediadores (beneficiários efetivos, permanência e matrículas, composição dos inscritos em 2024) e isenção da taxa de inscrição dos participantes do Pé-de-Meia. Eles transmitem o efeito do programa. Controlá-los removeria esse canal e estimaria só um efeito direto.

Município de aplicação (colisor). Condicionar nele cria associação espúria entre porte e desfecho. O projeto reduz o risco restringindo a amostra a um painel balanceado de municípios que já aplicavam o ENEM antes de 2024 e agregando por Região Imediata, e controla o porte.

### Hipóteses e limites

As setas são hipóteses do grupo. A dose mede também pobreza local: um choque de 2024 concentrado nas regiões mais pobres seria confundido com o efeito do programa. A diferença tripla absorve o que é comum aos grupos de uma região, mas não uma tendência que difira entre concluintes e egressos.

Os testes de pré-tendências rejeitam a hipótese no desenho principal e o placebo de 2019 é significativo. A leitura causal depende de não ter havido outro choque de 2024 específico para concluintes nas regiões mais expostas.

SUTVA. A interferência entre municípios (estudantes fazem a prova no município-polo) é mitigada pela unidade Região Imediata. O valor do incentivo é nacional e uniforme. Em 2025, a inscrição dos concluintes da rede pública veio pré-preenchida; por isso 2024 é o ano pós principal.

Idade e rede de ensino determinam a elegibilidade individual (Decreto, art. 3º), mas ficam fora do DAG porque a unidade é a região. O projeto usa a idade em análises de heterogeneidade e as matrículas do Censo Escolar. O campo de escola do ENEM não é usado, por causa da quebra de medição em 2024, e a situação de conclusão é autodeclarada.

Isenção da taxa. Em 2024, os participantes do Pé-de-Meia puderam pedir isenção da taxa de inscrição ao Inep, além de outros grupos (como estudantes da 3ª série de escola pública). Como o efeito estimado reúne o incentivo e esse canal, ele não separa o Incentivo-Enem da isenção. Também não está estabelecido se a isenção ampliou o público isento ou apenas nomeou um grupo já alcançado por outros critérios.

O decreto não fixa o limite de renda de "baixa renda"; a definição usada nas análises por renda deve citar a norma correspondente.

## Declaração de uso de inteligência artificial

Foi utilizada a ferramenta de inteligência artificial generativa Claude (Anthropic) na elaboração do texto desta atividade e como auxílio na análise, conforme a Política de Uso de IA na Pós-Graduação Stricto Sensu do IDP. A responsabilidade pelo conteúdo, pelas escolhas e pelas conclusões é do grupo.

Fontes: Decreto nº 11.901/2024; INEP/Agência Gov, Beneficiados do Pé-de-Meia podem fazer o Enem de graça (18/04/2024); repositório do grupo: github.com/pontealexandre/Artigo_Politicas_Publicas (pré-projeto, Seções 6 e 7, em docs/; dados em data/processed).
