# Ementa

- **Nível:** graduação avançada (Geologia, Geofísica, Física, Engenharia Ambiental, Oceanografia) e pós-graduação.
- **Carga horária sugerida:** 60 h (15 semanas, 4 h por semana: 2 h de teoria e 2 h de prática com os notebooks).
- **Pré-requisitos:** cálculo em várias variáveis, noções de equações diferenciais, estatística básica e Python introdutório (`numpy`, `matplotlib`).

## Conteúdo

Geometria e vocabulário de mantos de gelo. Balanço de massa superficial e basal; equação de continuidade integrada na vertical nas formas Euleriana e Lagrangiana. Medição de velocidade do gelo e descarga. Tensor de tensões, tensão desviadora e tensão motriz. Taxa de deformação, lei de Glen e dependência com a temperatura. Aproximação de gelo raso, perfil de Vialov, deslizamento basal e aproximação de plataforma fina. Equilíbrio hidrostático, altura acima da flutuação, flexão por maré, buttressing e instabilidade do manto de gelo marinho. Derretimento basal: oceanografia do Mar de Amundsen, ponto de fusão sob pressão, parametrizações e estimativa por conservação de massa. Altimetria a laser contadora de fótons (ICESat-2/ATLAS), produtos ATL03/06/11/15. Acesso a dados da NASA, estrutura HDF5, valores de preenchimento e controle de qualidade. Referenciais verticais e correções de maré e atmosféricas, verificadas empiricamente. Taxa de mudança de elevação por trilhas repetidas com correção de inclinação; incerteza por jackknife; sazonalidade. Conversão de elevação em massa e nível do mar: extrapolação espacial, densidade, firn, GIA e correlação espacial dos erros. Derretimento basal com altimetria.

Módulo avançado (Aulas 15–23): diferenças finitas, amplificação de ruído por derivadas, suavização e estabilidade de esquemas explícitos; integração de trajetórias; regressão robusta (MAD, M-estimadores, IRLS); autocorrelação, número efetivo de observações, semivariograma e krigagem; propagação de incertezas, Monte Carlo, erros comuns, jackknife e bootstrap por grupos e por blocos; testes pareados, poder estatístico, permutação, controle da taxa de falsas descobertas, efeitos fixos e concordância de Bland–Altman; Theil–Sen, ajuste não linear, datas de quebra, regressão logística e critérios de informação. Fraturas: deformações principais, tensão de von Mises, modelo de Nye e mecânica linear elástica da fratura; detecção de fendas em perfis de fótons; espalhamento livre, número de buttressing, força frontal, mélange e encalhe de fragmentos.

## Cronograma sugerido

| Semana | Aula | Atividade |
|---:|---|---|
| 1 | 00 Introdução | configuração do ambiente; Exercícios 0.1–0.3 |
| 2 | 01 Mantos de gelo | Exercícios 1.1–1.4 |
| 3 | 02 Conservação de massa | Exercícios 2.1–2.4 |
| 4 | 03 Velocidade do gelo | Exercícios 3.1–3.4 |
| 5 | 04 Tensão motriz | Exercícios 4.1–4.5 |
| 6 | 05 Reologia | Exercícios 5.1–5.4 |
| 7 | 06 Gelo raso | Exercícios 6.1–6.4; **prova 1 (Aulas 01–06)** |
| 8 | 07 Gelo flutuante e MISI | Exercícios 7.1–7.4 |
| 9 | 08 Derretimento basal | Exercícios 8.1–8.5 |
| 10 | 09 Como o ICESat-2 mede | Exercícios 9.1–9.4 |
| 11 | 10 Obter e ler ATL06 | Exercícios 10.1–10.4 |
| 12 | 11 Correções | Exercícios 11.1–11.4 |
| 13 | 12 Mudança de elevação | Exercícios 12.1–12.5 |
| 14 | 13 Massa e nível do mar | Exercícios 13.1–13.4 |
| 15 | 14 Derretimento basal com ICESat-2 | Exercícios 14.1–14.4; **entrega do projeto final** |

### Módulo avançado (segundo semestre ou disciplina optativa, 9 semanas)

| Semana | Aula | Atividade |
|---:|---|---|
| 1 | 15 Derivadas e estabilidade numérica | Exercícios 15.1–15.6 |
| 2 | 16 Regressão robusta | Exercícios 16.1–16.6 |
| 3 | 17 Dependência e krigagem | Exercícios 17.1–17.6 |
| 4 | 18 Propagação e reamostragem | Exercícios 18.1–18.6 |
| 5 | 19 Testes e comparações | Exercícios 19.1–19.6 |
| 6 | 20 Tendências, quebras e limiares | Exercícios 20.1–20.6; **prova (Aulas 15–20)** |
| 7 | 21 Fraturas e tensão de von Mises | Exercícios 21.1–21.5 |
| 8 | 22 Detectar fendas com ICESat-2 | Exercícios 22.1–22.6 |
| 9 | 23 Frente, mélange e fragmentos | Exercícios 23.1–23.5; **entrega do projeto** |

O projeto do módulo avançado pode refazer uma análise das Partes III e IV substituindo cada escolha estatística pela alternativa vista nas Aulas 16–20 (por exemplo, L1 no lugar do corte de 3σ, bootstrap por passagem no lugar do erro formal) e mostrar quanto o resultado muda.

**Projeto final sugerido:** repetir as Aulas 10–14 para outra geleira do Mar de Amundsen (Pine Island, Smith, Pope ou Kohler) ou para várias trilhas da Thwaites, com um relatório que declare cada escolha metodológica, o teste usado para justificá-la e o orçamento de incerteza.

## Avaliação sugerida

