<div align="center">

# 🚦 Laboratório de Semáforos Inteligentes

**Um cruzamento 3D para comparar decisões, aprender redes neurais e observar o trânsito.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-222222?logo=threedotjs&logoColor=white)
![Prolog](https://img.shields.io/badge/SWI--Prolog-L%C3%B3gica-B33B2E)

[Trabalhos AV2](#trabalhos-da-av2) · [Desempenho](#desempenho-medido) · [Paradigmas](#paradigmas-do-imperativo-à-orientação-a-objetos) · [Redes neurais](#redes-neurais-perceptron-e-adaline) · [Executar](#executar-localmente) · [Apresentação](docs/apresentacao/README.md) · [Entregas das disciplinas](docs/entregas.md)

</div>

![Laboratório atual: cruzamento curvo, veículos, pedestres e painéis translúcidos](docs/imagens/simulacao.png)

O laboratório simula veículos e pedestres em um cruzamento com duas faixas por sentido. O motor Python mantém o relógio, as filas, os sinais e as métricas. O navegador apresenta uma cena 3D em tela cheia, com controles de demanda, pedestres e velocidade de 1× a 24×.

**O modo Automático é o destaque da demonstração de desempenho:** obteve a menor espera média e a menor fila média nos três cenários avaliados. Os modos Regras e Rede neural permitem estudar como diferentes representações e critérios produzem decisões.

## Trabalhos da AV2

Este repositório reúne as entregas da AV2 de duas disciplinas. As duas usam o mesmo laboratório, mas cada uma tem sua entrega principal:

| Disciplina | O que o professor pediu | Onde está no projeto | Seminário (10 min) |
| --- | --- | --- | --- |
| **Paradigmas de Programação** | Partir de um código imperativo, analisá-lo e propor uma versão orientada a objetos, explicando classes, responsabilidades, relações e o que mudou | [imperativo.py](controladores/imperativo.py) → [orientado_objetos.py](controladores/orientado_objetos.py), com a análise em [Do imperativo à OO](docs/apresentacao/imperativo_para_oo.md) | [Roteiro de falas (PDF)](docs/apresentacao/roteiros/roteiro_paradigmas_falas.pdf) |
| **Redes Neurais Artificiais** | Implementar Perceptron e Adaline só com NumPy e Matplotlib, treinar para reproduzir um cálculo e comparar o aprendizado | [Notebook AND](experimento_neural/and_perceptron_adaline.ipynb), com estudos da taxa η e do cálculo `y = 2x₁ + 3x₂ − 1` | [Roteiro de falas (PDF)](docs/apresentacao/roteiros/roteiro_redes_neurais_falas.pdf) |

**Grupo:** Caio Simões, José Antônio e Pedro Garcia apresentam os dois seminários juntos. Caio apresenta os slides 1 a 4, José Antônio os slides 5 a 7 e Pedro os slides 8 a 11. As trocas acontecem em 3:20 e 6:40. O professor de Redes Neurais autorizou o trio, embora o enunciado preveja trabalho individual ou em dupla.

O [índice das entregas](docs/entregas.md) liga cada item dos enunciados ao arquivo, à célula do notebook ou ao teste correspondente. As versões OO e imperativa tomam sempre a mesma decisão (16 casos, 500 estados aleatórios e uma execução completa em [test_paradigmas.py](tests/test_paradigmas.py)), e a mudança não alterou o desempenho do trânsito: os 45 ensaios continuaram idênticos.

## Automático: controle orientado ao fluxo

Para demonstrar o controle aplicado, abra **Escolher controle dos sinais → Automático → Ativar automático**. O sistema inicia em Regras com tempos fixos; a ativação é explícita, e o aviso **Controle** identifica o modo em uso.

O Automático considera participantes próximos, aproximações, espera e continuidade do verde. Sua prioridade é:

1. Atender a emergência solicitada mais antiga.
2. Priorizar uma fase com espera acumulada de pelo menos 60 segundos.
3. Comparar as fases pela pontuação abaixo.

```text
pontuação = participantes próximos
          + 0,2 × participantes em aproximação
          + maior espera / 6
          + bônus de continuidade
```

O bônus vale **7** quando a fase já está verde e ainda tem participantes próximos. A estimativa de proximidade usa um horizonte de **6 segundos**. Isso favorece o escoamento de uma corrente antes de trocar o atendimento.

O verde tem mínimo de **3 segundos** e pode continuar enquanto a decisão favorecer a fase atual. Uma troca respeita **3 segundos de amarelo**, pelo menos **1 segundo de liberação** e a conclusão dos movimentos conflitantes já autorizados.

Essa política é uma heurística explícita em [motor_python/transito.py](motor_python/transito.py). Ela funciona sem consultar os pesos neurais. A eficácia observada vem da combinação de critérios de atendimento, continuidade e verde variável.

## Desempenho medido

![Comparação da espera acumulada por participante solicitado nos três cenários](docs/imagens/desempenho.png)

**45 execuções independentes:** 3 cenários × 3 sementes × 5 políticas, com 240 segundos simulados por execução. Resultados atualizados em **30/09/2026**, com pedestres a **1,7 unidade/s**.

Espera acumulada por participante solicitado, em segundos; **menor é melhor**:

| Cenário | Tempos fixos | Imperativo | Perceptron | Adaline | Automático | Redução do Automático¹ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fluxo desbalanceado | 25,63 | 15,85 | 9,95 | 10,26 | **8,89** | **43,9%** |
| Fluxo equilibrado | 13,49 | 11,90 | 12,18 | 12,41 | **10,48** | **12,0%** |
| Inversão de fluxo | 20,22 | 12,70 | 9,31 | 8,46 | **7,88** | **37,9%** |

¹ Em relação ao imperativo, que representa a política comum dos quatro paradigmas. Médias das sementes 42, 73 e 101; percentuais calculados antes do arredondamento.

A medida inclui espera de concluídos, ativos e pendentes até o fim do ensaio. Ela não estima a espera futura dos participantes restantes e difere da média dos concluídos exibida no painel principal.

O Automático liderou **espera e fila médias** nesses ensaios. Não liderou todas as medidas: no fluxo equilibrado, por exemplo, o imperativo concluiu em média 308 participantes, contra 304,3 do Automático. Por isso, o [relatório completo](experimento_transito/relatorio.md) também mostra concluídos, remanescentes e emergências. Os resultados descrevem estes cenários sintéticos, sem estabelecer um ótimo para qualquer trânsito.

<details>
<summary><strong>Configuração e reprodução dos ensaios</strong></summary>

- **Desbalanceado:** 36 carros/min por origem em N/S e 6 em L/O.
- **Equilibrado:** 22 carros/min por origem.
- **Inversão:** começa em 36/6 e troca as taxas aos 120 s.
- **Todos:** 0,3 ambulância/min por origem e 1 pedestre/min por travessia; motos e ônibus com taxa zero.
- O programa verifica conflitos a cada passo e igualdade da quantidade solicitada entre políticas para cada cenário/semente.

Na raiz do projeto:

```bash
.venv/bin/python experimento_transito/comparar.py --segundos 240 --sementes 42 73 101
.venv/bin/python experimento_transito/relatorio.py
```

Os comandos atualizam os resultados, o relatório e a cópia consultada pela interface. Para um ensaio separado, use `--saida /tmp/ensaio-transito.json` no primeiro comando.

[Dados individuais](experimento_transito/resultados.json) · [Metodologia](experimento_transito/README.md) · [Registro de verificação](docs/verificacao.md)

</details>

## Paradigmas: do imperativo à orientação a objetos

O problema é **escolher a próxima fase de atendimento**. O trabalho parte da solução imperativa em [imperativo.py](controladores/imperativo.py) e a reorganiza em orientação a objetos em [orientado_objetos.py](controladores/orientado_objetos.py). A análise completa, com classes, responsabilidades, diagrama de relações, o que mudou e por quê, está em **[Do imperativo à orientação a objetos](docs/apresentacao/imperativo_para_oo.md)**.

Como complemento, a mesma política também foi escrita nos paradigmas funcional e lógico. As quatro implementações recebem o mesmo estado imutável e devolvem uma proposta: `manter`, `transicionar` ou `aguardar`.

A política `prioridades_demanda_v1` considera emergência, espera acima do limite, prioridade opcional de ônibus e maior demanda. Os desempates são determinísticos. A máquina semafórica compartilhada valida os tempos e as ocupações antes de executar qualquer proposta.

| Paradigma | Como organiza a solução | Onde facilita | Onde exige cuidado | Código |
| --- | --- | --- | --- | --- |
| **Imperativo** | Laços percorrem pedidos; variáveis acumulam quantidade e antiguidade; condicionais escolhem a prioridade | Seguir a decisão passo a passo | Manter acumuladores e ramos coerentes ao acrescentar regras | [imperativo.py](controladores/imperativo.py) |
| **Orientado a objetos** | Objetos representam demanda, regras e política de seleção | Separar responsabilidades e localizar cada regra | Mais classes e chamadas indiretas para uma política pequena | [orientado_objetos.py](controladores/orientado_objetos.py) |
| **Funcional** | Funções puras filtram, transformam e selecionam dados imutáveis | Testar decisões isoladas e compor transformações | Ler expressões compostas e acompanhar as chaves de seleção | [funcional.py](controladores/funcional.py) |
| **Lógico** | Fatos de precedência e predicados descrevem condições e relações em Prolog | Expressar elegibilidade, conflitos e prioridades como regras | Entender ordem das cláusulas, cortes e comunicação entre processos | [logico.pl](controladores/logico.pl) |

No OO, `DemandaDaFase` encapsula os pedidos de cada fase, as subclasses da classe abstrata `Regra` implementam as prioridades e `PoliticaPrioridades` as aplica na ordem recebida. No funcional, `avaliar_fase` e `decidir` fazem os cálculos; a classe existente serve apenas de adaptador. No lógico, a decisão é calculada em Prolog: o [adaptador Python](controladores/adaptador_prolog.py) transporta o estado e valida a resposta.

**Exemplo comum:** uma ambulância com emergência solicitada em L/O tem precedência sobre uma fila comum maior em N/S. Todas as implementações devem propor o mesmo destino. Uma travessia conflitante em andamento continua protegida pelo motor.

Os [testes de paradigmas](tests/test_paradigmas.py) comparam prioridades, empates, 500 estados aleatórios e execuções completas. Essa equivalência permite discutir organização e manutenção do código sem atribuir diferenças de trânsito à sintaxe do paradigma. A referência **Tempos fixos** usa outra política e fica em [controle.py](motor_python/controle.py).

### Por que cada paradigma se adapta de um jeito?

A seleção de uma fase pode ser tratada como transformação de um estado em uma proposta. Isso favorece funções puras e consultas lógicas: a mesma entrada pode ser verificada sem mover nenhum participante. Já a evolução do cruzamento envolve relógio, filas e efeitos ordenados, que o motor coordena de forma imperativa e orientada a objetos. Essa divisão permite comparar a decisão sem duplicar toda a simulação.

| Mudança no problema | Imperativo | Orientado a objetos | Funcional | Lógico |
| --- | --- | --- | --- | --- |
| Acrescentar uma prioridade | Novo ramo e, se necessário, acumulador | Nova subclasse de `Regra` na tupla da política | Nova condição e chave de seleção | Nova cláusula e fato de precedência |
| Explicar por que uma fase venceu | Acompanhar variáveis e comparações | Acompanhar demanda, regra e selecionador | Examinar os valores de cada transformação | Acompanhar predicados e a chave ordenada |
| Preservar equivalência | Conferir os ramos e desempates | Conferir ordem das regras e contratos | Conferir composição e ausência de efeitos | Conferir ordem das cláusulas, cortes e desempates |

O imperativo é direto para esta política curta, mas suas variáveis ficam mais difíceis de acompanhar quando surgem muitas regras. O OO facilita localizar responsabilidades, com o custo de mais estrutura. O funcional torna a decisão fácil de testar, mas expressões compostas podem ficar densas. O lógico descreve bem relações e restrições, enquanto o transporte entre processos e o controle de falhas exigem trabalho adicional.

A escolha do paradigma não muda, por si só, a eficiência do trânsito: aqui as quatro versões seguem a mesma política. Os ganhos do **Automático** vêm de outra política de atendimento e de seus tempos variáveis, e não de uma superioridade automática de um estilo de programação.

[Do imperativo à OO](docs/apresentacao/imperativo_para_oo.md) · [Contrato e desempates](controladores/README.md) · [Comparação com funcional e lógico](docs/apresentacao/paradigmas.md)

## Redes neurais: Perceptron e Adaline

O projeto implementa manualmente dois neurônios artificiais clássicos, com **NumPy e Matplotlib**. O exercício acadêmico aprende a porta AND; uma extensão separada aprende preferências entre fases de trânsito.

### 1. Experimento obrigatório: AND bipolar

Entradas binárias e saída desejada bipolar:

| x₁ | x₂ | d |
| ---: | ---: | ---: |
| 0 | 0 | −1 |
| 0 | 1 | −1 |
| 1 | 0 | −1 |
| 1 | 1 | +1 |

O vetor é `x = [1, x₁, x₂]`, com o bias associado a `w₀`. A soma linear é `u = w·x`. Na predição, `sinal(u)` retorna +1 quando `u ≥ 0` e −1 nos demais casos.

| Aspecto | Perceptron | Adaline |
| --- | --- | --- |
| Erro usado na atualização | `d − y`, após o sinal | `d − u`, antes do sinal |
| Regra implementada | `w ← w + η(d − y)x` | `w ← w + η(d − u)x` |
| O que acompanha por época | Quantidade de classificações erradas | Soma dos erros quadráticos: `SSE = Σ(d − u)²` |
| Quando uma amostra já está na classe correta | Não corrige os pesos | Ainda pode corrigir o erro linear |
| Parada | Época inteira sem erros, ou limite | Variação absoluta de SSE abaixo de `10⁻⁶`, ou limite |
| Resultado obtido | **4 épocas; 4/4 acertos** | **100 épocas; 4/4 acertos** |

Ambos começam com pesos zero, taxa **η = 0,1**, mesma ordem de amostras e limite de **100 épocas**. No Adaline, o SSE é recalculado com os pesos finais de cada época. O sinal participa apenas da predição.

![Curvas de aprendizado da AND: erros do Perceptron e SSE do Adaline](experimento_neural/artefatos/curvas_aprendizado.png)

O Adaline terminou pelo limite de épocas: SSE final de aproximadamente **1,01822337** e última variação de **0,0000206593**, acima da tolerância. Acertar as quatro classes não significa zerar o erro linear. As atualizações por amostra também não garantem queda monotônica do SSE; o histórico registra 55 aumentos entre épocas.

A AND é linearmente separável para classificação, mas seus quatro alvos bipolares não podem ser reproduzidos exatamente por uma única função afim. Ajustar `(0,0)`, `(1,0)` e `(0,1)` para −1 exigiria `w₀ = −1` e `w₁ = w₂ = 0`, o que também daria −1 em `(1,1)`. Assim, pode haver separação correta das classes e, ao mesmo tempo, erro quadrático residual no Adaline.

A fronteira de decisão de ambos é `w₀ + w₁x₁ + w₂x₂ = 0`. Os [pesos exportados](pesos_neurais.json) preservam a precisão completa: no Perceptron, uma entrada ficou muito próxima da fronteira, e arredondar o bias pode mudar sua classificação.

O [notebook](experimento_neural/and_perceptron_adaline.ipynb) reúne treinamento, métricas por época, tabela de pesos, retas, comparação e predição interativa com tratamento de entradas inválidas. Dois estudos complementares mostram o efeito da taxa η no Adaline (com η = 0,01 o SSE cai em todas as épocas e chega a 1,0001, perto do mínimo teórico 1) e o Adaline reproduzindo o cálculo `y = 2x₁ + 3x₂ − 1`, com pesos aprendidos ≈ [−1, 2, 3]. No laboratório, **Regras → Para estudar: lógica AND** usa pedido de atendimento e admissibilidade como entradas; os modelos reproduzem a conjunção que define elegibilidade.

#### Pesos finais e retas de decisão

| Modelo | w₀ (bias) | w₁ | w₂ | Épocas | Reta de decisão, com coeficientes arredondados |
| --- | ---: | ---: | ---: | ---: | --- |
| Perceptron | −0,400000 | 0,400000 | 0,200000 | 4 | `−0,400000 + 0,400000·x₁ + 0,200000·x₂ = 0` |
| Adaline | −1,553960 | 1,109961 | 1,054341 | 100 | `−1,553960 + 1,109961·x₁ + 1,054341·x₂ = 0` |

Os coeficientes acima usam seis casas para leitura. Para reproduzir as predições, use os [pesos completos](pesos_neurais.json), especialmente o bias do Perceptron `−0.4000000000000001`.

![Retas de decisão aprendidas para as quatro combinações da AND](experimento_neural/artefatos/retas_decisao.png)

<details>
<summary><strong>Tabela exportada pelo notebook e versões para apresentação</strong></summary>

![Tabela de pesos finais, épocas e equações das retas de decisão](experimento_neural/artefatos/tabela_pesos.png)

As figuras estão disponíveis em PNG e SVG: [curvas](experimento_neural/artefatos/curvas_aprendizado.svg), [tabela](experimento_neural/artefatos/tabela_pesos.svg) e [retas](experimento_neural/artefatos/retas_decisao.svg).

</details>

#### Comparação pedida no trabalho — 13 linhas

A resposta abaixo também está no notebook, junto dos cálculos e gráficos.

O Perceptron mede o erro de classificação **depois** de aplicar a função sinal à soma ponderada.<br>
Sua atualização usa $d-y$, enquanto o gráfico conta quantas classificações estão erradas em cada época.<br>
Essa contagem é inteira e muda em saltos quando uma amostra atravessa a fronteira de decisão.<br>
Corrigir uma amostra pode modificar a classificação de outra, causando oscilações entre épocas.<br>
Por isso a curva pode ser irregular, apresentar patamares ou aumentar antes de chegar a zero.<br>
O Adaline mede o resíduo $d-u$ na saída **linear**, antes de qualquer aplicação do sinal.<br>
A regra delta usa a magnitude desse resíduo para ajustar os pesos a cada amostra.<br>
Seu gráfico mostra $SSE=\sum_i(d_i-\mathbf{w}\cdot\mathbf{x}_i)^2$, recalculado ao final da época.<br>
O SSE é uma função quadrática contínua dos pesos, ao contrário da contagem discreta do Perceptron.<br>
Com uma taxa adequada, os ajustes graduais costumam produzir uma curva visualmente mais suave.<br>
Suavidade não garante queda monotônica: atualizações por amostra e taxa fixa podem elevar o SSE.<br>
Nesta execução, o Adaline chega a 100 épocas sem satisfazer $|\Delta SSE|<10^{-6}$, embora acerte a AND.<br>
SSE residual e erro de classificação são distintos; no Adaline, o sinal só entra na predição final.

#### Predição interativa

Na última célula do notebook, `interagir()` solicita `x1` e `x2` e mostra a soma linear e a classe de **ambos os modelos** para o mesmo par de entradas. O laço é compartilhado para facilitar a comparação. Aceita `0`, `1` ou `sair`; entradas inválidas, como texto ou valores fora do domínio, repetem a pergunta sem encerrar o programa.

| Experimente | Resultado esperado |
| --- | --- |
| `x1 = 0`, `x2 = 0` | Perceptron e Adaline retornam −1 |
| `x1 = 1`, `x2 = 1` | Perceptron e Adaline retornam +1 |
| `abc`, `0.5` ou `2` em uma entrada | Mensagem de entrada inválida e nova solicitação |
| `sair` em qualquer entrada | Encerramento do laço |

[Como abrir o notebook](experimento_neural/README.md) · [Localização de cada requisito dos enunciados](docs/entregas.md)

### 2. Extensão: preferência neural no trânsito

A aba **Rede neural** usa outro conjunto de pesos, treinado com 2.400 exemplos sintéticos e avaliado em 1.200 exemplos separados, com semente **20260928**.

```text
x = [1, Δfila_próxima / 20, Δespera / 60, Δaproximações / 20, troca]
u = w·x
saída +1 → prefere a fase candidata
saída −1 → conserva a preferência atual
```

**Emergências prevalecem sobre as duas redes.** Uma ambulância com solicitação de emergência antecipa o encerramento do verde de outra fase, sem aguardar os 3 s mínimos normais. O amarelo de 3 s, a liberação mínima de 1 s e a conclusão das travessias conflitantes continuam obrigatórios. Entre emergências, a mais antiga tem precedência; sua fase é favorecida até a ambulância receber autorização. Veículos à frente precisam escoar: a prioridade não permite atravessar filas ou sinais fechados.

Os alvos de treinamento seguem a preferência sintética `sinal(Δfila + 0,5·Δespera + 0,2·Δaproximação − 0,12·troca)`, usando diferenças já normalizadas. A rede aprende essa preferência supervisionada; não recebe dados de uma cidade nem aprende por reforço.

| Modelo aplicado | Épocas | Acerto no teste sintético |
| --- | ---: | ---: |
| Perceptron | 70 | 100% |
| Adaline | 2 | 93,75% |

<details>
<summary><strong>Curvas do treinamento aplicado ao trânsito</strong></summary>

![Curvas de aprendizado de Perceptron e Adaline no conjunto sintético de preferências de trânsito](experimento_transito/aprendizado.png)

Este gráfico pertence à extensão de trânsito. O gráfico exigido pelo enunciado é o do experimento AND apresentado acima.

</details>

Esses percentuais medem imitação da preferência, enquanto o relatório de trânsito mede espera e atendimento. No cenário equilibrado, por exemplo, as redes aumentaram a espera em **2,3%** e **4,2%** frente ao imperativo. Os modos aplicados usam também verde variável, por isso os ensaios não isolam o efeito do aprendizado.

[Experimento AND](experimento_neural/README.md) · [Treinamento aplicado](experimento_transito/treinar.py) · [Roteiro para apresentar Redes Neurais](docs/apresentacao/redes_neurais.md)

## Arquitetura e execução

```mermaid
flowchart TD
    U[Usuário] --> V[Interface TypeScript e Three.js]
    V -->|Comandos via WebSocket| M[Motor Python e FastAPI]
    M -->|Estado oficial| V
    M --> P{Modo ativo}
    P --> R[Regras: tempos fixos ou quatro paradigmas]
    P --> N[Rede neural: preferência aprendida]
    P --> A[Automático: fila, espera e continuidade]
    R --> G[Validação de tempos e conflitos]
    N --> G
    A --> G
    G --> S[Sinais, movimentos e métricas]
    S --> M
    M --> E[Exportações JSON e CSV]
```

O Python mantém passos de **0,1 segundo simulado**. A aceleração de 1× a 24× altera o agendamento; as regras, as taxas por minuto simulado e os cálculos são preservados. Na execução acelerada, a publicação periódica para a tela fica limitada a 20 estados por segundo real. O ritmo alcançado depende do computador.

Veículos respeitam retenção e distância de seguimento. Pedestres autorizados concluem a travessia mesmo após o fechamento do sinal. O gerador usa chegadas Poisson com semente configurável; desligar uma fonte impede novas chegadas e preserva os pedidos já aceitos.

## Executar localmente

Pré-requisitos: **Python 3.12**, **Node.js ≥ 18.19**, npm e **SWI-Prolog** para o controlador lógico. Comandos para Bash, a partir da raiz do repositório.

**Terminal 1 — motor:**

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r motor_python/requirements.txt
.venv/bin/python -m uvicorn motor_python.main:app --host 127.0.0.1 --port 8000 --workers 1
```

**Terminal 2 — interface:**

```bash
cd cena_3d
npm ci
npm run dev
```

Abra o endereço informado pelo Vite, normalmente **http://127.0.0.1:5173**. A conexão padrão é `ws://127.0.0.1:8000/ws`. Use um worker: cada processo mantém sua própria simulação em memória.

<details>
<summary><strong>Prolog, outra porta e notebook</strong></summary>

Em Debian/Ubuntu, instale e verifique o Prolog:

```bash
sudo apt install swi-prolog-nox
swipl --version
swipl -q -g "use_module(library(mqi)),halt"
```

Sem SWI-Prolog/MQI, os demais controladores permanecem disponíveis. Para outra porta do motor, copie `cena_3d/.env.example` para `cena_3d/.env.local`, ajuste `VITE_WS_URL` e reinicie o Vite.

O experimento AND usa ambiente próprio:

```bash
cd experimento_neural
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-jupyter.txt
.venv/bin/python -m jupyter lab and_perceptron_adaline.ipynb
```

Execute as células em ordem. A última recebe `0`, `1` ou `sair` pelo teclado. Os pesos e as figuras já estão incluídos no repositório; não é necessário treinar para abrir o laboratório.

</details>

### Demonstrar o laboratório

1. Ative **Automático** para mostrar o controle orientado ao fluxo.
2. Em **Trânsito**, ligue **Entrada de trânsito** e ajuste a quantidade. **Incluir pedestres** controla suas novas chegadas.
3. Ajuste a velocidade entre 1× e 24×. Use **Dados** e **Trânsito** para recolher os painéis e ⛶ para tela cheia.
4. Explore **Regras** para comparar paradigmas e **Rede neural** para observar a política aprendida. Abrir uma aba não ativa o modo.
5. Exporte JSON ou CSV em **Salvar resultados** antes de **Recomeçar simulação**. O reinício limpa a execução e mantém as configurações.

Trocar o controlador durante uma sessão acumula resultados de políticas diferentes. Para comparar desempenho, use os ensaios independentes descritos acima.

## Organização do repositório

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| [motor_python/](motor_python/README.md) | Motor, API, sinais, métricas e mapa dos métodos principais |
| [controladores/](controladores/README.md) | Contratos e quatro implementações da política de prioridades |
| [experimento_neural/](experimento_neural/README.md) | Notebook AND, validação e figuras |
| [experimento_transito/](experimento_transito/README.md) | Treinamento aplicado, ensaios e resultados |
| [cena_3d/](cena_3d/README.md) | Interface Three.js e testes de navegador |
| [tests/](tests/README.md) | Testes do motor, integração e equivalência |
| [docs/apresentacao/](docs/apresentacao/README.md) | Roteiros por disciplina, com ordem de leitura dos arquivos |
| [docs/parametros.md](docs/parametros.md) | Valores atuais e seus arquivos de origem |
| [docs/historico/](docs/historico/README.md) | Requisitos e resultados de versões anteriores |
| [pesos_neurais.json](pesos_neurais.json) | Pesos e históricos da AND carregados pelo motor |

[Índice da documentação](docs/README.md) · [Guia técnico](docs/funcionamento.md) · [Protocolo WebSocket](motor_python/PROTOCOLO.md)

## Verificação

A verificação reúne **371 testes do back-end**, **16 testes independentes do experimento neural** e **34 testes de navegador**, todos aprovados. A compilação de produção da interface também passou. O treinamento aplicado reproduziu os pesos existentes, e os resultados atuais vêm dos 45 ensaios registrados em [docs/verificacao.md](docs/verificacao.md).

```bash
# Motor e controladores; requer SWI-Prolog
.venv/bin/python -m pip install -r motor_python/requirements-dev.txt
.venv/bin/python -m pytest -q

# Experimento AND; requer o ambiente numérico do experimento
experimento_neural/.venv/bin/python experimento_neural/verificar_experimento.py

# Interface
cd cena_3d
npm run build
npx playwright install chromium
npm test -- --workers=1
```

Os testes de navegador iniciam serviços nas portas 8001 e 5174, que precisam estar livres.

## Alcance do modelo

O cenário é didático, com dados sintéticos e movimentos retos. Os ensaios não representam validação para operação viária real nem benchmark de velocidade de CPU entre paradigmas.

A simulação continua sem clientes conectados. Há reinício e aceleração; pausa e avanço manual não estão disponíveis. Eventos e séries ficam em memória até o reinício, com exportação manual. Não há replay nem comparação simultânea de execuções na tela; a tabela de desempenho é carregada dos ensaios salvos.

---

Desenvolvido por [Caio Simões Martins](https://github.com/C4ioSimoes). Seminários da AV2 apresentados por Caio Simões, José Antônio e Pedro Garcia.
