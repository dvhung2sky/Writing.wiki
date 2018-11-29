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
>>> pd.get_dummies(pd.Series(list('abcaa')))  
--  a  b  c  
0  1  0  0  
1  0  1  0  
2  0  0  1  
3  1  0  0  
4  1  0  0  


## Normalize Data  
from sklearn import preprocessing  
X= preprocessing.StandardScaler().fit(X).transform(X)  


Standardize features by removing the mean and scaling to unit variance:  
z = (x - u) / s  
u : mean, s: standard deviation  

## Create train data / test data
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split( X, y, test_size=0.2, random_state=5)

sklearn.model_selection.train_test_split : 
    - If None, the random number generator is the RandomState instance used by np.random.  
        https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html  
    - X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)  


    - everytime you run it without specifying random_state, you will get a different result  
        https://stackoverflow.com/questions/28064634/random-state-pseudo-random-numberin-scikit-learn  

    - everytime you use 42, you will always get the same output the first time you make the split.  
    - This is useful if you want reproducible results,  
    - It doesn't matter what the actual random_state number is 42, 0, 21  
    - You should set the random_state to a fixed number while you test stuff, but then remove it in production.  








## Metric measurement
from sklearn.metrics import jaccard_similarity_score   
> Jaccard Index = (the number in both sets) / (the number in either set) * 100

from sklearn.metrics import f1_score  
> F1 = 2 * (precision * recall) / (precision + recall)

from sklearn.metrics import log_loss  
> -log P(yt|yp) = -(yt log(yp) + (1 - yt) log(1 - yp))


## Model










