# Do imperativo à orientação a objetos

Este é o documento central do trabalho de Paradigmas de Programação. O enunciado pede escolher um trecho em estilo imperativo, analisar como ele funciona, propor uma versão orientada a objetos que resolva o mesmo problema e explicar as classes, as responsabilidades, as relações e o que mudou na estrutura.

| | Arquivo | Linhas |
| --- | --- | ---: |
| **Solução original (imperativa)** | [controladores/imperativo.py](../../controladores/imperativo.py) | 45 |
| **Solução orientada a objetos** | [controladores/orientado_objetos.py](../../controladores/orientado_objetos.py) | 109 |
| Tipos de entrada e saída comuns | [controladores/contratos.py](../../controladores/contratos.py) | 51 |
| Prova de que as duas resolvem o mesmo problema | [tests/test_paradigmas.py](../../tests/test_paradigmas.py) | — |

As versões funcional e lógica (Prolog) existem no projeto como material complementar. Elas aparecem no final da apresentação, se houver tempo.

## 1. O problema

Em um cruzamento, várias **fases** disputam o verde. Cada fase agrupa movimentos compatíveis, como "norte–sul seguir em frente". Veículos e pedestres geram **solicitações** de atendimento. A cada passo da simulação, o controlador recebe um `Estado` imutável e devolve uma `Decisao`: manter a fase atual, transicionar para outra ou aguardar em vermelho.

A política escolhe a fase nesta ordem de prioridade:

1. **Emergência:** ambulância com pedido prioritário (quando a opção está ligada).
2. **Espera excessiva:** pedido mais antigo acima do limiar (30 s por padrão).
3. **Ônibus:** quando a opção está ligada.
4. **Maior demanda:** mais pedidos pendentes; em empate, o mais antigo.

Empates restantes são decididos pelo identificador da fase. Antes de terminar o verde mínimo, a proposta é sempre manter.

## 2. Como a solução original funciona

`ControladorImperativo.propor` é um único método. A classe serve apenas de casca para a interface comum; o algoritmo é imperativo. Ele faz tudo em uma passagem:

```text
para cada fase:                                    (linha 9)
    zera quantidade, mais_antiga, emergencia, onibus
    para cada pedido:                              (linha 14)
        se o pedido é desta fase:
            soma na quantidade
            atualiza o mais antigo, a emergência mais antiga e o ônibus mais antigo
    calcula a espera                               (linha 23)
    if/elif escolhe critério e chave de ordenação  (linhas 24–33)
    se a chave é menor que a de "melhor", troca    (linha 36)
if/elif monta a proposta: manter, aguardar ou transicionar   (linhas 39–44)
```

A chave é uma tupla que o Python compara elemento por elemento, por exemplo `(0, instante, 0., 'F-LO')`. O primeiro número é a precedência do critério; os demais desempatam.

### O que torna a versão original difícil de evoluir

| Característica | Consequência |
| --- | --- |
| Quatro acumuladores (`quantidade`, `mais_antiga`, `emergencia`, `onibus`) atualizados no mesmo laço | Cada regra nova exige mais uma variável e mais um `if` dentro do laço. Uma atualização esquecida quebra a regra em silêncio. |
| Prioridades em uma cadeia `if/elif` | A ordem das regras está misturada com o cálculo de cada uma. Não há como testar uma regra isoladamente. |
| Valores sentinela `float('inf')` significando "não existe" | O leitor precisa saber que `emergencia != float('inf')` quer dizer "há emergência". |
| Variável `melhor` atualizada durante o laço | Avaliar as fases e selecionar a melhor ficam no mesmo bloco. |
| Um método faz cálculo de demanda, regras, seleção e proposta | Tudo muda junto. Para entender uma parte é preciso ler o método inteiro. |

Para um algoritmo deste tamanho, o código imperativo é curto e fácil de seguir passo a passo. Essa é a sua vantagem, e ela é real.

## 3. Classes da versão orientada a objetos

| Classe | Responsabilidade | O que **não** faz |
| --- | --- | --- |
| `DemandaDaFase` | Guardar os pedidos de **uma** fase e responder perguntas sobre eles: `quantidade`, `mais_antigo(categoria, emergencia)` e `espera`. Filtra os pedidos uma única vez, no construtor. | Não sabe quais regras existem nem qual fase vence. |
| `Regra` (abstrata) | Definir o contrato de toda prioridade: um `criterio` (nome) e `avaliar(demanda, estado)`, que devolve a chave de ordenação ou `None` se a regra não se aplica. | Não pode ser instanciada; não contém lógica de prioridade. |
| `RegraEmergencia` | Aplicar-se quando há ambulância com pedido prioritário e a opção está ligada. | Não sabe da existência das outras regras. |
| `RegraEspera` | Aplicar-se quando a espera passa do limiar. | Idem. |
| `RegraOnibus` | Aplicar-se quando há ônibus e a opção está ligada. | Idem. |
| `RegraVolume` | Regra final, sempre aplicável: maior quantidade, depois mais antigo. | Idem. |
| `PoliticaPrioridades` | Guardar a **ordem** das regras, aplicá-las a cada demanda (a primeira que se aplica define a chave) e selecionar a menor chave entre fases com demanda. | Não monta a proposta nem consulta o relógio do semáforo. |
| `ControladorOrientadoObjetos` | Coordenar um passo: criar as demandas, pedir avaliação e seleção à política e traduzir o resultado em `Proposta`, respeitando o verde mínimo. | Não calcula demanda nem prioridade. |
| `Estado`, `Fase`, `Solicitacao` (contratos) | Representar a entrada, imutável (`@dataclass(frozen=True)`). | Não têm comportamento. |
| `Avaliacao`, `Decisao`, `Proposta` (contratos) | Representar a saída, imutável. | Idem. |

