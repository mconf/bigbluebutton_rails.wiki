_Notice: The API is a work-in-progress feature, being developed incrementally starting on version 2.2.0._


BigbluebuttonRails includes a json API to allow external access to resources in the gem. As of writing (06/2017), the API is in an initial stage and includes just a few methods to list and access rooms as a guest. These methods are all public, so there's still no authentication implemented in the API.

The API follows the conventions described by [jsonapi.org](http://jsonapi.org/).

## Available methods

### `rooms.json`

Returns a list of rooms available.

#### Parameters:

| Name | Required? | Description |
|:----:|:---------:|:------------|
| `sort` | No | Sort the results. Available options: `name`, `activity` (for inverse order, use `-name`). Default: `name`. |
| `page[size]` | No | The number of results to return in a "page" of results. Default: 10. |
| `page[number]` | No | The number of the page to be returned. Default: 1. |

#### Examples:

* `http://localhost:3000/api/conference/rooms.json?sort=activity`
* `http://localhost:3000/api/conference/rooms.json?sort=-name&page[size]=1`
* `http://localhost:3000/api/conference/rooms.json?sort=activity&page[size]=3&page[number]=2`

#### Response example:

`http://localhost:3000/api/conference/rooms.json?sort=activity&page[size]=2`

```json
{
   "links":{
      "self":"http://localhost:3000/api/conference/rooms.json?sort=activity&page%5Bsize%5D=2",
      "next":"http://localhost:3000/api/conference/rooms.json?sort=activity&page%5Bsize%5D=2&page%5Bnumber%5D=2",
      "first":"http://localhost:3000/api/conference/rooms.json?sort=activity&page%5Bsize%5D=2&page%5Bnumber%5D=1"
   },
   "data":[
      {
         "type":"room",
         "id":"messi",
         "attributes":{
            "name":"Lionel Messi",
            "private":false
         },
         "relationships":{
            "owner":{
               "data":{
                  "type":"user",
                  "id":"messi",
                  "attributes":{
                     "name":"Lionel Messi"
                  }
               },
               "links":{
                  "self":"/users/messi"
               }
            }
         },
         "links":{
            "self":"/conference/messi"
         }
      },
      {
         "type":"room",
         "id":"michael-jordan",
         "attributes":{
            "name":"Michael Jordan's Room",
            "private":true
         },
         "relationships":{
            "owner":{
               "data":{
                  "type":"user",
                  "id":"michael-jordan",
                  "attributes":{
                     "name":"Michael Jordan"
                  }
               },
               "links":{
                  "self":"/users/jordan"
               }
            }
         },
         "links":{
            "self":"/conference/michael"
         }
      }
   ]
}
```

### `rooms/:id/running.json`

### `rooms/:id/join.json`
