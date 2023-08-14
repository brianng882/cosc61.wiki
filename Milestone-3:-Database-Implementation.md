## Task 1: Create and execute a SQL Script to implement to schema of the database (DDL)

Steps taken:
1. Use 'Forward Engineer SQL CREATE Script' for ERD file
2. Change 'Constraint' name on all tables so they are unique and don't cause conflict
3. Run .sql file

.sql file https://drive.google.com/file/d/1X-s0U5xQL8GNwxH_f0JE8vubIkxKfM6E/view?usp=sharing

Table schemas after finishing implementation (columns deleted from 'countries' table after transferring data)
<img width="544" alt="Screenshot 2023-08-14 at 13 53 47" src="https://github.com/brianng882/cosc61/assets/90651095/7f6c6864-7b34-443c-a954-6f80ea21e6ac">
<img width="509" alt="Screenshot 2023-08-14 at 13 54 04" src="https://github.com/brianng882/cosc61/assets/90651095/ad441761-1250-45d2-a379-4f8faac8ad05">
<img width="619" alt="Screenshot 2023-08-14 at 13 54 18" src="https://github.com/brianng882/cosc61/assets/90651095/d67e86e4-ffde-4e48-956a-d59dcd0e5874">
<img width="599" alt="Screenshot 2023-08-14 at 13 56 43" src="https://github.com/brianng882/cosc61/assets/90651095/6bac6436-6087-4254-860f-38094cac2c7c">
<img width="485" alt="Screenshot 2023-08-14 at 13 55 23" src="https://github.com/brianng882/cosc61/assets/90651095/728c6ea1-7442-4099-a8ab-b30cd3e41686">
<img width="644" alt="Screenshot 2023-08-14 at 13 55 37" src="https://github.com/brianng882/cosc61/assets/90651095/0931e466-9f8c-4acc-99ea-93cd57ed3659">
<img width="515" alt="Screenshot 2023-08-14 at 13 55 51" src="https://github.com/brianng882/cosc61/assets/90651095/6115b14e-1c56-4345-a8e2-191862b64769">
<img width="545" alt="Screenshot 2023-08-14 at 13 56 03" src="https://github.com/brianng882/cosc61/assets/90651095/7863188b-1067-400b-b54e-96695d3e3b10">


## Task 2: Import the Data into your Database

