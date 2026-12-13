## [1.1.31] — 13/12/2026
- Inclui dezembro/2026 no filtro de meses, no resumo mensal e nos indicadores de seleção de todo o histórico.

## [1.1.30] — 13/12/2026
- Adiciona nova base de consumo diário de dezembro/2026, com leituras de 01/12 a 10/12 (total parcial de 58,63 kWh).

## [1.1.29] — 13/12/2026
- Atualiza a base diária de novembro/2026 com as leituras completas de 01/11 a 30/11/2026 (total de 169,41 kWh).

## [1.1.28] — 24/11/2026
- Ajusta o primeiro período personalizado de 20/10/2026–17/11/2026 para 21/10/2026–17/11/2026.

## [1.1.27] — 24/11/2026
- Restaura o período personalizado de 18/09/2026 a 20/10/2026, mantendo também os dois intervalos já existentes.

## [1.1.26] — 24/11/2026
- Atualiza os períodos personalizados para 20/10/2026–17/11/2026 e 18/11/2026–15/12/2026.
- Adiciona edição de despesas cadastradas: o botão Editar carrega os dados no formulário, permite salvar alterações ou cancelar a edição.

## [1.1.25] — 24/11/2026
- Substitui as leituras de novembro pela base diária informada de 01/11 a 22/11/2026 (120,77 kWh no período).

## [1.1.24] — 10/11/2026
- Renomeia o indicador “Total após desconto” para “Custo Total” no painel e no DRE.
- Reforça discretamente o destaque visual do card Custo Total com borda dourada, fundo suave e sombra mais evidente.

## [1.1.23] — 10/11/2026
- Atualiza o segundo período personalizado para 20/10/2026 a 15/11/2026.

## [1.1.22] — 10/11/2026
- Corrige o filtro das despesas adicionais: considera o mês da data de lançamento e, em períodos personalizados, inclui despesas cuja data esteja dentro do intervalo selecionado, inclusive nas datas inicial e final.

## [1.1.21] — 10/11/2026
- Destaca o card Total após desconto com fundo e tipografia em tom dourado, diferenciando-o dos demais indicadores.

## [1.1.20] — 10/11/2026
- Atualiza a base de consumo de novembro com as leituras diárias informadas de 01/11 a 09/11/2026.

## [1.1.19] — 04/11/2026
- Substitui a exportação CSV por arquivo Excel XLSX com resumo financeiro e detalhamento dos lançamentos do período filtrado.
- Formata o relatório com cabeçalhos personalizados, paleta verde, amarelo e branco, filtros, congelamento do cabeçalho e larguras de coluna ajustadas.

## [1.1.16] — 04/11/2026
- Adiciona um botão compacto somente com ícone ao lado de “Aplicar desconto” para zerar e remover o desconto global.
- Ao limpar, atualiza o campo, os cards e o DRE imediatamente, preservando os filtros selecionados.

## [1.1.13] — 04/11/2026
- Ajusta a largura dos controles para manter todos os filtros e o desconto em uma única linha em telas desktop largas, no zoom padrão.
- Adiciona favicon SVG com o mesmo símbolo de raio e a mesma paleta da marca exibida no título do site.

## [1.1.14] — 04/11/2026\n- Corrige a chave de armazenamento do desconto para usar corretamente o período personalizado selecionado.\n- Valida o desconto em relação ao custo de energia e atualiza imediatamente o campo, DRE e indicadores após aplicar.\n- Ajusta o grid dos filtros para manter o botão de desconto na mesma linha em resoluções desktop compatíveis com zoom de 100%.\n\n## [1.1.12] — 04/11/2026\n- Adiciona “Limpar seleção” aos filtros de mês, período personalizado e dias da base.\n- Reorganiza a barra em telas largas para colocar o desconto em uma segunda linha, mantendo o botão dentro do painel.\n- Ajusta o card diário para exibir o dia da semana em um elemento próprio logo abaixo da data.\n\n## [1.1.11] — 04/11/2026
- Exibe o dia da semana logo abaixo da data no card de detalhes do consumo diário.

