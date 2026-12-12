# Glaciologia Computacional com ICESat-2

Curso em notebooks Jupyter sobre dinâmica de mantos de gelo e altimetria a laser por satélite, usando a Geleira Thwaites e o Mar de Amundsen (Antártica Ocidental) como estudo de caso. Inspirado no formato do [Glaciology Data Analysis and Modeling book](https://ldeo-glaciology.github.io/glaciology-intro-book/) do Lamont-Doherty Earth Observatory: teoria derivada passo a passo, seguida de cálculo com dados reais.

## Princípios

1. **Nenhuma quantidade antes de ser definida.** A teoria de dinâmica do gelo (Parte II) vem antes da altimetria (Partes III e IV). Derretimento basal, por exemplo, é definido e estimado na Aula 08 antes de ser medido com o ICESat-2 na Aula 14.
2. **Dados direto das fontes.** Não há biblioteca própria do curso. BedMachine e MEaSUREs são lidos de cópias públicas em Zarr (sem baixar os arquivos inteiros); o ATL06 é buscado e baixado da NASA com `earthaccess`. Cada função usada é escrita no próprio notebook, depois de a física por trás dela ter sido explicada.
3. **Escolhas metodológicas são testadas, não herdadas.** Escala de suavização, janela sazonal, densidade de conversão, modelo de GIA, tratamento da zona de flexão: cada uma é discutida e testada com os dados.
4. **Incerteza honesta.** Erros formais são comparados com estimativas que respeitam a unidade independente real (a passagem do satélite, não o segmento) e a correlação espacial.

## Sumário

| Parte | Aula | Tema |
|---|---|---|
| I. Introdução | [00](aulas/00_introducao.ipynb) | Ferramentas, projeção polar EPSG:3031, primeiro acesso ao BedMachine, os três projetos de pesquisa |
| II. O gelo e seu movimento | [01](aulas/01_mantos_de_gelo.ipynb) | Vocabulário, geometria do Mar de Amundsen, firn, distância à linha de aterramento, volume e nível do mar |
| | [02](aulas/02_conservacao_de_massa.ipynb) | Continuidade Euleriana e Lagrangiana, derivada material, afinamento dinâmico, estimadores numa plataforma sintética |
| | [03](aulas/03_velocidade_do_gelo.ipynb) | Velocidade (MEaSUREs), erro de deslocamento, descarga, erros correlacionados, calibração da velocidade |
| | [04](aulas/04_tensao_e_tensao_motriz.ipynb) | Tensor de tensões, tensão motriz e como derivar dados ruidosos (diferenças finitas, suavização, função de transferência) |
| | [05](aulas/05_deformacao_e_reologia.ipynb) | Lei de Glen, deformações principais, tensão de von Mises, profundidade de Nye, mecânica da fratura, limiar de fratura |
| | [06](aulas/06_gelo_raso.ipynb) | Gelo raso, modelo numérico e sua estabilidade, propagação de uma perturbação, deslizamento basal |
| | [07](aulas/07_gelo_flutuante_e_misi.ipynb) | Equilíbrio hidrostático, flexão, buttressing, MISI, orçamento de erro da espessura, frente e fragmentos |
| | [08](aulas/08_derretimento_basal.ipynb) | Derretimento basal: oceano, ponto de fusão, caixa de fluxo, sinal e ruído da divergência, trajetórias RK2 |
| III. Altimetria a laser | [09](aulas/09_como_o_icesat2_mede.ipynb) | Princípio, instrumento ATLAS, produtos, algoritmo de segmentos, fendas em perfis de fótons |
| | [10](aulas/10_obter_e_ler_atl06.ipynb) | Buscar, baixar e ler ATL06; qualidade; segmentos por distância à linha de aterramento |
| | [11](aulas/11_referencias_e_correcoes.ipynb) | Referenciais verticais, maré e DAC testadas com os dados, borda livre e máscara coerente |
| IV. Da elevação à massa | [12](aulas/12_mudanca_de_elevacao.ipynb) | $dh/dt$ por trilhas repetidas, regressão robusta (MAD, IRLS), autocorrelação, jackknife por passagem |
| | [13](aulas/13_de_dhdt_a_massa.ipynb) | Área, densidade, GIA, orçamento de incerteza por Monte Carlo, krigagem, vazamento do GRACE |
| | [14](aulas/14_derretimento_basal_com_icesat2.ipynb) | Derretimento basal Euleriano e Lagrangiano (ajuste de Meng), jackknife, poder, MDC, Benjamini–Hochberg |
| Fechamento | [15](aulas/15_criterios_e_hipoteses.ipynb) | Critérios e hipóteses do curso e dos projetos, cada um com um teste executável e o valor adotado |
| Aprofundamento | [16](aulas/16_modelagem_matematica.ipynb) | Modelagem matemática: deduzir as equações a partir das leis de conservação, adimensionalizar, resolver e verificar contra soluções exatas (SSA, fluxo de Schoof, flexão, propagação de erro). Pode ser estudada logo depois da Parte II |

Cada aula termina com exercícios. A [ementa](EMENTA.md) traz o cronograma sugerido e a bibliografia.

Ao longo das aulas, os métodos dos três projetos de pesquisa apresentados na Aula 00 (afinamento dinâmico, derretimento basal, fendas e mélange) entram no ponto em que a teoria que os sustenta já foi vista, numa seção "Como os nossos projetos usam isto". A Aula 15 fecha o curso: reúne as hipóteses e critérios usados, testa cada um e resume os valores adotados.

## Como rodar

```bash
conda env create -f environment.yml
conda activate glaciologia-icesat2
jupyter lab
```

As Aulas 00–09 precisam apenas de internet (leem recortes do BedMachine e do MEaSUREs sob demanda). As Aulas 10–14 precisam de uma conta gratuita no [Earthdata Login](https://urs.earthdata.nasa.gov): na primeira execução, `earthaccess.login()` pede usuário e senha e pode gravá-los num `.netrc`.

A Aula 11 baixa as ~30 passagens da trilha 0698 sobre a Thwaites, **uma de cada vez**: cada arquivo `.h5` é aberto, as variáveis necessárias são extraídas para um Parquet leve em `dados/`, e o `.h5` é apagado num bloco `try/finally`. Nenhum arquivo bruto permanece em disco. As Aulas 12–15 leem os arquivos gerados.

## Dados

| Conjunto | Uso | Acesso |
|---|---|---|
| BedMachine Antarctica (Morlighem et al., 2020), cópia de 2019 | geometria, máscara, espessura | Zarr público do LDEO |
| MEaSUREs InSAR Antarctic Ice Velocity v2 (Rignot, Mouginot & Scheuchl) | velocidade | Zarr público do LDEO |
| ICESat-2 ATL06 versão 007 (Smith et al., 2019) | elevação | NSIDC via `earthaccess` |

As versões das cópias em Zarr são mais antigas do que as distribuídas hoje pelo NSIDC; isso é discutido nas aulas onde importa.

## Licença

Código sob MIT; texto e figuras sob CC-BY-4.0. Ver [LICENSE](LICENSE) e [CITATION.cff](CITATION.cff).