1. Change column headers in .csv file to match attribute names in 'countries' table
2. Opened .csv file in excel and manually clean cells to fit mysql format 
* Changed 'agri_land_%' column from percentage format to decimal w/ 4 decimal places
* Deleted ',' from numbers in 'land_area' column
* Deleted ',' from numbers in 'military_size' column
* Deleted ',' from numbers in 'co2_em' column
* Changed 'cpi_change_%' column from percentage format to decimal w/ 4 decimal places
* Changed 'forest_area_%' column from percentage format to decimal w/ 4 decimal places
* Used ctr+H command to delete all '$' from 'gas_price' column entries
* Used ctr+H command to delete all '$' from 'gdp' column entries
* Deleted ',' from numbers in 'gdp' column
* Changed 'prim_enroll' column from percentage format to decimal w/ 4 decimal places
* Changed 'tert_enroll' column from percentage format to decimal w/ 4 decimal places
* Used ctr+H command to delete all '$' from 'min_wage' column entries
* Changed 'out_health_exp' column from percentage format to decimal w/ 4 decimal places
* Deleted ',' from numbers in 'population' column
* Changed 'lab_parti_%' column from percentage format to decimal w/ 4 decimal places
* Changed 'tax_rev_%' column from percentage format to decimal w/ 4 decimal places
* Changed 'tax_rate' column from percentage format to decimal w/ 4 decimal places
* Changed 'unemp_rate_%' column from percentage format to decimal w/ 4 decimal places
* Deleted ',' from numbers in 'urban_pop' column
* Replace all empty cells in CSV with 0 (there was inconsistency in data where some cells with value 0 were left empty) - _**Note:**_ Initially, only half the rows int he CSV were being imported into the database. Filling the empty cells with 0 fixed the issue.
3. Export .csv file in Western(ASCII) format - [Cleaned CSV file](https://drive.google.com/file/d/1E3AmD8VpHh-LY5U-PAptx9x_6ZYZYKTB/view?usp=sharing)
4. Import .csv file data into 'countries' table using 'Table Data Import Wizard'
5. Insert relevant columns into 'country_cities' table and delete those columns from 'countries'
```
# Build 'country_cities' table
# Insert into 'country_cities'
INSERT INTO country_cities(cID, capital_maj_city, largest_city)
SELECT cID, capital_maj_city, largest_city FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN capital_maj_city,
DROP COLUMN largest_city;
```
6. Insert relevant columns into 'education' table and delete those columns from 'countries'
```
# Build 'education' table
# Insert into 'education'
INSERT INTO education(cID, prim_enroll, tert_enroll)
SELECT cID, prim_enroll, tert_enroll FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN prim_enroll,
DROP COLUMN tert_enroll;
```
7. Insert relevant columns into 'economics' table and delete those columns from 'countries'
```
# Build 'economics' table
# Insert into 'economics'
INSERT INTO economics(cID, gdp, min_wage, gas_price, cpi, cpi_change_percent, tax_rev_percent, tax_rate)
SELECT cID, gdp, min_wage, gas_price, cpi, cpi_change_percent, tax_rev_percent, tax_rate FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN gdp,
DROP COLUMN min_wage,
DROP COLUMN gas_price,
DROP COLUMN cpi,
DROP COLUMN cpi_change_percent,
DROP COLUMN tax_rev_percent,
DROP COLUMN tax_rate;
```
8. Insert relevant columns into 'country_currency' table and delete those columns from 'countries'
```
# Build 'country_currency' table
# Insert into 'country_currency'
INSERT INTO country_currency(cID, curr_code)
SELECT cID, curr_code FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN curr_code;
```
9. Insert relevant columns into 'environment' table and delete those columns from 'countries'
```
# Build 'environment' table
# Insert into 'environment'
INSERT INTO environment(cID, agri_land_percent, land_area, forest_area_percent, co2_em)
SELECT cID, agri_land_percent, land_area, forest_area_percent, co2_em FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN agri_land_percent,
DROP COLUMN land_area,
DROP COLUMN forest_area_percent,
DROP COLUMN co2_em;
```
10. Insert relevant columns into 'health' table and delete those columns from 'countries'
```
# Build 'health' table
# Insert into 'health'
INSERT INTO health(cID, phys_p_thousand, inf_mortality, mat_mortality_rat, out_health_exp)
SELECT cID, phys_p_thousand, inf_mortality, mat_mortality_rat, out_health_exp FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN phys_p_thousand,
DROP COLUMN inf_mortality,
DROP COLUMN mat_mortality_rat,
DROP COLUMN out_health_exp;
```
11. Insert relevant columns into 'military' table and delete those columns from 'countries'
```
# Build 'military' table
# Insert into 'military'
INSERT INTO military(cID, military_size)
SELECT cID, military_size FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN military_size;
```
12. Insert relevant columns into 'population' table and delete those columns from 'countries'
```
# Build 'population' table
# Insert into 'population'
INSERT INTO population(cID, population, density, birth_rate, fertility_rate, life_expect, urban_pop, lab_parti_percent, unemp_rate_percent)
SELECT cID, population, density, birth_rate, fertility_rate, life_expect, urban_pop, lab_parti_percent, unemp_rate_percent FROM countries;
# Delete columns from 'countries'
ALTER TABLE countries
DROP COLUMN population,
DROP COLUMN density,
DROP COLUMN birth_rate,
DROP COLUMN fertility_rate,
DROP COLUMN life_expect,
DROP COLUMN urban_pop,
DROP COLUMN lab_parti_percent,
DROP COLUMN unemp_rate_percent;
```

## Task 3: Execute SQL Queries to answer one of the proposed question from Milestone 1
Question: Which country with gross tertiary education enrollment % higher than 60% has the lowest total tax rate?

Query:
```
SELECT a.country, b.tert_enroll, c.tax_rate 
FROM countries a
JOIN education b ON a.cID=b.cID
JOIN economics c ON a.cID=c.cID
WHERE b.tert_enroll > .6
ORDER BY c.tax_rate;
```
Result of query:
<img width="1041" alt="Screenshot 2023-08-14 at 14 21 39" src="https://github.com/brianng882/cosc61/assets/90651095/a0af4134-f36e-4182-a14d-a20a24526f2e">

Findings to question:
Georgia has the lowest total tax rate out of all countries with gross tertiary education enrollment % higher than 60%.