# Welcome to the swpp-2023-project-team-1 wiki!

## API
**1-1. Register**

- Endpoint: **`/auth/register`**
- Request (POST)
    
    ```json
    {
      "email": "example@snu.ac.kr",
      "password": "qwer1234",
    	"userFullName": "Snu Kim",
      "userName": "snucse" 
    }
    ```
    
- Response
    - Status: `201 Created`
        
        ```json
        {}
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "errorCode": 400,
            "errorMessage": "WRONG_PW_FORMAT",
            "detail": "Wrong password format"
        }
        ```
        
        ```json
        {
            "errorCode": 400,
            "errorMessage": "DUPLICATED_USERNAME",
            "detail": "Username already exists"
        }
        ```
        
        ```json
        {
            "errorCode": 400,
            "errorMessage": "WRONG_EMAIL_FORMAT",
            "detail": "Wrong email format"
        }
        ```
        

**1-2. Login**

- Endpoint: **`/auth/login`**
- Request (POST)
    
    ```json
    {
      "email": "example@snu.ac.kr",
      "password": "qwer1234"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXMTYxNTA3..."
        }
        ```
        
    - Status: `401 Unauthorized`
        
        ```json
        {
            "errorCode": 401,
            "errorMessage": "INVALID_AUTHORIZATION",
            "detail": "Invalid email or password"
        }
        ```