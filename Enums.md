This is a list of enum types used in various Models in the Django database.

# PaymentStatus
Describes the status of a Payment. Possible values:
- `reserved` - This payment is reserved, but not paid.
- `paid` - This payment has successfully been paid and completed.
- `failed_by_expiration` - This payment has expired
- `failed_by_admin`

...etc [MORE TO COME]