| Componente | Peso |
|---|---:|
| Exercícios das aulas (notebooks entregues executados) | 40% |
| Prova sobre a teoria das Aulas 01–08 | 25% |
| Projeto final (notebook executável + apresentação) | 35% |

## Bibliografia

**Livros**
- Cuffey, K. M. & Paterson, W. S. B. (2010). *The Physics of Glaciers*, 4ª ed. Academic Press.
- van der Veen, C. J. (2013). *Fundamentals of Glacier Dynamics*, 2ª ed. CRC Press.
- Kingslake, J. et al. *The Glaciology Data Analysis and Modeling book*. https://ldeo-glaciology.github.io/glaciology-intro-book/

**Dinâmica e geometria**
- Glen, J. W. (1955). The creep of polycrystalline ice. *Proc. R. Soc. A* 228, 519–538.
- Kamb, B. & Echelmeyer, K. A. (1986). Stress-gradient coupling in glacier flow. *J. Glaciol.* 32, 267–284.
- MacAyeal, D. R. (1989). Large-scale ice flow over a viscous basal sediment. *JGR* 94, 4071–4087.
- Schoof, C. (2007). Ice sheet grounding line dynamics. *JGR* 112, F03S28. doi:10.1029/2006JF000664
- Gudmundsson, G. H. et al. (2012). The stability of grounding lines on retrograde slopes. *The Cryosphere* 6, 1497–1505.
- Pattyn, F. et al. (2012). Results of the Marine Ice Sheet Model Intercomparison Project, MISMIP. *The Cryosphere* 6, 573–588.
- Morlighem, M. et al. (2020). Deep glacial troughs and stabilizing ridges unveiled beneath the margins of the Antarctic ice sheet. *Nat. Geosci.* 13, 132–137.
- Rignot, E., Mouginot, J. & Scheuchl, B. (2011). Ice flow of the Antarctic Ice Sheet. *Science* 333, 1427–1430.

**Zona de aterramento e oceano**
- Holdsworth, G. (1969). Flexure of a floating ice tongue. *J. Glaciol.* 8, 385–397.
- Vaughan, D. G. (1995). Tidal flexure at ice shelf margins. *JGR* 100, 6213–6224.
- Holland, D. M. & Jenkins, A. (1999). Modeling thermodynamic ice–ocean interactions at the base of an ice shelf. *J. Phys. Oceanogr.* 29, 1787–1800.
- Jenkins, A. et al. (2018). West Antarctic Ice Sheet retreat in the Amundsen Sea driven by decadal oceanic variability. *Nat. Geosci.* 11, 733–738.
- Rignot, E. et al. (2013). Ice-shelf melting around Antarctica. *Science* 341, 266–270.

**Estatística e métodos numéricos**
- Huber, P. J. & Ronchetti, E. M. (2009). *Robust Statistics*, 2ª ed. Wiley.
- Efron, B. & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman & Hall.
- Wilks, D. S. (2011). *Statistical Methods in the Atmospheric Sciences*, 3ª ed. Academic Press.
- Cressie, N. (1993). *Statistics for Spatial Data*. Wiley.
- Benjamini, Y. & Hochberg, Y. (1995). Controlling the false discovery rate. *J. R. Stat. Soc. B* 57, 289–300.
- Bland, J. M. & Altman, D. G. (1986). Statistical methods for assessing agreement between two methods of clinical measurement. *Lancet* 327, 307–310.
- Sen, P. K. (1968). Estimates of the regression coefficient based on Kendall's tau. *J. Am. Stat. Assoc.* 63, 1379–1389.

**Fraturas, frente e mélange**
- Nye, J. F. (1957). The distribution of stress and velocity in glaciers and ice-sheets. *Proc. R. Soc. A* 239, 113–133.
- Weertman, J. (1957). Deformation of floating ice shelves. *J. Glaciol.* 3, 38–42.
- van der Veen, C. J. (1998). Fracture mechanics approach to penetration of surface crevasses on glaciers. *Cold Reg. Sci. Technol.* 27, 31–47.
- Morlighem, M. et al. (2016). Modeling of Store Gletscher's calving dynamics, West Greenland, in response to ocean thermal forcing. *Geophys. Res. Lett.* 43, 2659–2666.
- Gudmundsson, G. H. (2013). Ice-shelf buttressing and the stability of marine ice sheets. *The Cryosphere* 7, 647–655.
- Fürst, J. J. et al. (2016). The safety band of Antarctic ice shelves. *Nat. Clim. Change* 6, 479–482.
- Robel, A. A. (2017). Thinning sea ice weakens buttressing force of iceberg mélange and promotes calving. *Nat. Commun.* 8, 14596.

**ICESat-2 e mudança de massa**
- Markus, T. et al. (2017). The Ice, Cloud, and land Elevation Satellite-2 (ICESat-2). *Remote Sens. Environ.* 190, 260–273.
- Smith, B. et al. (2019). Land ice height-retrieval algorithm for NASA's ICESat-2 photon-counting laser altimeter. *Remote Sens. Environ.* 233, 111352.
- Smith, B. et al. (2020). Pervasive ice sheet mass loss reflects competing ocean and atmosphere processes. *Science* 368, 1239–1242.
- Adusumilli, S. et al. (2020). Interannual variations in meltwater input to the Southern Ocean from Antarctic ice shelves. *Nat. Geosci.* 13, 616–620.
- Moholdt, G. et al. (2014). Ice-shelf basal melting derived from CryoSat-2 and ICESat. *JGR Earth Surf.* 119, 2361–2380.
- Paolo, F. S. et al. (2023). Widespread slowdown in thinning rates of West Antarctic ice shelves. *The Cryosphere* 17, 3409–3433.
- Barletta, V. R. et al. (2018). Observed rapid bedrock uplift in Amundsen Sea Embayment promotes ice-sheet stability. *Science* 360, 1335–1339.
