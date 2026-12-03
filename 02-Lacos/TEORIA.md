# 02 — Laços de repetição em Python

Nos exercícios de contagem, uma única linha com `print(numero)` mostra vários números. Como isso acontece se a linha só aparece uma vez no arquivo? Ela está dentro de um **laço**, um trecho do programa que pode ser executado várias vezes. Cada passagem pelo bloco é uma **iteração**.

Para estudar, tente prever a saída de cada exemplo antes de executá-lo. No VS Code, use `Ctrl + Shift + V` para ler o guia formatado.

## Sumário

1. [Repetição com while](#1-repetição-com-while)
2. [Validação de entrada](#2-validação-de-entrada)
3. [Percursos com for e range](#3-percursos-com-for-e-range)
4. [Contadores e acumuladores](#4-contadores-e-acumuladores)
5. [Parada com sentinela e break](#5-parada-com-sentinela-e-break)
6. [Pular uma iteração com continue](#6-pular-uma-iteração-com-continue)
7. [Laços aninhados](#7-laços-aninhados)
8. [Revisão e prática](#8-revisão-e-prática)

## 1. Repetição com while

Imagine uma impressora com sete folhas. Cada cópia de um folheto usa duas. Para saber se dá para imprimir mais uma cópia, a impressora precisa verificar o estoque **antes de cada impressão**. Em Python, `while` significa “enquanto” e faz essa verificação.

```python
folhas = 7

while folhas >= 2:
    folhas -= 2
    print(f"Folhas restantes: {folhas}")

print("Impressão encerrada.")
```

Leia `while folhas >= 2` como “enquanto houver pelo menos duas folhas”. Quando o teste dá `True`, Python executa as duas linhas recuadas e volta ao teste. A instrução `folhas -= 2` equivale a `folhas = folhas - 2`. Quando o teste dá `False`, a execução segue para a linha depois do bloco.

Um **teste de mesa** acompanha os valores à mão, na ordem em que o programa os usa.

| Folhas antes do teste | `folhas >= 2` | Mensagem exibida no bloco |
| --- | --- | --- |
| 7 | `True` | Folhas restantes: 5 |
| 5 | `True` | Folhas restantes: 3 |
| 3 | `True` | Folhas restantes: 1 |
| 1 | `False` | Nenhuma |

A saída termina com `Impressão encerrada.` uma única vez, porque esse último `print` está alinhado com o `while`. Se você começar com apenas uma folha, a primeira verificação já dá `False` e o programa vai direto à mensagem final.

Ao escrever um `while`, identifique o **valor inicial**, a **condição para continuar** e **o que muda a cada volta**. Se a linha `folhas -= 2` ficar fora do bloco, a impressora começará com sete folhas e testará esse mesmo valor para sempre. Se isso acontecer durante um teste no terminal, use `Ctrl + C` para interromper o programa.

Nos dois exercícios da pasta, observe o sinal da atualização e o valor que ainda deve aparecer na última volta. Na contagem regressiva, o que apareceria na tela se você diminuísse o número antes do `print`? [01 — Contagem crescente](01_contagem-crescente.py) · [02 — Contagem regressiva](02_contagem-regressiva.py)

## 2. Validação de entrada

Uma reserva aceita de uma a quatro pessoas. Se alguém digitar `6`, o programa precisa oferecer outra tentativa. O `while` permite repetir a pergunta quantas vezes forem necessárias.

```python
pessoas = int(input("Reserva para quantas pessoas (1 a 4)? "))

while pessoas < 1 or pessoas > 4:
    print("Escolha uma quantidade de 1 a 4.")
    pessoas = int(input("Reserva para quantas pessoas (1 a 4)? "))

print(f"Reserva confirmada para {pessoas}.")
```

A leitura antes do laço fornece o primeiro valor para o teste. A leitura dentro dele permite substituir um valor recusado. Com as entradas `6`, `0` e `4`, o aviso aparece duas vezes e a reserva é confirmada para quatro pessoas. Se a primeira entrada for `1`, a confirmação é imediata.

Por que usar `or`? Basta o valor ficar abaixo do mínimo **ou** acima do máximo para pedir outra tentativa. As comparações estritas `<` e `>` deixam as duas pontas, `1` e `4`, entre as quantidades aceitas. O exemplo pressupõe que a pessoa digite um inteiro. Se ela digitar letras, `int()` gera um `ValueError` antes do teste de faixa. O tratamento desse erro aparece no bloco 04.

## 3. Percursos com for e range

Use `for` quando quiser fazer algo para cada valor de uma sequência. A cada volta, Python atribui o próximo valor à variável logo depois de `for`. Neste exemplo, qual letra aparecerá na segunda volta?

```python
for letra in "uva":
    print(letra)
```

As letras `u`, `v` e `a` aparecem nessa ordem, uma por linha. Depois do último caractere, o laço termina. Para percorrer uma sequência de **inteiros**, use `range`. O início é incluído e o limite final é excluído.

| Expressão | Valores percorridos | Como ler |
| --- | --- | --- |
| `range(4)` | `0, 1, 2, 3` | Começa em zero e avança de um em um. |
| `range(2, 5)` | `2, 3, 4` | Começa em dois e para antes de cinco. |
| `range(2, 9, 3)` | `2, 5, 8` | Soma três a cada passo. |
| `range(6, 0, -2)` | `6, 4, 2` | Subtrai dois a cada passo e para antes de zero. |
| `range(6, 0)` | Nenhum | O passo padrão é positivo e a faixa está em ordem decrescente. |

```python
for horario in range(8, 13, 2):
    print(f"Saída às {horario}h")
```

Os horários são 8h, 10h e 12h. O próprio `for` busca o próximo horário. Para conferir se entendeu o limite, troque `13` por `12` e preveja qual saída desaparecerá. O passo pode ser positivo ou negativo. Um passo zero gera `ValueError`.

## 4. Contadores e acumuladores

Em três dias de estudo, você quer saber **em quantos dias leu** e **quantas páginas leu ao todo**. Um dia com doze páginas acrescenta um à primeira medida e doze à segunda.

```python
dias_com_leitura = 0
total_paginas = 0

for dia in range(1, 4):
    paginas = int(input(f"Páginas lidas no dia {dia}: "))
    total_paginas += paginas
    if paginas > 0:
        dias_com_leitura += 1

print(f"Dias com leitura: {dias_com_leitura}")
print(f"Total de páginas: {total_paginas}")
```

O **contador** `dias_com_leitura` aumenta em um a cada dia que atende à condição. O **acumulador** `total_paginas` soma cada quantidade ao total anterior. Ambos começam em zero **antes** do laço para que o resultado de uma volta passe à seguinte. Experimente as entradas abaixo.

| Dia | Páginas informadas | Dias com leitura até aqui | Total de páginas até aqui |
| --- | --- | --- | --- |
| 1 | 12 | 1 | 12 |
| 2 | 0 | 1 | 12 |
| 3 | 6 | 2 | 18 |

Para calcular uma **média**, decida quais observações entram na conta. Nesses dados, a média por dia do período é `18 / 3`, ou seis páginas. A média por dia **com leitura** é `18 / 2`, ou nove páginas. Se o divisor depender dos dados, confira se ele é maior que zero antes de dividir.

Para acompanhar o **maior** ou o **menor** valor, guarde o primeiro valor lido como referência inicial para ambos. A cada leitura seguinte, compare o novo valor com cada referência e atualize a que precisar mudar. Pense em temperaturas de `-8`, `-3` e `-5` graus. Começando pela primeira leitura, o maior passa de `-8` para `-3`. Se você inicializasse o maior com zero, acabaria informando uma temperatura que ninguém mediu.

## 5. Parada com sentinela e break

Uma **sentinela** é um valor combinado para encerrar a leitura. Em um cadastro de títulos, podemos reservar a palavra `fim` para indicar que todos os livros já foram digitados. Como a decisão de parar vem logo depois de ler o título, podemos usar `break` nesse ponto.

```python
quantidade = 0

while True:
    titulo = input("Título do livro (ou fim para sair): ")
    if titulo == "fim":
        break
    quantidade += 1

print(f"Livros cadastrados: {quantidade}")
```

A condição `True` permite repetir o bloco indefinidamente. Ao ler `fim`, o `break` encerra o laço imediatamente e a execução segue para o `print` final. Colocar o teste **antes** de aumentar o contador garante que a palavra reservada fique fora da contagem. Digite `fim` logo na primeira pergunta para conferir qual é o resultado de um cadastro vazio.

Um menu funciona com a mesma ideia. Leia a opção no início de cada volta e verifique se ela pede para sair. Só depois peça os dados da operação escolhida. Assim, quem escolhe sair da calculadora termina o programa sem precisar digitar dois números.

## 6. Pular uma iteração com continue

Às vezes um valor deve ser ignorado e ainda há outros para examinar. Em um prédio com a sala 3 em manutenção, podemos percorrer as salas e anunciar apenas as disponíveis.

```python
for sala in range(1, 6):
    if sala == 3:
        continue
    print(f"Sala {sala} disponível")
```

Quando `sala` vale `3`, o `continue` pula as instruções restantes daquela volta. O `for` segue para a sala 4. A saída inclui as salas 1, 2, 4 e 5. Se você trocar `continue` por `break`, o percurso termina na sala 3 e apenas as salas 1 e 2 são anunciadas.

Em um `while`, `continue` volta diretamente ao teste da condição. Se o avanço de um contador estiver depois do `continue`, ele poderá ficar preso no mesmo valor. Ao prever a próxima volta, confira se a atualização ou a nova leitura será alcançada.

## 7. Laços aninhados

Para identificar as cadeiras de uma sala, é preciso combinar cada fileira com cada assento daquela fileira. Um laço pode ficar dentro de outro. Para cada volta do laço **externo**, o laço **interno** começa seu percurso desde o início.

```python
for fileira in range(1, 3):
    print(f"Fileira {fileira}")
    for assento in range(1, 4):
        print(f"  Assento {assento}")
```

```text
Fileira 1
  Assento 1
  Assento 2
  Assento 3
Fileira 2
  Assento 1
  Assento 2
  Assento 3
```

O título da fileira aparece duas vezes. A linha do assento é executada **2 × 3 = 6** vezes. A indentação mostra qual instrução pertence a cada nível. Um `break` dentro do laço dos assentos encerra somente o percurso dos assentos daquela fileira. O laço das fileiras ainda pode avançar.

## 8. Revisão e prática

1. Volte à impressora da seção 1. Com duas folhas, quantas cópias saem? O que mudaria se a condição fosse `folhas > 2`?
2. Quais valores aparecem em `range(5, -1, -2)`? O que você mudaria para contar de cinco até zero, de um em um?
3. No exemplo da leitura, o que acontece com o total se você mover `total_paginas = 0` para o início do bloco do `for`?
4. No cadastro de livros, preveja o resultado para as entradas `Lua`, `Sol` e `fim`. Em que linha a terceira volta termina?
5. Na sala de cadeiras, onde você colocaria um `print("Fim da fileira")` para que a mensagem aparecesse depois do último assento de cada fileira?

Para praticar, siga os exercícios 01 a 04 para contagem e entradas com `while`, 05 a 11 para percursos e cálculos, e 12 a 15 para controle de fluxo, laços aninhados e menu. Ao refazer a tabuada com `while` e com `for`, compare quem fornece o primeiro multiplicador, quem o atualiza e quando a repetição termina. [Exercícios do bloco 02 no planejamento](../PLANEJAMENTO.md#02--laços-02-lacos)
