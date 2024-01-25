This is a list of all models used in the Django database, along with their fields.

# Ticket
Describes one potential ticket, or an attempt at creating a ticket. Fields:
- `id`
- `external_id`
- `time_created`
- `payment`
- `status`
- `ticket_type`

# Payment
Describes one potential payment, or an attempt at creating a payment. Fields:
- `time_created`
- `swish_id`
- ~~tickets~~
- `status`
- `telephone_number`
- `email`
- `total_price`
- `sent_email`

# ChapterEvent
Describes one event at Fysiksektionen (such as one day of Fysikalen) where tickets can be bought. Fields:
- `title`
- `description`
- `max_tickets`
- `sales_stop_at`
- `ticket_types`

# TicketType
Describes one type of ticket (such as Student Discount Tickets or Full Price Tickets). Fields:
- `price`
- `title`
- `description`
- `reservation_duration`