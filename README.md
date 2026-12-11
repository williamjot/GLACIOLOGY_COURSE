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
| I. Introdução | [00](aulas/00_introducao.ipynb) | Ferramentas, projeção polar EPSG:3031, primeiro acesso ao BedMachine |
| II. O gelo e seu movimento | [01](aulas/01_mantos_de_gelo.ipynb) | Vocabulário, geometria do Mar de Amundsen, volume e nível do mar |
| | [02](aulas/02_conservacao_de_massa.ipynb) | Balanço de massa e equação de continuidade (Euleriana e Lagrangiana) |
| | [03](aulas/03_velocidade_do_gelo.ipynb) | Velocidade do gelo (MEaSUREs) e descarga através de uma seção |
| | [04](aulas/04_tensao_e_tensao_motriz.ipynb) | Tensor de tensões, tensão desviadora e tensão motriz |
| | [05](aulas/05_deformacao_e_reologia.ipynb) | Taxa de deformação e lei de Glen |
| | [06](aulas/06_gelo_raso.ipynb) | Aproximação de gelo raso, modelo numérico e deslizamento basal |
| | [07](aulas/07_gelo_flutuante_e_misi.ipynb) | Equilíbrio hidrostático, flexão por maré, buttressing e MISI |
| | [08](aulas/08_derretimento_basal.ipynb) | Derretimento basal: oceano, ponto de fusão, conservação de massa |
| III. Altimetria a laser | [09](aulas/09_como_o_icesat2_mede.ipynb) | Princípio, instrumento ATLAS, produtos, algoritmo de segmentos |
| | [10](aulas/10_obter_e_ler_atl06.ipynb) | Buscar, baixar e ler ATL06; valores de preenchimento; qualidade |
| | [11](aulas/11_referencias_e_correcoes.ipynb) | Referenciais verticais e correções de maré testadas com os dados |
| IV. Da elevação à massa | [12](aulas/12_mudanca_de_elevacao.ipynb) | $dh/dt$ por trilhas repetidas, jackknife por passagem, sazonalidade |
| | [13](aulas/13_de_dhdt_a_massa.ipynb) | Área, densidade, GIA, correlação espacial, nível do mar |
| | [14](aulas/14_derretimento_basal_com_icesat2.ipynb) | Derretimento basal sem estado estacionário; Euleriano e Lagrangiano |
| V. Métodos numéricos e estatística | [15](aulas/15_derivadas_e_estabilidade_numerica.ipynb) | Diferenças finitas, ruído das derivadas, suavização, estabilidade, Runge-Kutta, vazamento |
| | [16](aulas/16_regressao_robusta.ipynb) | Outliers, MAD, rejeição iterativa, Huber e L1 por IRLS, critérios de aceitação |
| | [17](aulas/17_dependencia_e_krigagem.ipynb) | Autocorrelação e $n_\text{ef}$, semivariograma, krigagem do leito, validação cruzada por linha |
| | [18](aulas/18_propagacao_e_reamostragem.ipynb) | Quadratura, Monte Carlo, erro comum, média ponderada, jackknife e bootstrap por grupos e blocos |
| | [19](aulas/19_testes_e_comparacoes.ipynb) | Teste pareado, poder, permutação, Benjamini–Hochberg, efeitos fixos, Bland–Altman |
| | [20](aulas/20_tendencias_quebras_e_limiares.ipynb) | Theil–Sen, ajuste não linear, data de quebra, regressão logística, AIC e BIC |
| VI. Fraturas, frente e mélange | [21](aulas/21_fraturas_e_tensao_de_von_mises.ipynb) | Deformações principais, tensão de von Mises, profundidade de Nye, mecânica da fratura |
| | [22](aulas/22_detectar_fendas_com_icesat2.ipynb) | Fendas em perfis de fótons: caixas de 2 m, teto móvel, trechos, controle invertido, validação |
| | [23](aulas/23_frente_melange_e_fragmentos.ipynb) | Espalhamento livre e buttressing, força na frente, calado e encalhe de fragmentos |

Cada aula termina com exercícios. A [ementa](EMENTA.md) traz o cronograma sugerido e a bibliografia.

As Partes V e VI formam um módulo avançado. A Parte V formaliza as escolhas estatísticas e numéricas feitas nas Partes III e IV (por que suavizar antes de derivar, por que um desvio robusto, por que o jackknife por passagem). A Parte VI aplica a teoria das Aulas 04, 05 e 07 a fraturas, à frente das plataformas e à mélange.

## Como rodar

```bash
conda env create -f environment.yml
conda activate glaciologia-icesat2
jupyter lab
```

As Aulas 00–09 precisam apenas de internet (leem recortes do BedMachine e do MEaSUREs sob demanda). As Aulas 15–23 não dependem do ATL06: usam dados sintéticos e, nas Aulas 15, 17, 21 e 23, recortes do BedMachine e do MEaSUREs lidos sob demanda. As Aulas 10–14 precisam de uma conta gratuita no [Earthdata Login](https://urs.earthdata.nasa.gov): na primeira execução, `earthaccess.login()` pede usuário e senha e pode gravá-los num `.netrc`.

A Aula 11 baixa as ~30 passagens da trilha 0698 sobre a Thwaites, **uma de cada vez**: cada arquivo `.h5` é aberto, as variáveis necessárias são extraídas para um Parquet leve em `dados/`, e o `.h5` é apagado num bloco `try/finally`. Nenhum arquivo bruto permanece em disco. As Aulas 12–14 leem os arquivos gerados.

## Dados

| Conjunto | Uso | Acesso |
|---|---|---|
| BedMachine Antarctica (Morlighem et al., 2020), cópia de 2019 | geometria, máscara, espessura | Zarr público do LDEO |
| MEaSUREs InSAR Antarctic Ice Velocity v2 (Rignot, Mouginot & Scheuchl) | velocidade | Zarr público do LDEO |
| ICESat-2 ATL06 versão 007 (Smith et al., 2019) | elevação | NSIDC via `earthaccess` |

As versões das cópias em Zarr são mais antigas do que as distribuídas hoje pelo NSIDC; isso é discutido nas aulas onde importa.

## Licença

Código sob MIT; texto e figuras sob CC-BY-4.0. Ver [LICENSE](LICENSE) e [CITATION.cff](CITATION.cff).