## 4. Como as classes se relacionam

```mermaid
classDiagram
    direction LR
    class ControladorOrientadoObjetos {
        -_politica: PoliticaPrioridades
        +propor(estado) Decisao
    }
    class PoliticaPrioridades {
        -_regras: tuple~Regra~
        +avaliar(demanda, estado) Avaliacao
        +selecionar(avaliacoes) Avaliacao
    }
    class Regra {
        <<abstract>>
        +criterio: str
        +avaliar(demanda, estado)* Optional~tuple~
    }
    class RegraEmergencia
    class RegraEspera
    class RegraOnibus
    class RegraVolume
    class DemandaDaFase {
        +fase: Fase
        -_pedidos: tuple~Solicitacao~
        -_tempo: float
        +quantidade: int
        +espera: float
        +mais_antigo(categoria, emergencia) Optional~float~
    }
    class Estado {
        <<frozen dataclass>>
    }
    class Decisao {
        <<frozen dataclass>>
    }

    ControladorOrientadoObjetos *-- PoliticaPrioridades : compõe
    PoliticaPrioridades o-- "1..*" Regra : agrega, em ordem
    Regra <|-- RegraEmergencia
    Regra <|-- RegraEspera
    Regra <|-- RegraOnibus
    Regra <|-- RegraVolume
    ControladorOrientadoObjetos ..> DemandaDaFase : cria uma por fase
    Regra ..> DemandaDaFase : consulta
    Regra ..> Estado : lê parâmetros
    ControladorOrientadoObjetos ..> Estado : recebe
    ControladorOrientadoObjetos ..> Decisao : devolve
```

- **Composição:** o controlador cria e possui sua `PoliticaPrioridades`. A política não existe fora dele.
- **Agregação ordenada:** a política mantém uma tupla de regras. A **posição** na tupla é a precedência: emergência vem antes de espera, que vem antes de ônibus, que vem antes de volume.
- **Herança e polimorfismo:** as quatro regras herdam de `Regra`. `PoliticaPrioridades.avaliar` chama `regra.avaliar(...)` sem saber qual regra é (Chain of Responsibility: a primeira que responde encerra a busca).
- **Dependência:** as regras só *consultam* `DemandaDaFase` e `Estado`; não guardam referência a eles. O controlador cria as demandas a cada passo e as descarta em seguida.

Fluxo de um passo:

```mermaid
sequenceDiagram
    participant M as Motor
    participant C as ControladorOrientadoObjetos
    participant D as DemandaDaFase
    participant P as PoliticaPrioridades
    participant R as Regras
    M->>C: propor(estado)
    loop para cada fase
        C->>D: DemandaDaFase(fase, pedidos, tempo)
        C->>P: avaliar(demanda, estado)
        loop até uma regra se aplicar
            P->>R: avaliar(demanda, estado)
            R-->>P: chave ou None
        end
        P-->>C: Avaliacao
    end
    C->>P: selecionar(avaliacoes)
    P-->>C: Avaliacao escolhida
    C-->>M: Decisao(proposta, avaliacoes, criterio)
```

## 5. O que mudou na estrutura

| No imperativo | Na versão OO | Por que mudou |
| --- | --- | --- |
| Laço interno com `quantidade += 1` e três comparações de "mais antigo" | `DemandaDaFase`: o construtor filtra os pedidos da fase; `quantidade`, `mais_antigo(...)` e `espera` respondem sob demanda | O cálculo da demanda ganhou um dono. Uma pergunta nova sobre os pedidos vira um método, sem mexer no laço das fases. |
| `mais_antiga = float('inf')` como "não existe" | `mais_antigo(...)` devolve `None` | `None` é o jeito explícito do Python de dizer "não existe". |
| Cadeia `if/elif` de critérios | Quatro classes `Regra`, cada uma com seu `avaliar` | Cada regra fica isolada, pode ser lida e testada sozinha, e não conhece as outras. |
| Ordem das regras implícita na ordem dos `elif` | Ordem explícita na tupla `PoliticaPrioridades._regras`, que também pode ser recebida pelo construtor | A precedência virou um dado, e não mais a forma do código. |
| Variável `melhor` atualizada dentro do laço | `PoliticaPrioridades.selecionar` com `min(..., key=chave)` | Avaliar e selecionar viraram etapas separadas. |
| Um método com todas as responsabilidades | Um controlador que só coordena: demandas → avaliações → seleção → proposta | O método `propor` agora descreve **o que** acontece; o **como** está nas classes. |
| — | Classe abstrata `Regra` | Formaliza o contrato. Uma regra sem `avaliar` nem chega a ser criada (`TypeError`), o que é verificado em teste. |

