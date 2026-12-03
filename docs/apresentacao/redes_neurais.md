# Redes Neurais Artificiais

O trabalho obrigatório é implementar Perceptron e Adaline em Python para aprender a porta AND. A entrega principal é [and_perceptron_adaline.ipynb](../../experimento_neural/and_perceptron_adaline.ipynb).

## 1. Apresente os dados

| x₁ | x₂ | Saída desejada |
| ---: | ---: | ---: |
| 0 | 0 | −1 |
| 0 | 1 | −1 |
| 1 | 0 | −1 |
| 1 | 1 | +1 |

O vetor completo é `[1, x1, x2]`. O primeiro valor corresponde ao bias. Ambos os modelos começam com pesos zero, taxa 0,1 e limite de 100 épocas. Na predição, a soma `u = w·x` retorna +1 quando `u ≥ 0`, e −1 nos demais casos.

## 2. Mostre o treinamento

Use os títulos das células para navegar:

| Parte do notebook | O que explicar |
| --- | --- |
| Base obrigatória e convenções | Entradas binárias, saída bipolar e bias |
| Perceptron | `treinar_perceptron`: calcula o sinal antes da correção |
| Adaline | `treinar_adaline`: corrige usando a saída linear |
| Predição e verificação exaustiva da AND | As quatro combinações com os pesos finais |
| Curvas de aprendizado | Erros por época e SSE, em escalas diferentes |
| Pesos, épocas e retas de decisão | Tabela e equação `w0 + w1·x1 + w2·x2 = 0` |
| Comparação acadêmica | Diferença entre erro de classificação e erro linear |
| Estudo complementar 1 | Por que o Adaline oscila com η = 0,1 e converge com η = 0,01 |
| Estudo complementar 2 | O Adaline reproduzindo um cálculo aritmético, `y = 2x1 + 3x2 − 1` |
| Última célula | Consulta interativa de ambos os modelos |

**Perceptron:** `w ← w + 0,1 · (d − y) · x`. O erro depende da classe obtida após a função sinal. Para depois de uma época inteira sem classificação errada.

**Adaline:** `w ← w + 0,1 · (d − u) · x`. O erro é calculado antes do sinal. Ao final de cada época, calcula o SSE nas quatro amostras. Para quando a variação absoluta do SSE fica abaixo de `10⁻⁶`, ou ao atingir 100 épocas.

As regras foram implementadas manualmente. O experimento usa NumPy e Matplotlib, além da biblioteca padrão; Jupyter é a ferramenta para abrir o notebook.

## 3. Explique os resultados

| Modelo | Épocas | Motivo de parada | AND |
| --- | ---: | --- | --- |
| Perceptron | 4 | Época sem erro | 4 de 4 corretas |
| Adaline | 100 | Limite de épocas | 4 de 4 corretas |

O SSE final do Adaline é aproximadamente **1,01822337**. A última variação foi **0,0000206593**, acima da tolerância. Acertar todas as classes não significa zerar o erro linear.

O Perceptron conta erros discretos, por isso sua curva muda em saltos. O Adaline mede uma função quadrática contínua dos pesos, mas as atualizações por amostra não garantem queda em todas as épocas. Nesta execução, houve 55 aumentos de SSE. Mostre o gráfico observado e explique esse comportamento.

Os pesos completos estão em [pesos_neurais.json](../../pesos_neurais.json). No Perceptron, arredondar o bias pode mudar a classificação de uma entrada na fronteira; use o JSON original nos cálculos e a [tabela](../../experimento_neural/artefatos/tabela_pesos.png) na exposição.

### Pergunta provável: “por que o Adaline não convergiu?”

Mostre o **Estudo complementar 1** ([figura](../../experimento_neural/artefatos/taxas_adaline.png)). Com η = 0,1 e atualização por amostra, cada correção ultrapassa o ponto ótimo e os pesos ficam oscilando em torno de `w* = [-1,5; 1; 1]`, cujo SSE é 1, o mínimo possível. Com η = 0,01, o SSE cai em todas as épocas e chega a 1,0001 em 748 épocas.

### Pergunta provável: “a AND é um cálculo?”

Sim, é um cálculo lógico. Para mostrar também uma conta aritmética, use o **Estudo complementar 2** ([figura](../../experimento_neural/artefatos/calculo_adaline.png)). O Adaline aprende `y = 2x1 + 3x2 − 1` com pesos ≈ `[-1, 2, 3]` e acerta entradas que não estavam no treino. O Perceptron não serve para isso, porque sua saída é só ±1.

### Pergunta provável: “com os pesos da tabela, (1,0) dá u = 0, então a saída é +1?”

