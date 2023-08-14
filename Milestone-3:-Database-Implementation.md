## Task 1: Create and execute a SQL Script to implement to schema of the database (DDL)

.sql file https://drive.google.com/file/d/1X-s0U5xQL8GNwxH_f0JE8vubIkxKfM6E/view?usp=sharing

## Task 2: Import the Data into your Database

1. Change column headers in .csv file to match attribute names in 'countries' table
2. Opened .csv file in excel and manually format cells to fit mysql attribute types 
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
* Replace all empty cells in CSV with 0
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