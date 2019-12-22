Os avanços da computação Cloud nos permitiram imaginar e elaborar novas aplicações e diferentes abordagens sobre a resolução de problemas clássicos da Ciência da Computação. Eu elaborei este projeto como uma demonstração e simples exercício de como poderíamos repensar umas das principais definições formais que trata sobre máquinas abstratas equivalentes à definição da Máquina Universal de Turing.

A computação carrega alguns princípios inerentes que possuem uma incrível capacidade de transmitir as próprias definições e os problemas clássicos (alguns sem resposta) não se importando a forma: seja por meio de uma mentalização de uma máquina abstrata, expressões e linguagens ou até mesmo nas pecinhas que compõem a Cloud: um monte de máquinas virtuais, configurações de rede e roteamento. Tudo isso, sem exceção, é contaminado pelos mesmos princípios computacionais que governam a Teoria da Computação desde a formalização matemática do início do século XX por Alonzo Church e Alan Turing.

Depois de toda a elaboração deste projeto, foi possível implementar um simulador de umas das definições formais mais simplórias da Teoria da Computação que trata sobre Máquinas de Contagem ou de Registradores - costumamos chamar de NORMA (Number Theoretic Register Machine) (Bird, 1976).

Entretanto, qual artifício de implementação fiz uso? AWS Lambda e AWS Step Functions. Novamente, a Cloud carrega as mesmas velhas características que um computador mentalizado num papel possui. Isso é o que alimentou minha certeza de que nada sairia fora do esperado.

Busquei algumas inspirações de como eu poderia tornar o design das instruções mais simples e como eu poderia lidar com divisão das tarefas computacionais. Mais a frente eu explico. É importante informar que eu não visei otimalidades ou truques de performance. Eu somente repensei como eu poderia remontar os blocos que fazem parte da realidade funcional dos computadores.

Vale a nota de que a simulação implementada produziu um computador limitado em memória que por sua vez é também uma Máquina Virtual primitiva, feita de funções lambda em NodeJS com transições de estado definidos pelo Amazon States Language.

## Minsky's Counter Machine

...defina um computador de contagem de Minsky que usa {inc, dec, beqz(r, z_true, z_false)}


## O Design e Inspiração Arquitetural

....inspiração no modelo de Von Neumann e na construção de Unidade de Controle

