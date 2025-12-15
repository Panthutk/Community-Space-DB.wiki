## 1. Purpose
Stores a physical place or building information that a host open for rental, A venue can contains one or more bookable spaces.

## 2. Primary Key
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys
__Super Keys:__<br>
Any attribute set containing at least one candidate key.<br>
Examples:
- {id}
- {name, owner}
- {id, name}__,__  {id, address, city, province, country} __etc.__

__Candidate Keys:__
- {id}
- {name, owner}

## 4. Foreign Key
- __owner__ : Unique identification of user who create the Venue.

## 5. Attributes
| Attribute     | Type         |  Null |   Description       | Example |
| ------------- |:------------:|:-----:|:-------------------:| :-----------:|
| id            |  bigint      | No | <p> System-generated primary identifier for the venue record. <p/> |    1   |
| name          | varchar(255) | No | <p> venue display name. <p/> |  Building 10 - Faculty of Engineering Kasetsart University     |
| owner         | ForeignKey   | No | <p> Unique contact email used as an alternate identifier. <p/>  |   JimReal@gmail.com    |
| venue_type    | varchar(10)  | No | <p> Unique phone number stored in normalized E.164 format. <p/> | +39812389678 |
| address       | varchar(255) | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| city          | varchar(255) | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| province      | varchar(255) | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| country       | varchar(255) | No | <p> Hash of the user’s authentication password. <p/> |        |
| google_map_link | URL    | Yes | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12     |
| description   | text | Yes | <p> Timestamp of last modification. <p/> |   2025-01-10 10:03:55   |
| created_at    | timestamp  | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| updated_at    | timestamp  | No | <p> Timestamp of last modification. <p/> |   2025-01-10 10:03:55 |

## 6. Constraints
#### Database Contrain: 
- **UNIQUE :** "None"
- **NOT NULL :** id, name, owner, venue_type, address, city, province, country, created_at, updated_at
- **Check Constraint :**
    - Every Venue must has owner.
    - The Venue owner is User who create that Venue, and Venue ownership can't be give to other people by User later. 

#### Business Logic Constraints: 
- multiple Venue can has the same {address, city, province, country}, but we treat that situation as outliners so that why we has description field.  
- Users can't manage other user Venue.
- Same Owner can't create Venue with the same name even other data is different.

## 7. Functional Dependencies
- **id →** name, owner, phone, password_hash
- **email →** id, name, phone, password_hash
- **phone →** id, name, email, password_hash

## 8. Normalization Notes
- Satisfies 1NF: All columns contain atomic value with same type and unique name.
- Satisfies 2NF: The primary key is a single-field attribute(id), so no partial dependencies exist.
- Satisfies 3NF: All non-key attributes depend only on the key and not on other non-key attributes.

## 9. Sample Rows
| id  | name |   email     |   phone | password_hash | created_at |updated_at |
| :----:|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|
| 1|Alice|alice@test.com|+66812345678| pbkdf2_sha256$1000000$2k7qcQqJ<br>  a7NP7KPc6nqeVk$qw1jhECvDvS9jg<br> OdOegMooigFLCEh8Q88jTuWatcLnE= | 2025-01-10 09:30:12 | 2025-01-10 10:03:55 |
| 2|John| John@hotmail.com|+441238981839| pbkdf2_sha256$1000000$SJrqOnMZ<br> Gz0hJ7BUdFefuP$L05v7k8PMX6OEH<br> 0cXz0KXZWTqQeJTN/P2DgW6ES1QrY= | 2025-02-01 08:12:33 | 2025-02-01 08:45:20 |
| 3|Jane| Jane@gmail.com|+39812345678| pbkdf2_sha256$1000000$8NSstiDP<br> IvWeUwgIsgN65a$f8CpBESWrwGehtO<br> RWSIjJ2b7aGk5j7WzTAOmTQlbxwo= | 2025-01-29 14:03:10 | 2025-01-29 17:21:49 |
| 4|Dan| Nad@test.com|+66912345678| pbkdf2_sha256$1000000$raMfB2Vw<br> e1Z6VrnHDT7Fci$79+p8YP9pFncRW<br> PjPzEu+bgyDfZPsrufZPmQBKj2bZU= | 2025-01-15 10:55:02 | 2025-01-16 09:12:18 |
| 5|Gone| Going@gmail.com|+869876543210| pbkdf2_sha256$1000000$ae03HvQL<br> aHZxOZfGDhSRNM$XaMtyixC283Qhgo<br> 5sDLYcoxf8peCLKBcp2ZCQbrSSm0=| 2025-02-10 09:00:00 | 2025-02-10 09:00:00 |