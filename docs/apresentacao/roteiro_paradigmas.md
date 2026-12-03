# Roteiro do seminário de Paradigmas

**Do imperativo à orientação a objetos no controle de semáforos.** Apresentação de 10 minutos para três integrantes: Caio Simões, José Antônio e Pedro Garcia. Versão para imprimir: [roteiro em PDF](roteiros/roteiro_paradigmas_falas.pdf).

O enunciado (AV2) pede quatro coisas:

- partir de um código imperativo e analisar como ele funciona;
- propor uma versão orientada a objetos que resolva o mesmo problema;
- explicar as classes, as responsabilidades e as relações entre elas;
- justificar o que mudou na estrutura.

Este roteiro segue essa ordem. O conteúdo de apoio está em [Do imperativo à orientação a objetos](imperativo_para_oo.md).

## Divisão das falas

| Integrante | Slides | Tempo | Responsabilidade |
| --- | --- | --- | --- |
| Caio Simões | 1 a 4 | 0:00–3:20 | Problema, solução original e seus limites |
| José Antônio | 5 a 7 | 3:20–6:40 | Classes, relações e o que mudou |
| Pedro Garcia | 8 a 11 | 6:40–10:00 | Justificativas, extensão, evidência e conclusão |

Ensaiem com cronômetro e troquem de integrante em 3:20 e 6:40. São cerca de 1.200 palavras de fala. Indicações em *itálico* orientam quem apresenta e não devem ser lidas em voz alta.

---

## Conteúdo dos slides

### Slide 1 — Do imperativo à orientação a objetos
- **Título:** Do imperativo à orientação a objetos
- **Subtítulo:** Reorganizando a decisão de um semáforo inteligente
- **Destaque:** Mesmo problema. Mesma decisão. Outra organização.
- **Imagem:** a captura atual do laboratório.
- **Rodapé:** Paradigmas de Programação · Laboratório de Semáforos Inteligentes

### Slide 2 — O problema: qual fase atender?
- **Esquerda, em lista numerada:**
  1. Emergência solicitada
  2. Espera acima de 30 s
  3. Ônibus (opcional)
  4. Maior demanda
- **Direita, no quadro "Exemplo":** 8 carros em N/S · 1 ambulância em L/O → **próximo destino: L/O**
- **Rodapé:** Entrada: `Estado` imutável. Saída: `Decisao` (manter, transicionar ou aguardar). O motor valida tempos e conflitos.

### Slide 3 — A solução original: `imperativo.py`
- **Código** (fonte monoespaçada; versão resumida):

  ```python
  for fase in estado.fases:
      quantidade, mais_antiga, emergencia, onibus = 0, inf, inf, inf
      for pedido in estado.solicitacoes:
          if pedido.movimento in fase.movimentos:
              quantidade += 1
              # atualiza mais_antiga, emergencia e onibus
      if quantidade == 0:            chave = (4, ...)
      elif emergencia != inf:        chave = (0, ...)
      elif espera > limiar:          chave = (1, ...)
      elif onibus != inf:            chave = (2, ...)
      else:                          chave = (3, -quantidade, ...)
      if chave < melhor.chave:       melhor = avaliacao
  ```

- **À direita:** 1. Percorre fases e pedidos · 2. Acumula em variáveis · 3. `if/elif` escolhe a prioridade · 4. Guarda a melhor
- **Rodapé:** Um método, 45 linhas · `controladores/imperativo.py`

### Slide 4 — Onde a versão original pesa
| No código | Consequência |
| --- | --- |
| 4 acumuladores no mesmo laço | Regra nova = mais uma variável e mais um `if` |
| Prioridades em `if/elif` | Ordem e cálculo misturados; regra não testável sozinha |
| `float('inf')` como "não existe" | Significado implícito |
| Um método faz tudo | Para mudar uma parte, é preciso ler o todo |

- **Destaque:** Vantagem real: curto e fácil de seguir linha por linha.

### Slide 5 — As classes e suas responsabilidades
| Classe | Responsabilidade |
| --- | --- |
| `DemandaDaFase` | Guarda os pedidos de uma fase; responde quantidade, mais antigo e espera |
| `Regra` *(abstrata)* | Contrato: `criterio` + `avaliar()` → chave ou `None` |
| `RegraEmergencia`, `RegraEspera`, `RegraOnibus`, `RegraVolume` | Cada uma decide só o seu critério |
| `PoliticaPrioridades` | Guarda a ordem das regras e escolhe a menor chave |
| `ControladorOrientadoObjetos` | Coordena o passo e monta a proposta |

- **Rodapé:** Entrada e saída continuam imutáveis: `Estado` e `Decisao` · `controladores/orientado_objetos.py`

