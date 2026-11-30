# Data Visualization
### Projeto de Data Visualization | MBA em Engenharia de Dados

**Observatório interativo:** [Acessar o site](https://matheus09gr.github.io/data-visualization/)  
**Base de dados:** [wrc-winners-dataset.xlsx](./wrc-winners-dataset.xlsx)

---

## Sobre o projeto

Neste projeto, analiso os campeões do Campeonato Mundial de Rali (WRC) a partir de uma base com **50 registros anuais, de 1977 a 2026**. Desenvolvi um observatório com gráficos e filtros para investigar como os títulos ficaram distribuídos ao longo do tempo.

O objetivo não foi apenas descobrir quem venceu mais, mas entender **quando os títulos se concentraram em poucos pilotos**, qual foi a relação entre **pilotos e fabricantes dos carros campeões** e como mudou a participação das **nacionalidades**.

A seguir apresento as perguntas, os principais gráficos e minhas conclusões. **É possível entender os resultados diretamente neste README**, sem baixar o projeto ou executar nenhum código. O [Observatório WRC](https://matheus09gr.github.io/data-visualization/) permite explorar os dados com mais detalhes.

## Perguntas investigadas

1. **Como mudou a concentração de títulos entre pilotos e montadoras no WRC ao longo das décadas?**
2. **Como mudou o domínio das nacionalidades dos campeões do WRC ao longo dos últimos 50 anos?**

Para comparar períodos equivalentes, dividi a base em cinco intervalos de dez temporadas cada: 1977–1986, 1987–1996, 1997–2006, 2007–2016 e 2017–2026.

---

## 1. Concentração de títulos entre pilotos e montadoras

### Os títulos ficaram mais concentrados ao longo do tempo?

![Gráfico de barras comparando a participação percentual dos pilotos e fabricantes líderes em cada período de dez temporadas.](./observatorio-wrc/assets/concentracao-por-periodo.svg)

**O que encontrei:** no período **1977–1986**, o piloto mais vitorioso conquistou **2 dos 10 títulos (20%)**. Já em **2007–2016**, Sébastien Loeb ficou com **6 de 10 títulos (60%)**, enquanto os outros quatro foram conquistados por Sébastien Ogier. Ou seja, **apenas dois pilotos** dividiram todas as conquistas desse intervalo.

A concentração também apareceu entre os fabricantes associados aos títulos de pilotos: em **2017–2026**, a Toyota esteve presente em **7 das 10 temporadas (70%)**.

| Período | Pilotos campeões diferentes | Fabricantes diferentes | Participação do piloto líder | Participação do fabricante líder |
|:--|--:|--:|--:|--:|
| 1977–1986 | 9 | 6 | 20% (2/10) | 20% (2/10) |
| 1987–1996 | 6 | 4 | 30% (3/10) | 40% (4/10) |
| 1997–2006 | 5 | 4 | 30% (3/10) | 30% (3/10) |
| 2007–2016 | 2 | 2 | 60% (6/10) | 60% (6/10) |
| 2017–2026 | 5 | 3 | 50% (5/10) | 70% (7/10) |

*Os percentuais medem a participação do líder em cada período de dez títulos. Quando há empate, mais de um piloto ou fabricante pode atingir a mesma participação máxima.*

### Muitos títulos significam muitos pilotos campeões?

![Comparação horizontal entre o número de títulos associados a cada montadora e a quantidade de pilotos campeões diferentes.](./observatorio-wrc/assets/montadoras-e-pilotos.svg)

Outro contraste que chamou minha atenção foi a diferença entre **Toyota e Citroën**. Na série histórica, a Toyota aparece associada a **11 títulos conquistados por sete pilotos diferentes**. A Citroën aparece com **nove títulos, todos conquistados por um único piloto: Sébastien Loeb**.

Isso mostra que a concentração não precisa ser observada somente pelo total de títulos. Fabricantes com muitas conquistas podem apresentar perfis bastante diferentes quando analisamos a quantidade de pilotos envolvidos.

**Minha conclusão sobre a primeira pergunta:** a distribuição dos títulos não foi uniforme ao longo das décadas. Houve um aumento expressivo da concentração em determinados períodos, especialmente em 2007–2016, mas também mudanças posteriores na diversidade de campeões. Por isso, considero importante observar tanto a participação dos líderes quanto o número de pilotos e fabricantes diferentes.

---

## 2. Domínio das nacionalidades dos campeões

### Quais países concentraram os títulos?

![Gráfico de barras empilhadas com os títulos por nacionalidade em cada período, destacando França, Finlândia e demais países.](./observatorio-wrc/assets/nacionalidades-por-periodo.svg)

O gráfico permite observar uma mudança importante na origem dos campeões. **A Finlândia conquistou cinco dos dez títulos** tanto em 1977–1986 quanto em 1997–2006. Em contrapartida, **entre 2007 e 2016, os dez títulos foram conquistados por pilotos franceses**.

No período **2017–2026**, cinco nacionalidades diferentes aparecem na base. Isso demonstra uma diversificação em relação à década anterior, embora a França ainda tenha conquistado cinco dos dez títulos.

### Mais títulos significam mais pilotos campeões de um país?

| Nacionalidade | Títulos na base | Pilotos campeões diferentes | Fabricantes associados |
|:--|--:|--:|--:|
| França | 19 | 3 | 4 |
| Finlândia | 16 | 8 | 7 |

**O que encontrei:** a França lidera em títulos, mas eles estão distribuídos entre apenas **três pilotos**. A Finlândia tem **16 títulos com oito pilotos diferentes**. Assim, o país que mais venceu não é necessariamente aquele que teve a maior diversidade de campeões.

**Minha conclusão sobre a segunda pergunta:** o domínio das nacionalidades mudou consideravelmente ao longo dos períodos. A concentração francesa entre 2007 e 2016 foi o caso mais evidente, mas a comparação com a Finlândia mostra por que o total de títulos, sozinho, não conta toda a história.

---

## Conclusão geral

O que mais me chamou a atenção foi perceber que **quantidade de títulos e diversidade de vencedores não são a mesma coisa**.

O caso de 2007–2016 resume bem essa diferença: dez temporadas, apenas dois pilotos campeões e uma única nacionalidade. Por outro lado, a comparação entre Toyota e Citroën, assim como entre França e Finlândia, mostra que um número elevado de conquistas pode estar concentrado em poucas pessoas ou distribuído entre vários campeões.

Essas comparações me ajudaram a ir além de uma classificação de vencedores e a construir uma análise sobre **concentração, continuidade e diversidade** no campeonato.

Para explorar as nove visualizações, comparar outros períodos e consultar os campeões por temporada, acesse o **[Observatório WRC interativo](https://matheus09gr.github.io/data-visualization/)**.

## Dados e metodologia

- **Base utilizada:** [wrc-winners-dataset.xlsx](./wrc-winners-dataset.xlsx), disponível na raiz do repositório.
- **Recorte:** 50 registros anuais, de 1977 a 2026, conforme os dados usados no projeto.
- **Unidade de análise:** um título de piloto por temporada, não vitórias em etapas individuais de rali.
- **Fabricantes:** referem-se à marca do carro associado ao piloto campeão; **não** representam títulos oficiais do campeonato de construtores.
- **Critério de contagem:** cada piloto é contado uma vez entre os campeões distintos de cada período, mesmo que tenha vencido várias temporadas. Um mesmo piloto pode aparecer em períodos diferentes.
- **Participação do líder:** títulos do líder ÷ dez temporadas × 100.
- **Cuidados com a interpretação:** os percentuais de pilotos e fabricantes são dimensões sobrepostas e não devem ser somados. Os gráficos descrevem associações e concentração, sem determinar a causa das conquistas.
- **Limitações da base:** 1977 e 1978 correspondem à *FIA Cup for Rally Drivers*, antecessora do título de pilotos do WRC iniciado em 1979. O registro de 2026 foi mantido conforme a planilha utilizada, **sem validação externa do resultado oficial**. Portanto, os resultados devem ser lidos como uma análise da base fornecida.

## Ferramentas e acesso

O projeto utiliza uma base em Excel e um observatório desenvolvido com **HTML, CSS e JavaScript**, publicado com **GitHub Pages**. Os gráficos acima estão incorporados neste README para leitura imediata, enquanto o site disponibiliza filtros e detalhamento interativo.

- [Abrir o Observatório](https://matheus09gr.github.io/data-visualization/)
- [Consultar a base Excel](./wrc-winners-dataset.xlsx)
- [Consultar os arquivos do Observatório](./observatorio-wrc/)

---

## Dificuldades apresentadas

A principal dificuldade deste projeto foi traduzir em representações visuais claras um conjunto de dados que eu já dominava. Por conhecer bem a base, muitas informações me pareciam autoexplicativas, mas, ao longo da construção dos gráficos, percebi que essa familiaridade criava um viés: o que era evidente para mim não necessariamente seria para um público sem contato prévio com o tema.

Esse problema ficou claro na análise da concentração de títulos entre pilotos e montadoras. Os primeiros gráficos utilizavam apenas percentuais, que, embora corretos, não permitiam dimensionar o fenômeno analisado. Passei a incluir também os valores absolutos e a revisar a estrutura de cada visualização para que a mensagem principal ficasse explícita.

Outro ponto crítico foi a legibilidade. Foram necessários ajustes sucessivos de tipografia, tamanho de fonte, paleta de cores e contraste, pois uma visualização adequada na minha tela podia perder clareza em outros dispositivos, conforme brilho, resolução e dimensões. Em um dos gráficos, por exemplo, tive que alterar a cor dos rótulos dentro das barras, que apresentavam contraste insuficiente com o preenchimento.

Também tratei da responsividade como requisito de projeto. Como o Observatório não deveria funcionar bem apenas em desktop, adaptei os gráficos, os espaçamentos e os elementos de interação para garantir uma navegação fluida e a compreensão das informações em dispositivos móveis.

Concluo que a maior dificuldade não esteve na criação dos gráficos em si, mas na mudança de perspectiva: avaliá-los do ponto de vista de alguém sem conhecimento prévio do WRC. O domínio dos dados favorece a análise, mas não garante, por si só, a capacidade de comunicá-los de forma acessível.
