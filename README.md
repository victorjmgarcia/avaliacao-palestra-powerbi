# Avaliação de Palestra de Power BI: o que manter e o que mudar

Dashboard em Power BI que analisa 2.000 avaliações de uma palestra para responder à pergunta dos organizadores: **o que manter e o que mudar na próxima edição?**

**Resultado em uma frase:** o público ficou dividido (41,6% satisfeitos contra 38,4% insatisfeitos) e o pedido mais claro é por mais prática, citado em 445 avaliações (22%) e presente nos três níveis de conhecimento.

![Visão geral do dashboard](img/01_visao_geral.jpg)

## Principais achados

| Achado | Número | Recomendação |
| --- | --- | --- |
| Público dividido | 41,6% satisfeitos contra 38,4% insatisfeitos; nota média 3,06 e desvio padrão 1,41 | Não usar a nota média sozinha como indicador de sucesso |
| Mais prática é o pedido nº 1 em todos os níveis | 445 menções: 148 (nenhum conhecimento), 141 (básico), 156 (avançado) | Fechar cada tópico com um exercício guiado |
| Profundidade e clareza aparecem juntas | 350 pedem mais aprofundamento; 152 acharam a explicação confusa | Explicação central clara e material avançado opcional; dividir turmas por nível não resolve sozinho |
| O local soma 353 queixas | Acústica (130), estrutura (122) e calor (101) | Rever o espaço antes da próxima edição |
| Pontos fortes | Conteúdo relevante (317) e boa didática (311) | Manter professor e temas |

**O achado mais importante é uma limitação:** a nota não acompanha o comentário. A nota média fica entre 3,00 e 3,16 em todos os sentimentos, e entre 2,99 e 3,12 em todas as 15 respostas sobre didática, material e espaço. Quem elogiou deu a mesma nota de quem criticou. Por isso as conclusões se apoiam nos comentários, e a recomendação final é revisar o formulário de avaliação.

![Resumo para os organizadores](img/02_resumo.png)

## O dashboard

| Página | O que mostra | Interação |
| --- | --- | --- |
| Visão geral | KPIs, distribuição das notas, sentimento dos comentários, pontos positivos e de melhoria | Filtro cruzado entre visuais |
| Perfil do público | Nota por tema, satisfação por nível, pontos de melhoria por nível | Segmentadores de nível e tema; dicas de ferramenta com saldo e comparativo |
| Aspectos do evento | Respostas sobre didática, material e espaço e a nota média de cada uma | Segmentador de nível |
| Detalhe do ponto | Comentários originais de um ponto de melhoria escolhido | Drill-through a partir da página Perfil do público (página oculta) |

Navegação por botões em todas as páginas. Os títulos dos gráficos trazem a conclusão, não o nome dos campos.

## Como foi feito

**1. Tratamento (Power Query).** Tipos de dados ajustados, espaços removidos e nível de conhecimento padronizado em três valores.

**2. Classificação dos comentários.** Os 83 comentários distintos foram classificados à mão em sentimento e pontos citados, com regras fixas: Positivo é só elogio, Negativo é só crítica ou pedido, Neutro é elogio e crítica na mesma frase. A IA nativa do Power BI exige licença Premium; com 83 frases, a regra manual é viável e qualquer pessoa consegue auditar.

**3. Modelo de dados (esquema estrela).**

| Tabela | Tipo | Linhas | Papel |
| --- | --- | --- | --- |
| fAvaliacoes | Fato | 2.000 | Uma linha por avaliação: nota, nível, tema, didática, material, espaço e comentário |
| fAspectos | Fato (DAX) | 6.000 | As respostas sobre didática, material e espaço empilhadas, uma linha por avaliação e aspecto |
| dComentarios | Dimensão | 83 | Comentário classificado: sentimento, ponto positivo, ponto de melhoria, quantidade e nota média |
| dNivel | Dimensão (DAX) | 3 | Nível de conhecimento com coluna de ordem |
| dConteudo | Dimensão (DAX) | 6 | Tema da palestra |

**4. Medidas DAX.** Principais medidas do modelo:

```DAX
% Satisfeitos =
DIVIDE(CALCULATE([Qtd Avaliacoes], fAvaliacoes[Nota] >= 4), [Qtd Avaliacoes])

% Insatisfeitos =
DIVIDE(CALCULATE([Qtd Avaliacoes], fAvaliacoes[Nota] <= 2), [Qtd Avaliacoes])

Saldo Satisfacao = [% Satisfeitos] - [% Insatisfeitos]

Nota Media vs Geral = [Nota Media] - CALCULATE([Nota Media], ALL(fAvaliacoes))

% Respostas no Aspecto =
DIVIDE([Qtd Respostas], CALCULATE([Qtd Respostas], ALLEXCEPT(fAspectos, fAspectos[Aspecto])))
```

Trecho da tabela calculada fAspectos (o arquivo .pbix tem a fórmula completa):

```DAX
fAspectos = UNION(
    SELECTCOLUMNS(fAvaliacoes, "ID", fAvaliacoes[ID], "Nivel_de_conhecimento", fAvaliacoes[Nivel_de_conhecimento],
        "Conteudo_abordado", fAvaliacoes[Conteudo_abordado], "Nota", fAvaliacoes[Nota],
        "Aspecto", "Didática do professor", "Resposta", fAvaliacoes[Didatica_do_professor]),
    -- mesma estrutura para "Material de apoio" e "Espaço do evento"
)
```

Por que top-2-box em vez da média: as notas se distribuem quase por igual de 1 a 5 (entre 18,5% e 20,8% cada). A média 3,06 parece "neutra", mas esconde um público dividido.

![Recomendações](img/03_recomendacoes.png)

## Limitações

- A nota não se relaciona com o comentário, o que indica problema na coleta ou dados gerados para exercício.
- A base cobre um único evento, num único dia: não há série temporal para tendência.
- A classificação de sentimento é manual. As regras estão documentadas, mas outra pessoa poderia classificar alguns comentários de forma diferente.

## Dados

Base de 2.000 avaliações de uma palestra de Power BI (15/03/2025), disponibilizada pela EBAC no curso de Analista de Dados e Power BI para fins de estudo.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `projeto_final_avaliacao_palestra.pbix` | Dashboard completo (abrir no Power BI Desktop, gratuito) |
| `docs/apresentacao_resumo.pdf` | Apresentação de 4 slides para os organizadores |
| `img/` | Imagens usadas neste README |

## Ferramentas

Power BI Desktop · Power Query · DAX · modelagem em esquema estrela

## Autor

Victor José de Morais Garcia, analista de dados júnior em Fortaleza-CE.
[LinkedIn](https://www.linkedin.com/in/victorjmgarcia) · [GitHub](https://github.com/victorjmgarcia) · victor.jdmg@gmail.com