### Slide 6 — Como as classes se relacionam
- **Imagem:** o diagrama de classes da seção 4 de [imperativo_para_oo.md](imperativo_para_oo.md). Para exportar, abra o arquivo no GitHub (o Mermaid aparece desenhado) e faça uma captura de tela, ou cole o bloco `mermaid` em mermaid.live e exporte em PNG.
- **Quatro legendas curtas ao lado:**
  - **Composição:** o controlador possui a política
  - **Agregação ordenada:** a política guarda as regras; a posição é a precedência
  - **Herança:** as 4 regras herdam de `Regra`
  - **Dependência:** as regras consultam `DemandaDaFase` e `Estado`

### Slide 7 — O que mudou
| Imperativo | Orientado a objetos |
| --- | --- |
| Acumuladores no laço | Métodos de `DemandaDaFase` |
| `float('inf')` | `None` |
| Cadeia `if/elif` | Uma classe por regra |
| Ordem implícita nos `elif` | Ordem explícita na tupla de regras |
| Variável `melhor` | `PoliticaPrioridades.selecionar()` |
| Um método faz tudo | Controlador só coordena |

- **Rodapé:** Não mudou: `Estado`, `Decisao` e as chaves de ordenação.

### Slide 8 — Por que essas escolhas
- **`DemandaDaFase`:** filtra uma vez e responde a várias regras.
- **Uma classe por regra:** é o ponto que mais muda na política.
- **Classe abstrata `Regra`:** o contrato fica escrito e é verificado.
- **Regras sem estado:** uma instância serve para todas as fases.
- **Proposta no controlador:** depende do relógio do semáforo, não da prioridade.

### Slide 9 — Acrescentar uma regra: veículo escolar
- **Esquerda, em "Imperativo":** + variável `escolar` · + `if` no laço · + `elif` na cadeia
- **Direita, em "Orientado a objetos":**

  ```python
  class RegraEscolar(Regra):
      criterio = 'escolar'
      def avaliar(self, demanda, estado):
          instante = demanda.mais_antigo('escolar')
          if instante is not None:
              return (2, instante, 0., demanda.fase.id)

  PoliticaPrioridades((RegraEmergencia(), RegraEspera(),
                       RegraEscolar(), RegraOnibus(), RegraVolume()))
  ```

- **Rodapé:** Exemplo hipotético: supõe que a categoria já chegue no `Estado`. As regras existentes não são editadas.

### Slide 10 — Custos e evidência
- **Esquerda, em "Custos":** 45 → 109 linhas · 1 → 8 classes · mais saltos para seguir uma decisão
- **Direita, em "Mesma decisão":**
  - 16 casos de prioridade e desempate
  - 500 estados aleatórios
  - Execução completa de 900 passos, sem conflito
  - Teste de herança e injeção das regras
- **Rodapé:** `tests/test_paradigmas.py` · a cena é igual porque a política é a mesma.

### Slide 11 — O que aprendemos
- **Destaque:** O imperativo descreve **passos**. A orientação a objetos distribui **responsabilidades**.
- **Linha 2:** A vantagem da OO aparece quando a política cresce ou muda.
- **Linha 3 (menor):** No repositório, a mesma decisão também foi escrita em estilo funcional e lógico (Prolog). Slides reserva.

### Slides reserva (depois do encerramento)
- **R1 · Funcional:** o slide 6 atual.
- **R2 · Lógico:** o slide 7 atual.

---

## Falas de Caio Simões

0:00 a 3:20 · Slides 1 a 4

### Slide 1 — Do imperativo à orientação a objetos
*0:00–0:30 (30 s). Apresente o tema e a pergunta do trabalho.*

Boa tarde! O nosso trabalho parte de um código escrito no estilo imperativo e mostra como o reorganizamos em orientação a objetos. O código vem do nosso laboratório de semáforos inteligentes, uma simulação de um cruzamento. A pergunta que vamos responder é: o que muda na estrutura quando trocamos de paradigma, e por que fizemos cada escolha? Já adiantando: a decisão final é exatamente a mesma, mas a organização do código é bem diferente.

### Slide 2 — O problema: qual fase atender?
*0:30–1:30 (60 s). Explique "fase" e aponte o exemplo da ambulância.*

O problema é escolher qual fase do cruzamento recebe o próximo verde. Uma fase é um grupo de movimentos que podem andar juntos, como norte e sul seguindo em frente. Veículos e pedestres fazem pedidos de atendimento. O controlador recebe uma fotografia da situação, que chamamos de Estado, e devolve uma Decisão: manter a fase, trocar para outra ou aguardar no vermelho.

