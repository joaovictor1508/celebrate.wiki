# **Diagrama**
![diagrama](https://github.com/joaovictor1508/celebrate/assets/127452811/737812bf-69bb-4409-8d3f-071ce63cae39)

## Cliente
### Um dos principais agente do sistema, responsável por contratar eventos.
|Atributos| Descrição |
|-----| ----- |
| Nome | Nome do Cliente|
| Email | Email do Cliente|
| Telefone | Telefone do Cliente |
| CPF | CPF do Cliente |

## Fornecedor
### Um dos principais agente do sistema, responsável por fornecer os produtos/serviços pro evento.
| Atributos   | Descrição |
| ------------- | ------------- |
| Nome | Nome do Fornecedor |
| Email | Email do Fornecedor |
| Telefone | Telefone do Forncedor |
| CNPJ | CNPJ do Fornecedor |

## Evento
### Classe evento reúne as classes produto e serviço para a realização do evento customizado.
| Atributos   | Descrição |
| ------------- | ------------- |
| Data | Data do Evento |
| Horário | Horário do Evento |
| Tipo de Evento | Tipo do Evento solicitado (Ex: Aniversário ou Casamento) |


## Produtos
### Informações dos Produtos oferecidos pelo fornecedor.
| Atributos   | Descrição |
| ------------- | ------------- |
| Nome | Nome do Produto |
| Valor Unitário | Valor do Produto |

## Serviços
### Informações dos Serviços oferecidos pelo fornecedor.
| Atributos   | Descrição |
| ------------- | ------------- |
| Nome | Nome do Serviço|
| Valor Unitário | Valor do Serviço |

## Disponibilidade do Serviço
### Datas e Horários informados pelo fornecedor de quando é possível realizar o serviço.
| Atributos   | Descrição |
| ------------- | ------------- |
| Datas | Datas disponíveis para a realização do Serviço |
| Horários | Horários disponíveis para a realização do Serviço |


## Disponibilidade do Produto
### Quantidade de produto em estoque informado pelo fornecedor.
| Atributos   | Descrição |
| ------------- | ------------- |
| Quantidade | Quantidade disponível do Produto |

## Pagamento
### Informações do pagamento do Evento.
| Atributos   | Descrição |
| ------------- | ------------- |
| Sacado | Quem irá pagar o evento (Cliente) |
| Cedente | Quem irá receber o pagamento (Fornecedor) |
| Valor | Valor do evento a ser pago |