# Project: Spire

<img width="360" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/54fd698d-529b-4b8c-9463-895a77cf92fa">

### Table of Contents
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
    - [2.1.2 MVC Diagram](#212-mvc-diagram)
  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-db-model)
    - [2.2.2 Backend Class Diagram](#222-db-model)
    - [2.2.3 DB Model](#223-db-model)
  - [2.3 Implementation Details](#23-implementation-details)
    - [2.3.1 Frontend](#231-frontend)
    - [2.3.2 Backend](#232-backend)
    - [2.3.3 AI](#232-AI)
- [3. Testing Plan](#3-testing-plan-starting-from-iteration-3)
  - [3.1 Unit and Integration Testing](#31-unit-integration-testing-plan)
    - [3.1.1 Frontend Testing Plan](#311-frontend-testing-plan)
    - [3.1.2 Backend Testing Plan (fastAPI)](#312-backend-testing-plan-fastapi)
  - [3.2 Acceptance Testing](#32-acceptance-testing-plan)


# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2023-10-08 | Initial version |
| Rev 1.1 | 2023-10-19 | Updated implemented Auth & Post APIs details |
| Rev 1.2 | 2023-11-02 | Updated high-level system architecture |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="937" alt="Screenshot 2023-11-05 at 1 01 17 AM" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/78595247/69c01845-0fb4-468a-9ee3-d26ceb2c5ea2">

Our project consists of a front-end and a back-end, and some functions depend on external services (Stable Diffusion, Notifee, etc.). Page views are implemented in Kotlin with Retrofit for HTTP communication with the API server. The backend server is deployed on AWS EC2 instances mainly using FastAPI and PostgreSQL (Docker image). AWS S3 is used for storing images. Inference server is used for generating images using Stable Diffusion, which is served by NVIDIA Triton inference server and Kubernetes.
* * *
### 2.1.2 MVC Diagram
<img width="800" alt="MVC" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/78595247/8ad20bec-8a01-47c7-947e-9ce43c3c2ebf"><br/>
The above diagram is the MVC diagram. Our project follows MVC design pattern and we will request or respond JSON data from Android views to server models via API endpoints.
* * *

## 2.2. Class Diagrams and Data Models
### 2.2.1 Android Class Diagram
The following class diagram depicts relationships and dependencies of activities, fragments and data classes of Android project. One thing to note is that activities and fragments that are covered with dotted lines imply that there exists an architecture inside each of them, including UI layer and data layer. UserProfileDetail class is a child class of UserProfile, which includes more detailed informations of a specific user, whereas UserProfile includes only username and small profile image. This separation efficiently relieves the data size when retrieving post or comment data.
<img width="5360" alt="Spire - wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/125340163/6aafde62-56a4-4c3f-bf60-981ed15160b3">

### 2.2.2 Backend Class Diagram

<img width="854" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/3088b442-4d4c-4d25-a8bd-945c5b204119">



### 2.2.3 DB Model
#### E-R Diagram
The E-R diagram depicts the database model comprising various entities such as users, posts, comments, likes, follows, blocks, notifications, and images. These entities have associated attributes representing user details, post content, like and comment counts, timestamps, and more. Relationships exist between these entities, defining connections like a post belonging to a user, a comment related to a post, a like associated with a post or comment, and follow/block actions involving users.
<img src="https://i.ibb.co/3Wx7WrY/spire-3.png" width="873.75px" height="709.5px" title="E-R Diagram" alt="E-R Diagram"></img><br/>
Below is the description for each model.
|Model|Description|
|---|---|
|User|The user. Has bio and profile image. Can create a post by creating a new image from an existing image by writing a prompt. Can have followers and followings. Can like posts and comments.|
|Post|Posts with newly created image as prompted and content by users|
|Comment|Comments on posts by users|
|Image|Contains original image, masked image, newly created image, and used prompt|
|Notification|Notifications for follows or likes|
|PostLike|Likes on posts by users|
|CommentLike|Likes on comments by users|
|Follow|A user following another user|

* * *
## 2.3. Implementation Details
### 2.3.1 Frontend
| Class | Method | Parameters | return | Description |
| --- | --- | --- | --- | --- |
| LoginActivity | login() | email: String, password: String |  | Login with given email and password |
| RegisterActivity | register() | email: String, password: String, username: String |  | Register with the given email, password, and username |
| FeedFragment | fetchPosts() | List\<Post\> |  | List the post in the feed |
| ProfileFragment | fetchUserData() | user: UserProfileDetail, userStatus: String |  | Show user profile with three statuses: mine, followee's, other user's |
| ProfileFragment | sendFollowRequest() | user: UserProfileDetail |  | Send a follow request to other user |
| ProfileFragment | unfollow() | user: UserProfileDetail |  | Unfollow a user |
| EditProfileActivity | editBio() | content: String |  | Edit bio with a given content |
| EditProfileActivity | editUsername() | username: String |  | Edit username as given |
| EditProfileActivity | changePassword() | password: String |  | Edit password as given |
| SearchFragment | searchUser() | searchQuery: String |  | Search user with a given query |
| NotificationFragment | fetchNotifications() | List\<Notification\> |  | Show notifications list |
| CreatePostActivity | selectImage() |  |  | Select an image from gallery |
| CreatePostActivity | drawMask() |  |  | Draw a mask on an image |
| CreatePostActivity | runModelInference() | originalImage, mask, prompt: String |  | Run AI model to inference and create a modified image |
| CreatePostActivity | uploadPost() | editedImage, content: String |  | Upload a post with a modified image |
| CreatePostActivity | fetchPromptSuggestion() | originalImage |  | Suggest prompts from an image |
| Notification | delete() | id: int |  | Delete the notification |
| Post | comment() | id: int, content: String, user: UserProfile |  | Write a comment |
| Post | like() | id: int, user: UserProfile |  | Like a post |
| Post | update() | id: int, content: String, imageUrl: String |  | Update the post with given content and image |
| Post | delete() | id: int |  | Delete the post |
| Comment | like() | id: int, user: UserProfile |  | Like a comment |
| Comment | update() | id: int, content: String |  | Update the comment with given content |
| Comment | delete() | id: int |  | Delete the comment |


### 2.3.2 Backend
#### 2.3.2.1 API
|Name|Domain|Method|URL|
|:---|:---|:---|:---|
|Register|Auth|POST|`/auth/register`|
|Login|Auth|POST|`/auth/login`|
|Check Email and Username exits|Auth|GET|`/auth/check`|
|Token Verification|Auth|POST|`/auth/verify`|
|Token Refresh|Auth|POST|`/auth/refresh`|
|Logout|Auth|GET|`/auth/logout`|
|Find Password|Auth|POST|`/auth/findpw`|
|Unregister|Auth|POST|`/auth/unregister`|
|Send Code Email|Auth|POST|`/auth/email`|
|Code Verification|Auth|POST|`/auth/verify/code`|
|Get All Feeds|Feed|GET|`/feed`|
|Get Alerts|Alert|GET|`/alert`|
|Get User Profile|User|GET|`/user/{user_id}/profile`|
|Edit User Profile|User|GET|`/user/{user_id}/profile`|
|Search User|User|GET|`/user/{user_name}`|
|Follow User|User|POST|`/user/{user_id}/follow`|
|Unfollow User|User|DELETE|`/user/{user_id}/unfollow`|
|Accept User Follow Request|User|POST|`/user/{user_id}/accept`|
|Delete User|User|DELETE|`/user`|
|Get Post|Post|GET|`/post/{post_id}`|
|Create Post|Post|POST|`/post`|
|Modify Post Text|Post|PUT|`/post/{post_id}`|
|Delete Post|Post|DELETE|`/post/{post_id}`|
|Write Post Comment|Post|POST|`/post/{post_id}/comment`|
|Modify Post Comment|Post|PUT|`/post/{post_id}/comment/{comment_id}`|
|Delete Post Comment|Post|DELETE|`/post/{post_id}/comment/{comment_id}`|
|Like Post|Post|POST|`/post/{post_id}/like`|
|Upload Image|Image|POST|`/image/upload`|
|Image Generation|Image|POST|`/image/generate`|

**1. Auth**

**1-1. Register**

- Endpoint: **`/auth/register`**
- Request (`POST`)
    
    ```json
    {
        "email": "string",
        "password": "string",
        "username": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "access_token": "string",
            "refresh_token": "string",
            "user_id": "string",
            "username": "string"
        }
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "USER__DUPLICATE_EMAIL_OR_USERNAME",
        }
        ```
        
**1-2. Login**

- Endpoint: **`/auth/login`**
- Request (`POST`)
    
    ```json
    {
    	"email": "string",
    	"password": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "access_token": "string",
            "refresh_token": "string",
            "user_id": "string",
            "username": "string"
        }
        ```
        
    - Status: `401 Unauthorized`
        
        ```json
        {
            "error_code": 401,
            "message": "USER__PASSWORD_DOES_NOT_MATCH",
        }
        ```

    - Status: `404 Not Found`
        
        ```json
        {
            "error_code": 404,
            "message": "USER__NOT_FOUND",
        }
        ```
**1-3. Check Email and Username exits**

- Endpoint: **`/auth/check`**
- Request (`GET`)
    
    ```json
    {
        "email": "string"
        "username": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
       ```json
      {
        "email_exits": true
        "username_exits": false
      }
      ```
    
**1-4. Token Verification**

- Endpoint: **`/auth/verify`**
- Request (`POST`)
    
    ```json
    {
        "access_token": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {}
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "TOKEN__DECODE_ERROR",
        }
        ```

    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "TOKEN__EXPIRED_TOKEN",
        }
        ```

**1-5. Token Refresh**

- Endpoint: **`/auth/refresh`**
- Request (`POST`)
    
    ```json
    {
        "access_token": "string"
        "refresh_token": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "access_token": "string"
            "refresh_token": "string"
        }
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "TOKEN__DECODE_ERROR",
        }
        ```

**1-6. Logout**

- Endpoint: **`/auth/logout`**
- Request (`GET`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Logout Success"  
        }
        ```

    - Status: `401 Unauthorized`
        
        ```json
        {
            "error_code": 401,
            "message": "UNAUTHORIZED",
        }
        ```
        

**1-7. Find Password**

- Endpoint: **`/auth/findpw`**
- Request (`POST`)
    
    ```json
    {
        "email": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Logout Success"  
        }
        ```
        
    - Status: `404 Not Found`
        
        ```json
        {
            "error_code": 404,
            "message": "USER__NOT_FOUND",
        }
        ```

**1-8. Unregister**

- Endpoint: **`/auth/unregister`**
- Request (`DELETE`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "User {req.user.id} deleted successfully"  
        }
        ```

    - Status: `401 Unauthorized`
        
        ```json
        {
            "error_code": 401,
            "message": "UNAUTHORIZED",
        }
        ```

    - Status: `404 Not Found`
        
        ```json
        {
            "error_code": 404,
            "message": "USER__NOT_FOUND",
        }
        ```

**1-9. Send Code Email**

- Endpoint: **`/auth/email`**
- Request (`POST`)
    
    ```json
    {
        "email": [
                     "user@example.com"
                 ]
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Email sent to {email}"  
        }
        ```

    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "USER__DUPLICATE_EMAIL_OR_USERNAME",
        }
        ```

**1-10. Code Verification**

- Endpoint: **`/auth/verify/code`**
- Request (`POST`)
    
    ```json
    {
        "email": "string",
        "code": 000000
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Code verified successfully"  
        }
        ```

    - Status: `404 Not Found`
        
        ```json
        {
            "error_code": 404,
            "message": "CODE__NOT_FOUND",
        }
        ```
**2. Feed**

**2-1. Get All Feeds**

- Endpoint: **`/feed`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "content": [
                {
        	    "id": <post UID: Long>,
        	    "user":{
        		       "userId": <user UID: Long>,
        		       "userName": <user id: String>,
        		       "profileImage": <user image file url: String>			
        	    },
        	    "image": <user image file url: String>,
        	    "createdAt": <created datetime: TimeStamp>,
        	    "modifiedAt": <modified datetime: TimeStamp>,
        	    "likes": <post likes: Int>,
        	    "comments": <post comments count: Int>
        	},
        	...
            ]
        }
        ```
        

**3. Alert**

**3-1. Get Alerts**

- Endpoint: **`/alert`**
- Request (GET)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "alerts": [
        	{
        	    "id": <alert UID: Long>,
        	    "title": <alert title: String>,
        	    "content": <alert content: String>,
        	    "thumbnail": <alert thumbnail file url: String>
        	    "createdAt": <alert datetime: TimeStamp>,
        	    "type": <alert type: String>
        	},
        	...
            ]
        }
        ```

**4. User**

**4-1. Get User Profile**

- Endpoint: **`/user/{user_id}/profile`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "id": <user UID: Long>,
            "userName": <user username: String>,
            "bio": <user bio: String>,
            "profileImage": <user profile image file url: String>,
            "posts":[
        	{
        	    "thumbnail": <post image file url: String>
        	}	
            ]
        }
        ```
        

**4-2. Follow User**

- Endpoint: **`/user/{user_id}/follow`**
- Request (`POST`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {}
    ```
    

**4-3. Unfollow User**

- Endpoint: **`/user/{user_id}/unfollow`**
- Request (`POST`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {}
        ```
        

**4-4. Accept User Follow Request**

- Endpoint: **`/user/{user_id}/accept`**
- Request (`POST`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {}
        ```
        

**4-5. Search User**

- Endpoint: **`/user/{user_name}`**
- Request (`GET`)
    
    ```json
    {
        "searchName": <user username: String>
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "content": [
        	{
        	    "id": <user UID: Long>,
        	    "userName": <user username: String>,
        	    "profileImage": <user profile image file url: String>
        	    "isFollower": <is follower: Boolean>,
        	    "isFollowing": <is following: Boolean>
        	},
        	...
            ]
        }
        ```
        
    

**4-6. Delete User**

- Endpoint: **`/user`**
- Request (`DELETE`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```
        {}
        ```
        
**5. Post**

**5-1. Get Post**

- Endpoint: **`/post/{post_id}`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Status: `200 OK`
    
    ```json
    {
    	"content": "string",
        "post_image_url": "string",
        "created_at": "2023-10-14T14:46:06.129048Z",
        "updated_at": "2023-10-14T14:46:06.129048Z",


    	"likes": <number of likes: Integer>,
    	"comments":[
    	    {
    	        "userId": <user UID: Long>,
    	        "userName": <user id: String>,
    	        "profileImage": <user image file url: String>,
    	        "createdAt": <created datetime: TimeStamp>,
    	        "modifiedAt": <modified datetime: TimeStamp>,
    	        "content": <comment content: String>*
    	    },	...
    	]
    }
    ```

    - Status: `404 Not Found`   
        ```json
        {
            "error_code": 404,
            "message": "POST__NOT_FOUND"
        }
        ```

**5-2. Create Post**

- Endpoint: **`/post`**
- Request (`POST`)
    
    ```json
    {
    	"image": "string"
    	"content": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
        "post_id" : post.id
    }
    ```
    

**5-3. Modify Post Text**

- Endpoint: **`/post/{post_id}`**
- Request (`PUT`)
    
    ```json
    {
    	"content": <post content: String>
    }
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {}
    ```
    

**5-4. Delete Post**

- Endpoint: **`/post/{post_id}`**
- Request (`DELETE`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
        "message": "Post {post_id} deleted successfully"
    }
    ```

    - Status: `404 Not Found`   
        ```json
        {
            "error_code": 404,
            "message": "POST__NOT_FOUND"
        }  
        ```  

**5-5. Write comment**

- Endpoint: **`/post/{post_id}/comment`**
- Request (`POST`)
    
    ```json
    {
    	"content": "string"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "comment_id" : comment.id
        }
        ```

        

**5-6.Modify Comment**

- Endpoint: **`/post/{post_id}/comment/{comment_id}`**
- Request (`PUT`)
    
    ```json
    {
    	"content": <comment content: String>
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {}
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "errorCode": 400,
            "errorMessage": "BAD_REQUEST",
            "detail": "Bad request format"
        }
        ```
        
    - Status: `401 Unauthorized`
        
        ```json
        {
            "errorCode": 401,
            "errorMessage": "INVALID_TOKEN",
            "detail": "Missing or invalid authentication token"
        }
        ```
        
    - Status: `403 Forbidden`
        
        ```json
        {
            "errorCode": 403,
            "errorMessage": "COMMENT_NOT_WRITTEN_BY_USER",
            "detail": "You did not write this comment"
        }
        ```
        
    - Status: `404 Not Found`
        
        ```json
        {
            "errorCode": 404,
            "errorMessage": "POST_NOT_FOUND",
            "detail": "Post with id <postId> does not exist"
        }
        ```
        
        ```json
        {
            "errorCode": 404,
            "errorMessage": "COMMENT_NOT_FOUND",
            "detail": "Comment with id <commentId> does not exist"
        }
        ```
        

**5-7. Delete Comment**

- Endpoint: **`/post/{post_id}/comment/{comment_id}`**
- Request (`DELETE`)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "message": "Comment {comment_id} deleted successfully"
        }
        ```
        
    - Status: `403 Forbidden`
        
        ```json
        {
            "error_code": 403,
            "message": "COMMENT__NOT_WRITTEN_BY_USER"
        }
        ```
        
    - Status: `404 Not Found`   
        ```json
        {
            "error_code": 404,
            "message": "COMMENT__NOT_FOUND"
        }
        ```
        

**5-8. Like Post**

- Endpoint: **`/post/{post_id}/like`**
- Request(POST)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        ```json
        {
            "message": "User {post_like.user_id} toggled like Post {post_like.post_id} successfully"
        }
        ```
        
    - Status: `404 Not Found`
        
        ```json
        {
            "error_code" = "404",
            "message" = "POST__NOT_FOUND"
        }
        ```
        

**6. Image Generation**

**6-1. Upload Image**

- Endpoint: **`/image/upload`**
- Request (`POST`)
    
    ```json
    {
    	"originalImage": <original image file: TBD>
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "tags": [<recommendation tags: String>, ...]
        }
        ```
        

**6-2. Image Generation**

- Endpoint: **`/image/generate`**
- Request (`POST`)
    
    ```json
    {
    	"originalImage": <original image file: TBD>,
    	"maskImage": <mask image file: TBD>,
    	"prompt": <prompt: String>
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "generatedImage": <generated image file: TBD>
        }
        ```

### 2.3.3 AI
<img width="2208" alt="Spire - wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/125340163/ae21b339-cb88-406c-b844-e23585cd226d">

Above diagram demonstrates image generation framework used in our project. Given input image, user can retrieve desired edited image with text prompt guidance. And user can further specify image region one would wish to change or to keep by drawing mask on top of the image.

Grounded-SAM is a panoptic segmentation model that generates masks for each instance in input image which user can further modify this to specify the desired region to edit.

https://github.com/IDEA-Research/Grounded-Segment-Anything

We will use Stable diffusion model as base model for image generation and adopt two conditional sampling method for text guided image generation, instruct-pix2pix and SDEdit. By instruct-pix2pix sampling method along with input image, text prompt, one can obtain desired edited image and by SDEdit sampling method along with input image, text prompt and mask, one can obtain desired edited image with edited region specified.

https://github.com/Stability-AI/generative-models

https://github.com/timothybrooks/instruct-pix2pix

https://github.com/ermongroup/SDEdit

### 3. Testing Plan (starting from Iteration 3)
* * *
### 3.1 Unit and Integration Testing
#### 3.1.1 Frontend Testing

- Use the [Android test class](https://developer.android.com/studio/test/test-in-android-studio)

- Create unit tests in `test` package and instrumented tests in `androidTest` package

- Run tests on multiple devices

- Example of unit tests

  - Login: incorrect password, email not found, etc.

  - Register: incorrect email format, incorrect password format, etc.

  - Create post: no mask drawn, no prompt, exit while running model inference, etc.

#### 3.1.2 Backend Testing Plan (FastAPI)
- Setup the Testing Environment:
```bash
pip install pytest httpx
```
- Organize Our Project Structure:
```bash
/spire-api
  |-- main.py         # FastAPI application
  |-- /app
      |-- __init__.py
      |-- routers.py  # FastAPI route handlers
  |-- /tests
      |-- __init__.py
      |-- test_main.py # Test code
```
- Writing a Simple FastAPI Application:
```bash
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
async def read_hello():
    return {"message": "Hello, world!"}
```
- Writing Test Code
```bash
import httpx
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_read_hello():
    response = client.get("/hello")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello, world!"}
```
- Running Test
```bash
pytest
```
### 3.2 Acceptance Testing
We will proceed acceptance testing for five key user stories as below.
- As a first-time user, I can register and login through e-mail and password, so that I can now use Spire with my new account.
- As a personalized user, I can customize my profile and add a profile picture, so that I can personalize my presence on Spire.
- As a creative user, I can use prompts to recreate my original image, so that I can create unique and personalized visuals. 
- As a sociable user, I can create a new post and share it with my friends, so that I can communicate and engage with others on Spire.
- As an interactive user, I can view and leave likes or comments on posts made by other users, so that I can interact with their content and show my appreciation or thoughts.
