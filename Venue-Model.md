## 1. Purpose

## 2. Primary Key
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys

## 4. Foreign Keys

## 5. Attributes

## 6. Constraints
#### Database Contrain: 

#### Business Logic Constraints: 

## 7. Functional Dependencies


## 8. Normalization Notes
- Satisfies 1NF: All columns contain atomic value with same type and unique name.
- Satisfies 2NF: The primary key is a single-field attribute(id), so no partial dependencies exist.
- Satisfies 3NF: All non-key attributes depend only on the key and not on other non-key attributes.

## 9. Sample Rows
| id  | name |   owner     |   venue_type | address | city | province | country | google_map_link | description | created_at | updated_at |
| ----|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|:-----:| :--------:|:-------:|:-------:|:------:|
| 1|Building 10 - Faculty of Engineering Kasetsart University|5|GRID| 50 Ngamwongwan Road, Lat Yao|Chatuchak| Bangkok | Thailand | https://maps.app.goo.gl/VnHucSDZNaJHtm5v7 | | 2025-11-12 10:11:12 | 2025-11-12 10:11:12 |