# Spire Design Documentation

## Document Revision History

## System Design
### System Architecture
#### 1.1 Model

***

### Class Diagrams and Data Models

### Implementation Details
### Frontend


### Backend
#### API
|Name|Domain|Method|URL|
|:---|:---|:---|:---|
|Register|Auth|POST|`/auth/register`|
|Login|Auth|POST|`/auth/login`|
|Token Verification|Auth|POST|`/auth/verify`|
|Logout|Auth|GET|`/auth/logout`|
|Find Password|Auth|POST|`/auth/findpw`|
|Get All Feeds|Feed|GET|`/feed`|
|Get User Feeds|Feed|GET|`/feed/{user_id}`|
|Get Alerts|Alert|GET|`/alert`|
|Get User Profile|User|GET|`/user/{user_id}/profile`|
|Edit User Profile|User|GET|`/user/{user_id}/profile`|
|Get User Posts|User|GET|`/user/{user_id}/profile`|
|Follow User|User|POST|`/user/{user_id}/follow`|
|Unfollow User|User|GET|`/user/{user_id}/unfollow`|
|Search User|User|GET|`/user/{user_name}`|
|Delete User|User|DELETE|`/user`|
|Write Post|Post|POST|`/post`|
|Modify Post|Post|PUT|`/post/{post_id}`|
|Delete Post|Post|DELETE|`/post/{post_id}`|
|Write Post Comment|Post|POST|`/post/{post_id}/comment`|
|Modify Post Comment|Post|PUT|`/post/{post_id}/comment/{comment_id}`|
|Delete Post Comment|Post|DELETE|`/post/{post_id}/comment/{comment_id}`|
|Like Post|Post|POST|`/post/{post_id}/like`|
|Image Generation|Image|POST|``|


### Testing Plan (starting from Iteration 3)
***
