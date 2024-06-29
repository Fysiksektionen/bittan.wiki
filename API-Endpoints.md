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
|201 CREATED|Reservation of tickets are successfull. Recieves a session cookie that is used to access the tickets. |
|403 FORBIDDEN|Returned if the request tried to perform forbidden operations. Such as requesting to many or a negative amount of tickets.|
|500 INTERNAL SERVER ERROR|Returned when there is an unknown error with the server. |

## Example request

```bash
curl --cookie-jar cookies.utf8 -v POST <Your URL>/reserve-ticket/ \
        --header "Content-Type:application/json" \
        --data '{
                "chapter_event": "<Event_Id>",
                "tickets":
                [
                        {
                                "ticket_type": "<Ticket Type1>",
                                "count": <Count1>
                        },
                        {
                                "ticket_type": "<Ticket Type2>"
                                "count": <Count2>
                        }
                ]
        }'
```
Reserves tickets to the event with event_id. Reserves Count1 of Type1 tickets and Count2 of Type2 tickets. 
