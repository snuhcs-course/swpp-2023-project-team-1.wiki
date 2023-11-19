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
| Rev 1.3 | 2023-11-05 | Updated implemented Follow & Search APIs details | 
| Rev 1.4 | 2023-11-05 | Updated Android class diagram |
| Rev 1.4.1 | 2023-11-05 | Updated Android implementation details |
| Rev 1.5 | 2023-11-19 | Updated Follow APIs details and implemented notification API |
| Rev 1.5.1 | 2023-11-19 | Updated Password APIs |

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
The following class diagram depicts relationships and dependencies of activities, fragments and data classes of Android project. One thing to note is that activities and fragments that are covered with dotted lines imply that there exists an architecture inside each of them, including UI layer and data layer. UserDetail class is a child class of User, which includes more detailed informations of a specific user, whereas User includes only username and small profile image. This separation efficiently relieves the data size when retrieving post or comment data.
<img width="874" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/7c264fd4-05e5-4651-87df-86b7f00f790d">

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
| VerifyEmailActivity | verifyCode() | code: String |  | Verify email with 6 digit code |
| VerifyEmailActivity | startTimer() |  |  | Starts timer to send email again |
| SignUpActivity | register() | email: String, password: String, username: String |  | Register with the given email, password, and username |
| FeedFragment | fetchPosts() | List\<Post\> |  | List the post in the feed |
| FeedFragment | like() | post: Post |  | Like or unlike the post |
| PostDetailsFragment | comment() | post: Post, content: String |  | Leaves a comment on current post |
| ProfileFragment | fetchUserData() | user: UserProfileDetail, userStatus: String |  | Show user profile with three statuses: mine, followee's, other user's |
| ProfileFragment | sendFollowRequest() | user: UserProfileDetail |  | Send a follow request to other user |
| ProfileFragment | unfollow() | user: UserProfileDetail |  | Unfollow a user |
| EditProfileActivity | editBio() | content: String |  | Edit bio with a given content |
| EditProfileActivity | editUsername() | username: String |  | Edit username as given |
| EditProfileActivity | changePassword() | password: String |  | Edit password as given |
| EditProfileActivity | logout() |  |  | Log out from current user |
| SearchFragment | searchUser() | searchQuery: String |  | Search user with a given query |
| NotificationFragment | fetchNotifications() | List\<Notification\> |  | Show notifications list |
| MainActivity | selectImage() |  |  | Select an image from gallery |
| CameraActivity | onTakePhoto() |  |  | Takes photo |
| CameraActivity | onSwitchCamera() |  |  |  Switches current camera between rear and front |
| ImageEditActivity | drawMask() |  |  | Draw a mask on an image |
| ImageEditActivity | inference() | originalImage: Base64, mask: Base64, prompt: String |  | Run AI model to inference and create a modified image |
| ImageEditActivity | fetchPromptSuggestion() | originalImage |  | Suggest prompts from an image |
| WriteTextActivity | uploadPost() | editedImage, content: String |  | Upload a post with a modified image |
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
|Unregister|Auth|POST|`/auth/unregister`|
|Send Code Email|Auth|POST|`/auth/email`|
|Code Verification|Auth|POST|`/auth/verify/code`|
|Password Verification|Auth|POST|`/auth/verify/password`|
|Change Password|Auth|PATCH|`/auth/password`|
|Get My Profile|User|GET|`/user/me`|
|Get User Profile|User|GET|`/user/{user_id}`|
|Edit My Profile|User|PATCH|`/user/me`|
|Request Follow|User|POST|`/user/{user_id}/follow_request`|
|Cancel Follow Request|User|DELETE|`/user/{user_id}/cancel_request`|
|Accept Follow Request|User|POST|`/user/{user_id}/accept_request`|
|Reject Follow Request|User|POST|`/user/{user_id}/reject_request`|
|Unfollow User|User|DELETE|`/user/{user_id}/unfollow`|
|Reject Follow|User|DELETE|`/user/{user_id}/reject_follow`|
|Get User Follow Info|User|GET|`/user/{user_id}/follow_info`|
|Get Followers|User|GET|`/user/{user_id}/followers`|
|Get Followings|User|GET|`/user/{user_id}/followings`|
|Get Posts with pagination|Post|GET|`/post`|
|Get My Posts with pagination|Post|GET|`/post/me`|
|Get Other User Posts with pagination|Post|GET|`/post/{user_id}`|
|Create Post|Post|POST|`/post`|
|Get Post|Post|GET|`/post/{post_id}`|
|Update Post Content|Post|PATCH|`/post/{post_id}`|
|Delete Post|Post|DELETE|`/post/{post_id}`|
|Get Comments with pagination|Post|GET|`/post/{post_id}/comment`|
|Create Post Comment|Post|POST|`/post/{post_id}/comment`|
|Update Post Comment|Post|PATCH|`/post/comment/{comment_id}`|
|Delete Post Comment|Post|DELETE|`/post/comment/{comment_id}`|
|Like Post|Post|POST|`/post/{post_id}/like`|
|Upload Image|Image|POST|`/image/upload`|
|Image Generation|Image|POST|`/image/generate`|
|Search User|Search|GET|`/search/user/{search_string}`|
|Get My Notifications|Notification|GET|`/notification/me`|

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
       

