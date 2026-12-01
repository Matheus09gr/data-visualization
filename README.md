# Projeto de Visualização de Dados — 50 anos de campeões do WRC

MBA em Engenharia de Dados | Data Visualization | Série histórica de 1977 a 2026

**[Acessar o Observatório interativo](https://matheus09gr.github.io/data-visualization/)** · **[Consultar a base Excel](./wrc-winners-dataset.xlsx)**

---

## Fonte de dados e contexto do projeto

O projeto utiliza a planilha [wrc-winners-dataset.xlsx](./wrc-winners-dataset.xlsx), que reúne os pilotos vencedores por temporada, sua nacionalidade, a montadora e o modelo do carro utilizado.

O Campeonato Mundial de Rali (WRC) reúne competições disputadas em diferentes tipos de terreno. Neste trabalho, o foco está nos campeões de cada temporada, e não no resultado das corridas individuais.

O objetivo é investigar como a distribuição dos títulos mudou ao longo do tempo, verificando se as conquistas ficaram concentradas em poucos pilotos, fabricantes e nacionalidades ou se houve maior diversidade de campeões.

### Panorama geral da base

| Indicador | Quantidade |
|:--|--:|
| Registros anuais de campeões | **50** |
| Pilotos campeões diferentes | **23** |
| Fabricantes associados aos títulos | **12** |
| Nacionalidades representadas | **10** |
| Períodos de análise | **5** |

Os números descrevem a base fornecida, incluindo os registros de 1977 e 1978 (FIA Cup for Rally Drivers) e o registro de 2026, cujo resultado oficial não foi validado externamente. Essas limitações são detalhadas ao final.

### Problema analítico

Saber quem possui mais títulos não é suficiente para compreender a história da competição. Um grande número de conquistas pode estar concentrado em um único piloto ou distribuído entre vários campeões. Da mesma forma, um país pode liderar em títulos sem apresentar a maior diversidade de pilotos vencedores.

A análise busca distinguir esses comportamentos e identificar em quais períodos a concentração foi mais evidente.

## Perguntas analíticas

**Pergunta 1 — Concentração:** Como mudou a concentração de títulos entre pilotos e montadoras no WRC ao longo das décadas?

**Pergunta 2 — Nacionalidades:** Como mudou o domínio das nacionalidades dos campeões do WRC ao longo dos últimos 50 anos?

Para permitir comparações equivalentes, organizei os registros em cinco intervalos de dez temporadas: 1977–1986, 1987–1996, 1997–2006, 2007–2016 e 2017–2026. Utilizei intervalos de dez anos consecutivos a partir do primeiro registro, em vez de décadas convencionais do calendário.

---

## Resposta à pergunta 1 — Concentração de títulos entre pilotos e montadoras

### Metodologia

Utilizei duas medidas complementares:

- **Diversidade de vencedores:** quantidade de pilotos diferentes e de fabricantes diferentes associados aos campeões de cada período. Um piloto que venceu várias temporadas é contado uma única vez nessa medida.
- **Concentração dos títulos:** participação percentual do piloto e do fabricante com mais títulos associados em cada período.

A participação do líder é calculada por:

$$
C_p = \frac{T_{\text{líder},p}}{N_p}\times 100
$$

Em que $T_{\text{líder},p}$ é o número de títulos do piloto líder ou de títulos associados ao fabricante líder no período $p$, e $N_p$ corresponde ao total de registros desse período (10).

Por exemplo, entre 2007 e 2016, Sébastien Loeb conquistou seis dos dez títulos:

$$
C_{2007-2016}=\frac{6}{10}\times 100=60\%
$$

O cálculo é realizado separadamente para pilotos e fabricantes. Em caso de empate, utiliza-se a maior frequência individual, sem somar os líderes empatados.

### Visualização 1 — Diversidade de pilotos e fabricantes

![Barras agrupadas com o número de pilotos e fabricantes distintos por período.](./observatorio-wrc/assets/diversidade-pilotos-montadoras.svg)

### Visualização 2 — Participação dos líderes

![Participação percentual do piloto e do fabricante líderes por período de dez temporadas.](./observatorio-wrc/assets/concentracao-por-periodo.svg)

### Resultados encontrados

| Período | Pilotos distintos | Fabricantes distintos | Piloto líder | Fabricante líder |
|:--|--:|--:|--:|--:|
| 1977–1986 | 9 | 6 | 2/10 (20%) | 2/10 (20%) |
| 1987–1996 | 6 | 4 | 3/10 (30%) | 4/10 (40%) |
| 1997–2006 | 5 | 4 | 3/10 (30%) | 3/10 (30%) |
| 2007–2016 | 2 | 2 | 6/10 (60%) | 6/10 (60%) |
| 2017–2026 | 5 | 3 | 5/10 (50%) | 7/10 (70%) |

### Interpretação da primeira resposta

Entre 1977 e 1986, nove pilotos diferentes conquistaram os dez títulos da base. O piloto mais vitorioso do período, Walter Röhrl, conquistou apenas dois deles (20%).

A concentração aumentou nas décadas seguintes e chegou ao ponto mais evidente entre 2007 e 2016. Nesse intervalo, todos os títulos ficaram entre apenas dois pilotos: Sébastien Loeb, com seis conquistas, e Sébastien Ogier, com quatro. Os carros campeões também ficaram restritos a duas montadoras, Citroën e Volkswagen.

No último período da base, 2017–2026, a diversidade voltou a crescer, passando de dois para cinco pilotos diferentes. Porém, a Toyota esteve associada a sete dos dez títulos (70%), indicando que a maior diversidade de pilotos não foi acompanhada de uma redução equivalente da concentração por fabricante.

**Resposta:** a concentração dos títulos variou ao longo do tempo, atingindo um ponto de forte concentração entre pilotos em 2007–2016. No intervalo seguinte, o número de campeões diferentes aumentou, mas os títulos permaneceram concentrados em poucos fabricantes.

### Justificativa das visualizações

**Barras agrupadas — diversidade:** escolhi esse formato porque permite comparar diretamente duas contagens em uma mesma escala. A redução de nove para dois pilotos e a posterior recuperação para cinco ficam evidentes, sem exigir a leitura detalhada da tabela.

**Barras agrupadas — participação:** o segundo gráfico complementa a contagem de vencedores ao mostrar quanto os líderes concentraram. A escala percentual de 0 a 100% facilita comparar períodos, e a apresentação dos valores absolutos na tabela esclarece o denominador dos percentuais.

Os percentuais de pilotos e fabricantes não devem ser somados: o mesmo título pode estar associado às duas dimensões.

### Análise complementar — Títulos e pilotos por fabricante

![Comparação de títulos associados aos fabricantes e pilotos campeões diferentes.](./observatorio-wrc/assets/montadoras-e-pilotos.svg)

A Toyota aparece associada a **11 títulos conquistados por sete pilotos diferentes**, enquanto a Citroën aparece com **nove títulos, todos de Sébastien Loeb**. Isso mostra que fabricantes com muitos títulos podem ter perfis de concentração bastante diferentes.

**Justificativa:** as barras horizontais agrupadas permitem acomodar os nomes dos fabricantes e comparar, para cada um, o total de títulos e a diversidade de pilotos. Ambas as métricas usam a mesma escala de contagem, mas representam medidas distintas.

---

## Resposta à pergunta 2 — Domínio das nacionalidades dos campeões

### Metodologia

Para analisar a nacionalidade dos campeões, utilizei a quantidade de nacionalidades diferentes em cada período e o número de títulos conquistados pelos pilotos de cada nacionalidade.

A participação de uma nacionalidade $n$ no período $p$ é dada por:

$$
P_{n,p}=\frac{T_{n,p}}{N_p}\times100
$$

Em que $T_{n,p}$ corresponde ao número de registros de títulos de pilotos daquela nacionalidade e $N_p$ é o total de registros do período.

Por exemplo, os pilotos franceses conquistaram todos os dez títulos entre 2007 e 2016:

$$
P_{\text{França},2007-2016}=\frac{10}{10}\times100=100\%
$$

No gráfico de composição, França e Finlândia aparecem separadamente por serem as duas nacionalidades mais frequentes na base. As demais foram agrupadas para facilitar a leitura. Essa simplificação não altera o total de títulos de cada período.

### Visualização 3 — Diversidade de nacionalidades

![Número de nacionalidades diferentes representadas entre os campeões a cada dez temporadas.](./observatorio-wrc/assets/diversidade-nacionalidades.svg)

### Visualização 4 — Distribuição dos títulos por nacionalidade

![Barras empilhadas com os títulos da França, Finlândia e demais nacionalidades por período.](./observatorio-wrc/assets/nacionalidades-por-periodo.svg)

### Resultados encontrados

| Período | Nacionalidades distintas | França | Finlândia | Demais nacionalidades |
|:--|--:|--:|--:|--:|
| 1977–1986 | 4 | 0 | 5 | 5 |
| 1987–1996 | 5 | 1 | 4 | 5 |
| 1997–2006 | 4 | 3 | 5 | 2 |
| 2007–2016 | 1 | 10 | 0 | 0 |
| 2017–2026 | 5 | 5 | 2 | 3 |

Cada linha representa dez registros de campeões. Os valores de França, Finlândia e demais nacionalidades são quantidades de títulos e totalizam dez em cada período.

### Interpretação da segunda resposta

A Finlândia apresentou destaque nos primeiros períodos, conquistando cinco títulos entre 1977 e 1986, quatro entre 1987 e 1996 e outros cinco entre 1997 e 2006.

A maior mudança ocorreu entre 2007 e 2016: todos os dez títulos foram conquistados por pilotos franceses. Nesse período, a quantidade de nacionalidades diferentes caiu para uma.

Entre 2017 e 2026, a base voltou a apresentar cinco nacionalidades campeãs. A França manteve a maior participação, com cinco títulos, mas deixou de concentrar todas as conquistas.

**Resposta:** o domínio passou de uma forte presença finlandesa nos primeiros períodos para uma concentração integral na França entre 2007 e 2016, seguida de uma diversificação das nacionalidades campeãs no período mais recente da base.

### Justificativa das visualizações

**Barras simples — diversidade:** a contagem de nacionalidades por período torna possível identificar rapidamente a redução da diversidade em 2007–2016 e sua recuperação no período seguinte.

**Barras empilhadas — composição:** como todos os intervalos possuem dez registros, as barras têm o mesmo comprimento total. As cores mostram a participação de cada grupo no conjunto e evidenciam a mudança do domínio finlandês para o francês. O agrupamento das demais nacionalidades reduz o número de cores; o detalhamento completo está disponível no Observatório.

### Análise complementar — Títulos e diversidade de pilotos por país

| Nacionalidade | Títulos | Participação na base | Pilotos campeões distintos | Fabricantes associados |
|:--|--:|--:|--:|--:|
| França | 19 | 38% | 3 | 4 |
| Finlândia | 16 | 32% | 8 | 7 |

A França lidera em títulos, mas suas 19 conquistas estão distribuídas entre três pilotos. A Finlândia possui 16 títulos conquistados por oito pilotos diferentes. Juntas, as duas nacionalidades representam 35 dos 50 registros (70%).

Esse resultado demonstra que o total de títulos e a diversidade de campeões oferecem perspectivas complementares sobre o domínio de um país.

---

## Visualizações complementares e Observatório

Além dos cinco gráficos estáticos apresentados neste README, desenvolvi um [Observatório interativo](https://matheus09gr.github.io/data-visualization/) com nove visualizações, filtros por período, indicadores e dados de cada temporada.

Outras formas de consultar a análise:

- [Pilotos e montadoras — gráficos por período](https://matheus09gr.github.io/data-visualization/observatorio-wrc/v3-1.html#graficos)
- [Nacionalidades — composição completa e linha do tempo histórica](https://matheus09gr.github.io/data-visualization/observatorio-wrc/v3-1.html#nacionalidades)
- [Mapa de calor — cruzamento entre nacionalidades e fabricantes](https://matheus09gr.github.io/data-visualization/observatorio-wrc/v3-1.html#mapa-relacoes)

A linha do tempo permite localizar cada título em sua sequência histórica, enquanto o mapa de calor facilita identificar combinações recorrentes entre nacionalidades e fabricantes. Essas visualizações complementam as respostas principais sem exigir a inclusão de todos os gráficos no README.

## Limitações da análise

- Cada registro representa um campeão por temporada, não o total de corridas disputadas ou vencidas. A análise descreve a distribuição dos títulos e não o desempenho de todos os competidores.
- Os títulos associados às montadoras correspondem ao fabricante do carro do piloto campeão. Não são títulos oficiais do Campeonato Mundial de Construtores.
- Os registros de 1977 e 1978 correspondem à FIA Cup for Rally Drivers, antecessora do campeonato mundial de pilotos iniciado em 1979. Foram mantidos para preservar o recorte da base.
- O registro de 2026 foi mantido conforme os dados utilizados no projeto, sem validação independente do resultado oficial. A interpretação do último período depende da confirmação desse registro.
- As nacionalidades são as registradas na base, incluindo a denominação histórica Alemanha Ocidental.
- Os resultados são descritivos. Não permitem determinar se a nacionalidade do piloto, a montadora ou outros fatores causaram as conquistas.

## Conclusão do projeto

O que mais me chamou a atenção foi perceber que **quantidade de títulos e diversidade de vencedores não são a mesma coisa**.

O período de 2007 a 2016 sintetiza essa diferença: dez títulos, apenas dois pilotos campeões, dois fabricantes associados e uma única nacionalidade. No período seguinte, houve recuperação da diversidade de pilotos e países, embora os títulos associados aos fabricantes continuassem bastante concentrados.

As comparações entre Toyota e Citroën e entre França e Finlândia reforçam que uma classificação baseada apenas no total de títulos não é suficiente para compreender a distribuição das conquistas.

Com isso, as duas perguntas se complementam: a primeira evidencia mudanças na concentração entre pilotos e fabricantes; a segunda mostra como essa concentração se manifesta na origem dos campeões.

## Ferramentas utilizadas

Excel para a base de dados; HTML, CSS e JavaScript para as visualizações interativas; SVG para os gráficos estáticos apresentados neste README; GitHub e GitHub Pages para documentação e disponibilização do projeto.

---

## Dificuldades apresentadas

A principal dificuldade deste projeto foi traduzir em representações visuais claras um conjunto de dados que eu já dominava. Por conhecer bem a base, muitas informações me pareciam autoexplicativas, mas, ao longo da construção dos gráficos, percebi que essa familiaridade criava um viés: o que era evidente para mim não necessariamente seria para um público sem contato prévio com o tema.

Esse problema ficou claro na análise da concentração de títulos entre pilotos e montadoras. Os primeiros gráficos utilizavam apenas percentuais, que, embora corretos, não permitiam dimensionar o fenômeno analisado. Passei a incluir também os valores absolutos e a revisar a estrutura de cada visualização para que a mensagem principal ficasse explícita.

Outro ponto crítico foi a legibilidade. Foram necessários ajustes sucessivos de tipografia, tamanho de fonte, paleta de cores e contraste, pois uma visualização adequada na minha tela podia perder clareza em outros dispositivos, conforme brilho, resolução e dimensões. Em um dos gráficos, por exemplo, tive que alterar a cor dos rótulos dentro das barras, que apresentavam contraste insuficiente com o preenchimento.

Também tratei da responsividade como requisito de projeto. Como o Observatório não deveria funcionar bem apenas em desktop, adaptei os gráficos, os espaçamentos e os elementos de interação para garantir uma navegação fluida e a compreensão das informações em dispositivos móveis.

Concluo que a maior dificuldade não esteve na criação dos gráficos em si, mas na mudança de perspectiva: avaliá-los do ponto de vista de alguém sem conhecimento prévio do WRC. O domínio dos dados favorece a análise, mas não garante, por si só, a capacidade de comunicá-los de forma acessível.

---

**[Acessar o Observatório completo](https://matheus09gr.github.io/data-visualization/)** · [Base Excel](./wrc-winners-dataset.xlsx) · [Arquivos do projeto](./observatorio-wrc/)
