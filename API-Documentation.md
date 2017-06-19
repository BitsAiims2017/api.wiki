
# AIIMS IMS API v0.0.1

The API backend for the AIIMS Inventory Management System

- [Item](#item)
	- [1.1 Request all items](#1.1-request-all-items)
	- [1.2 Add a new item](#1.2-add-a-new-item)
	- [2.1 Request item information](#2.1-request-item-information)
	- [2.2 Change item information](#2.2-change-item-information)
	- [2.3 Delete item](#2.3-delete-item)
	
- [Login](#login)
	- [1.1 Request login token](#1.1-request-login-token)
	
- [Search](#search)
	- [1.1 Search for users](#1.1-search-for-users)
	- [1.2 Search for items](#1.2-search-for-items)
	
- [User](#user)
	- [1.1 Request all users&#39; information](#1.1-request-all-users&#39;-information)
	- [1.2 Add a new user](#1.2-add-a-new-user)
	- [2.1 Request user information](#2.1-request-user-information)
	- [2.2 Change user information](#2.2-change-user-information)
	- [2.3 Delete user](#2.3-delete-user)
	


# Item

## 2.3 Delete item



	DELETE /item/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id			| Number			|  <p>The id of item to be deleted</p>							|

### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}:
```
## 2.1 Request item information

<p>This can be used to get item details</p>

	GET /item/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id			| String			|  <p>The id of the item</p>							|

### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
## 1.1 Request all items



	GET /item?params


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page			| 			|  <p>The page number of items</p>							|
| size			| 			|  <p>The number of items on each page</p>							|
| sort			| 			|  <p>The field to sort according to</p>							|
| order			| 			|  <p>The order to sort with 'asc' or 'desc'</p>							|

### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
## 1.2 Add a new item

<p>This can only by used by admin to add a new item</p>

	POST /item


## 2.2 Change item information



	PUT /item/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| item			| Number			|  <p>The id of the item to be changed</p>							|
| parameter			| Type			|  <p>The parameter to change</p>							|

### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
# Login

## 1.1 Request login token

<p>Sending a post to this route will return a login token which should be sent with every request to access data. There is no need for logout since the token expires after a fixed time anyway</p>

	POST /auth


### Success Response

Success:

```
{
     "token": "an access token"
}
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
# Search

## 1.2 Search for items



	GET /search/items?params


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| query			| 			|  <p>The query to search for</p>							|
| limit			| 			|  <p>The number of items in result</p>							|
| sort			| 			|  <p>The field to sort according to</p>							|
| order			| 			|  <p>The order to sort with 'asc' or 'desc'</p>							|

### Success Response

Success:

```
{
    "status": "Status code",
    "data": [{Objects}]
}
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
## 1.1 Search for users



	GET /search/users?params


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| query			| 			|  <p>The query to search for</p>							|
| limit			| 			|  <p>The number of items in result</p>							|
| sort			| 			|  <p>The field to sort according to</p>							|
| order			| 			|  <p>The order to sort with 'asc' or 'desc'</p>							|

### Success Response

Success:

```
{
    "status": "Status code",
    "data": [{Objects}]
}
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
# User

## 2.3 Delete user



	DELETE /user/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username			| Number			|  <p>The username to be deleted</p>							|

### Error Response

Error:

```
{
    "status": "Error status code",
    "message": "Error Message"
}
```
## 1.1 Request all users&#39; information

<p>This can only by used by admin to get the imformation about all users in one place.</p>

	GET /user/


### Success Response

Success:

```
[{
    "name": "User Name",
    "role": "User Role"
}]
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "error": "Error Message"
}
```
## 2.1 Request user information

<p>This can be used to get user details</p>

	GET /user/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username			| Number			|  <p>The username of the user</p>							|

### Success Response

Success:

```
{
    "name": "Name",
    "username": "Username",
    "role": "User Role"
}
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "error": "Error Message"
}
```
## 1.2 Add a new user

<p>This can only by used by admin to add a new user</p>

	POST /user/


## 2.2 Change user information



	PUT /user/:id


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username			| Number			|  <p>The username to be changed</p>							|
| name			| String			|  <p>(optional) New name</p>							|

### Success Response

Success:

```
{
    "id": "User ID",
    "name": "New Name",
    "role": "User Role"
}
```
### Error Response

Error:

```
{
    "status": "Error status code",
    "error": "Error Message"
}
```
