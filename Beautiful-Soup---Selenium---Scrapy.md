Welcome to the data_crawling wiki!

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
data = soup.find_all(class_="item-tag")

## advanced search: 

js = "https://angel.co/company_filters/search_data"  
headers = {"X-Requested-With": "XMLHttpRequest", "User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/50.0.2661.75 Safari/537.36"}  
u = "https://angel.co/companies/startups?ids%5B%5D={}&total={}&page={}&sort=signal&new=false&hexdigest={}"

with requests.Session() as s:  
>params = s.post(js, data={"sort": "signal","page":1,'filter_data[signal][min]':1,'filter_data[signal][max]':10}, headers=headers).json() 
companies = s.get(u.format("&ids%5B%5D=".join(map(str, params["ids"])),params["page"],          params["hexdigest"]), headers=headers)

