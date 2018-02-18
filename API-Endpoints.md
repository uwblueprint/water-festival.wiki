# FAQ

### Create new FAQ question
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
#### Request Method: DELETE
#### Required Parameters:
| Key | Type | Description |
| ---- | ---- | ----------- |
| faqIDs | Array[String]| array of FAQ IDs to be deleted |
#### JSON Result: None

***

### Update an FAQ question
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