O que **não** mudou, de propósito: a entrada `Estado`, a saída `Decisao` e as chaves de ordenação. É isso que permite provar que as duas versões resolvem o mesmo problema.

## 6. Justificativa das escolhas

**Por que `DemandaDaFase` é uma classe, e não uma função?** Os mesmos pedidos filtrados são consultados por várias regras. A classe filtra uma vez e responde a várias perguntas. Os atributos `_pedidos` e `_tempo` ficam encapsulados, e as regras só usam a interface pública.

**Por que cada regra é uma classe?** É o ponto de mudança mais provável da política. Separar as regras permite acrescentar, remover ou reordenar prioridades sem tocar nas outras. Uma regra nova não exige editar as existentes:

```python
class RegraBicicleta(Regra):
    criterio = 'bicicleta'

    def avaliar(self, demanda, estado):
        instante = demanda.mais_antigo('bicicleta')
        if instante is not None:
            return (2, instante, 0., demanda.fase.id)

politica = PoliticaPrioridades((RegraEmergencia(), RegraEspera(), RegraBicicleta(), RegraVolume()))
```

**Por que uma classe abstrata, se o Python aceita duck typing?** Funcionaria sem ela. Com ela, a relação "toda regra tem `criterio` e `avaliar`" fica escrita no código, aparece no diagrama e é verificada pelo interpretador.

**Por que as regras não guardam estado?** Elas recebem tudo de que precisam em `avaliar`. Assim, a mesma instância serve para todas as fases e todos os passos, e o resultado depende só da entrada, o que facilita os testes.

**Por que a proposta (manter/aguardar/transicionar) ficou no controlador?** Ela depende do relógio do semáforo (`estado.relogio`), não das prioridades. É exatamente a responsabilidade do controlador: traduzir a escolha da política em uma ação. Colocá-la na política misturaria duas razões de mudança.

**Por que os contratos são imutáveis?** O controlador não pode alterar o estado do motor. Ele apenas propõe. A máquina semafórica do motor valida tempos e conflitos antes de executar qualquer proposta.

## 7. Custos da versão OO

| Aspecto | Imperativo | OO |
| --- | --- | --- |
| Tamanho | 45 linhas, 1 classe-casca | 109 linhas, 8 classes |
| Seguir uma decisão do início ao fim | Leitura linear, em um método | Saltos entre controlador, política, regra e demanda |
| Desempenho | Uma passagem pelos pedidos por fase | `mais_antigo` percorre os pedidos da fase a cada consulta (algumas vezes por fase). Irrelevante para dezenas de pedidos. |
| Acrescentar uma prioridade | Nova variável no laço + novo `elif` | Nova subclasse de `Regra` + posição na tupla |
| Testar uma prioridade isolada | Só pelo método inteiro | Instanciar a regra e chamar `avaliar` |

Para quatro regras, a vantagem da OO é de organização, não de quantidade de código. Ela aparece quando a política cresce ou quando cada regra precisa ser testada ou trocada separadamente.

## 8. Evidência de que resolvem o mesmo problema

[tests/test_paradigmas.py](../../tests/test_paradigmas.py) executa as versões com as mesmas entradas e exige respostas idênticas:

- 16 casos de prioridade e desempate com resultado esperado;
- 500 estados aleatórios, repetidos com a ordem dos pedidos e das fases invertida;
- execuções completas da simulação, sem conflitos;
- `test_oo_regras_sao_polimorficas_e_injetaveis`: `Regra` não pode ser instanciada, e uma política só com `RegraVolume` ignora a emergência, como esperado.

```bash
.venv/bin/python -m pytest tests/test_paradigmas.py -q
```

Como a política é a mesma, o desempenho do trânsito também é o mesmo. A mudança de paradigma altera a organização do código, não as decisões.

## 9. Roteiro sugerido para a apresentação

O roteiro completo, com o texto de cada slide e as falas dos três integrantes, está em [roteiro_paradigmas.md](roteiro_paradigmas.md). Resumo da ordem:

1. **Problema** (seção 1) e demonstração rápida na interface: **Regras → Imperativo → Ativar regras**.
2. **Solução original:** abrir `imperativo.py` e percorrer o laço e o `if/elif` (seção 2).
3. **Classes e responsabilidades:** tabela da seção 3.
4. **Relações:** diagrama da seção 4, abrindo `orientado_objetos.py` ao lado.
5. **O que mudou e por quê:** seções 5 e 6, com o exemplo de `RegraBicicleta`.
6. **Custos e evidência:** seções 7 e 8; trocar para **Orientado a objetos** na interface.
7. *(Opcional)* As versões funcional e lógica no [roteiro comparativo](paradigmas.md).
