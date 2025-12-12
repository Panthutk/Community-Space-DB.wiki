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
| id  | Venue | name |   space_width | space_height | booking_step_minute | minimum_booking_minute | price_per_hour | cleaning_fee | is_published | amenities_enabled | description | created_at | updated_at |
| ----|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|:-----:| :--------:|:-------:|:-------:|:------:|:-------:|:------:|
| 1 | 2 | A1 | 5.00 | 5.00 | 30 | 10 | 200.0 | 20.0 | True | True | Near Toilet room | 2025-12-12 07:47:12 | 2025-12-12 07:50:23 |
