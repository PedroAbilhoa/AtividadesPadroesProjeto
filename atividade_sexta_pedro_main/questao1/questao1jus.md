# Questão 1 – Sistema de Cálculo de Risco

## Contexto
Sistema financeiro que processa métricas de risco usando diferentes algoritmos:  
- Value at Risk (VaR)  
- Expected Shortfall (Perda Esperada)  
- Stress Testing (Teste de Estresse)

O cliente precisa trocar o algoritmo de risco dinamicamente, sem conhecer detalhes técnicos.

---

## Padrões de Projeto Utilizados

### 1. Strategy (`AlgoritmoDeRisco`)
Permite alternar entre diferentes algoritmos em tempo de execução. Cada cálculo de risco é encapsulado em uma estratégia concreta:
AlgoritmoVaR
AlgoritmoPerdaEsperada
AlgoritmoTesteEstresse

**Motivo de escolha:**  
Motivo da escolha: A escolha do Strategy foi natural porque ele permite exatamente o que o cliente pediu: trocar o algoritmo de risco a qualquer momento, sem complicação. Isso limpa o código, evitando um amontoado de "if/else" e, o melhor, facilita adicionar novos algoritmos no futuro sem quebrar o que já funciona (seguindo o Princípio Aberto/Fechado).
---

### 2. Context Object (`ContextoRisco`)
Agrupa e compartilha parâmetros complexos entre os algoritmos, como:
Valor do portfólio
Nível de confiança
Dados de mercado (mapa de parâmetros financeiros)

**Motivo da escolha:**  
Como todos os algoritmos "bebem" da mesma fonte de dados (valor do portfólio, dados de mercado, etc.), criamos um "pacote" único para carregar essas informações. Usar um Objeto de Contexto evita ter que passar um milhão de parâmetros soltos para todo lado, o que simplifica muito a manutenção e impede a duplicação desnecessária de código (respeitando a Responsabilidade Única).

---

### 3. Simple Factory (`FabricaAlgoritmoDeRisco`)
Responsável por instanciar os algoritmos com base em uma chave de negócio (ex.: `"var"`,`"stress"`).  O cliente não precisa conhecer construtores nem classes concretas.

**Motivo da escolha:**  
A fábrica funciona como um "cardápio". O cliente só precisa pedir o cálculo que quer (ex: "var" ou "stress") e a fábrica se vira para criar e entregar o objeto certo. Isso atende perfeitamente à regra de negócio que pedia para o cliente não ter que se preocupar com os detalhes técnicos de qual classe instanciar.

---

### 4. Context Holder / Orquestrador (`MotorDeRisco`)
Mantém a estratégia atual e executa o cálculo. Permite trocar o algoritmo em runtime de forma segura e centralizada.

**Motivo da escolha:**  
O Motor é o "maestro" do sistema. Ele guarda qual estratégia (algoritmo) está ativa e manda ela calcular quando preciso. Isso é ótimo porque separa o gerenciamento da troca de algoritmos da execução do cálculo em si, deixando o código mais organizado (SRP) e fazendo com que as partes principais do sistema dependam de contratos, e não de implementações específicas (DIP).

---

### 5. DTO (`ResultadoRisco`)
Padroniza a saída do cálculo, desacoplando o cliente das implementações concretas.

---

## Justificativas Gerais

Precisava trocar algoritmos facilmente.	Padrão Strategy foi a solução.

Muitos dados eram iguais para todos os cálculos.	Agrupei tudo em um Context Object.

O cliente não podia saber como criar cada algoritmo.	A Simple Factory esconde essa complexidade.

Algo precisava gerenciar a troca e a execução.	O MotorDeRisco (Orquestrador) faz esse papel.

Queria um código fácil de manter e crescer.	Segui o princípios SOLID.

---

## Princípios SOLID aplicados

SRP (Resp. Única)Cada peça faz só o seu trabalho (uma classe calcula, outra guarda dados, outra orquestra).

OCP (Aberto/Fechado)Se um novo cálculo de risco surgir, basta criar uma nova estratégia sem precisar alterar o motor.

LSP (Subst. Liskov)Qualquer algoritmo novo que criarmos funcionará no sistema, desde que siga o "manual" (a interface AlgoritmoDeRisco).

ISP (Segregação de Interface)A interface é enxuta, pedindo só o essencial (nome() e calcular()), sem sobrecarregar as classes com métodos que elas não usam.

DIP (Inversão de Dependência)O sistema "conversa" com abstrações (interfaces), não com as classes concretas. Isso dá muito mais flexibilidade para trocar peças.
---

