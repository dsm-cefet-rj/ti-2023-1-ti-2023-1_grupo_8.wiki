# Arquitetura do Projeto

# Arquitetura As-is
O estilo arquitetural em camadas é organizado hierarquicamente, cada camada oferecendo serviço a camada acima dela e servindo como cliente da camada inferior

# Padrões de software utilizados

## Front-End

![Front drawio (3)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/94737ae9-469c-4780-8287-9fbcee4130ce)

## Back-End

![backend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/72f5c41d-dee4-4df5-82c6-4dd194cae909)


## Lista de componentes sugeridos:

| componentes  | Responsabilidade |
| ------------- | ------------- |
| Index  | Renderizar a pagina principal e a aplicação |
| routes | Responsavel por fazer a conexão do front com o back  |
| Models | Definir os atributos as entidades da aplicação |
| Pages  | Diferentes visuais para cada pagina da aplicação |
| Components  | Componentes para facilitar a renderização quando necessario  | 

# Arquitetura To-Be

## Front-End:

![DiagramaModificado drawio (1)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_8/assets/54731845/2a225562-18d9-4c6e-b068-25c0f09e4846)



# Padrões de software sugeridos:

* **Command**: A fila de pedidos a ser feita pela cozinha pode ser implementada utilizando o padrão Command. Cada pedido gera um comando, fazendo o pedido entrar na fila, onde o primeiro pedido a ser feito é o primeiro a ser atendido. Na cozinha, deve existir um comando que libere o pedido quando estiver pronto, gerando uma atualização no status do pedido.


# Sugestões para melhoria de Performance e Segurança da aplicação

## Performance:
Remover componentes obsoletos : Evitar usar componentes obsoletos como os que armazenam pedidos já concluídos, ocupando espaço quando não tem uso efetivo.
Mover componentes específicos para locais com menor acesso: Deixar componentes mais específicos como consultar uma Mesa específica dentro de um mesmo local, fora da rota que todas operações passam ajuda na velocidade do sistema.
APIs não são muito úteis para itens específicos: APIs que são usadas para um item específico tendem a ajudar a maior parte do sistema, logo torná-la mais acessível ajuda na performance. 

## Segurança: 
Adicionar mais formas de tratar erros no Back-end : Não existem formas efetivas de tratar eventuais erros no Back-end em caso de erro, seria mais efetivo criar múltiplos casos de erro, como o 404 quando o erro é sobre não encontrar o que foi requisitado.
Fazer uso de Login com senha : Adiciona uma camada a mais de segurança aos dados dos usuários.
Usar senha de dois Fatores : Melhora ainda mais a segurança em conjunto com a primeira sugestão.
