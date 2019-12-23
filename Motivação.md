Os avanços da computação Cloud nos permitiram imaginar e elaborar novas aplicações e diferentes abordagens sobre a resolução de problemas clássicos da Ciência da Computação. Eu elaborei este projeto como uma demonstração e simples exercício de como poderíamos repensar umas das principais definições formais que trata sobre máquinas abstratas equivalentes à definição da Máquina Universal de Turing.

A computação carrega alguns princípios inerentes que possuem uma incrível capacidade de transmitir as próprias definições e os problemas clássicos (alguns sem resposta) não se importando a forma: seja por meio de uma mentalização de uma máquina abstrata, expressões e linguagens ou até mesmo nas pecinhas que compõem a Cloud: um monte de máquinas virtuais, configurações de rede e roteamento. Tudo isso, sem exceção, é contaminado pelos mesmos princípios computacionais que governam a Teoria da Computação desde a formalização matemática do início do século XX por Alonzo Church e Alan Turing.

Depois de toda a elaboração deste projeto, foi possível implementar um simulador de umas das definições formais mais simplórias da Teoria da Computação que trata sobre Máquinas de Contagem ou de Registradores - costumamos chamar de NORMA (Number Theoretic Register Machine) (Bird, 1976).

Entretanto, qual artifício de implementação fiz uso? AWS Lambda e AWS Step Functions. Novamente, a Cloud carrega as mesmas velhas características que um computador mentalizado num papel possui. Isso é o que alimentou minha certeza de que nada sairia fora do esperado.

Busquei algumas inspirações de como eu poderia tornar o design das instruções mais simples e como eu poderia lidar com divisão das tarefas computacionais. Mais a frente eu explico. É importante informar que eu não visei otimalidades ou truques de performance. Eu somente repensei como eu poderia remontar os blocos que fazem parte da realidade funcional dos computadores.

Vale a nota de que a simulação implementada produziu um computador limitado em memória que por sua vez é também uma Máquina Virtual primitiva, feita de funções lambda em NodeJS com transições de estado definidos pelo Amazon States Language.

## Register Machine

Em Teoria da Computação, existe uma série de formalismos que definem máquinas que possuem poder
computacional equivalentes de tal forma ser possível simular a Máquina Universal de Turing, que é
nossa base atual do significado de se "fazer computação" independente da maneira na qual essas máquinas
computacionais são implementadas.

Existem diversos modelos que definem essas máquinas teóricas. Uma das mais simples é a Minsky's Counter Machine.

### Minsky's Counter Machine

Diversos cientistas da computação teorizaram um conjunto de características simples que um Counter Machine
poderia ser capaz de executar. Um dos cientistas proeminentes foi Marvin Minsky, co-fundador do departamento
de Inteligência Artificial do Massachusetts Institute of Technology (MIT). 

Em 1961, Marvin Minsky descreveu que um Counter Machine poderia ser constituído por 2 instruções:

```
INC(r, z)
JZDEC(r, z_true, z_false)
```

Onde `r` é chamado de registrador, que pode armazenar um número inteiro não-negativo, `z` é a posição
da Instrução na lista `I`. O programa é definido por `I`, sendo uma lista de instruções que pode receber apelidos chamados de **labels**. Acrescenta-se uma instrução `HALT` indicando parada da execução.

Outros modelos de Counter Machine estabelecem uma entidade chamada **Instruction Counter** ou **IC**,
que é um registro que armazena um número inteiro não-negativo indicando a posição de leitura
de uma entidade abstrata capaz de executar cada elemento de `I`.

#### Exemplo de Programa para Minsky Machine

Seja `I` a lista de instruções com `I = I0, I1, I2` e R o conjunto de registradores com `R = {r0, r1}`.
Inicialmente, podemos deixar os registradores com os valores de entrada `r0 = 0` e `r1 = 2`.

Abaixo, cada elemento de `I` é definido como:

```
I0: INC(r0, I1)
I1: INC(r0, I2)
I2: JZDEC(r1, I3, I0)
I3: HALT
```

Suponhando-se uma entidade abstrata capaz de executar a lista `I`. Ela irá proceder:

```
faça IC <- I0 equivalente IC <- 0
execute I0: INC(r0, I1), logo r0 = 0 + 1 = 1; faça IC <- I1 equivale IC <- 1
execute I1: INC(r0, I2), logo r0 = 1 + 1 = 2; faça IC <- I2 equivale IC <- 2
execute I2: JZDEC(r1, I3, I0) equivale if r1 is 0 then faça IC <- I3 else faça IC <- I0
                              equivale if 2 is 0 then faça IC <- 3 else faça IC <- 0;
                              faça IC <- 0 e r1 = r1 - 1 = 2 - 1 = 1. Logo r1 = 1.

execute I0: INC(r0, I1), logo r0 = 2 + 1 = 3; faça IC <- I1 equivale IC <- 1
execute I1: INC(r0, I2), logo r0 = 3 + 1 = 4; faça IC <- I2 equivale IC <- 2
execute I2: JZDEC(r1, I3, I0) equivale if r1 is 0 then faça IC <- I3 else faça IC <- I0
                              equivale if 1 is 0 then faça IC <- 3 else faça IC <- 0;
                              faça IC <- 0 e r1 = r1 - 1 = 1 - 1 = 0. Logo r1 = 0.

execute I0: INC(r0, I1), logo r0 = 4 + 1 = 5; faça IC <- I1 equivale IC <- 1
execute I1: INC(r0, I2), logo r0 = 5 + 1 = 6; faça IC <- I2 equivale IC <- 2
execute I2: JZDEC(r1, I3, I0) equivale if r1 is 0 then faça IC <- I3 else faça IC <- I0
                              equivale if 0 is 0 then faça IC <- 3 else faça IC <- 0;
                              faça IC <- 3.

execute I3: HALT. Portanto, fim do programa.
```

Os registradores depois da computação agora são `r0 = 6` e `r1 = 0`.

A computação do programa realizou uma operação aritmética em particular. Como temos 2 instruções de incrementos a `r0` independente do valor de `r1`, qualquer instrução sempre irá somar a constante 2 de forma a produzir uma função

```
r0 = 2r1 + 2
```

Nomeando a constante chamando de `c` teremos

```
r0 = c * r1 + c
equivale r0 = c(r1 + 1)
```

Essa função `f` pode ser definida como

```
f = c(r1 + 1) - r0
f(r1, r0, c) = c(r1 + 1) - r0
```

f(2, 0, 2) = 2(0 + 1) - 2 = 2 - 2 = 0
f(2, 0, 1) = 1(0 + 1) - 2 = 1 - 2 = -1

## O Design e Inspiração Arquitetural

....inspiração no modelo de Von Neumann e na construção de Unidade de Controle

