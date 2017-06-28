# Animals

## Search

`GET /api/animals/search/:term?page=1`

### Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| **Term** | String  | null | The search term to query against *tagNumber* or *tattoo* |
| Page | Integer | 1 | Pagination |

### Response

Headers

```
Request URL: //localhost:5000/api/animals/search/123456
Status: 200
totalCount: n
```
Body

```
[
   {
      "pkId":"A0123456-L17-123456",
      "tagNumber":"L17-123456",
      "tagTail":"123456",
      "tattoo":null,
      "ownerName":"John Doe",
      "phone":"(555) 555-55555",
      "petName":"Spot",
      "petType":"DOG",
      "breed":"Beagle",
      "color":"WHITE",
      "tagExpDate":"05/30/2017",
      "vacExpDate":"05/30/2018"
   },
   ...
]
```