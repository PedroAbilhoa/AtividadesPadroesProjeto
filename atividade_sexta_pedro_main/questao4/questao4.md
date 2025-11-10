# Questão 4 – Sistema de Validação de NF-e

## Contexto

O sistema valida documentos fiscais eletrônicos (NF-e) aplicando várias regras em sequência, onde cada validador é especializado em um aspecto do documento.

---

## Requisitos do Problema

Cada validador especializado verifica um aspecto da NF-e.

A cadeia deve suportar validações condicionais (ex: se um falhar, pular outro).

Implementar circuit breaker que interrompe após 3 falhas.

Implementar rollback para validadores que modificam o documento.

Cada validador possui timeout individual.
---

## Padrões de Projeto Utilizados

Chain of Responsibility
A sequência de validadores (ValidadorSchemaXml, ValidadorCertificadoDigital, ValidadorRegrasFiscais, ValidadorBancoDados, ValidadorSefaz) é encadeada e processada na ordem.

Motivo da escolha: Este padrão funciona como uma "linha de montagem". A NF-e passa por cada validador (estação) em ordem. Cada estação faz sua parte e decide se a NF-e pode seguir para a próxima. Isso é perfeito para o problema, pois nos permite adicionar, remover ou reordenar as estações de validação facilmente, sem precisar bagunçar a lógica principal do sistema.
---

### 2. Command + Rollback
Cada Validador é tratado como um comando autônomo que pode:

Executar (validar(...))

Desfazer (rollback(...))

**Motivo da escolha:**  
Alguns validadores não apenas leem, mas alteram a NF-e (ex: calculando impostos). Se um passo lá na frente falhar, precisamos de um "botão de desfazer". Tratar cada validador como um "Comando" nos dá exatamente isso: cada um sabe como executar sua ação (validar) e também como reverter o que fez (rollback), atendendo ao requisito de forma limpa.
---

### 3. Circuit Breaker
Implementado dentro de CadeiaValidacao, interrompe o fluxo após 3 falhas consecutivas, evitando sobrecarga e ações desnecessárias.

**Motivo da escolha:**  
Isso é, literalmente, um "disjuntor". Se o sistema começar a receber uma enxurrada de NF-es inválidas (3 falhas seguidas), ele "desarma" e para de tentar. Isso protege o sistema de gastar recursos processando algo que claramente está errado e evita sobrecarregar serviços externos (como o da SEFAZ) com requisições inúteis.
---

### 4. Timeout
Cada etapa possui tempo máximo configurável (Future.get(timeout)).

**Motivo da escolha:**  
Não podemos ficar esperando para sempre, especialmente por serviços externos (como a SEFAZ). Cada validador tem um "cronômetro". Se ele não terminar seu trabalho no tempo estipulado, o sistema o considera como "falho" e aborta aquela etapa. Isso garante que o sistema continue ágil e não "congele" por causa de um único passo lento.

---

## Justificativas de Design


Encadear múltiplas validações: Uma "esteira" (CadeiaValidacao) que passa a NF-e por cada Etapa.	--> Chain of Responsibility
Parar após 3 falhas: Um contador de falhas que "desliga a chave" da esteira. -->	Circuit Breaker

Validadores independentes:	Uma "interface contrato" (Validador) que todos assinam. -->	Strategy / Command

Reverter mudanças: Se a esteira falhar, ela volta chamando o rollback() de quem já rodou. --> Command + Rollback

Controle de tempo de execução:	Um "cronômetro" (Future.get(timeout)) para cada etapa.	--> Timeout Handling

Dependências condicionais:	A própria "esteira" tem a inteligência de pular etapas se necessário. --> Conditional Chain

---

## Princípios SOLID aplicados

SRP	Cada classe tem seu papel. O ValidadorSchemaXml só sabe de XML. A CadeiaValidacao só sabe organizar a fila. Cada um foca no seu trabalho.

OCP	Se o governo criar uma nova regra, basta criar um ValidadorRegraNova e encaixá-lo na "esteira", sem alterar os validadores que já existem.

LSP	A "esteira" trata todos os validadores da mesma forma. Para ela, não importa se o validador consulta um banco de dados ou a SEFAZ, desde que ele cumpra o contrato Validador.

ISP	O contrato (Validador) é enxuto, exigindo apenas os métodos que todos precisam ter: validar e rollback. Nada a mais, nada a menos.

DIP	A CadeiaValidacao (a "esteira") não depende de nenhum validador concreto. Ela depende da abstração (Validador). Isso nos dá flexibilidade total para montar a fila de validação que quisermos.

---

## Validadores Implementados

1-ValidadorSchemaXml - Verifica estrutura XML contra XSD - Somente leitura
2-ValidadorCertificadoDigital - Verifica validade e revogação do certificado - Somente leitura
3-ValidadorRegrasFiscais - Calcula impostos - Modifica documento
4-ValidadorBancoDados - Verifica duplicidade e insere número - Modifica documento + rollback
5-ValidadorSefaz - Consulta online da SEFAZ - Somente leitura
---

