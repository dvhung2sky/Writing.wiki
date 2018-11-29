# Welcome to the data_crawling wiki!

BeautifulSoup is a tool which help programmer quickly extract valid data from web pages.  
BeautifulSoup is only used to parse HTML.  
BeautifulSoup is a library.  
 
Scrapy is a framework.  
Scrapy is used to download HTML. With Scrapy, We can change proxy, can send out many requests at the same time.  
But it has some limitations when data comes from java script or loading dynamicaly.

Selenium can be used for getting data from java script or dynamically loading pages.


# 1- Beautiful soup: 
## Package to import:

import requests  
from bs4 import BeautifulSoup  
import re  
import pickle  

## working with a link :  
link='https://angel.co/new_tags/tag_list_paginated?page={}&sort=startups&type=MarketTag'  
page = requests.get(link)  
soup = BeautifulSoup(page.json()["html"], "html.parser")  
or  
soup = BeautifulSoup(page.content, 'html.parser')



data = soup.find_all(class_="item-tag")  

## advanced search: 
headers = {"X-Requested-With": "XMLHttpRequest", "User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/50.0.2661.75 Safari/537.36"}  
js = "https://angel.co/company_filters/search_data"  
u = "https://angel.co/companies/startups?ids%5B%5D={}&total={}&page={}&sort=signal&new=false&hexdigest={}"

with requests.Session() as s:  
> params = s.post(js, data={"sort": "signal","page":1,'filter_data[signal][min]':1}, headers=headers).json()  
  
> data = s.get(u.format("&ids%5B%5D=".join(map(str, params["ids"])),params["page"],          params["hexdigest"]), headers=headers)  

soup = BeautifulSoup(data.json()["html"], "html.parser")  

# 2- Selenium: 
from selenium import webdriver  
from bs4 import BeautifulSoup as bs  

### call webdriver:  
driver = webdriver.Chrome('/usr/bin/chromedriver')  

### get link:  
driver.get("https://angel.co/markets")  
html = driver.page_source  
driver.quit()  
soup = bs(html,"html.parser")  


from selenium import webdriver  
from selenium.webdriver.common.keys import Keys  
from selenium.webdriver.common.action_chains import ActionChains  
browser = webdriver.Chrome(executable_path=r"F:\Downloads\chromedriver_win32\chromedriver.exe")  
browser.get("http://www.facebook.com")  
email = browser.find_element_by_name("email")  
email.send_keys("Your_Username_Goes_Here",Keys.TAB)  
pw = browser.find_element_by_name("pass")   
pw.send_keys("Your_Password_Goes_Here",Keys.RETURN)  










# 3- Scrapy

## Interactive mode:  

from scrapy.crawler import CrawlerProcess  
from scrapy.utils.project import get_project_settings

process = CrawlerProcess(get_project_settings())  
for i in range(10):  
---process.crawl('description', id_s=i\*100,id_e=i\*100+100,id_f=i)  

process.start()

## Spider folder:
create a class with:  
Start_request method:  
------link = 'https://www.google.com/search?q='  
------request = scrapy.Request(url=link, callback=self.parse)  

Parse method:  
------response.xpath("//div[@id='main_content']/div[@id='section_left']/div[2]//a/text()").extract()
  





