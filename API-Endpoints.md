# FAQ

### Create new FAQ question
#### Endpoint: `/faq/insert`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| question | String | |
| answer| String | |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| faq| FAQ| FAQ Object with updated fields |

***

### Get list of FAQ
#### Endpoint: `/faq/list`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:
Array of:
| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| question | String | |
| answer| String | |


***

### Get single FAQ
#### Endpoint: `/faq/id/:id`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| question | String | |
| answer| String | |


***

### Delete a list of FAQ questions
#### Endpoint: `/faq/delete`
#### Request Method: DELETE
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message|String| |
#### JSON Result: None

***

### Update an FAQ question
#### Endpoint: `/faq/edit`
#### Request Method: PUT
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| id| String| ID of question to be updated |
| question | String | new question |
| answer | String | new answer |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| faq| FAQ| FAQ Object with updated fields |


***


# Activity

### Create new Activity
#### Endpoint: `/activities/insert`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| title| String | |
| description| String | |
| startTime| Date | |
| endTime| Date| |
| station| Number| station number of activity |
| grade| Number| |
| imageURI| String | URL to activity's image|
| isNewActivity| Boolean| true if it is a new activity for this year|
| isOpen| Boolean| true if activity is open|
| state| String| more details on state (used when `isOpen` is false) |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| activity| Activity| new Activity Object |

***

### Get list of activities
#### Endpoint: `/activities/list`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:
Array of:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| title| String | |
| description| String | |
| startTime| Date | |
| endTime| Date| |
| station| Number| station number of activity |
| grade| Number| |
| imageURI| String | URL to activity's image|
| isNewActivity| Boolean| true if it is a new activity for this year|
| isOpen| Boolean| true if activity is open|
| state| String| more details on state (used when `isOpen` is false) |


***

### Get single activity
#### Endpoint: `/activities/id/:id`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| title| String | |
| description| String | |
| startTime| Date | |
| endTime| Date| |
| station| Number| station number of activity |
| grade| Number| |
| imageURI| String | URL to activity's image|
| isNewActivity| Boolean| true if it is a new activity for this year|
| isOpen| Boolean| true if activity is open|
| state| String| more details on state (used when `isOpen` is false) |


***

### Delete a list of activities
#### Endpoint: `/activities/delete`
#### Request Method: DELETE
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| activityIDs| Array[String]| array of FAQ IDs to be deleted |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message|String| |

***

### Update an activity
#### Endpoint: `/activities/edit`
#### Request Method: PUT
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| id| String| ID of activity to be updated |
| title| String | |
| description| String | |
| startTime| Date | |
| endTime| Date| |
| station| Number| station number of activity |
| grade| Number| |
| imageURI| String | URL to activity's image|
| isNewActivity| Boolean| true if it is a new activity for this year|
| isOpen| Boolean| true if activity is open|
| state| String| more details on state (used when `isOpen` is false) |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| activity| Activity| Activity Object with updated fields |


***

# Users

### Create new user
#### Endpoint: `/users/insert`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| user| User| new UserObject |

***

### Get list of users
#### Endpoint: `/users/list`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:
Array of:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |


***

### Get single user
#### Endpoint: `/users/id/:id`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |


***

### Delete a list of users
#### Endpoint: `/users/delete`
#### Request Method: DELETE
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| userIDs| Array[String]| array of user IDs to be deleted |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message|String| |

***

### Update a user
#### Endpoint: `/users/edit`
#### Request Method: PUT
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | id of User to be updated |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| user| User| UserObject with updated fields |


***

### Authenticate a user
#### Endpoint: `/users/authenticate`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| username| String | |
| password| String| |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| success| String | true if authentication successful |
| user| User| UserObject with updated fields (if successful) |
| error| String| error message (if unsuccessful)


***

# Users

### Create new user
#### Endpoint: `/users/insert`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| user| User| new UserObject |

***

### Get list of users
#### Endpoint: `/users/list`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:
Array of:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |


***

### Get single user
#### Endpoint: `/users/id/:id`
#### Request Method: GET
#### Required Parameters: None
#### JSON Result:

| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | |
| createdAt | Date | When the object was created |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |


***

### Delete a list of users
#### Endpoint: `/users/delete`
#### Request Method: DELETE
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| userIDs| Array[String]| array of user IDs to be deleted |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message|String| |

***

### Update a user
#### Endpoint: `/users/edit`
#### Request Method: PUT
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| id  | String | id of User to be updated |
| name| String | Full name|
| username| String | |
| school| String | |
| day| Number| Day of event attending (1 - 5) |
| phoneNumber| String| |
| password| String| |
| activities| Array[String]| List of user's selected activities |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| message| String | |
| user| User| UserObject with updated fields |


***

### Authenticate a user
#### Endpoint: `/users/authenticate`
#### Request Method: POST
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| username| String | |
| password| String| |
#### JSON Result:
| Key | Type | Description |
| ---- | ---- | ----------- |
| success| String | true if authentication successful |
| user| User| UserObject with updated fields (if successful) |
| error| String| error message (if unsuccessful)


***

