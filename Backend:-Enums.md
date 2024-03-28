This is a list of enum types used in various Models in the Django database.

# PaymentStatus
Describes the status of a Payment. Possible values:
- `RESERVED` - This payment is reserved, but not paid.
- `PAID` - This payment has successfully been paid and completed.
- `FAILED_EXPIRED_RESERVATION` - This payment has expired
- `FAILED_ADMIN` - This payment has been purposefully disabled by a human admin user

...etc [MORE TO COME]