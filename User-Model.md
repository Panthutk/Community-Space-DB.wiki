## 1. Purpose
Stores core account information, authentication fields. used to identify users and grant different functionalities based on account.

## 2. Primary Key
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys
__Super Keys:__<br>
Any attribute set containing at least one candidate key.<br>
Examples:
- {id}
- {email}
- {phone}
- {name, email}__,__  {id, name, phone} __etc.__

__Candidate Keys:__
- {id}
- {email}
- {phone}

## 4. Foreign Keys
“No foreign keys.”

## 5. Attributes
| Attribute     | Type         |  Null |   Description       | Example |
| ------------- |:------------:|:-----:|:-------------------:| :-----------:|
| id            |  bigint      | No | <p> System-generated primary identifier for the user record. <p/> |    1   |
| name          | varchar(255) | No | <p> User-provided display name (first name or nickname). <p/> |  Jim     |
| email         | email    | No | <p> Unique contact email used as an alternate identifier. <p/> |   JimReal@gmail.com    |
| phone         | varchar(25)  | No | <p> Unique phone number stored in normalized E.164 format. <p/> | +39812389678 |
| password_hash | varchar(255) | No | <p> Hash of the user’s authentication password. <p/> |    pbkdf2_sha256$1000000$qnQm28rk<br> p8Z06T9Qm2lM0G$erHdfB0aScXLaX<br> qdxxj1Mm4q83Acu06+7UzxGsq+NtQ=  |
| created_at    | timestamp    | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| updated_at    | timestamp    | No | <p> Timestamp of last modification. <p/> |   2025-01-10 10:03:55   |

## 6. Constraints
#### Database Contrain: 
- **UNIQUE :** email, phone 
- **NOT NULL :** id, name, email, phone, password_hash, created_at, updated_at
- **Check Constraint :**
    - "phone" attribute must be between 10 and 16 characters (depending on country code).
    - Normal User can't query to get Any User password_hash.

#### Business Logic Constraints: 
- "phone" attribute must follow E.164 formatting before being stored.
- Every user can rent the Spaces and host the Venues.

## 7. Functional Dependencies
- **id →** name, email, phone, password_hash, created_at, updated_at
- **email →** id, name, phone, password_hash, created_at, updated_at
- **phone →** id, name, email, password_hash, created_at, updated_at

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