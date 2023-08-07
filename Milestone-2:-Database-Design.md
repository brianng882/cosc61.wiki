## Task 1: Create an Entity Relationship Diagram for the proposed database

<img width="867" alt="Screenshot 2023-08-06 at 23 56 51" src="https://github.com/brianng882/cosc61/assets/90651095/26722b7d-7603-4985-9675-28f7e4015885">

ERD (.mwb file in google drive): https://drive.google.com/file/d/1DmfJVx7o9iF6BDm808W7lAIN9TpP967X/view?usp=sharing

## Task 2: Database Build Plan

1. Create parent table 'Countries' and define schema to include all attributes in the database
2. Change names of columns in CSV file to match attributes in 'Countries'
3. Load CSV file into 'Countries' table

4. Build 'Country Cities' table
- Create table and define schema according to ERD for 'Country Cities'
- Insert relevant columns from 'Countries' into 'Country Cities' using SELECT statement in subquery
- Delete those same relevant columns from 'Countries' (except cID)

5. Build 'Education' table (same 3 steps as 'Country Cities')
6. Build 'Economics' table (same 3 steps as 'Country Cities')
7. Build 'Country Currency' table (same 3 steps as 'Country Cities')
8. Build 'Environment' table (same 3 steps as 'Country Cities')
9. Build 'Health' table (same 3 steps as 'Country Cities')
10. Build 'Military' table (same 3 steps as 'Country Cities')
11. Build 'Population' table (same 3 steps as 'Country Cities')