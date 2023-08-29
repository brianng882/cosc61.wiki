# Task 1: Database Features and Enhancements
## Enhancement Documentation

Overview:

I built an AWS-hosted front-end search tool for the countries database. The search tool lets users query results by applying one or more filters on a simple, easy to use front-end web app.

As seen from the sample input and output below, users can apply filters by inputting the filters they want to apply and leaving the other filters empty then clicking submit. The result screen will display the number of results that fit your requirement and list out the results based on the 'Order' filters you apply.

Sample Input:
![44 206 254 28_global_countries html (1)](https://github.com/brianng882/cosc61/assets/90651095/0387f6ff-e96f-4acb-aade-d4b043844e2a)
Sample Output:
![44 206 254 28_global_countries_search php](https://github.com/brianng882/cosc61/assets/90651095/e35b20ee-bd8d-4c4c-9b6d-7f4a24f40527)


Filters:

There are 4 main types of filters implemented in my search tool: 
1) A 'String Filter' takes input from a text box and filters string entries that contain the input keyword (I.e. entering 'Chi' for country would include 'China' as a result)
2) A 'Number Filter' takes input from a text box and filters number entries by bounding results to a minimum and a maximum. User can choose to input only the min, only the max or both.
3) A 'Range Filter' takes input from a set of radio buttons that let users select pre-defined cases. (I.e. 250 million+ in population)
4) An 'Order Filter' lets users select either ascending or descending. The web app orders the results based on these 'Order Filters'. 


Filter Specifics:

a) Country - Keyword (String Filter), Order Filter

b) GDP - Range Filter (1 trillion+, 250 billion to 1 trillion, Less than 250 billion), Order Filter

c) Minimum Wage - Max, Min Filter (Number Filter), Order Filter

d) Population - Range Filter (250 million+, 10 million to 250 million, less than 10 million), Order Filter

e) Tax Rate - Max, Min Filter (Number Filter), Order Filter

f) Tertiary Enrollment - Max, Min Filter (Number Filter), Order Filter

g) Life Expectancy - Max, Min Filter (Number Filter), Order Filter

h) Latitude - Max, Min Filter (Number Filter), Order Filter

i) Longitude - Max, Min Filter (Number Filter), Order Filter

Other Features:

1) Reset - Press reset to clear form

### Modules

