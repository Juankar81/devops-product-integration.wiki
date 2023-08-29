A tabela `products` deverá ser criada na storage account com a seguinte definição.

| Column | Description |
|------|-------|
| Name | Nome do produto. Não é utilizado para lógica de negócio. |
| MigrationDate | Data de migração do produto a partir da qual as seguintes colunas (org, location & provider) são consideradas. |
| Organization | Organização a qual o produto pertence (ex. P.TEC.ELEVATION). É o equivalente à collection no TFS. |
| Location | Localização do produto dentro da organização (ex: Rose). É o equivalente ao teamproject no TFS. |
| Provider | Provider no qual o código do produto está a ser gerido (ex: TFS) |
| Partition Key | Agrupador de equipas (ex: rose, gse, diez, etc) |
| Row Key | Equipas por cada agrupador. Não é utilizado para lógica de negócio. (ex: Prod-Rose, Rose-AS, Gse, cda) |

### Configuração Multi-Produto
É possível configurar multiplas Organizations/Locations para o mesmo produto.
#### Exemplo
| PartitionKey | RowKey | Name | MigrationDate | Organization | Location | Provider |
|------|------|------|-------|-------|-------|-------|
| teste | product_one | Test Product | 2020-01-01T00:00:00.000Z | P.TEC.Elevation | ERP10\team_one | TFS |
| teste | product_two | Test Product | 2020-01-01T00:00:00.000Z | P.TEC.Elevation | ERP10\team_two | TFS |
| teste | product_three | Test Product | 2020-01-01T00:00:00.000Z | P.TEC.ERP | ERP10\PROD-PLT | TFS |

#### NOTA
`Deverá existir a seguinte entrada nesta tabela com o nome "default" e sem location, para que desta forma, seja possível operar sobre produtos que não estão configurados. Nestes casos o nome do produto passa a ser usado como a sua location diretamente.`

| PartitionKey | Name | MigrationDate | Organization | Location | Provider |
|------|------|-------|-------|-------|-------|
| default | default | 2020-01-01T00:00:00.000Z | P.TEC.ELEVATION |  | TFS |

