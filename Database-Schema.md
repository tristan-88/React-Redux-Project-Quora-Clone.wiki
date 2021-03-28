![Schema-img](https://github.com/tristan-88/React-Redux-Project-Quora-Clone/blob/main/frontend/public/project-items/Mgt-Cards%20Channel%20Schema.png?raw=true)


***
# Main Feature Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
username| string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

## `mgtCards`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
cardName | text | not null
cardImg | URL | not null
cardSet | text | not null
commentId | int | not null, foreign key
createdAt | timestamp | not null
updatedAt | timestamp| not null

* `commentId` references `comments` table

## `comments`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
content | text | not null
userId | int | not null, foreign key
mgtCardId | int | not null, foreign key 
createdAt | timestamp | not null
updatedAt | timestamp| not null

* `mgtCardId` references `mgtCards` table
* `userId` references `users` table


## `answerComments`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
answer | text | not null
userId | int | not null, foreign key
commentId | int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `userId` references `users` table
* `commentId` references `comments` table

***
#Bonus Feature Table

## `votes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
voteDirection | boolean | not null
userId | int | not null, foreign key
commentId| int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `userId` references `users` table
* `commentId` references `comments` table

## `collection`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | not null, foreign key
mgtCardId| int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `userId` references `users` table
* `mgtCardId` references `mgtCards` table
