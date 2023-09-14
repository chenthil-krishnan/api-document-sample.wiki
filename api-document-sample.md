This is the API document sample
# introduction
## This is the ...
## We use this for...
## How to connect
## authentication
## Requests and responses
### balance
### only `GET` operation
endpoint is **`{{baseUrl}}/v1/balance`**
response code: `200 ok`
{ "object": "balance", "available": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ] }
      
