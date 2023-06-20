# Arquitetura do Projeto

## Arquitetura As-is
O estilo arquitetural em camadas é organizado hierarquicamente, cada camada oferecendo serviço a camada acima dela e servindo como cliente da camada inferior

Para detectar os estilos arquiteturais, o projeto foi analisado nos seguintes pontos de vista: integração com o banco de dados, integração entre os componentes do sistema e o usuário final (Cliente e Servidor), acoplamento de software (MVC).

O sistema está dividido em back-end e front-end. O front-end será localizado em um servidor e será entregue ao cliente, configurando um estilo arquitetural do tipo Layered: o Client-Server. Neste estilo, o cliente requisita o site para o servidor - que interpreta a requisição – e devolve todo o código para ser executado na máquina do cliente. Por sua vez, o front-end pode requisitar ao back-end diversas informações, sendo utilizado como um recurso e devolvendo as informações ao front-end em forma de JSON.

## Organização dos módulos
### Camada de visão:
* frontend/src/pages/AddMesa.js
* frontend/src/pages/AllMesas.js
* frontend/src/pages/CardapioMesa.js
* frontend/src/pages/DetailsMesa.js
* frontend/src/pages/Cozinha.js
* frontend/src/pages/EditMesas.js
* frontend/src/pages/ExibeMesa.js
* frontend/src/pages/ExibePedidosConcluidos.js
* frontend/src/pages/PedidoMesa.js
* frontend/src/pages/TelaGarcom.js
* frontend/src/pages/Home/index.js
* frontend/src/pages/Cardapio/index.js
* frontend/src/components/CheckButton.js
* frontend/src/components/CheckButton2.js
* frontend/src/components/shared/DeleteConfirmation.js
* frontend/src/components/shared/Layout.js

### Camada de Controller:
* frontend/src/features/store.js
* frontend/src/features/mesas/itemslice.js
* frontend/src/features/mesas/mesaslice.js
* frontend/src/features/mesas/pedidoslice.js
* frontend/src/features/exibepedido/exibepedidoslice.js

* backend/routes/cardapio.js
* backend/routes/index.js
* backend/routes/mesas.js
* backend/routes/pedidos.js

### Camada de Modelo:
* backend/models/cardapio.js
* backend/models/mesas.js
* backend/models/pedidos.js


### Front-End

![Front drawio (3)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/94737ae9-469c-4780-8287-9fbcee4130ce)

### Back-End

![backend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/72f5c41d-dee4-4df5-82c6-4dd194cae909)


### Lista de componentes:

| componentes  | Responsabilidade |
| ------------- | ------------- |
| Index  | Renderizar a pagina principal e a aplicação |
| routes | Responsavel por fazer a conexão do front com o back  |
| Models | Definir os atributos as entidades da aplicação |
| Pages  | Diferentes visuais para cada pagina da aplicação |
| Components  | Componentes para facilitar a renderização quando necessario  | 

## Arquitetura To-Be

### Front-End:

![DiagramaModificado drawio (2)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/67294fce-fa47-431b-82ca-c406c4204295)

### Back-End:

![Back_Modificado drawio (2)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/137e56e0-571c-41bd-8ca5-b89c716d664b)

## Padrões de software sugeridos:

* **Command**: A fila de pedidos a ser feita pela cozinha pode ser implementada utilizando o padrão Command. Cada pedido gera um comando, fazendo o pedido entrar na fila, onde o primeiro pedido a ser feito é o primeiro a ser atendido. Na cozinha, deve existir um comando que libere o pedido quando estiver pronto, gerando uma atualização no status do pedido.
* **Strategy**: As diferentes formas de pagamento podem utilizar o padrão Strategy, criando subclasses intercambiáveis com diferentes lógicas para um mesmo processo. A lógica para pagamento via cartão poderia ter uma lógica para verificar se o cliente informou os dados do cartão ao criar a conta  e  , se precisar, pedir os dados do cartão; o pagamento por Pix geraria um QR Code e a verificação automática de pagamento e o pagamento em dinheiro poderia calcular o troco possível para valores comuns (com cédulas de 10,20 e 50 reais, por exemplo).
* **Adapter**: O Adapter pode ser utilizado para simplificar as interações com os objetos a partir da criação de serviços de manipulação para cada tipo de dado, evitando a interação direta com o banco de dados. Assim, cada serviço criado pode cuidar de etapas como a consulta ou a atualização, usando qualquer lógica – simples ou complexa. Assim, as partes da aplicação que precisassam usar um recurso específico usam da mesma interface.

### Componentes sugeridos para melhoria

Controllers: Processam solicitações e geram respostas. Indispensável para analisar dados de entrada recebidos por solicitação, encaminhar aos modelos, incorporar os resultados dos modelos nas visualizações , gerando as respostas de saída.

Camada de DAO: A camada de DAO no back-end separaria a lógica de acesso a dados, auxiliando na complexidade do sistema de armazenamento. Isso facilita ao reuso de código, promove a separação de responsabilidades e melhora a eficiência dos testes do sistema.

Services: Os services no backend encapsulam a lógica de negócios, facilitando a separação de responsabilidades e a reutilização de código. Eles auxiliam os testes unitários e fornecem uma interface coesa para as operações relacionadas a um domínio.

### Sugestão para organização do código:
Fazer uma estrutura na organização do código como essa:

- pages/AddItem/index.js

- pages/AddMesa.js/index.js

- pages/AllMesas/index.js

- pages/AllMesas/styles.css

- pages/CardapioMesa/index.js

- pages/CardapioMesa/styles.css

- pages/Cozinha/index.js

- pages/DetailsMesa/index.js

- pages/EditMesas/index.js

- pages/ExibeMesa/index.js

- pages/ExibeMesa/styles.css

- pages/ExibePedidosConcluido/index.js

- pages/ExibePedidosConcluido/styles.css

- pages/PedidoMesa/index.js

- pages/PedidoMesa/styles.css


## Sugestões para melhoria de Performance e Segurança da aplicação

### Performance:
* Remover componentes obsoletos : Evitar usar componentes obsoletos como os que armazenam pedidos já concluídos, ocupando espaço quando não tem uso efetivo.
* Mover componentes específicos para locais com menor acesso: Deixar componentes mais específicos como consultar uma Mesa específica dentro de um mesmo local, fora da rota que todas operações passam ajuda na velocidade do sistema.
* APIs não são muito úteis para itens específicos: APIs que são usadas para um item específico tendem a ajudar a maior parte do sistema, logo torná-la mais acessível ajuda na performance. 
* Utilizar paginação: Se o endpoint /cardapio por exemplo, retornar uma grande quantidade de dados, considere implementar paginação para limitar a quantidade de resultados retornados por vez. Isso pode melhorar o desempenho da consulta e reduzir a carga no servidor e na rede.
* Utilizar RabbitMQ: Para o gerenciamento da fila o RabbitMQ,  ele age como um intermediário que processa as nossas mensagens entre produtores e consumidores, além de contar com filas que possuem diversas opções de encaminhamento.

### Segurança: 
* Adicionar mais formas de tratar erros no Back-end : Não existem formas efetivas de tratar eventuais erros no Back-end em caso de erro, seria mais efetivo criar múltiplos casos de erro, como o 404 quando o erro é sobre não encontrar o que foi requisitado.
* Fazer uso de Login com senha : Adiciona uma camada a mais de segurança aos dados dos usuários.
* Usar senha de dois Fatores : Melhora ainda mais a segurança em conjunto com a primeira sugestão.