**1-7. Unregister**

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

**1-8. Send Code Email**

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

**1-9. Code Verification**

- Endpoint: **`/auth/verify/code`**
- Request (`POST`)
    
    ```json
    {
        "email": "string",
        "code": 012345,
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
**1-10. Password Verification**

- Endpoint: **`/auth/verify/password?password={password}`**
- Request (`POST`)
    
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Password verified successfully"  
        }
        ```

    - Status: `401 Unauthorized`
        
        ```json
        {
            "error_code": 401,
            "message": "USER__PASSWORD_DOES_NOT_MATCH",
        }
        ```

**1-11. Change Password**

- Endpoint: **`/auth/verify/password?new_password={new_password}`**
- Request (`PATCH`)
    
    
- Response
    - Status: `200 OK`
        
        ```json
        {
          "message" : "Password changed successfully"  
        }
        ```

**2. User**

**2-1. Get My Profile**

- Endpoint: **`/user/me`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "id": "string",
            "email" : "string",
            "username": "string",
            "bio": "string",
            "profile_image_url": "string",
        }
        ```

**2-2. Get User Profile**

- Endpoint: **`/user/{user_id}`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "id": "string",
            "email" : "string",
            "username": "string",
            "bio": "string",
            "profile_image_url": "string",
        }
        ```

**2-3. Edit User Profile**

- Endpoint: **`/user/me`**
- Request (`PATCH`)
    
    ```
    {
           "user_update" : {
                            "username": "string",
                            "bio": "string",
                            "profile_image_url": "string",
                         },

           "file" : <UploadFile>
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "id": "string",
            "email" : "string",
            "username": "string",
            "bio": "string",
            "profile_image_url": "string",
        }
        ```
        

**2-4. Request Follow**

- Endpoint: **`/user/{user_id}/follow_request`**
- Request (`POST`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Requested user {user_id} follow"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "USER__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__MYSELF",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__ALREADY_EXISTS",
    }
    ```

**2-5. Cancel Follow Request**

- Endpoint: **`/user/{user_id}/cancel_request`**
- Request (`DELETE`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Canceled user {user_id} follow request"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__WRONG_STATUS",
    }
    ```

**2-6. Accept Follow Request**

- Endpoint: **`/user/{user_id}/cancel_request`**
- Request (`POST`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Accepted user {user_id} follow request"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__ALREADY_ACCEPTED",
    }
    ```

 **2-7. Reject Follow Request**

- Endpoint: **`/user/{user_id}/reject_request`**
- Request (`DELETE`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Rejected user {user_id} follow request"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__WRONG_STATUS",
    }
    ```  

**2-8. Unfollow User**

- Endpoint: **`/user/{user_id}/unfollow`**
- Request (`DELETE`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Unfollowed user {user_id}"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__WRONG_STATUS",
    }
    ```

 **2-9. Reject Follow**

- Endpoint: **`/user/{user_id}/reject_follow`**
- Request (`DELETE`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
    	"message" : "Rejected user {user_id} follow"  
    }
    ```

    - Status: `404 Bad Request`
    
    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__NOT_FOUND",
    }
    ```

    ```json
    {
        "error_code": 404,
        "message": "FOLLOW__WRONG_STATUS",
    }
    ```

**2-10. Get User Follow Info**

- Endpoint: **`/user/{user_id}/follow_info`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
        "follower_cnt": int,
        "following_cnt": int,
        "follower_status": int,
        "following_status": int
    }
    ```

**2-11. Get Followers**

- Endpoint: **`/user/{user_id}/followers`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
	  "total": 0,
	  "items": [
	    {
	      "email": "string",
	      "id": "string",
	      "username": "string",
	      "profile_image_url": "string",
              "is_follower": bool, 
              "is_following": bool
	    }
	  ],
	  "next_cursor": 0
	}
    ```

**2-12. Get Followings**

- Endpoint: **`/user/{user_id}/followings`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
    
    ```json
    {
	  "total": 0,
	  "items": [
	    {
	      "email": "string",
	      "id": "string",
	      "username": "string",
	      "profile_image_url": "string"
              "is_follower": bool, 
              "is_following": bool
	    }
	  ],
	  "next_cursor": 0
	}
    ```
   
        
**3. Post**

**3-1. Get Posts with pagination**

- Endpoint: **`/post`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Status: `200 OK`
    
    ```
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

