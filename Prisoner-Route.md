## Create

### Create Prisoner

Query type: POST
Route: localhost:3000/prisoner/prisoner
Body Parameters:
birthName - String
chosenName - String
inmateID - String
prison - Int (Required, verified against existing prisons) - The internal ID of an existing prison in our system.
releaseDate - Date - e.g. "2029-04-05T23:24:24.819Z"
bio - String
status - String - Must be 'pending', 'pretrial', 'incarcerated', or 'free'
Returns: Prisoner object:
* prisoner
  * id - Int,
  * birthName
  * chosenName
  * prison
  * inmateID
  * releaseDate
  * bio
  * updatedAt
  * createdAt
* msg
  * If successful:
    * "Prisoner created successfully"
  * If unsuccessful:
    * [various error messages]


## Read

### Get List of Prisoners
Query type: POST
Route: localhost:3000/prisoner/prisoners
URL Query Parameters:


### Get Prisoner by ID
Query type: POST
Route: localhost:3000/prisoner/prisoner


## Update

## Delete