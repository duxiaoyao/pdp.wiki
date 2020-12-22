把季度对应的值赋予给日期dataframe  
```
df_daily = pd.DataFrame({'val': range(1, 201)}, index=pd.date_range('2009-06-20', periods=200))
quarters = df_daily.index.to_period('Q').unique().asfreq('D')
df_quarter = pd.DataFrame({'qr_val': range(101, 101 + len(quarters))}, index=quarters)
df_daily['qr_val'] = df_quarter.loc[df_daily.index.to_period('Q').asfreq('D'), 'qr_val'].values
# df_daily['qr_val'] = df_daily.apply(lambda x: df_quarter.at[x.name.to_period('Q'), 'qr_val'], axis=1)
# df_daily['qtr'] = df_daily.index.to_period('Q').asfreq('D')
# df_daily.merge(df_quarter, how='left', left_on='qtr', right_index=True)
df_daily.loc['2009-06-20':'2009-09-20', 'x'] = 'b'
```
  
和时间处理相关的API  
```
DataFrame: resample, idmax, idmin, asof, at_time, between_time, first, last, first_valid_index, last_valid_index, to_period, to_timestamp, asfreq, mask, where   
Index: get_loc, asof, asof_locs, argmin, argmax, argsort, searchsorted  
PeriodIndex: asfreq  
np: where, select, argpartition, sort, diff, count_nonzero  
```
  
Get all the details of student with maximum/minimum score as shown below  
```
df.loc[df['Score'].idxmax()]
df.loc[df['Score'].idxmin()]
```

缺省数据发现和处理  
```
total= df_train.isnull().sum().sort_values(ascending=False)
percent = (df_train.isnull().sum()/df_train.count()).sort_values(ascending=False)
missing_data = pd.concat([total, percent], axis=1, keys=['Total','Percent'])
missing_data.head(20)

df_train= df_train.drop((missing_data[missing_data['Total'] > 1]).index,1)
df_train= df_train.drop(df_train.loc[df_train['Electrical'].isnull()].index)
df_train.isnull().sum().max() #justchecking that there's no missing data missing..
```

Set up formatting so larger numbers aren't displayed in scientific notation  
```
pd.set_option('display.float_format', lambda x: '%.3f' % x)
```

split pandas dataframe into two random subsets  
```
from sklearn.model_selection import train_test_split
train, test = train_test_split(df, test_size=0.2)
```

Get the unique values of ‘B’ column    
`df.B.unique()`  

Get number of unique values in column 'C'  
`df.C.nunique(dropna = True)`

Get frequency count of column A  
```
count = df['A'].value_counts()  
count = df.groupby(['A']).count()  
count = df.groupby(['A', 'B']).size() 
```

Get five largest/smallest values in column age  
```
df.nlargest(5, ['Age'])
df.nsmallest(5, ['Age'])
```

Get duplicate rows  
```
duplicate_except_first = df[df.duplicated()]
duplicate_except_last = df[df.duplicated(keep='last'))]
duplicate_with_all = df[df.duplicated(keep='false'))]
```

Drop duplicate rows  
```
df.drop_duplicates()
df.drop_duplicates(keep='last')
df.drop_duplicates(keep='false')
```

Output a dataframe without NaN values for a particular column  
`df[df['id'].notnull()]`

Output a dataframe with values for a particular column cannot be transformed to number  
`df[pd.to_numeric(df.profit, errors='coerce').isnull()]`

Output a dataframe with values for a particular column can be transformed to number  
`df[pd.to_numeric(df.profit, errors='coerce').notnull()]`

Change dtypes  
When a dataset gets larger, we need to [convert the dtypes](https://pbpython.com/pandas_dtypes.html) in order to save memory  
```
df[col_int] = df[col_int].astype('int32')
df[col_float] = df[col_float].astype('float32')
```

check the number of missing data for each column  
`df.isnull().sum().sort_values(ascending=False)`

Remove white space in columns  
```
df[col] = df[col].str.lstrip()
df[col] = df[col].str.strip()
```

Convert from string to datetime format  
`df.insert(loc=2, column='timestamp', value=pd.to_datetime(df.transdate, format='%Y-%m-%d %H:%M:%S.%f')) `

Concat 2 columns with strings if the last 3 letters of the first column are 'pil'  
```
mask = df['col_1'].str.endswith('pil', na=False)
col_new = df[mask]['col_1'] + df[mask]['col_2']
col_new.replace('pil', ' ', regex=True, inplace=True) # replace the 'pil' with emtpy space
```

converting numerical values in a column to discrete intervals based on the range specified   
Use `pd.cut` or `pd.qcut` if you want to convert a continuous variable to a categorical variable  