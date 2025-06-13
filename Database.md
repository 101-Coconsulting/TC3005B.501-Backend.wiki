# Database

The database for this backend uses [MariaDB](https://mariadb.com/), an SQL
relational database management system, and is being accessed by the backend API
using the [node.js connector](https://mariadb.com/kb/en/about-mariadb-connector-nodejs/).

> [!important]
> The ER diagrams and the documentation isn't a 100% match with the implemented
> Database due to a lack of documentation maintenance. So please refer to the
> SQL scripts in the repository for any discrepancies. Sorry for the
> inconvenience.

## Tables

### Catalogues

The following tables are considered catalogues since they are independent
from any other table and are usually required to be initialized and filled
before any other tables can be filled. They are immutable catalogues to be
referenced by the rest of the tables.

#### Country

The Country catalogue is meant to serve as a list of all of the known countries
that a trip can take place in. Either as a destination, or as the origin for
any trip.

##### Attributes

- `country_id`
    - description: Primary Key identifier of the country.
    - type: `int` an integer.
- `country_name`
    - description: Name of the country.
    - type: `text` a chunk of text

##### Diagram

```mermaid
erDiagram
    Country {
        int country_id PK
        text country_name
    }
```

#### City

The City Catalogue, like the Country Catalogue, is meant to serve as a list of
all of the known cities that a trip can take place in. Either as a destination,
or as the origin for any trip.

#### Attributes

- `city_id`
    - description: Primary Key identifier of the city.
    - type: `int` an integer
- `city_name`
    - description: The name of the city
    - type: `text` a chunk of text

#### Diagram

```mermaid
erDiagram
    City {
        int city_id PK
        text city_name
    }
```

#### Receipt_Type

The Receipt_Type catalogue is meant to determine the types of receipts (or
vouchers) that an applicant can upload to validate their expenses. Basically
categorizing the types of expenses an applicant can have during a trip.

##### Attributes

- `receipt_type_id`
    - description: Primary Key identifier of the receipt type
    - type: `int` an integer
- `receipt_type_name`
    - description: Name of the receipt type
    - type: `text` a chunk of text

##### Diagram

```mermaid
erDiagram
    Receipt_Type {
        int receipt_type_id PK
        text receipt_type_name
    }
```

#### Role

The Role catalogue is meant to determine the roles available for users of the
system to be assigned. These are ultimately responsible for determining their
access to different endpoints and parts of the system.

##### Attributes

- `role_id`
    - description: Primary Key identifier for the role
    - type: `int` an integer
- `role_name`
    - description: The name of the role
    - type: `text` a chunk of text

##### Diagram

```mermaid
erDiagram
    Role {
        int role_id PK
        text role_name
    }
```

#### Department

The Department catalogue is meant to represent the organizational department to
which a certain user is a member of. Hence its meant to serve more of an
organizational role to determine who is in charge of attending a certain travel
request application.

##### Attributes

- `department_id`
    - description: Primary Key identifier of the department
    - type: `int` an integer
- `department_name`
    - description: Name of the department
    - type: `text` a chunk of text
- `costs_center`
    - description: Cost Center related to the department, used for accounting
        purposes
    - type: `text` a chunk of text
- `active`
    - description: Represent if a department is still operational and has access to
        the system.
    - type: `bool` true or false

##### Diagram

```mermaid
erDiagram
    Department {
        int department_id PK
        text department_name
        text costs_center
        bool active
    }
```

## Entity Relationship Diagram

The Entity Relationship Diagrams can be found in the corresponding
directory: [database/Entity Relationship Model](https://github.com/101-Coconsulting/TC3005B.501-Backend/tree/main/database/Entity%20Relationship%20Model)

The following is an Entity Relationship Diagram made in [mermaid](https://mermaid.js.org/),
but lacks some accuracy since it cannot portray directly which
foreign key is related to which attribute of another table, and
just signals the relationship between the tables in general.

```mermaid
---
config:
  theme: neo
---
erDiagram
    User }|--o{ Role : "1 : M"
    User }|--o{ Department : "1 : M"
    User }o--|{ Alert : "M : 1"
    User }o--|{ Request : "M : 1"
    Request }o--|{ Route_Request : "M : 1"
    Route_Request }|--o{ Route : "1 : M"
    Route ||--|| Country : "2 : M"
    Route ||--|| City : "2 : M"
    Request }o--|{ Receipt : "M : 1"
    Receipt }o--|{ Receipt_Type : "M : 1"
    User {
        int user_id PK
        text user_name
        text password
        int role_id FK
        text workstation
        text user_email
        text user_phone_number
        date creation_date
        date last_mod_date
        time last_mod_time
        bool active
        int department_id FK
    }
    Role {
        int role_id PK
        text role_name
    }
    Department {
        int department_id PK
        text department_name
        text costs_center
        bool active
    }
    Alert {
        int alert_id PK
        int user_id FK
        longtext alert_text
        date alert_date
        time alert_time
    }
    Request {
        int request_id PK
        int user_id FK
        enum status
        longstring notes
        float requested_fee
        float imposed_fee
        int route_request_id FK
        date request_date
        time request_time
        date last_mod_date
        time last_mod_time
        bool active
    }
    Route_Request {
        int route_request_id PK
        int request_id FK
        int route_id FK
    }
    Route {
        int route_id PK
        int router_index
        text id_origin_country FK
        text id_origin_city FK
        text id_destination_country FK
        text id_destination_city FK
        bool plane_needed
        bool hotel_needed
        date beginning_date
        time beginning_time
        date ending_date
        time ending_time
    }
    City {
        int city_id PK
        text city_name
    }
    Country {
        int country_id PK
        text country_name
    }
    Receipt {
        int receipt_id PK
        enum validation
        date submission_date
        time submission_time
        date validation_date
        time validation_time
        int receipt_type_id FK
        int request_id FK
    }
    Receipt_Type {
        int receipt_type_id PK
        text receipt_type_name
    }
```

The following is an `.svg` image of the same ER diagram done in
[draw.io](https://www.drawio.com/):

![draw.io ER diagram](https://github.com/101-Coconsulting/TC3005B.501-Backend/blob/main/database/Entity%20Relationship%20Model/Draw.io%20-%20Model%20.svg)
