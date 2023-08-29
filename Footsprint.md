Deverá existir uma tabela `footprintsproducts` criada na storage account com a seguinte definição.

| Column | type | Description |
|------|---|-------|
| PartitionKey | String | Chave da tabela (nome do produto) |
| Id | Int64 | Id do produto footprints (consultar tabela Products na db: brgsql01v/IMCONFIGURATION). |
| Name | String | Nome do produto footprints (informativo) |
| DefaultSearchId | Int64 | Id da pesquisa de tickets usada no produto quando esta não é especificada |
| TicketDefinitionId | Int64 | Id de definição do item do tipo TICKET no footprints |

[mais informação](https://github.com/primaverabss/devops-service-footprintsprovider/wiki/how-to)

#### Exemplo

| PartitionKey | Id| Name | DefaultSearchId | TicketDefinitionId |
|------|-------|-------|-------|-------|
| roseas | 122 | Rose Accounting Services | 2401 | 43327 |

Os dados desta tabela podem ser consultados na tabela "products" do IMConfiguration