1) HTML File ([file](https://github.com/brianng882/cosc61/blob/main/global_countries.html)) - global_countries.html: HTML form that takes input for queries in multiple different ways (text box, radio buttons)
2) PHP File ([file](https://github.com/brianng882/cosc61/blob/main/global_countries_search.php)) - global_countries_search.html: PHP file that the HTML form runs to execute queries and display results. This PHP file has to be able to parse together really long and complicated queries that contains multiple different 'WHERE' conditions and 'ORDER BY' conditions.


## Timeline
1. Planned out enhancement features that I wanted to execute
2. Opened existing EC2 server on AWS and started MYSQL.
3. Opened EC2 MYSQL databases on MYSQL Workbench. (At this point it only contains pets database)
4. Export database from local device to EC2 server. I used [this guide](https://dev.mysql.com/doc/workbench/en/wb-admin-export-import-management.html) to figure out how to export cross servers.

a) Used export wizard on local device database to obtain .sql file

b) Used import wizard on EC2 server to import .sql file (Here is the [final .sql file](https://drive.google.com/file/d/19L_ZBs6_091kPCXtbPxHnZ8mw8zWT3Vw/view?usp=sharing))

c) Encountered problem with ERROR 1046: No database selected when using import wizard. I added "USE global_countries;" to the mysql file after realizing this is what was causing the error. (I used this [link](https://stackoverflow.com/questions/4005409/error-1046-no-database-selected-how-to-resolve) to figure out what the error means)

d) Tested whether the import had worked through the EC2 server command line

<img width="619" alt="Screenshot 2023-08-28 at 18 51 14" src="https://github.com/brianng882/cosc61/assets/90651095/303e824e-774e-4d85-a346-55f647374e9b">

5. Writing the html file (Source used: [HTML Guide](https://www.w3schools.com/html/default.asp))

a) Used html form syntax

b) Learned how to use radio button syntax `<input type="radio" name="s_life_order" value="Desc">`

c) Used pre-saved html icons for the ascending `&#x2191;` and descending button `&#x2193;`

6. Writing the PHP file (Source used: [PHP Guide](https://www.w3schools.com/php/default.asp))

Problems encountered:

1. Figuring out how to create queries with multiple WHERE conditions (Source I used to figure out this approach: [Link](https://forums.phpfreaks.com/topic/276707-how-to-do-multiple-condition-in-sql-query-using-php-and-ajax/))

a) Created $conditions, $params, $paramTypes arrays to hold conditions

b) For each condition, add the condition syntax which includes a placeholder into the $conditions array (i.e. 'd.gdp > ?')

c) Append the parameter and parameter type into their respective arrays

d) After doing this for every single condition, append each condition to an initial query. I used the following code:

<img width="302" alt="Screenshot 2023-08-28 at 19 36 05" src="https://github.com/brianng882/cosc61/assets/90651095/f7933d11-2ded-4d20-81b2-c1270dc5746b">
<img width="483" alt="Screenshot 2023-08-28 at 19 36 17" src="https://github.com/brianng882/cosc61/assets/90651095/1089b78d-84ce-43c6-a22d-5b2dc8ccab83">

2. Figuring out how to append the multiple ORDER BY conditions (After testing with different approaches, I used a similar approach as problem 1)

a) For each condition, I directly appended the Order By conditions into a $orderBy array. For example:

<img width="354" alt="Screenshot 2023-08-28 at 19 41 38" src="https://github.com/brianng882/cosc61/assets/90651095/8046b3e6-d636-4517-b9cf-126b0feee137">

b) Appended the ORDER BY conditions to the query with the initial query and the WHERE conditions:

<img width="438" alt="Screenshot 2023-08-28 at 19 43 08" src="https://github.com/brianng882/cosc61/assets/90651095/80c42d2c-19b6-4b57-bab8-4712df17fda3">

3. Coming up with the syntax for the results display page - Used this source to figure out the syntax: [fetch_assoc guide](https://www.php.net/manual/en/function.mysql-fetch-assoc.php) 

<img width="1436" alt="Screenshot 2023-08-28 at 19 47 28" src="https://github.com/brianng882/cosc61/assets/90651095/4487438d-941f-4c94-ae5e-6f6cd3c9186c">

# Task 2: Answering Questions

### Question 1: Which country has the highest life expectancy?

Input: ![54 173 194 251_global_countries html](https://github.com/brianng882/cosc61/assets/90651095/09d63903-2835-40ca-83ed-32c639885096)
Output: 

<img width="801" alt="Screenshot 2023-08-28 at 21 58 27" src="https://github.com/brianng882/cosc61/assets/90651095/a7c21f51-6148-456d-926f-73348cc1353b">

Result: San Marino at 85.4 years.

### Question 2: How many countries don't have a minimum wage?

Input: 
![54 173 194 251_global_countries html (1)](https://github.com/brianng882/cosc61/assets/90651095/fd6e4c05-61a8-4172-bec8-b467d7f90937)

Output:

<img width="813" alt="Screenshot 2023-08-28 at 22 11 51" src="https://github.com/brianng882/cosc61/assets/90651095/126d8c76-eadd-439d-9bfb-bea79c647961">

Result: 45 countries.

### Question 3: Which country with gross tertiary education enrollment % higher than 60% has the lowest total tax rate?

Input:
![54 173 194 251_global_countries html (2)](https://github.com/brianng882/cosc61/assets/90651095/c95ea8db-31d5-44df-adc2-ab15d1f7b014)


Output: 
<img width="808" alt="Screenshot 2023-08-28 at 22 14 46" src="https://github.com/brianng882/cosc61/assets/90651095/f7cde667-101a-4662-9383-4d2be362d274">


Result: Georgia.

### Question 4: How many countries lie within ±15 degrees latitude of the equator? (between -15 and 15 degrees latitude)

Input: 
![54 173 194 251_global_countries html (3)](https://github.com/brianng882/cosc61/assets/90651095/26544a5d-6154-4b5f-9828-5483228dc018)


Output:
<img width="807" alt="Screenshot 2023-08-28 at 22 16 08" src="https://github.com/brianng882/cosc61/assets/90651095/7935a4f6-372e-4475-b028-3d5c182a6b55">


Result: 69 countries.

### Reflections on the process of building a database with a goal of learning from the data

I think with the addition of my front-end advancement to my database, it becomes really easy to query the database to answer questions correctly and quickly. As opposed to typing a really long MYSQL query, it only takes a few seconds to input the correct filter parameters. This is evident in the answer to the 4 questions above which took me significantly less time to find results compared to if I had to directly query the database with MYSQL statements.

Throughout this process of building the database with a goal to learn from the data, it has become evident to me that although building a database to query data might not be the most effective when trying to process small amounts of data, doing so for large amounts of data with complex relationships is really beneficial. With a structured database and appropriate front-end, we are able to gain insights on complicated data very quickly while avoiding human error.