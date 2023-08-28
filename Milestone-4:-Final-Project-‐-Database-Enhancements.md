# Task 1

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

1) HTML File - global_countries.html: HTML form that takes input for queries in multiple different ways (text box, radio buttons)
2) PHP File - global_countries_search.html: PHP file that the HTML form runs to execute queries and display results. This PHP file has to be able to parse together really long and complicated queries that contains multiple different 'WHERE' conditions and 'ORDER BY' conditions.


## Timeline