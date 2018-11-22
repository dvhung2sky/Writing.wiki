# Classification problem : multi-feature input / binary output

## Import data : csv file  ---> pandas
df = pd.read_csv('loan_train.csv')

## Data assessment
df.head()  
df['loan_status'].values
df['AAA'].value_count()  

## Data visualization 
import seaborn as sns   

## Convert Categorical features to numerical values
[Male/Female] ---> [1/0]

## One Hot Encoding
[Bechalor/High school / College]

## Normalize Data


## Model










