# Questão 2 – Integração com Sistema Bancário Legado

##  Contexto
O sistema precisa integrar com um sistema bancário legado que possui:
- Interface incompatível com a atual (`processarTransacao(HashMap<String,Object>)`);
- Tipos de dados obsoletos;
- Codificação de moedas específica (USD=1, EUR=2, BRL=3).

A interface moderna utiliza:
```java
autorizar(String cartao, double valor, String moeda)
```

É necessário converter entre as duas interfaces de forma bidirecional.
---

##  Padrões de Projeto Utilizados

### 1. Adapter (bidirecional)
Foram criados dois adaptadores:
ClasseDireçãoFunçãoAdaptadorLegadoParaModernoLegado ➜ ModernoPermite que o código novo chame o sistema antigo.

AdaptadorModernoParaLegadoModerno ➜ LegadoPermite que o sistema antigo use o processador novo.

**Motivo da escolha:**  
A escolha do Adapter foi óbvia aqui. Ele age como um "tradutor universal" entre dois sistemas que "falam línguas" diferentes. Foi a solução perfeita para fazer o sistema, ao mesmo tempo, mantendo tudo bem organizado e desacoplado.

---

##  Funcionamento

### Interfaces
- `ProcessadorTransacoes`: define o contrato moderno
- `ISistemaBancarioLegado`: contrato do sistema antigo

### Implementações
- `SistemaBancarioLegado`: simula o sistema antigo.
- `ProcessadorTransacoesBasico`: implementação moderna simples.
- `ConversorMoeda`: traduz moedas entre formato texto e códigos do legado.

### Adaptadores
- `AdaptadorLegadoParaModerno`: converte chamadas modernas para formato de HashMap do legado.  
  Também trata campo canal obrigatório, que não existe na interface moderna.
- `AdaptadorModernoParaLegado`: converte chamadas do legado para o formato moderno.

---

##  Justificativas de Design


Como fazer o sistema novo "falar" com o antigo?	AdaptadorLegadoParaModerno (Tradução Novo ➜ Legado)	

Como fazer o antigo "entender" o sistema novo?	AdaptadorModernoParaLegado (Tradução Legado ➜ Novo)	

O legado exigia dados que o novo não tem (ex: "canal").	O adaptador insere esse dado "na mão" (automaticamente).	

Traduzir moedas (ex: "USD" para 1 e vice-versa).	ConversorMoeda (uma classe "ajudante" só para isso).	Utility

A comunicação precisava ir e vir (bidirecional).	Criamos um adaptador independente para cada direção.	Adapter bidirecional

---

##  Princípios SOLID aplicados

SRP	Cada adaptador tem uma única missão: traduzir em uma direção. Um vai, o outro volta.

OCP	Se amanhã surgir um outro sistema legado (ex: SAP), podemos criar um novo adaptador sem quebrar os que já existem.

LSP	Os adaptadores cumprem 100% o contrato das interfaces que eles "prometem" implementar. Ninguém que usa o adaptador é pego de surpresa.

ISP	As interfaces são enxutas e diretas ao ponto, definindo só o que é preciso (autorizar de um lado, processarTransacao do outro).

DIP	O sistema depende das "promessas" (interfaces), e não das classes "reais" (implementações). Isso nos dá total flexibilidade para trocar as peças.

##  Benefícios do Design

A integração entre o sistema novo e o legado ficou "invisível", como se fosse uma peça só.

Ponto principal: O código legado original não sofreu NENHUMA alteração.

Os sistemas podem ser usados um pelo outro, mas sem ficarem "grudados" (baixo acoplamento).

A "tradução" funciona perfeitamente nos dois sentidos, convertendo todos os formatos de dados necessários.

O problema foi 100% resolvido, seguindo todas as regras definidas no enunciado.

---
