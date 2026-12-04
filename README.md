# DAG do Programa Pé-de-Meia

Material acadêmico sobre o desenho causal da avaliação do **Programa Pé-de-Meia**, com foco no **Incentivo-Enem** e na inscrição e participação no ENEM.

Atividade do módulo 1 da disciplina **Avaliação de Políticas Públicas com Dados**, do **Mestrado Profissional em Administração Pública do IDP**, em 2026.

**[Abrir o PDF final do exercício](entrega/Atividade_Modulo_1_DAG_Pe_de_Meia.pdf)**

## Pergunta de pesquisa

No ENEM 2024, primeira edição com o Incentivo-Enem, o número de concluintes do ensino médio inscritos cresceu mais nas regiões mais expostas ao Pé-de-Meia do que o número de inscritos não elegíveis (egressos) das mesmas regiões?

## Desenho da avaliação

| Elemento | Definição no projeto |
| --- | --- |
| Política | Programa Pé-de-Meia, com foco no Incentivo-Enem |
| Exposição (dose) | Famílias do Bolsa Família em dezembro de 2023 ÷ domicílios do Censo 2022 |
| Desfechos | Inscrição e participação no ENEM |
| Unidade de análise | Região Geográfica Imediata × grupo de inscritos × ano |
| Grupos | Concluintes, egressos e cursando |
| Período | 2017 a 2025, excluindo 2020 e 2021 |
| Ano pós principal | 2024 |
| Desenho principal | Diferença tripla, comparando concluintes e egressos na mesma região e ano |

## Diagrama causal (DAG)

![DAG do Pé-de-Meia e do ENEM com os confundidores, a dose, os mediadores, o desfecho e o colisor](figuras/dag-inscricoes-faixas.svg)

[SVG editável](figuras/dag-inscricoes-faixas.svg) · [PNG em alta resolução](figuras/dag-inscricoes-faixas.png) · [Figura original da atividade](figuras/dag-original.png)

O diagrama organiza as hipóteses causais, os confundidores, os mediadores e o colisor considerados no projeto:

- **Confundidores:** renda da população, porte da região e localização regional.
- **Covariáveis pré-tratamento:** nível e tendência do desfecho antes de 2024.
- **Mediadores:** beneficiários efetivos, permanência, matrículas e isenção da taxa de inscrição.
- **Colisor:** ser município de aplicação do ENEM, sob a hipótese de que porte e demanda local prévia influenciem a escolha das sedes.

A [atividade completa](Atividade_DAG_Pe_de_Meia.md) apresenta as justificativas para controlar determinadas variáveis e evitar o condicionamento nos mediadores e no colisor.

## Conteúdo do repositório

| Arquivo | Conteúdo |
| --- | --- |
| [Atividade_DAG_Pe_de_Meia.md](Atividade_DAG_Pe_de_Meia.md) | Texto extraído do documento original, organizado em Markdown |
| [figuras/dag-original.png](figuras/dag-original.png) | Imagem original do diagrama causal |
| [.gitignore](.gitignore) | Regras para arquivos de sistema e configurações locais |

Este repositório reúne a documentação da atividade. Os dados e os scripts de estimação não estão incluídos aqui. O documento remete ao [repositório do artigo do grupo](https://github.com/pontealexandre/Artigo_Politicas_Publicas) para o pré-projeto e os dados processados.

## Limitações da interpretação causal

Segundo a atividade, os testes de pré-tendências rejeitam a hipótese no desenho principal e o placebo de 2019 é significativo. A interpretação causal depende da ausência de outro choque de 2024 específico para concluintes nas regiões mais expostas.

A dose também reflete pobreza local. Além disso, o efeito estimado reúne o incentivo financeiro e o possível canal de isenção da taxa de inscrição, sem separar suas contribuições. O documento discute essas limitações e as hipóteses necessárias em mais detalhe.

## Como consultar

Leia a [atividade em Markdown](Atividade_DAG_Pe_de_Meia.md) diretamente no GitHub ou clone o repositório:

```bash
git clone https://github.com/primodeckers/dag-pe-de-meia.git
cd dag-pe-de-meia
```

Não há instalação de dependências ou execução de código necessária para consultar o material.

## Autoria

- Alexandre Ferreira Ponte
- Elisangela Andrade Rocha Osorio
- Renê Estevam Deckers

**Data da atividade:** 4 de dezembro de 2026.

## Referências e transparência

O documento original cita a Lei nº 14.818/2024, o Decreto nº 11.901/2024, a notícia “Beneficiados do Pé-de-Meia podem fazer o Enem de graça” (INEP/Agência Gov, 18/04/2024) e o repositório do artigo do grupo.

A declaração de uso de inteligência artificial da atividade foi preservada no Markdown. A conversão para Markdown e a preparação deste repositório tiveram auxílio do Codex.
