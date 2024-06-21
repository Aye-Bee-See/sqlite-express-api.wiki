# Create

## Register Admin User

* Query type: POST
* Route: localhost:3000/auth/user
* Body Parameters:
  * username - String (Required, Unique) - Must be between 3 and 16 characters
  * email - String (Required, Unique) - Must be in email format
  * password - String (Required) - Must be a minimum of 7 characters
  * name - String (Optional) - Must be between 3 and 32 characters
  * bio - String (Optional) - Must be between 12 and 2400 characters
  * role - String (Optional) - Must consist of either [admin, user, banned]
* Returns: User object

# Read

## Get List of Users

* Query type: GET
* Route: localhost:3000/auth/users
* URL Query Parameters:
  * role - String (Optional) - Searches for users by their role rather than showing all users
  * full - String (Optional) - Anything other than true registers as false.  Shows user with a list of their chats.  This is currently broken.
* Returns: List of users, either all users or users by role if that parameter

## Get Single User

* Query type: GET
* Route: localhost:3000/auth/user
* URL Query Parameters
  * id - Int (Optional) - Finds user if their ID matches an existing user
  * email - String (Optional) - If no ID is provided, finds user if their email matches to an existing user
  * username - String (Optional) - If no ID or Email is provided, finds user if their username matches an existing user 
  * full - String (Optional) - Anything other than true registers as false.  Shows user with a list of their chats.  This is currently broken.
* Returns: User object if found based on selected query parameter

# Update

## Update User

* Query type: PUT
* Route: localhost:3000/auth/user
* Body Parameters:
  * id - Int (Required)
  * username - String (Optional, Unique) - Must be between 3 and 16 characters
  * email - String (Optional, Unique) - Must be in email format
  * password - String (Optional) - Must be a minimum of 7 characters
  * name - String (Optional) - Must be between 3 and 32 characters
  * bio - String (Optional) - Must be between 12 and 2400 characters
  * role - String (Optional) - Must consist of either [admin, user, banned]
* Returns: 
  * msg: Success or failure message
  * updatedRows (An int consisting of how many user objects were updated (should be one if successful), 
  * newUser: The updated user object

# Delete

## Delete User

* Query type: DELETE
* Route: localhost:3000/auth/user
* Body Parameters:
  * id - Int (Required)
* Returns: 
  * msg: Success or failure message - String 
  * deletedRows: An int consisting of how many user objects were updated (should be one if successful) - String

# Other

## Protected
This route is just for testing, it should ultimately be removed.

* Query type: GET
* Route: localhost:3000/auth/user
* Returns:
  * msg: 
**if successfully authenticated with bearer JWT**: "Congrats! You are seeing this because you are authorized."
**otherwise**: "Unauthorized"

## Login
* Query type: POST
* Route: localhost:3000/auth/login
* Body Parameters:
  * username - String (Required) - Must be between 3 and 16 characters
  * password - String (Required)
* Returns:
  * If successful:
    * msg: "ok"
    * token: [bearer token object]
  * If failure:** 
    * msg: [various error messages]