Com os pesos arredondados (−0,4; 0,4; 0,2), sim: u = 0 e o sinal dá +1, o que estaria errado. O peso real é w0 = −0,4000000000000001, e então u ≈ −5,55·10⁻¹⁷ < 0, o que dá −1, a resposta correta. A causa é o ponto flutuante: 0,1 não tem representação exata em binário. Por isso o JSON guarda todos os dígitos. O Perceptron achou uma reta que passa praticamente em cima do ponto (1,0); ele para no primeiro acerto e não busca uma margem de separação.

## 4. Faça a predição interativa

Execute as células em ordem e, na última, informe `0` ou `1` para cada entrada. Mostre `(0, 0)` e `(1, 1)`. Digite um texto inválido para mostrar o tratamento de erro. Digite `sair` para encerrar.

As figuras e a [comparação em 13 linhas](../../experimento_neural/artefatos/comparacao.txt) já estão salvas. A [pasta do experimento](../../experimento_neural/README.md) explica como executar e validar tudo novamente.

## 5. Se houver tempo, mostre a integração

Em **Regras → Para estudar: lógica AND**, o motor usa duas entradas: pedido de atendimento e admissibilidade da fase. O resultado indica se a fase é elegível. O motor continua responsável pelos tempos e conflitos.

A aba **Rede neural** é uma extensão separada: usa cinco entradas e pesos de [pesos_transito.json](../../experimento_transito/pesos_transito.json), treinados com preferências sintéticas de trânsito. Não substitui o exercício AND nem comprova eficiência urbana pelo simples acerto das predições.

## 6. Ajustes no seminário (slides e roteiro em PDF)

O roteiro final, com a fala de cada slide para Caio Simões, José Antônio e Pedro Garcia, está em [roteiro_redes_neurais_falas.pdf](roteiros/roteiro_redes_neurais_falas.pdf) e já incorpora os ajustes abaixo. Os números dos slides conferem com o notebook e com `pesos_neurais.json`.

| Onde | Ajuste |
| --- | --- |
| Slide 7, gráfico do Perceptron | A linha está suavizada e passa de 3 entre as épocas 2 e 3. Uma contagem de erros só assume valores inteiros. Ligue os pontos com retas (no PowerPoint ou Google Slides, desative "linha suavizada") ou use a figura [curvas_aprendizado.png](../../experimento_neural/artefatos/curvas_aprendizado.png). |
| Roteiro, página 1 | O enunciado AV2 diz "individual ou em dupla". O professor autorizou o grupo de três (Caio Simões, José Antônio e Pedro Garcia); a divisão em três partes se mantém. |
| Roteiro, páginas 5 e 6 | Trocar a fonte para `Trabalho_Redes_Neurais_Artificiais_AV2.pdf` e a versão do repositório para a revisão de 25/11/2026. |
| Depois do slide 11 | Acrescentar os dois slides reserva abaixo, para perguntas. Eles não entram nos 10 minutos. |

### Slide reserva R1 — Por que o Adaline não convergiu?
- **Imagem:** [taxas_adaline.png](../../experimento_neural/artefatos/taxas_adaline.png).
- **Texto:**

  | η | Épocas até a parada | SSE final |
  | --- | ---: | ---: |
  | 0,1 | 145 | 1,0185 (oscila) |
  | 0,05 | 259 | 1,0041 |
  | 0,01 | 748 | 1,0001 (cai em todas as épocas) |

- **Rodapé:** SSE mínimo possível na AND = 1. Taxa alta oscila; taxa baixa converge, porém mais devagar.
- **Fala de apoio:** "Com taxa 0,1, cada correção passa um pouco do ponto, e os pesos ficam rodando em volta do melhor ajuste. Por isso o SSE sobe e desce e não atinge a tolerância em 100 épocas. Com 0,01, ele desce em todas as épocas e chega a praticamente 1, que é o menor valor possível para a AND com saída linear."

### Slide reserva R2 — O Adaline reproduzindo uma conta
- **Imagem:** [calculo_adaline.png](../../experimento_neural/artefatos/calculo_adaline.png).
- **Texto:** Alvo `y = 2x₁ + 3x₂ − 1`, com 9 exemplos. Em 139 épocas, aprendeu os pesos ≈ [−1, 2, 3].
- **Teste fora do treino:** (0,25; 0,75) → 1,750000 (a conta dá 1,75).
- **Rodapé:** O Perceptron não faz isso: sua saída é só −1 ou +1.
- **Fala de apoio:** "O enunciado pede reproduzir um cálculo. A AND é um cálculo lógico. Para mostrar uma conta aritmética, usamos a mesma função de treino do Adaline sem a função sinal. Ele descobriu sozinho os coeficientes 2, 3 e −1 e acerta entradas que nunca viu."
