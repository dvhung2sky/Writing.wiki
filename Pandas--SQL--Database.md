READ FILE IN PYTHON: 

* Read line by line: (5Gb)
    with open("npidata_pfile_20050523-20181111.csv") as infile:
        for line in infile:

* read all line in a string
    txt = f.read()








QUORA _ KAGGLE

https://github.com/GanjinZero/Quora-Insincere-Questions-Classification/blob/master/tfidf_naive_bayes.ipynb





DATABASE : 

    use SQL : to get data out of the db file.
    use Pandas : after that data is in a csv file, I'll do everything else in Pandas


    Command in Pandas vs SQL : https://pandas.pydata.org/pandas-docs/stable/comparison_with_sql.html


    Pandas : data is stored on RAM  --> quickly discover information
    SQL : data is kept in disk

    Pandas : implements a number of powerful data operations.



PANDAS : 

    df = pd.DataFrame([{ 'Company name' : comp_name, 'Description 1' : des1, 'Description 2' : des2,  'Description 3' : des3}])

    df['Company name'].unique()

    df.columns[0:5]  : get column names

    np.unique() : Returns the sorted unique elements of an array. 
    


    df.groupby('sex').size()
    df[(df['time'] == 'Dinner') & (df['tip'] > 5.00)]





SQL: 



https://www.pythonforengineers.com/open-a-5-gb-file-in-python/


Sqlite, a free database that comes inbuilt with Python.
Sqlite can easily handle websites with 100K/day visitors


we use ":memory", which means that the database is stored in memory and will be lost when the python session is closed.

SQL is case insensitive, but good practice is to use UPPER CASE for SQL commands, and lower case for stuff


WHERE city LIKE "Z%"  : the % symbol says any number of characters after 
WHERE city = " "



## insert data

conn = sqlite3.connect(db)  
c = conn.cursor()  
c.executemany("INSERT INTO npi_data VALUES (?,?,?,?)",db_list)  
conn.commit()  

## get data
c.execute("SELECT * FROM npi_data WHERE state='CA'")  
result = c.fetchall()  








MySQL:

http://www.mysqltutorial.org/basic-mysql-tutorial.aspx
https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial


Testing MySQL    systemctl status mysql.service

Connecting to the MySQL : mysql -u root -p

                          mysql> QUIT





mysql -u root -p < Downloads/example.sql

SHOW DATABASES;

USE databases;

SHOW tables;

Select * from table_name;



SELECT * from offices;



SELECT city, postalCode from offices where country = 'USA'





SELECT city, postalCode from offices where country <> 'USA';


Null condition: 

SELECT city, postalCode from offices where country <> 'USA' AND state IS NULL;


SELECT city, postalCode from offices where country <> 'USA' AND state IS NULL AND city='Paris';




WHERE :  =, <> or !=, >, <, >=, <=, is NULL, 






%sql in jupyter notebook

%load_ext sql