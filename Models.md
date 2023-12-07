This is a list of all models used in the Django database, along with their fields.

# Ticket
Describes one potential ticket, or an attempt at creating a ticket. Fields:
- id
- external_id
- time_created
- payment
- status
- ticket_type

# Payment
Describes one potential payment, or an attempt at creating a payment. Fields:
- time_created
- swish_id
- tickets
- status
- telephone_number
- email
- total_price
- sent_email

# Event
Describes one event