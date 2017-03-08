- Let us imagine we now have 100.000 Facebook pages to get fans count of, every 10 minutes. Please provide a quick answer to the following questions:

## What would you change in your architecture to cope with the load?

Adding 100 000 records is definitely a lot of data to add to a MySQL database. As an alternative, NoSQL databases such as Cassandra. Moreover, if we want to stay with SQL databases, having that many rows in a table will tremendously impact the speed of queries. Therefore, we can archive data that are no longer relevant and free up space in our database. Another method to increase the efficiency of queries would be to shard the rows into subsets of tables such as splitting the data into alphabetical order where each row be placed in the table of the corresponding to the company's name first letter.

## What kind of other possible problems would you think of?

Facebook is likely going to limit the number of API calls, at 100 000 API calls per 10 minutes this limit will quickly be reached. Therefore, an alternative is to use a web crawler instead of making API call where using a VPN we can alter the IP address when the "limit" is reached. An alternative would be to calculate the rate of growth of each page and create an estimate of the number of followers and instead of getting the followers of the 100 000 pages simultaneously every 10 minutes, we can split it over an hour.

## How would you propose to control data quality?

To compare the newly crawled data to the previously crawled data and if the growth exceeds or is drastically lower than a certain threshold then we can flag it as an inconsistency.

- Any other comments you might find useful