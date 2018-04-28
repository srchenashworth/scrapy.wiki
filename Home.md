**spider on scrapy :**

https://python.gotrained.com/scrapy-tutorial-web-scraping-craigslist/

**1.install scrapy**

$sudo pip install scrapy --ignore-installed six

**2.Creating a Scrapy Project**
Now, you need to create a Scrapy project. In your Terminal/CMD navigate to the folder in which you want to save your project and then run the following command:


$ scrapy startproject craigslist


**3.Creating a Scrapy Spider**
In your Terminal, navigate to the folder of the Scrapy project we have created in the previous step. As we called it craigslist, the folder would be with the same name and the command should simply be:

$ cd craigslist

 After that, create the spider using the genspider command and give it any name you like; here we will call it jobs. Then, it should be followed by the URL.

$ scrapy genspider jobs https://newyork.craigslist.org/search/egr

**4.Editing the Scrapy Spider**

**5.Storing the Scraped Data to CSV**

You can now run your spider and store the output data into CSV, JSON or XML. To store the data into CSV, run the following command in Terminal. The result will be a CSV file called result-titles.csv in your Scrapy spider directory.


$ scrapy crawl jobs -o result-titles.csv



