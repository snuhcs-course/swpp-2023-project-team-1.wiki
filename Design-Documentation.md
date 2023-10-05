# Project: Spire

<img width="360" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/54fd698d-529b-4b8c-9463-895a77cf92fa">

### Table of Contents
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
    - [2.1.2 MVC Diagram](#212-mvc-diagram)
  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 DB Model](#221-db-model)
  - [2.3 Implementation Details](#23-implementation-details)
    - [2.3.1 Frontend](#231-frontend)
    - [2.3.2 Backend](#232-backend)
- [3. Testing Plan](#3-testing-plan-starting-from-iteration-3)


# 1. Document Revision History

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img src="https://i.ibb.co/bNSv77M/Group-4.png"><br/>
Our project consists of a front-end and a back-end, and some functions depend on external services (Firebase, Stable Diffusion, Notifee, etc.). Page views are implemented in Java or Kotlin with Retrofit for HTTP communication with the API server. The backend is built using FastAPI and the model is PostgreSQL. Firebase and Stable Diffusion services are used to provide and support some of our services.
* * *
### 2.1.2 MVC Diagram
<img width="800" alt="MVC" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/14998076/f9bae56f-1f89-4bb7-b45d-a3c79dba4fd8"><br/>
* * *
The above diagram is the MVC diagram. Our project follows MVC design pattern and we will request or respond JSON data from Android views to server models via API endpoints.

## 2.2. Class Diagrams and Data Models
### 2.2.1 DB Model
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


### 2.3.2 Backend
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

### 2.3.3 AI
<img width="2208" alt="Spire - wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/125340163/ae21b339-cb88-406c-b844-e23585cd226d">

Above diagram demonstrates image generation framework used in our project. Given input image, user can retrieve desired edited image with text prompt guidance. And user can further specify image region one would wish to change or to keep by drawing mask on top of the image.

Grounded-SAM is a panoptic segmentation model that generates masks for each instance in input image which user can further modify this to specify the region to edit.

https://github.com/IDEA-Research/Grounded-Segment-Anything

We will use Stable diffusion model as base model for image generation and adopt two conditional sampling method for text guided image generation, instruct-pix2pix and SDEdit. By instruct-pix2pix sampling method along with input image, text prompt, one can obtain desired edited image and by SDEdit sampling method along with input image, text prompt and mask, one can obtain desired edited image with edited region specified.

https://github.com/Stability-AI/generative-models

https://github.com/timothybrooks/instruct-pix2pix

https://github.com/ermongroup/SDEdit

By instruct-pix2pix sampling method along with input image, text prompt, one can obtain desired edited image and by SDEdit sampling method along with input image, text prompt and mask, one can obtain desired edited image with edited region specified.

### 3. Testing Plan (starting from Iteration 3)
* * *
