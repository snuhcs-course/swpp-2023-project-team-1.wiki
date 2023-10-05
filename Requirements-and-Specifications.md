# Project: Spire

<img width="360" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/54fd698d-529b-4b8c-9463-895a77cf92fa">

### Table of Contents
- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-project-abstract)
- [3. Customer](#3-customer)
- [4. Competitive Landscape](#3-competitive-landscape)
- [5. Functional Requirements](#5-functional-requirements)
  - [5.1 Use Cases](#51-use-cases)
  - [5.2 User Stories](#52-user-stories)
- [6. Non-functional Requirements](#6-non-functional-requirements)
- [7. User Interface Requirements](#7-user-interface-requirements)
  - [7.1 Workflow](#71-workflow)
  - [7.2 Views](#72-views)

# 1. Documentation Revision History


# 2. Project Abstract


# 3. Customer

# 4. Competitive Landscape

# 5. Functional Requirements
## 5.1 Use Stories
### 5.1.1. 

### 5.1.2. 

### 5.1.3.

### 5.1.4. 

### 5.1.5. Generate an image

## 5.2 User Cases


# 6. Non-functional Requirements
## 6.1 Image generation latency

# 7. User Interface Requirements
## 7.1 Workflow

<img width="3118" alt="Spire - wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/14998076/2c1a0cc0-1619-4212-bec5-aeeab2dd3bc0">

## 7.2 Views

<img width="720" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/7b6a3420-3bb9-461d-a113-5875f9c0237c">

### 7.2.1 Initialize

### 7.2.2 Login
* User can log in with e-mail and password
* Social login including Google is also available
* Login will be automatic until manual logout

### 7.2.3 Register
* User can register a new account
* Requires e-mail, password, and username only. No full name is required
* If the register is successfully completed, the user will log in automatically
* User can update bio later

<img width="720" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/b793ce69-0d49-4df5-8e20-e8835fcc352b">

### 7.2.4 Feed
* List of posts
* If the user wants to see details or comments, we will show [Post page](#725-post) instead

### 7.2.5 Post
* Includes writer's profile image, username, last updated time, text, image, likes and comments
* User can like a post and leave a comment

<img width="720" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/b0a56841-f214-43ad-ab9d-3d6417fcf13d">

### 7.2.6 Notifications
* Include recent notifications
* We will only send notifications about likes, comments, and friend-requests

### 7.2.7 Search
* Can search users
* Initially, shows recent search results
* Displays the users that contain the text in username when the user enters the text

<img width="720" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/a08103eb-c9d5-49a0-a2ef-adc56335e660">

### 7.2.8 Select Image
* Image-creating process
* User may select only one image

### 7.2.9 Mask & Edit
* User can edit only part of selected image via prompt
* We will recommend some prompt, or the user can also type his own prompt
* User must draw a mask on the part of the image they want to edit
* Drawing-mask task may be deleted

### 7.2.10 Write Text

<img width="720" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-1/assets/105447127/cd2c517b-bf7f-4928-b89a-6e692e294744">

### 7.2.11 Profile

### 7.2.12 Edit Profile