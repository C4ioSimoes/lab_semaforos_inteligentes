# Entregas das disciplinas

Este índice relaciona os dois enunciados fornecidos com os materiais do repositório. O notebook é a entrega principal de Redes Neurais; a reorganização do controlador imperativo em orientação a objetos é a de Paradigmas. O Automático e a rede aplicada ao trânsito são extensões do laboratório.

## Redes Neurais Artificiais

Referência atual: `Trabalho_Redes_Neurais_Artificiais_AV2.pdf`. Pede implementar Perceptron ou Adaline com apenas NumPy e Matplotlib, treinar o modelo para reproduzir um cálculo e comparar o comportamento de aprendizado. O enunciado prevê trabalho individual ou em dupla; o professor autorizou o mesmo trio de Paradigmas. Roteiro de falas: [PDF](apresentacao/roteiros/roteiro_redes_neurais_falas.pdf). A tabela abaixo também cobre os itens detalhados do enunciado anterior (`.docx`).

| Pedido do trabalho | Onde encontrar |
| --- | --- |
| Implementação manual com NumPy e Matplotlib, sem bibliotecas de modelos prontos | [Notebook](../experimento_neural/and_perceptron_adaline.ipynb), células `ambiente`, `treinar-perceptron` e `treinar-adaline` |
| Entradas binárias, saída bipolar, bias e sinal com limiar zero | Notebook, células `base-and` e `dados-e-sinal` |
| Mesma inicialização, taxa 0,1 e limite de 100 épocas | Notebook, célula `ambiente`: pesos zero, `ETA`, `MAX_EPOCAS` |
| Regra de Rosenblatt, contagem impressa dos erros e parada em época sem erro | Notebook, célula `treinar-perceptron` |
| Regra delta com saída linear, SSE impresso e parada por variação menor que 10⁻⁶ ou limite | Notebook, célula `treinar-adaline` |
| Predição interativa, saída com `sair` e tratamento de entradas inválidas | Notebook, células `funcoes-interativas` e `interacao-final`; laço compartilhado mostra ambos os modelos |
| Curvas de aprendizado, com escalas identificadas | Notebook, célula `curvas`; [figura PNG](../experimento_neural/artefatos/curvas_aprendizado.png) e [SVG](../experimento_neural/artefatos/curvas_aprendizado.svg) |
| Tabela com pesos, épocas e equação da reta | Notebook, célula `tabela`; [figura PNG](../experimento_neural/artefatos/tabela_pesos.png) e [SVG](../experimento_neural/artefatos/tabela_pesos.svg) |
| Reproduzir um cálculo aritmético (complemento) | Notebook, células `calculo-texto` e `calculo-adaline`: Adaline aprende `y = 2x1 + 3x2 − 1`; [figura](../experimento_neural/artefatos/calculo_adaline.png) |
| Comparar o comportamento de aprendizado, inclusive o efeito da taxa | Notebook, células `taxas-texto`, `taxas-adaline` e `taxas-conclusao`; [figura](../experimento_neural/artefatos/taxas_adaline.png) |
| Texto de 10 a 15 linhas sobre as curvas e o ponto onde cada modelo mede o erro | Notebook, célula `comparacao-texto`, com 13 linhas; reproduzido no [README](../README.md#comparação-pedida-no-trabalho--13-linhas) |

As células são identificadas pelo campo `id` do notebook. No Jupyter, use os títulos de seção para encontrá-las; o [roteiro de apresentação](apresentacao/redes_neurais.md) indica a ordem.

O notebook também inclui [retas de decisão](../experimento_neural/artefatos/retas_decisao.png), verificação das quatro combinações e exportação dos [pesos completos](../pesos_neurais.json). A [comparação em texto](../experimento_neural/artefatos/comparacao.txt) acrescenta os números observados nessa execução.

O Perceptron parou em 4 épocas sem erro. O Adaline acertou as quatro entradas, mas atingiu 100 épocas sem cumprir a tolerância do SSE. Esse resultado é apresentado como foi obtido; os critérios não foram alterados para forçar uma convergência.

## Paradigmas da Programação

Referência atual: `Trabalho_paradigmas_de_programacao_av2.pdf`. Pede escolher um trecho imperativo, analisar a solução original e propor uma versão orientada a objetos, explicando classes, responsabilidades, relações, o que mudou na estrutura e por quê. Grupo de 3 a 4 integrantes, com apresentação ao professor.

| Pedido do trabalho | Onde encontrar |
| --- | --- |
| Trecho original em estilo imperativo | [imperativo.py](../controladores/imperativo.py), `ControladorImperativo.propor`: laços, acumuladores e `if/elif` |
| Análise de como a solução original funciona | [Do imperativo à OO](apresentacao/imperativo_para_oo.md), seção 2 |
| Versão orientada a objetos que resolve o mesmo problema | [orientado_objetos.py](../controladores/orientado_objetos.py); equivalência em [test_paradigmas.py](../tests/test_paradigmas.py) |
| Classes necessárias e responsabilidade de cada uma | [Do imperativo à OO](apresentacao/imperativo_para_oo.md), seção 3 |
| Como as classes se relacionam | Mesma página, seção 4: diagrama de classes e de sequência |
| O que mudou na estrutura e justificativa das escolhas | Mesma página, seções 5 a 7 |
| Apresentação ao professor | [Roteiro de slides e falas](apresentacao/roteiro_paradigmas.md) e [versão em PDF](apresentacao/roteiros/roteiro_paradigmas_falas.pdf), para Caio Simões, José Antônio e Pedro Garcia |

As versões funcional e lógica, com a [comparação dos quatro paradigmas](apresentacao/paradigmas.md), ficam como complemento. Os testes de [equivalência](../tests/test_paradigmas.py) e [integração Prolog](../tests/test_prolog.py) apoiam a análise.

## Demonstração de desempenho

O modo **Automático** teve a menor espera média e a menor fila média nos três cenários dos 45 ensaios atuais. A [tabela completa](../experimento_transito/relatorio.md) inclui as outras medidas; o [gráfico](imagens/desempenho.png) compara a espera. Esse resultado não transforma o Automático em uma rede neural nem em um quinto paradigma equivalente: sua política é diferente.

O enunciado de Paradigmas não solicita gráficos de desempenho. O de Redes Neurais solicita curvas do treinamento da AND. A comparação de trânsito complementa essas entregas e deve ser apresentada com essa distinção.
