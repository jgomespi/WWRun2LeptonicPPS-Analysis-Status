# WW Run 2 Leptonic PPS — Analysis Status

[Public dashboard](https://jgomespi.github.io/WWRun2LeptonicPPS-Analysis-Status/) · [Guia para quem está começando no CMS](#primeiros-passos) · [Eight-week handover](#oito-semanas)

**30 December 2026 · Phase 5 of 7 in progress · Blinded analysis**

The 2018 blinded model is the reference for comparison. The team is checking the 2017 statistical model, signal provenance and how detector uncertainties propagate through the kinematic fit. The next steps are to finish the 2017 checks, test the combination with 2018 and validate 2016 before combining all periods. The observed signal region remains closed.

| Phase | Status | What this stage delivers |
|---|---|---|
| 1. Reproducible workflow | Complete | Data processing in manageable batches with a record of each input |
| 2. 2018 nominal analysis | Complete | Baseline event reconstruction and control checks |
| 3. 2018 kinematic reconstruction | Complete | A tested way to compare central and forward measurements |
| 4. 2018 blinded model | Complete | A reviewed technical reference for the other years |
| 5. Remaining years | **In progress** | Independent checks for 2017 and 2016, including signal provenance |
| 6. Run 2 combination | Planned | One model with a justified treatment of uncertainties shared across years |
| 7. Review and observed result | Awaiting approval | A frozen analysis, explicit permission to unblind and final checks |

Each row represents a milestone. The remaining rows can take very different amounts of time. The schedule below is for training a new analyst.

<a id="primeiros-passos"></a>

## Primeiros passos de um mestrando no CMS

Seu primeiro objetivo é explicar um gráfico de controle. Você terá conseguido quando souber dizer o que foi medido, o que foi simulado, quais eventos entraram e como outra pessoa pode reproduzir a figura.

### 1. Desenhe o processo no seu caderno

Escreva **p p → p + W⁺W⁻ + p**. Cada próton emite um fóton. Os dois fótons podem produzir um par de bósons W. No canal leptônico, cada W decai em um lépton carregado e um neutrino. Procuramos eventos com elétrons ou múons. Os prótons podem continuar quase na direção do feixe, tendo perdido parte da energia.

- O detector central do **CMS** mede os léptons. Os neutrinos escapam e contribuem para o desequilíbrio de momento no plano transversal ao feixe.
- O **PPS**, sigla de *Precision Proton Spectrometer*, mede os prótons que saem próximos ao feixe. Suas perdas de energia ajudam a estimar a massa do sistema central.
- Pode haver outras colisões no mesmo cruzamento dos feixes. Esse efeito se chama *pileup*. Um próton de outra colisão pode ser associado por engano aos léptons.

**Exercício.** Explique ao orientador por que encontrar dois léptons e dois prótons ainda deixa dúvidas sobre a origem do evento. Confira o desenho com a [introdução do CMS ao PPS](https://cms.cern/node/2101).

### 2. Prepare seu acesso com o orientador

1. Confirme se sua própria conta CERN permite entrar no serviço de computação do grupo. **LXPLUS** é o ambiente remoto onde você trabalha. **EOS** é o armazenamento onde ficam os arquivos.
2. Peça o endereço do projeto privado, a linha de desenvolvimento ativa (*branch*), o ambiente de software e acesso de leitura aos resultados autorizados. Use sua própria conta. Guarde credenciais fora do Git.
3. No projeto privado, siga a seção de entrada para novos alunos. Identifique a versão do código (*commit*) e o último relatório aceito. Mostre os dois ao responsável antes da primeira execução.
4. Se faltar uma permissão ou arquivo, anote o serviço, a ação e o erro. Envie esses detalhes pelo canal interno, sem credenciais. A equipe pode recuperar o acesso sem repetir a produção.

Esta página pública acompanha o progresso. O código de análise, as instruções operacionais, os dados e os resultados internos ficam no ambiente restrito do grupo.

### 3. Aprenda a ler um histograma

Peça ao responsável uma figura interna já validada em uma **região de controle**. Ela seleciona eventos úteis para estudar um fundo, isto é, outro processo que pode imitar o sinal procurado.

1. Leia o título e a legenda. Anote o ano, o tipo de par de léptons, a variável do eixo horizontal e sua unidade.
2. Escolha um intervalo do eixo horizontal, chamado *bin*. Confira o que o eixo vertical representa. Uma contagem por intervalo e uma densidade por unidade têm interpretações diferentes.
3. Identifique os pontos dos dados e as contribuições da simulação de Monte Carlo (**MC**). Os eventos simulados recebem pesos, por isso uma previsão pode ser fracionária.
4. Se houver um painel **Dados/MC**, a razão vale um quando a contagem coincide com a previsão. Com previsão zero, a divisão fica indefinida. Leia a legenda da faixa de incerteza antes de tirar conclusões.
5. Compare o total e a forma da distribuição. Anote em qual intervalo aparece a maior diferença e proponha uma verificação. Uma discrepância sozinha não identifica sua causa.

### 4. Entenda por que a análise está cega

A **região de sinal** reúne eventos compatíveis com o processo procurado. Durante o desenvolvimento, os dados observados dessa região ficam fechados. Uma amostra **Asimov** representa a previsão do modelo e permite testar o método sem olhar o resultado observado.

Um **ajuste cinemático** testa a compatibilidade das medidas de um evento. Um **ajuste estatístico** compara distribuições e estima parâmetros. No segundo caso, *prefit* significa antes do ajuste e *postfit* depois dele. Pergunte sempre qual conjunto de dados entrou no ajuste. Um gráfico ajustado a uma previsão Asimov não mede concordância com dados reais.

Leia a [introdução ao Combine](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/main/what_combine_does/introduction/) depois de dominar o gráfico de controle. Comece identificando o parâmetro de interesse e uma fonte de incerteza que possa alterar a previsão.

### 5. Faça a primeira reprodução acompanhada

Use o roteiro privado para testar o ambiente e reproduzir uma figura de controle a partir de histogramas já verificados. Use apenas simulações de sinal produzidas centralmente pelo CMS. Se a origem de um arquivo for incerta, pare e peça a referência ao responsável.

Registre no caderno interno a pergunta física, a versão do código, a origem dos histogramas, o comando, a figura e o que concluiu. Compare o conteúdo de um bin e a soma dos bins com a referência. Se algo divergir, preserve as duas versões. Um teste de software bem-sucedido não basta para aprovar uma conclusão de física.

### Como testar uma incerteza no ajuste

O ajuste cinemático estima grandezas que não medimos diretamente, como os momentos dos neutrinos. O ajuste estatístico usa distribuições de muitos eventos para testar uma hipótese de sinal. São etapas diferentes.

Para entender uma variação sistemática, imagine que você mudou apenas a incerteza da medida de um próton. Repita o cálculo com o mesmo evento e as mesmas condições iniciais. Verifique quais entradas mudaram. Outras grandezas podem mudar **como consequência** do novo ajuste. Se outra entrada mudou antes do cálculo, investigue isso primeiro.

No exercício com o orientador, faça uma tabela com a entrada que você variou, o que manteve fixo e o efeito sobre o resultado. Comece com eventos de teste. Os sinais usados na análise precisam ter origem central CMS demonstrada.

<a id="oito-semanas"></a>

## Roteiro de oito semanas

| Semana | Faça com o responsável | Entrega que demonstra autonomia |
|---|---|---|
| 1 | Desenhe o processo, obtenha os acessos e localize a versão ativa | Entre com sua conta e explique o papel do PPS |
| 2 | Leia uma figura e siga o exemplo de reprodução | Mostre a figura e confira um bin |
| 3 | Siga o caminho de um evento simulado até o histograma | Explique a seleção, o peso e a origem da amostra |
| 4 | Compare um fundo antes e depois de uma variação | Separe mudança de normalização de mudança de forma |
| 5 | Estude os dois tipos de ajuste | Identifique o que está fixo, o que varia e o que continua cego |
| 6 | Leia um relatório aceito e um que exigiu investigação | Justifique qual etapa pode continuar |
| 7 | Reproduza o exercício em uma sessão nova, sem instruções orais | Entregue uma página para outro aluno seguir |
| 8 | Conduza uma reunião curta de passagem | Demonstre a reprodução, explique a pendência atual e proponha a próxima verificação |

Se só houver uma hora com o analista anterior, use-a para entrar com sua conta, encontrar uma figura, conferir a origem dela e explicar o que faria se a reprodução falhasse.

## Public updates

The maintainer updates this README and the dashboard together when a milestone or the current focus changes. Keep public updates at the level of progress and introductory teaching. Keep operational details, dataset inventories, code, internal plots, numbers and review material in the restricted project. Do not post analysis output in public issues.
