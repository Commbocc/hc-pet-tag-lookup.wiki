# Animals

## Search

`GET /api/animals/search/:term`

### Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| **Term** | String  | null | The search term to query against *tagNumber* or *tattoo* |

### Response

Headers

```
Request URL: //localhost:5000/api/animals/search/123456
Status: 200
```
Body

```
[
   {  
      "animal":{  
         "animal_id":"A1234567",
         "PetName":"SPOT",
         "tattoo":null,
         "PetType":"DOG",
         "Breed":"BEAGLE",
         "Color":"WHITE",
         "VacExpire":"2016-12-03T00:00:00.000Z"
      },
      "owner":{  
         "person_id":"P0123456",
         "FirstName":"JOHN",
         "LastName":"DOE",
         "Phone":"(813) 555-5555"
      },
      "tags":[  
         {  
            "TagNumber":"L17-123456",
            "TagExpire":"2016-12-03T00:00:00.000Z"
         }
      ]
   },
   ...
]
```