A escolha segue uma ordem de prioridade. Primeiro, emergência solicitada. Depois, espera acima de trinta segundos. Em seguida, ônibus, quando essa opção está ligada. Por último, a fase com mais pedidos. No exemplo, oito carros em norte–sul perdem para uma única ambulância em leste–oeste. O controlador só propõe; o motor confere tempos e conflitos antes de abrir o sinal.

### Slide 3 — A solução original: `imperativo.py`
*1:30–2:35 (65 s). Aponte o laço externo, o interno, a cadeia de `if/elif` e a variável `melhor`.*

Esta é a solução original. Ela está inteira num único método, `propor`, com quarenta e cinco linhas. O laço de fora percorre as fases. Para cada fase, quatro variáveis começam zeradas: quantidade, pedido mais antigo, emergência mais antiga e ônibus mais antigo. O laço de dentro percorre os pedidos e vai acumulando esses valores.

Depois, uma cadeia de `if/elif` descobre qual prioridade vale para aquela fase e monta uma chave de ordenação. O primeiro número da chave é a prioridade; os outros desempatam. Por fim, se a chave for menor que a da melhor fase até agora, ela vira a melhor. Existe uma classe em volta do método, mas ela é só uma casca: o raciocínio é todo de passos, variáveis e condições.

### Slide 4 — Onde a versão original pesa
*2:35–3:20 (45 s). Leia a coluna de consequências e passe a palavra para José Antônio.*

Para um código pequeno, isso funciona bem e é fácil de seguir linha por linha. O problema aparece quando a política cresce. Toda regra nova pede mais uma variável e mais um `if` no mesmo laço. A ordem das prioridades está misturada com o cálculo de cada uma, então não dá para testar uma regra sozinha. O valor infinito significa "não existe", mas só quem conhece o código sabe disso. E, como um método faz tudo, para mudar uma parte é preciso entender o todo. Foi isso que motivou a versão orientada a objetos.

## Falas de José Antônio

3:20 a 6:40 · Slides 5 a 7

### Slide 5 — As classes e suas responsabilidades
*3:20–4:35 (75 s). Use a ideia de uma equipe: cada classe cuida de uma tarefa.*

Na versão orientada a objetos, dividimos o trabalho como numa equipe, em que cada classe cuida de uma tarefa. `DemandaDaFase` guarda os pedidos de uma fase e responde perguntas sobre eles: quantos são, qual é o mais antigo, quanto tempo estão esperando. Isso é encapsulamento: os pedidos ficam guardados dentro dela, e o resto do código só faz perguntas.

`Regra` é uma classe abstrata. Ela define o contrato: toda regra tem um nome de critério e um método `avaliar`, que devolve a chave de ordenação ou nada, se a regra não se aplica. As quatro regras concretas, emergência, espera, ônibus e volume, cuidam cada uma só do seu critério. `PoliticaPrioridades` guarda a ordem das regras e escolhe a fase com a menor chave. E o controlador apenas coordena o passo e monta a proposta final.

### Slide 6 — Como as classes se relacionam
*4:35–5:40 (65 s). Aponte no diagrama cada tipo de seta enquanto fala.*

O diagrama mostra quatro relações. O controlador possui a política: isso é composição, porque a política não existe fora dele. A política guarda uma lista ordenada de regras, e a posição na lista é a precedência: a primeira regra que se aplica decide. As quatro regras herdam de `Regra`. Por isso a política chama `avaliar` sem saber qual regra está usando. Isso é polimorfismo. Por fim, as regras dependem de `DemandaDaFase` e do Estado: elas só consultam esses objetos, sem guardá-los.

Na prática, em cada passo, o controlador cria uma demanda por fase. A política passa cada demanda pelas regras até uma responder. Depois, escolhe a melhor avaliação.

### Slide 7 — O que mudou
*5:40–6:40 (60 s). Percorra a tabela linha por linha e passe a palavra para Pedro Garcia.*

Comparando lado a lado: os acumuladores do laço viraram métodos de `DemandaDaFase`. O infinito, que significava "não existe", virou `None`, que diz isso explicitamente. A cadeia de `if/elif` virou uma classe por regra. A ordem, que antes estava escondida na sequência dos `elif`, agora é uma tupla que se pode ler e trocar. A variável `melhor` virou o método `selecionar`. E o método que fazia tudo virou um controlador que só coordena.

O que não mudou foi de propósito: a entrada, a saída e as chaves de ordenação continuam iguais. É isso que nos permite provar que as duas versões tomam a mesma decisão.

## Falas de Pedro Garcia

6:40 a 10:00 · Slides 8 a 11

### Slide 8 — Por que essas escolhas
*6:40–7:45 (65 s). Uma frase por escolha; não leia o código.*

