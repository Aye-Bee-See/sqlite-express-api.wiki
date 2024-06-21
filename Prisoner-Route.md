## Create

### Create Prisoner

* Query type: POST
* Route: localhost:3000/prisoner/prisoner
* Body Parameters:
  * birthName - String (Optional)
  * chosenName - String (Optional)
  * inmateID - String (Optional)
  * prison - Int (Required, verified against existing prisons) - The internal ID of an existing prison in our system. (Optional)
  * releaseDate - Date (Optional) - e.g. "2029-04-05T23:24:24.819Z"
  * bio - String (Optional)
  * status - String (Optional) - Must be 'pending', 'pretrial', 'incarcerated', or 'free'
* Returns:
  * If successful:
    * prisoner
      * id - Int
      * birthName - String
      * chosenName - String
      * prison - Int
      * inmateID - String
      * releaseDate - Date
      * bio - String
      * updatedAt - Date
      * createdAt - Date
    * msg: "Prisoner created successfully."
  * If unsuccessful:
      * msg: [various error messages]

## Read

### Get List of Prisoners
* Query type: POST
* Route: localhost:3000/prisoner/prisoners
* URL Query Parameters:
  * prison - Int - Displays only prisoners in a certain prison, specified by internal ID.
  * full - Boolean - Displays more details on each prisoner, including the chats they own.
* Returns:
  * prisoners
    * id - Int
    * birthName - String
    * chosenName - String
    * prison - Int
    * inmateID - String
    * releaseDate - Date
    * bio - String
    * updatedAt - Date
    * createdAt - Date

### Get Prisoner by ID
* Query type: POST
* Route: localhost:3000/prisoner/prisoner/{prison id}
* URL Parameters:
    * {prisoner id} - Int (Required) 

## Update

### Update Prisoner

* Query type: PUT
* localhost:3000/prisoner/prisoner
* Body Parameters:
  * id - Int (Required)
  * birthName - String (Optional)
  * chosenName - String (Optional)
  * inmateID - String (Optional)
  * prison - Int (Required, verified against existing prisons) - The internal ID of an existing prison in our system. (Optional)
  * releaseDate - Date (Optional) - e.g. "2029-04-05T23:24:24.819Z"
  * bio - String (Optional)
  * status - String (Optional) - Must be 'pending', 'pretrial', 'incarcerated', or 'free'
* Returns:
  * prisoners
    * id - Int
    * birthName - String
    * chosenName - String
    * prison - Int
    * inmateID - String
    * releaseDate - Date
    * bio - String
    * updatedAt - Date
    * createdAt - Date

## Delete

### Delete Prisoner
* Query type: DELETE
* localhost:3000/prisoner/prisoner
* Body parameters:
  * id - Int (Required)
* Returns:
  * If successful:
    * msg: "Prisoner successfully deleted."
  * If unsuccessful:
    * msg: "No such prisoner."