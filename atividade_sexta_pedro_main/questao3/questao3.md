# Questão 3 – Sistema de Controle de Usina Nuclear

## Contexto

Você está modelando um sistema de controle para uma usina nuclear com estados complexos de operação.  
A usina pode estar em um dos seguintes estados:

- `DESLIGADA`
- `OPERACAO_NORMAL`
- `ALERTA_AMARELO`
- `ALERTA_VERMELHO`
- `EMERGENCIA`
- `MANUTENCAO` (modo especial)

---

## Requisitos

Cada transição de estado deve validar condições de temperatura, pressão e radiação.

Algumas transições são bidirecionais, outras são unidirecionais.

Deve-se evitar transições circulares perigosas.

O estado EMERGENCIA só pode ser ativado após ALERTA_VERMELHO.

Deve haver um modo manutenção, que sobreescreve os estados normais temporariamente.

### Regras de transição:

OPERACAO_NORMAL → ALERTA_AMARELO	temperatura > 300°C

ALERTA_AMARELO → ALERTA_VERMELHO	temperatura > 400°C por mais de 30s

ALERTA_VERMELHO → EMERGENCIA	sistema de resfriamento falhar

---

## Padrões de Projeto Utilizados

### 1. State
Cada estado da usina (DESLIGADA, OPERACAO_NORMAL, ALERTA_AMARELO, ALERTA_VERMELHO, EMERGENCIA, MANUTENCAO) é representado como uma classe concreta que implementa a interface EstadoUsina.

**Motivo da escolha:**
O problema aqui é o excesso de regras e condições. Tentar gerenciar o estado da usina com um switch ou vários if/else aninhados rapidamente se tornaria um pesadelo de manutenção (o "código macarrão").

O padrão State resolve isso de forma brilhante: ele transforma cada estado em um objeto independente. Assim, a lógica de transição e o comportamento específico de ALERTA_AMARELO (por exemplo) ficam encapsulados dentro da classe EstadoAlertaAmarelo. A usina principal apenas delega a responsabilidade para o estado atual, tornando o código limpo, seguro e muito mais fácil de entender.

---

## Princípios SOLID Aplicados

SRP	Cada classe de estado tem uma única preocupação: gerenciar as regras daquele estado específico. O EstadoNormal não sabe (nem precisa saber) o que o EstadoEmergencia faz.

OCP	Se precisarmos adicionar um novo estado (ex: EstadoEvacuacao), basta criar uma nova classe. Não precisamos alterar nenhuma das classes de estado que já existem e estão funcionando.

LSP	A Usina trata todos os estados da mesma maneira, pois todos "assinam o mesmo contrato" (a interface EstadoUsina), garantindo que a troca de um estado por outro não quebre o sistema.

ISP	A interface EstadoUsina é enxuta, exigindo apenas os métodos que são realmente essenciais para todos os estados (como entrar, sair, avaliarTransicao).

DIP	A UsinaNuclear (classe principal) não depende de qual estado está ativo, ela depende apenas da abstração (EstadoUsina). Isso dá flexibilidade total para o sistema evoluir.

---

