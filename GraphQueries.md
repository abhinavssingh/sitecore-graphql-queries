# GraphQL Cheat Sheet

| Serial Number | Query Description                                                                                                | Query Example                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| 1             | **Get Content Data**<br>Retrieves content item and its children from a specific path and language.               | GetData.gql                            |
| 2             | **Get Media Items**<br>Searches for media items under a specific path (media library) and returns their details. | GetMediaItems.gql                      |
| 3             | **Get Data Through Datasource (without fragments)**<br>Fetches fields from a datasource item. items.             | GetDataSourceDetails.gql               |
| 4             | **Get Data Through Datasource (with fragmments)**<br>Fetches fields from a datasource item, using fragments card | GetDataSourceDetailsUsingFragments.gql |
| 5             | **Get Layout details**<br>Get layout details of a site                                                           | GetLayoutDetails.gql                   |
| 6             | **Get Items through search**<br>Get items based on search criteria                                               | GetItemsThroughSearch.gql              |
| 7             | **Create Template using mutation query**<br>Creates template based on provided parent item id                    | CreateTemplate.gql                     |
| 8             | **Create Item using mutation query**<br>Creates item based on provided template                                  | CreateItem.gql                         |
| 9             | **Update Item using mutation query**<br>Updates item properties based on provided item id                        | UpdateItem.gql                         |