**3-2. Create Post**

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
    

**3-3. Modify Post Text**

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
    

**3-4. Delete Post**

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

**3-5. Write comment**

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

        

**3-6.Modify Comment**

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
        

**3-7. Delete Comment**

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
        

**3-8. Like Post**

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
        
**4. Search**

**4-1. Search User**

- Endpoint: **`/search/user/{search_string}`**
- Request (`GET`)
    
    ```
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
		  "total": 0,
		  "items": [
		    {
		      "email": "string",
		      "id": "string",
		      "username": "string",
		      "profile_image_url": "string",
		      "is_follower": bool,
		      "is_following": bool
		    }
		  ],
		  "next_cursor": 0
		}
        ```

        
**5. Notification**

**5-1. Get My Notifications**

- Endpoint: **`/notification/me`**
- Request (GET)
    
    ```json
    {}
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "total": 0,
            "items": [
                {
                    "notification_type": "GENERAL",
                    "read_at": "2023-11-19T13:14:07.939Z",
                    "id": "string",
                    "created_at": "2023-11-19T13:14:07.939Z",
                    "updated_at": "2023-11-19T13:14:07.939Z",
                    "sender_id": "string",
                    "sender": {
                        "id": "string",
                        "username": "string",
                        "profile_image_url": "string"
                    },
                    "recipient_id": "string",
                    "recipient": {
                        "id": "string",
                        "username": "string",
                        "profile_image_url": "string"
                    },
                    "post_id": "string"
                }
            ],
            "next_cursor": 0
        }
        ```


### 2.3.3 AI
#### 2.3.3.1 API
|Name|Domain|Method|URL|
|:---|:---|:---|:---|
|Infer|stable_diffusion|POST|`/models/stable_diffusion/infer`|
|Infer| grounded_sam |POST|`/models/grounded_sam/infer`|

**1. Infer**

**1-1. stable_diffusion**

- Endpoint: **`/models/stable_diffusion/infer`**
- Request (`POST`)
    
    ```json
    {
        "INPUT_IMAGE": "string",
        "MASK": "string",
        "PROMPT": "string",
        "NEGATIVE_PROMPT": "string",
        "SAMPLES": "INT32",
        "BASE_STEPS": "INT32"
        "REFINER_STEPS": "INT32",
        "GUIDANCE_SCALE_BASE": "FP32",
        "GUIDANCE_SCALE_REFINER": "FP32"
        "STRENGTH_BASE": "FP32",
        "STRENGTH_REFINER": "FP32"
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "OUTPUT IMAGES": ["string",...]
        }
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "INVALID ARGS",
        }
       ```
**1-2. grounded_sam**

- Endpoint: **`/models/grounded_sam/infer`**
- Request (`POST`)
    
    ```json
    {
        "INPUT_IMAGE": "string",
    }
    ```
    
- Response
    - Status: `200 OK`
        
        ```json
        {
            "OUTPUT IMAGES": ["string",...]
        }
        ```
        
    - Status: `400 Bad Request`
        
        ```json
        {
            "error_code": 400,
            "message": "INVALID ARGS",
        }
       ``` 

![pipeline](https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/125340163/9bd5d634-c047-46c4-9f1a-091ccd07fd3d)

Above diagram demonstrates image generation framework used in our project. We utilizes SDXL models for text guidance image generation and image conditional text guidance image inpainting. This two pipeline both uses same 2 UNets with cross attention base model and refiner model. 

For text guidance image generation, with VAE in both end of architecture, in latent space, starting with isotropic unit gaussian noise, we iteratively forward pass base model UNet with text conditioned and unconditioned and update the noise with classifier free guidance to obtain output latent. We further refine it by using same schema as before but with refiner model UNet and starting with output latent of base model.

For image conditional text guidance image inpainting, we apply gaussian noise for masked region of input image and apply same schema as before.

https://github.com/Stability-AI/generative-models

Grounded-SAM is a panoptic segmentation model that generates masks for each instance in input image which user can further modify this to specify the desired region to edit.

https://github.com/IDEA-Research/Grounded-Segment-Anything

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
- Given that the user is on the Spire login page,
When the user selects "Sign up" and enters a valid email, password, and username,
Then the user should be registered and logged into Spire with a new account.
- Given that the user is on the Spire search page,
When the user enters a username into the search bar,
Then users matching the search query should be displayed and the user can follow them.
- Given that the user is viewing a post,
When they select "Like" or "Comment",
Then their interaction should be recorded and displayed.
- Given that the user is in the image generation section of Spire,
When they upload an image from gallery and apply a mask and a creative prompt,
Then the image should be recreated according to the selected prompt.
- Given that the user is creating a new image from a text prompt,
When they write some text prompt,
Then the image should be generated.
