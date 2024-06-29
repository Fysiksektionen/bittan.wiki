# Reserve ticket
Currently only available in ticket-reservation branch. 
`POST /reserve-ticket/`
Reserves ticket for later payment. 

## Request body
The parameters and data of this endpoint are subjects to change since the API is still in development. 

* `chapter_event` `string` *Required*</span> <br>
    The id of the chapter event tickets are being booked for. 

* `tickets` `Array<Object>` *Required* <br>
    A list of objects that contains information about the ticket type to reserve as well as how many of each ticket type to reserve. 
    * `ticket_type` `string` *Required* <br>
        The name of the ticket type to reserve.
    * `count` `int` *Required* <br>
        How many of the ticket type to reserve. Minimum value is $1$. 

## Response
If successfull a session cookie will be returned. 

## Response codes 

|Response code||
|---------:|:---------------|
|||
|||
|||
|||
