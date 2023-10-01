# Welcome to the swpp-2023-project-team-1 wiki!

**1-1. Register**
- Endpoint: **`/auth/registe`**
- Request (POST)
    
    ```json
    {
      "email": "example@snu.ac.kr",
      "password": "qwer1234",
    	"userFullName": "Snu Kim",
      "userName": "snucse" 
    }
    ```

**1-3. `/auth/verify`**

> Request (POST)
> 
> 
> ```json
> {
>   "email": "example@snu.ac.kr",
>   "password": "qwer1234"
> }
> ```
> 
> Response (Status: `200 OK`)
> 
> ```json
> {
>     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXMTYxNTA3..."
> }
> ```
> 
> Response (Status: `401 Unauthorized`)
> 
> ```json
> {
>     "errorCode": 401,
>     "errorMessage": "INVALID_AUTHORIZATION",
>     "detail": "Invalid email or password"
> }
> ```
>