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

Os registradores depois da computação agora possuem os valores `r0 = 6` e `r1 = 0`. O programa acabou também por executar
uma função `f`. Podemos escrever a função `f` recebendo como parâmetro `r1` e depois `r0` recebendo o valor retornado da execução da função `f`.

```
f(r1) = 2 * r1 + 2
r0 = f(r1)
```

Podemos até supor outros valores para `r1` de modo a prever o que o programa irá resultar.

* Para `f(0)` teremos `f(0) = 2 * 0 + 2 = 2`. Logo, `r0 = 2`
* Para `f(1)` teremos `f(1) = 2 * 1 + 2 = 4`. Logo, `r0 = 4`
* Para `f(2)` teremos `f(2) = 2 * 2 + 2 = 6`. Logo, `r0 = 6`

### Projeto de um Minsky-like Machine

Assim como outros formalismos de Counter Machine, podemos decompor algumas instruções de maneira a
simplificar a implementação ou demonstração de execução.

A instrução `JZDEC(r, z_true, z_false)` realiza um **jump zero**, isto é, faz **IC** receber o valor de `z_true`
caso `r` seja `0`. Caso `r` seja diferente de `0`, faz **IC** receber o valor de `z_false` _e_ `r` é decrementado, ou seja, `r = r - 1`. Portanto, podemos desmembrar sem descaracterização de definição `JZDEC` em 2 instruções:

```
JZDEC(r, z_true, z_false) ::=
    I(z): BEQZ(r, z_true, I(z+1)) com z_true diferente de z+1
    I(z+1): DEC(r, z_false)
```

Eu trouxe a definição de `JZDEC` em outros termos que precisam seguir uma condição exata para ser capaz de substituir sem prejuízo das operações definidas por Minsky. No entanto, isso não quer dizer que `BEQZ` e `DEC` não possam ser usadas para outros propósitos, pois assim como elas em determinadas condições são capazes de simular `JZDEC`, também são capazes
de executar novas funções.

Agora podemos dizer que existe uma nova Counter Machine definida por

```
INC(r, z)
DEC(r, z)
BEQZ(r, z_true, z_false)
```

#### Eliminação de jumps para `INC` e `DEC`

A razão que torna necessário a explicitação dos valores de **IC** das instruções `INC` e `DEC` é por puro formalismo, porque a entidade abstrata que executa os jumps precisa saber o valor que **IC** precisará assumir seguindo `IC <- z`.

Imaginemos que essa entidade abstrata seja capaz de fazer essa atribuição de **IC** para cada elemento de `I`. Chamo essa entidade abstrata de **Control Unit**, responsável por obter a instrução `I(IC)` e, ao término da execução, obter a próxima instrução `I(IC + 1)`.

#### Eliminação da instrução `HALT`

A instrução `HALT` existe para indicar para a entidade abstrata que executa o programa para parar de executar. Com a criação de uma **Unit Control** ou **UC**, quando **UC** alcançar uma posição em `I(IC)` sem instrução correspondente,  
podemos implicitamente provocar um `HALT`. Logo,

```
HALT ::= I(IC) ∉ I
```

#### λnorma Counter Machine

O projeto de um Minsky-like Machine eu chamei de simplesmente de **λnorma**. 

* Possui as instruções

```
INC(r)
DEC(r)
BEQZ(r, z_true, z_false)
```

* Seja `I` o **programa** e uma função `I(PC)` com `PC ∈ Z`.

* Há uma **Unit Control** ou **UC** que descreve

```
UC executa PC = 0
Executar I(0)
PC <- PC + 1

UC executa PC = 1
Executar I(1)
PC <- PC + 1

...

UC executa PC = N
Executar I(PC)
PC <- PC + 1
```

* Há um state chamado `HALT` que é especificado como

```
HALT ::= I(PC) ∉ I
```

* A memória de registradores é constituída por uma lista de números inteiros `R = {r0, r1, ..., rn}`.


