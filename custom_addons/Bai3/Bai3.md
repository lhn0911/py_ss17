Model: `inventory.product`
Table: `inventory_product`

| Field Name | Python ORM Type    | PostgreSQL Column Type  |
|-----------|---------------------|---------------------------|
| name      | fields.Char         | varchar                  |
| price     | fields.Float        | double precision         |
| stock     | fields.Integer      | integer                  |