## [1.1.10] — 04/11/2026\n- Ajusta a distribuição de larguras dos filtros em telas largas para manter o botão “Aplicar desconto” dentro do painel.\n- Permite que o campo de desconto reduza sua largura de forma controlada sem cortar o botão.\n\n## [1.1.15] — 04/11/2026
- Adiciona botão “Limpar todos os filtros”, que restaura a visão completa com todos os meses selecionados e remove os filtros de período personalizado e dias individuais.
- Mantém tarifa, desconto global e despesas cadastradas ao limpar os filtros.

# Histórico de versões

## [1.1.9] — 04/11/2026
- Sincroniza os filtros de mês e dias: a lista de dias exibe somente datas dos meses selecionados.
- Ao alterar os meses, atualiza a lista de dias e preserva apenas as datas ainda compatíveis.
- Mantém o filtro de período personalizado independente dos filtros de mês e dias.


## [1.1.8] — 04/11/2026
- Adiciona filtro de períodos personalizados com os intervalos 18/09/2026–20/10/2026 e 20/10/2026–19/11/2026.
- Ao selecionar períodos personalizados, eles passam a controlar o recorte de datas sem conflito com os filtros de mês e dias individuais.
- Permite selecionar um ou ambos os intervalos e associa descontos à seleção de períodos.


## [1.1.7] — 04/11/2026
- Fecha os menus de período e dias ao clicar fora deles.
- Mantém o menu aberto durante cliques nas opções e permite fechar com Esc.


## [1.1.6] — 04/11/2026
- Remove a mensagem de status do desconto abaixo do campo.
- Corrige os menus de seleção para não serem cortados pelo contêiner de filtros.
- Adiciona filtro multisseleção por datas individuais da base de consumo.
- Faz o card de custo estimado de energia exibir o valor líquido após desconto; o DRE mantém a dedução discriminada e evita descontar duas vezes.


## [1.1.5] — 04/11/2026
- Permite selecionar um ou vários meses no período de análise, inclusive todo o histórico.
- Mantém os controles financeiros em uma única linha; em telas estreitas, a faixa permite rolagem horizontal sem quebrar os campos.
- Ajusta o desconto para ser armazenado por combinação de meses selecionados.


## [1.1.4] — 04/11/2026
- Reorganiza os controles de período, tarifa e desconto em uma única linha em telas largas.
- Ajusta larguras e tipografia da tarifa-base; em telas menores, os controles se reorganizam sem sobreposição.


## [1.1.3] — 04/11/2026
- Adiciona campo de desconto em reais ao lado dos filtros de período e tarifa.
- Permite aplicar desconto por período selecionado, com persistência local no navegador.
- Exibe o desconto como dedução no DRE e calcula o total líquido após desconto.


## [1.1.2] — 04/11/2026
- Aumenta o card de detalhes do gráfico diário e fixa sua posição na tela para evitar recorte pela área rolável do gráfico.


## [1.1.1] — 04/11/2026
- Aumenta o tamanho dos valores de kWh e das barras no gráfico diário.
- Adiciona card flutuante ao passar o mouse ou focar o dia, com data, consumo, custo estimado e comparação com o dia anterior.
- Destaca em amarelo os dias cujo consumo supera o do dia imediatamente anterior.


## [1.1.0] — 04/11/2026
- Evolução para painel DRE de energia com paleta verde.
- Tarifa padrão configurada em R$ 1,1780/kWh e editável no painel.
- Consolidação das leituras diárias das planilhas de setembro, outubro e novembro de 2026.
- Indicadores de consumo, custo estimado, despesas adicionais e total de custos.
- Comparativo mensal, gráfico de consumo diário, histórico de despesas e exportação CSV.
- Leituras zeradas de novembro excluídas da base ativa por serem dados ainda indisponíveis.

## [1.0.0] — 04/11/2026
- Estrutura inicial, cadastro de lançamentos, filtros, histórico, CSV e extrator Cemig.
