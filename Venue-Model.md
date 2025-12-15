## 1. Purpose
Stores information about a physical location or building created by a host for rental purposes.
Renters do not interact directly with venue records; instead, they interact with space records, which reference the venue through "venue.id" .

## 2. Primary Key
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys
__Super Keys:__<br>
Any attribute set containing at least one candidate key.<br>
Examples:
- {id}
- {id, name}__,__  {id, address, city, province, country} __etc.__

__Candidate Keys:__
- {id}

## 4. Foreign Key
- __owner__ : the unique identifier of the user account that created and owns the venue.

## 5. Attributes
| Attribute     | Type         |  Null |   Description       | Example |
| ------------- |:------------:|:-----:|:-------------------:| :-----------:|
| id            |  bigint      | No | <p> System-generated primary identifier for the venue record. <p/> |    1   |
| name          | varchar(255) | No | <p> venue display name. <p/> |  Building 10 - Faculty of Engineering Kasetsart University     |
| owner         | ForeignKey   | No | <p> Reference to the Account.id of the user who created and owns the venue. Ownership is permanent and cannot be transferred.<p/>  |  5 |
| venue_type    | varchar(10)  | No | <p>  Specifies how the venue is rented: GRID for multiple rentable spaces within the venue, or WHOLE for renting the entire venue as a single unit. <p/> | GRID |
| address       | varchar(255) | No | <p> Street address or detailed location of the venue. <p/> |   50 Ngamwongwan Road, Lat Yao  |
| city          | varchar(255) | No | <p> City or district where the venue is located. <p/> |   Chatuchak   |
| province      | varchar(255) | No | <p> City or district where the venue is located. <p/> |  Bangkok   |
| country       | varchar(255) | No | <p> City or district where the venue is located. <p/> |   Thailand     |
| description   | text | Yes | <p> Additional descriptive information used to clarify the venue’s characteristics or distinguish it from other venues at the same address. <p/> |   floor 5, room 202   |
| is_active   | boolean | No | <p> Indicates whether the venue is hidden (soft-deleted). When False, the venue is not visible to both hosts and renters. <p/> |   True   |
| created_at    | timestamp  | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| updated_at    | timestamp  | No | <p> Timestamp of last modification. <p/> |   2025-01-10 10:03:55 |

## 6. Constraints
#### Database Contrain: 
- **UNIQUE :** "None"
- **NOT NULL :** id, name, owner, venue_type, address, city, province, country, description, is_hide, created_at, updated_at
- **Check Constraint :**
    - Every venue record must be associated with exactly one owner.
    - The venue owner must be the user who created the venue record, and venue ownership cannot be reassigned after creation by user themself.

#### Business Logic Constraints: 
- Multiple venues may share the same combination of {address, city, province, country}. Such cases are considered exceptional, and the description field is used to provide additional details to distinguish between venues at the same location.  
- Users are only permitted to view and manage venues that they own. A user cannot modify, manage, or delete venues created by other users.
- Venues cannot be permanently deleted by users. venue records associated with financial transactions and other users’ booking, hard deletion by the owner might cause the problem. Instead, the system enforces a soft-delete mechanism using the is_active flag. Only administrators are allowed to perform permanent deletion when appropriate.

## 7. Functional Dependencies
- **id →** name, owner, venue_type, address, city, province, country, is_hide, created_at, updated_at

## 8. Normalization Notes
- Satisfies 1NF: All columns contain atomic value with same type and unique name.
- Satisfies 2NF: The primary key is a single-field attribute(id), so no partial dependencies exist.
- Satisfies 3NF: All non-key attributes depend only on the key and not on other non-key attributes.

## 9. Sample Rows
| id  | name |   owner     |   venue_type | address | city | province | country  | description |  is_active  | created_at | updated_at |
| ----|:-----------------:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|:-----:| :-------:| :-------: | :-------:|:------:|
| 1|Building 10 - Faculty of Engineering Kasetsart University|5|GRID| 50 Ngamwongwan Road, Lat Yao|Chatuchak| Bangkok | Thailand  |   | True  | 2025-11-12 10:11:12 | 2025-11-12 10:11:12 |
| 2  | CU Centennial Park Conference Hall |   8     |   WHOLE | 254 Phayathai Road | Pathum Wan | Bangkok | Thailand  | Near BTS Siam, main hall|  True  | 2025-11-13 09:20:45 | 2025-11-13 09:20:45 |
| 3  | Chiang Mai Creative Workspace |   12     |  GRID | 23 Nimmanhaemin Road | Mueang Chiang Mai | Chiang Mai | Thailand  | Rooms A–D, second floor |  False  | 2025-11-14 14:05:30 | 2025-11-14 14:05:30 |
| 4  | Phuket Beachfront Event Venue |   15 |  WHOLE | 88 Thaweewong Road, Patong | Kathu | Phuket | Thailand  |  |  False  | 2025-11-15 16:42:10 | 2025-11-16 08:10:55 |
| 5  | Samyan Co-Learning Space |   9 |   GRID | 944 Rama IV Road | Pathum Wan | Bangkok | Thailand  | Floor 5, Rooms 501–506 |  True  | 2025-11-16 11:30:00 | 2025-11-16 11:30:00 |
