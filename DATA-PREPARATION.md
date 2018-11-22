# multi-feature input / binary output

## Import data : csv file  ---> pandas
df = pd.read_csv('loan_train.csv')

## Data assessment  
df.head()  
df[['Principal','terms','age','Gender','education']].head()  
df['loan_status'].values  
df['AAA'].value_count()  
df.groupby(['education'])['loan_status'].value_counts(normalize=True)  


## Data visualization 
import seaborn as sns   

## Convert Categorical features to numerical values  
[Male/Female] ---> [1/0]  

## One Hot Encoding  
[Bechalor/High school / College]   
Feature = df[['Principal','terms','age','Gender','weekend']]   
Feature = pd.concat([Feature,pd.get_dummies(df['education'])], axis=1)   
Feature.head()  



## Normalize Data  
from sklearn import preprocessing  
X= preprocessing.StandardScaler().fit(X).transform(X)  

## Model










