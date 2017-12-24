## Getting subscribed locations

URL: `localhost:8080/api/v1/locationSub`

Method: `GET`

Headers: 
 - `Authorization`: `Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJBdXRoZW50aWNhdGlvbiIsImlzcyI6Ik1zb2NpZXR5IiwiaWQiOiJEQTQ0OEJGMUQ2QzJDNThEMUNGMDhFREIzOUI0RkEyOEI3MURERDhFQzRENUY2NTkyODdBOERCMUZGOTU1OTREIiwiZW1haWwiOiJnaG9zdG9wczFAaG90bWFpbC5zZyJ9.3YA0oduJc18SDY9SKmUn-GsRcXnKM9rWfGk8n8u9amc` **Note: After Bearer there has to be a space before the token** 

Success Response: 
```json
[
    1,
    5,
    7
]
```

Error Response: Nothing
 - Code : `200`

---
## Subscribing to Post
URL: `localhost:8080/api/v1/locationSub`

Method: `POST`

Headers: 
 - `Authorization`: `Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJBdXRoZW50aWNhdGlvbiIsImlzcyI6Ik1zb2NpZXR5IiwiaWQiOiJEQTQ0OEJGMUQ2QzJDNThEMUNGMDhFREIzOUI0RkEyOEI3MURERDhFQzRENUY2NTkyODdBOERCMUZGOTU1OTREIiwiZW1haWwiOiJnaG9zdG9wczFAaG90bWFpbC5zZyJ9.3YA0oduJc18SDY9SKmUn-GsRcXnKM9rWfGk8n8u9amc` **Note: After Bearer there has to be a space before the token** 

Required data Params: 
 - `locationId=[String]`

Success Response: `Successfully subbed to $locationId`

Error Response: 
 - Code : `400 Bad Request`
```json
{
    "msg": "Bad Request. Invalid locationId",
    "errorId": 1782
}
```
**or**
```json
{
    "msg": "Bad Request. Invalid locationId",
    "errorId": 8451
}
```

---
## Unsubscribing from location
URL: `localhost:8080/api/v1/locationSub`

Method: `DELETE`

Headers: 
 - `Authorization`: `Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJBdXRoZW50aWNhdGlvbiIsImlzcyI6Ik1zb2NpZXR5IiwiaWQiOiJEQTQ0OEJGMUQ2QzJDNThEMUNGMDhFREIzOUI0RkEyOEI3MURERDhFQzRENUY2NTkyODdBOERCMUZGOTU1OTREIiwiZW1haWwiOiJnaG9zdG9wczFAaG90bWFpbC5zZyJ9.3YA0oduJc18SDY9SKmUn-GsRcXnKM9rWfGk8n8u9amc` **Note: After Bearer there has to be a space before the token** 

Required data Params: 
 - `locationId=[String]`

Success Response: `Successfully unsubbed from $locationId`

Error Response: 
 - Code : `400 Bad Request`
```json
{
    "msg": "Bad Request. Invalid locationId",
    "errorId": 1782
}
```