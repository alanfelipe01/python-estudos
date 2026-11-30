> **Para ler este guia formatado no VS Code:** pressione `Ctrl + Shift + V`. Para abrir a visualização ao lado do arquivo, pressione `Ctrl + K`, solte as teclas e depois pressione `V`. Se os atalhos não funcionarem, clique com o botão direito na aba `TEORIA.md`, na parte de cima do editor, e selecione **Open Preview** ou **Abrir Visualização**. No GitHub, o arquivo já aparece formatado ao ser aberto.

# 01 — Fundamentos de lógica e Python

Este guia é para quem está começando do zero. Leia na ordem, execute os exemplos e altere os valores para observar o resultado. Depois, pratique com os exercícios indicados em cada seção. Você não precisa decorar tudo antes de praticar: volte aqui sempre que precisar.

## Sumário

1. [Programas, lógica e algoritmos](#1-programas-lógica-e-algoritmos)
2. [Conhecendo e executando Python](#2-conhecendo-e-executando-python)
3. [Saída de dados com print](#3-saída-de-dados-com-print)
4. [Variáveis e valores](#4-variáveis-e-valores)
5. [Tipos de dados](#5-tipos-de-dados)
6. [Entrada e conversão de tipos](#6-entrada-e-conversão-de-tipos)
7. [Operadores aritméticos](#7-operadores-aritméticos)
8. [Expressões e ordem das operações](#8-expressões-e-ordem-das-operações)
9. [Comparações e valores booleanos](#9-comparações-e-valores-booleanos)
10. [Operadores lógicos](#10-operadores-lógicos)
11. [Tomada de decisão](#11-tomada-de-decisão)
12. [Formatação de textos e números](#12-formatação-de-textos-e-números)
13. [Como analisar, testar e corrigir](#13-como-analisar-testar-e-corrigir)
14. [Revisão do bloco](#14-revisão-do-bloco)

## 1. Programas, lógica e algoritmos

Um **programa** é um conjunto de instruções que o computador executa. **Lógica de programação** é a maneira de organizar o raciocínio para resolver um problema: identificar o que sabemos, o que queremos descobrir e quais passos ligam uma coisa à outra.

Um **algoritmo** é uma sequência finita e ordenada de passos para atingir um objetivo. Pode ser escrito em linguagem comum antes de virar código. Por exemplo, para calcular o dobro de um número:

1. Receber um número.
2. Multiplicar esse número por 2.
3. Mostrar o resultado.

Esses passos seguem o modelo **entrada → processamento → saída**:

| Etapa | Pergunta | Exemplo |
| --- | --- | --- |
| Entrada | Quais dados são necessários? | Um número, como `4` |
| Processamento | O que fazer com os dados? | Calcular `4 * 2` |
| Saída | O que deve ser apresentado? | `8` |

Nem todo programa precisa pedir dados ao usuário ou mostrar algo na tela, mas esse modelo ajuda a planejar os exercícios deste bloco. **Pseudocódigo** é uma descrição dos passos parecida com código, mas sem exigir as regras de uma linguagem específica:

```text
leia numero
dobro recebe numero * 2
mostre dobro
```

Na prática, leia o enunciado, separe entradas e saídas, escreva os passos e teste o raciocínio com valores simples. Só então traduza para Python. Os blocos de construção que usaremos são **sequência** (instruções em ordem) e **decisão** (escolher um caminho conforme uma condição). Repetição aparece no bloco 02.

## 2. Conhecendo e executando Python

**Python** é uma linguagem de programação: ela fornece regras para escrever instruções que o interpretador Python executa. Um arquivo de código normalmente termina em `.py`.

Com Python 3 instalado, abra um terminal na pasta do repositório e execute, por exemplo:

```bash
python 01-basico/01_Boas_Vindas.py
```

Dependendo da instalação, o comando pode ser `python3` ou, no Windows, `py`. Para conferir a instalação, use `python --version`. Se o terminal informar que o comando não foi encontrado, confira a instalação do Python e se ele está disponível no PATH. [Página oficial do Python](https://www.python.org/downloads/).

O código costuma ser executado de cima para baixo. Python diferencia maiúsculas de minúsculas: `nome` e `Nome` são nomes diferentes, e `print` não é o mesmo que `Print`.

```python
# Este comentário explica o código e não é executado.
print("Olá!")  # Um comentário também pode vir após uma instrução.
```

Textos entre aspas triplas podem ocupar várias linhas; no começo de um arquivo ou função, são usados como **docstrings**, para documentar seu propósito. Neste repositório, comentários e textos de documentação também são úteis para registrar enunciado e raciocínio.

**Pratique:** [01 — Boas-vindas](01_Boas_Vindas.py) e [02 — Apresentação](02_Apresentacao.py).

## 3. Saída de dados com print

`print()` mostra valores na saída, normalmente o terminal. O que está entre parênteses são os valores passados à função.

```python
print("Olá, mundo!")
print(10)
print("Idade:", 20)
```

Saída:

```text
Olá, mundo!
10
Idade: 20
```

Por padrão, `print` separa argumentos por um espaço e termina com uma quebra de linha. Aspas indicam texto: `print("10")` mostra o texto `10`, enquanto `print(10)` mostra um número. Eles parecem iguais na tela, mas têm tipos diferentes.

## 4. Variáveis e valores

Uma **variável** é um nome associado a um valor. Ela permite guardar dados e usá-los depois. O sinal `=` faz uma **atribuição**: primeiro é avaliada a expressão à direita; depois o nome à esquerda passa a se referir ao resultado.

```python
idade = 20
idade = idade + 1
print(idade)  # 21
```

A segunda linha usa o valor anterior de `idade`, soma 1 e associa o resultado ao mesmo nome. `=` não significa comparação; para comparar usamos `==`.

Regras e boas práticas para nomes:

- Use letras, números e `_`, mas não comece com número. Não use espaços nem hífens: prefira `preco_total` a `preco total`.
- Não use palavras reservadas do Python, como `if`, `else` e `True`. Escolha nomes que descrevam o dado.
- Python aceita letras acentuadas em identificadores, mas nomes sem acento costumam facilitar a digitação e a compatibilidade.
- Evite nomes de funções e tipos existentes, como `print`, `str` e `int`: atribuir outro valor a esses nomes dificulta seu uso.
- Por convenção, use letras minúsculas e separe palavras com `_`: `nota_final`.

Antes de usar uma variável, atribua um valor a ela. Caso contrário, ocorrerá `NameError`.

**Pratique:** [02 — Apresentação](02_Apresentacao.py).

## 5. Tipos de dados

O **tipo** descreve a natureza de um valor e quais operações fazem sentido com ele. Neste bloco, os principais são:

| Tipo | Uso | Exemplos |
| --- | --- | --- |
| `int` | Número inteiro | `-3`, `0`, `42` |
| `float` | Número de ponto flutuante, usado para valores com parte decimal | `1.5`, `-0.25`, `2.0` |
| `str` | Texto, também chamado de string | `"Ana"`, `'Python'`, `"42"` |
| `bool` | Valor lógico | `True`, `False` |

Em código Python, use ponto para separar a parte decimal: `1.5`, não `1,5`. Textos podem usar aspas simples ou duplas, desde que sejam abertas e fechadas com o mesmo tipo. `True` e `False` começam com letra maiúscula.

```python
idade = 20
altura = 1.75
nome = "Lia"
estuda = True
print(type(idade))   # <class 'int'>
print(type(nome))    # <class 'str'>
```

`type()` informa o tipo de um valor. Python determina o tipo a partir do valor; uma variável pode receber depois um valor de outro tipo, embora nomes claros ajudem a evitar confusão.

```python
print(2 + 3)        # 5: soma de números
print("2" + "3")    # 23: junção de textos
```

Juntar textos com `+` chama-se **concatenação**. Operações entre tipos incompatíveis, como `"2" + 3`, causam `TypeError`. Valores `float` são aproximações binárias: alguns cálculos decimais podem apresentar pequenas diferenças, como em `0.1 + 0.2`. Formatar a saída ajuda na apresentação, mas não altera o valor guardado.

**Pratique:** [03 — Tipos](03_Tipos.py).

## 6. Entrada e conversão de tipos

`input()` apresenta uma mensagem opcional, espera o usuário digitar e pressionar Enter, e devolve o que foi digitado como **texto** (`str`), mesmo que pareça um número.

```python
nome = input("Qual é o seu nome? ")
print("Olá,", nome)
```

Para realizar cálculos, converta o texto para o tipo numérico adequado:

```python
quantidade = int(input("Quantidade inteira: "))
preco = float(input("Preço: "))
print(quantidade * preco)
```

Leia de dentro para fora: `input` recebe o texto; `int` ou `float` tenta convertê-lo; `=` guarda o resultado. `int("12")` resulta em `12`, `float("1.5")` em `1.5` e `str(12)` em `"12"`. Já `int("1.5")`, `int("abc")` e `float("1,5")` causam `ValueError`: esses textos não têm o formato aceito pela conversão indicada. `int(2.9)` resulta em `2`, pois descarta a parte fracionária em direção a zero; não arredonda.

Neste bloco, considere que o usuário digita números no formato solicitado, a menos que o enunciado peça outra validação. Trataremos conversões inválidas com `try`/`except` no bloco 04. Para respostas em texto, a comparação é exata: `"Sim"`, `"sim"` e `" sim "` são diferentes. Métodos como `strip()` e `lower()` podem remover espaços das pontas e converter letras para minúsculas; isso não remove acentos.

**Pratique:** [04 — Soma](04_soma_dois_numeros.py) e [05 — Antecessor e sucessor](05_antecessor_sucessor.py).

## 7. Operadores aritméticos

Operadores combinam valores para produzir resultados. Considere `a = 7` e `b = 2`:

| Operador | Operação | Exemplo | Resultado |
| --- | --- | --- | --- |
| `+` | Adição | `a + b` | `9` |
| `-` | Subtração | `a - b` | `5` |
| `*` | Multiplicação | `a * b` | `14` |
| `/` | Divisão | `a / b` | `3.5` |
| `//` | Divisão com arredondamento para baixo | `a // b` | `3` |
| `%` | Resto da divisão | `a % b` | `1` |
| `**` | Potência | `a ** b` | `49` |

`/` produz um `float` mesmo quando a divisão é exata, como em `8 / 2`, que resulta em `4.0`. Para números negativos, `//` arredonda em direção a menos infinito: `-7 // 2` resulta em `-4`, e não em `-3`. O resto acompanha essa regra: `-7 % 2` resulta em `1`. A relação `a == (a // b) * b + (a % b)` vale quando `b` não é zero.

Não se pode usar zero como divisor em `/`, `//` ou `%`; isso causa `ZeroDivisionError`. Se um divisor vier do usuário, verifique se é zero antes da operação. O resto também ajuda a verificar paridade: um inteiro é par quando seu resto por `2` é `0`.

Atalhos como `pontos += 1` equivalem a `pontos = pontos + 1`: calculam e reatribuem o valor. A variável precisa já existir.

**Pratique:** [06 — Operadores aritméticos](06_operadores_aritmeticos.py), [08 — Conversor de temperatura](08_conversor_temperatura.py) e [09 — Desconto](09_desconto_produto.py).

## 8. Expressões e ordem das operações

Uma **expressão** combina valores, variáveis e operadores para produzir um resultado. Assim como na matemática, a ordem importa: parênteses vêm primeiro; depois potência; depois multiplicação, divisões e resto; por fim adição e subtração. Operadores de mesma prioridade geralmente são avaliados da esquerda para a direita; potências agrupam da direita para a esquerda.

```python
print(2 + 3 * 4)      # 14
print((2 + 3) * 4)    # 20
print(2 ** 3 ** 2)    # 512, isto é, 2 ** (3 ** 2)
```

Use parênteses quando ajudarem a deixar o raciocínio claro. Por exemplo, a média de três valores é `(a + b + c) / 3`; em `a + b + c / 3`, apenas `c` é dividido por 3. Compare o resultado esperado à conta antes de executar.

**Pratique:** [07 — Média de notas](07_media_notas.py).

## 9. Comparações e valores booleanos

Uma **condição** é uma expressão que pode ser avaliada para decidir um caminho. Comparações produzem `True` ou `False`:

| Operador | Significado | Exemplo verdadeiro |
| --- | --- | --- |
| `==` | Igual | `5 == 5` |
| `!=` | Diferente | `5 != 3` |
| `>` | Maior | `5 > 3` |
| `<` | Menor | `3 < 5` |
| `>=` | Maior ou igual | `5 >= 5` |
| `<=` | Menor ou igual | `3 <= 5` |

```python
temperatura = 22
print(temperatura > 20)   # True
print(temperatura == 20)  # False
```

Na comparação de textos, maiúsculas, espaços e acentos importam: `"Ana" == "ana"` é `False`. Para verificar um intervalo inclusivo, podemos escrever `0 <= nota <= 10`, equivalente a `nota >= 0 and nota <= 10`. Ao ler o enunciado, observe se as fronteiras estão incluídas: “maior que 5” usa `> 5`; “a partir de 5” usa `>= 5`.

**Pratique:** [10 — Par ou ímpar](10_par_ou_impar.py), [11 — Comparar números](11_comparar_numeros.py) e [13 — Validação de nota](13_validacao_nota.py).

## 10. Operadores lógicos

Eles combinam ou invertem condições. Considere `A` e `B` como resultados booleanos:

| A | B | `A and B` | `A or B` | `not A` |
| --- | --- | --- | --- | --- |
| `False` | `False` | `False` | `False` | `True` |
| `False` | `True` | `False` | `True` | `True` |
| `True` | `False` | `False` | `True` | `False` |
| `True` | `True` | `True` | `True` | `False` |

- `and`: as duas condições precisam ser verdadeiras.
- `or`: basta pelo menos uma ser verdadeira; também é verdadeiro quando ambas são.
- `not`: inverte o valor lógico da condição.

```python
idade = 20
possui_ingresso = True
print(idade >= 18 and possui_ingresso)  # True
print(idade < 12 or idade >= 60)        # False
print(not possui_ingresso)              # False
```

Escreva cada comparação por completo: `idade == 12 or idade == 13`. A expressão `idade == 12 or 13` não verifica as duas idades: em Python, valores podem ser avaliados como verdadeiros ou falsos, e `or` pode devolver um dos próprios valores. Entre os operadores lógicos, `not` tem prioridade sobre `and`, que tem prioridade sobre `or`. Use parênteses para deixar condições longas claras.

Python avalia `and` e `or` da esquerda para a direita e pode parar quando o resultado já está definido. Isso é útil, por exemplo, em `divisor != 0 and numero / divisor > 2`: se o divisor for zero, a divisão não será avaliada.

**Pratique:** [14 — Acesso ao evento](14_acesso_evento.py).

## 11. Tomada de decisão

Uma decisão executa instruções conforme o resultado de uma condição. Em Python usamos `if`, `elif` e `else`:

```python
temperatura = 18

if temperatura < 15:
    print("Está frio")
elif temperatura < 25:
    print("Está agradável")
else:
    print("Está quente")
```

A saída é `Está agradável`. O programa testa as condições de cima para baixo e executa apenas o primeiro bloco verdadeiro daquela cadeia. Se nenhuma condição for verdadeira, executa `else`, quando ele existe. Pode haver vários `elif`, nenhum `elif` e nenhum `else`. `else` não recebe condição.

Os dois-pontos (`:`) marcam o início de um bloco. A **indentação** — espaços no começo da linha — mostra quais instruções pertencem ao bloco. Por convenção, use quatro espaços em cada nível e não misture tabulações e espaços.

```python
saldo = 50
compra = 30

if compra <= saldo:
    saldo = saldo - compra
    print("Compra aprovada")

print("Saldo:", saldo)  # Fora do if: sempre executa.
```

Um `if` independente é avaliado mesmo depois de outro `if`; já `elif` só é avaliado se as condições anteriores da mesma cadeia forem falsas. Isso faz diferença quando as condições se sobrepõem. Também é possível colocar um `if` dentro de outro, formando decisões aninhadas.

Planeje as faixas sem deixar lacunas ou sobreposição acidental. No exemplo da temperatura, `15` entra na segunda faixa e `25` na última. Teste valores abaixo, iguais e acima de cada fronteira. Quando houver cálculos inválidos, como divisão por zero, coloque a verificação **antes** do cálculo.

**Pratique:** [12 — Situação do aluno](12_situacao_aluno.py), [13 — Validação de nota](13_validacao_nota.py) e [15 — Calculadora condicional](15_calculadora_condicional.py).

## 12. Formatação de textos e números

Uma **f-string** facilita inserir valores em um texto: coloque `f` antes das aspas e expressões entre chaves.

```python
produto = "Caderno"
valor = 12.5
print(f"{produto}: R$ {valor:.2f}")
```

Saída: `Caderno: R$ 12.50`. Em `:.2f`, o `f` indica formato decimal de ponto fixo e `.2` pede duas casas decimais na apresentação. O valor guardado em `valor` continua o mesmo. Expressões também podem aparecer dentro das chaves, como `f"Total: {valor * 2:.2f}"`.

**Pratique:** [07 — Média de notas](07_media_notas.py) e [09 — Desconto](09_desconto_produto.py).

## 13. Como analisar, testar e corrigir

Antes de escrever, transforme o enunciado em perguntas:

1. **Entrada:** quais dados recebo? Qual o tipo e o formato de cada um?
2. **Processamento:** quais contas ou decisões preciso fazer e em qual ordem?
3. **Saída:** o que devo informar e em qual formato?
4. **Restrições:** há limites, valores inválidos ou operações que precisam ser verificadas?
5. **Teste de mesa:** escolha uma entrada e acompanhe no papel o valor de cada variável e o caminho percorrido.

Por exemplo, para informar se uma compra de R$ 35 cabe em um orçamento de R$ 40: entrada são os dois valores; processamento é comparar `35 <= 40`; saída é a mensagem correspondente. Depois teste compra igual ao orçamento e compra maior que ele.

Ao testar, inclua valores comuns, zero quando fizer sentido, negativos se forem permitidos e valores nas fronteiras. Compare resultado obtido e esperado. Para localizar um problema, confira a mensagem de erro, a linha indicada, os valores e a ordem das operações. `print()` temporários podem ajudar a acompanhar as variáveis.

| Situação | O que observar |
| --- | --- |
| `SyntaxError` | Falta de aspas, parênteses, dois-pontos ou outra regra de escrita. |
| `IndentationError` | Espaços incorretos em um bloco. |
| `NameError` | Nome digitado de forma diferente ou usado antes da atribuição. |
| `ValueError` | Texto incompatível com a conversão, como `int("abc")`. |
| `TypeError` | Operação entre tipos incompatíveis, como texto mais número. |
| `ZeroDivisionError` | Divisor zero em `/`, `//` ou `%`. |
| Resultado incorreto sem erro | Reveja o raciocínio, as condições, as fronteiras e os parênteses. |

O último caso é um **erro lógico**: o programa roda, mas não resolve o problema corretamente. Uma mensagem de erro é uma pista; leia também as linhas anteriores, porque a causa pode estar antes da linha apontada.

## 14. Revisão do bloco

Tente responder com suas palavras antes de consultar o texto:

1. Qual a diferença entre entrada, processamento e saída? Descreva os três em um problema do cotidiano.
2. O que é um algoritmo? Por que testar os passos antes de escrever código?
3. Qual a diferença entre `10`, `10.0` e `"10"`? O que `input()` devolve?
4. Qual a diferença entre `=`, `==` e `!=`?
5. O que `/`, `//` e `%` fazem? Por que verificar um divisor antes de usá-lo?
6. Por que `(a + b) / 2` e `a + b / 2` podem dar resultados diferentes?
7. Quando usar `and`, `or` e `not`? `or` aceita as duas condições verdadeiras?
8. Como `if`, `elif` e `else` escolhem um caminho? O que a indentação determina?
9. Como testar uma regra que aceita valores de 0 a 10, inclusive?
10. Qual a diferença entre um erro que interrompe o programa e um erro lógico?

Em seguida, avance pelos [exercícios do bloco 01 no planejamento](../PLANEJAMENTO.md#01--básico-01-basico) e refaça alguns sem consultar suas primeiras soluções. Para referência adicional, consulte o [tutorial oficial de Python](https://docs.python.org/pt-br/3/tutorial/).
