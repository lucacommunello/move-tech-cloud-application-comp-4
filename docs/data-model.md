# Modelo de Dados - API de Pedidos

Este documento descreve a estrutura de dados e o relacionamento entre as tabelas da aplicação, conforme definido no SQLAlchemy.

## Tabelas e Atributos

### Tabela: `orders` (Pedidos)
Guarda o cabeçalho do pedido.

| Coluna | Tipo | Restrições / Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | String | Primary Key, gerado via UUID | Identificador único do pedido |
| `customer` | String | Not Null | Nome do cliente |
| `status` | String | Default: "open" | Estado atual do pedido |
| `created_at` | DateTime | Default: datetime.now (UTC) | Data e hora de criação |

### Tabela: `items` (Itens do Pedido)
Guarda os produtos de cada pedido.

| Coluna | Tipo | Restrições / Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | String | Primary Key, gerado via UUID | Identificador único do item |
| `order_id` | String | Foreign Key (`orders.id`), Not Null | Referência ao pedido (cria o vínculo) |
| `sku` | String | Not Null | Código do produto |
| `description`| String | Not Null | Descrição do produto |
| `quantity` | Integer| Not Null | Quantidade comprada |

## Relacionamento

* **1:N (Um para Muitos):** Existe uma relação de **um para muitos** entre `orders` e `items`.
* **Explicação:** Um único pedido (`Order`) pode conter vários itens (`Item`), mas cada item pertence a apenas um único pedido. 
* **Vínculo:** Essa ligação é feita através da chave estrangeira (Foreign Key) `order_id` na tabela `items`, que aponta diretamente para a chave primária `id` da tabela `orders`.
* **Comportamento (Cascade):** A classe `Order` define um cascade `"all, delete-orphan"`, o que significa que, ao apagar um pedido, todos os seus itens associados serão excluídos automaticamente do banco de dados.