Cada escolha tem um motivo. `DemandaDaFase` é uma classe porque várias regras fazem perguntas sobre os mesmos pedidos; ela filtra uma vez e responde a todas. Cada regra virou uma classe porque as prioridades são o ponto que mais muda numa política de trânsito. Usamos uma classe abstrata, mesmo o Python aceitando sem ela, para que o contrato fique escrito no código; uma regra sem `avaliar` nem chega a ser criada. As regras não guardam estado, então uma única instância serve para todas as fases e o resultado depende só da entrada. Por fim, a decisão de manter ou trocar ficou no controlador porque depende do relógio do semáforo, não da prioridade. Colocá-la na política misturaria dois motivos de mudança.

### Slide 9 — Acrescentar uma regra: veículo escolar
*7:45–8:35 (50 s). Explique que é uma mudança hipotética.*

Vamos testar a organização com uma mudança hipotética: dar prioridade a veículos escolares, supondo que essa categoria já chegue no Estado. No imperativo, precisaríamos de uma variável nova, de mais um `if` dentro do laço e de mais um `elif` na cadeia, tudo no mesmo método. Na versão orientada a objetos, criamos uma subclasse de `Regra` com o seu critério e a colocamos na posição desejada da lista. Neste exemplo, ela tem a mesma precedência do ônibus, e entre os dois vence o pedido mais antigo. Nenhuma regra existente precisa ser editada.

### Slide 10 — Custos e evidência
*8:35–9:30 (55 s). Seja honesto sobre o custo e aponte os testes.*

A orientação a objetos tem custo. O código passou de quarenta e cinco para cento e nove linhas, e de uma para oito classes. Para seguir uma decisão, é preciso pular entre controlador, política, regra e demanda. Para quatro regras, a vantagem é de organização, não de tamanho.

E como sabemos que as duas versões resolvem o mesmo problema? O arquivo `test_paradigmas` executa as duas com as mesmas entradas e exige respostas idênticas: dezesseis casos de prioridade e desempate, quinhentos estados aleatórios e uma execução completa de novecentos passos sem conflito. Há também um teste que confirma a herança e a troca de regras. Por isso a cena na tela é igual: a política é a mesma.

### Slide 11 — O que aprendemos
*9:30–10:00 (30 s). Encerre no tempo; as perguntas ficam para depois.*

O imperativo descreve passos. A orientação a objetos distribui responsabilidades. A segunda forma custa mais estrutura, mas deixa cada regra isolada, testável e fácil de trocar, e essa vantagem cresce junto com a política. No repositório, a mesma decisão também foi escrita nos estilos funcional e lógico, e temos slides reserva se quiserem ver. Obrigado!

---

## Perguntas prováveis

**Qual é o código original?** `controladores/imperativo.py`. A classe `ControladorImperativo` é só a interface que o motor espera; o algoritmo é imperativo.

**Por que a versão OO tem mais que o dobro de linhas?** Cada responsabilidade ganhou nome e lugar. Para quatro regras, a vantagem é de organização. Ela aparece quando a política cresce ou quando uma regra precisa ser testada ou trocada sozinha.

**A versão OO é mais lenta?** `mais_antigo` percorre os pedidos de uma fase algumas vezes por passo. Com dezenas de pedidos, isso é irrelevante. Os 45 ensaios de trânsito não mudaram.

**Por que não usar só duck typing, sem a classe abstrata?** Funcionaria. A classe abstrata deixa a relação escrita no código e impede uma regra incompleta: um teste confirma que `Regra()` gera erro.

**Por que a proposta não ficou em `PoliticaPrioridades`?** Manter ou trocar depende do relógio do semáforo, como o tempo mínimo de verde. A política só decide prioridades. Separar mantém um motivo de mudança por classe.

**E o funcional e o lógico?** São complementos: a mesma política em outros dois paradigmas, com os mesmos testes de equivalência. Estão nos slides reserva e em [paradigmas.md](paradigmas.md).

**Onde está cada trecho?**

| Arquivo | Trecho |
| --- | --- |
| `controladores/contratos.py` | `Estado` e `Decisao` |
| `controladores/imperativo.py` | `ControladorImperativo.propor` |
| `controladores/orientado_objetos.py` | `DemandaDaFase`, `Regra`, `PoliticaPrioridades`, `ControladorOrientadoObjetos` |
| `tests/test_paradigmas.py` | `test_equivalencia_em_estados_aleatorios_e_independencia_da_ordem`, `test_oo_regras_sao_polimorficas_e_injetaveis` |

**Fontes:** enunciado `Trabalho_paradigmas_de_programacao_av2.pdf`; código deste repositório na revisão de 25/11/2026.
