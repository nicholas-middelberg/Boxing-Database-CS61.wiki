The tables fighters.csv and popular_matches.csv were cleaned in python using pandas. 

Python script can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/clean_fighters_table.py).
Output files fighters_clean.csv can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/fighters_clean.csv), and fights_clean.csv can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/fights_clean.csv).


```
import pandas as pd

fighter_df = pd.read_csv ('fighters.csv') #read in fighters csv
fights_df = pd.read_csv('popular_matches.csv') #read in fights csv
```

## The following data was dropped:
- Fighters removed for not having any fights: 842 (1918 left)
```
fighter_df = fighter_df[(fighter_df['wins'] != 0) | (fighter_df['losses'] != 0) | (fighter_df['draws'] != 0)] #remove fighters with no fighting record (uninteresting)
```
- Fights removed for having a fighter listed not in the fighter table, after removing those fighters with no fights: 74 (78 left)
```
fights_df = fights_df[fights_df.opponent_1.isin(fighter_df.name) == True]
fights_df = fights_df[fights_df.opponent_2.isin(fighter_df.name) == True]
```

## Other changes:
- Renamed 'looses' column to 'losses' and 'age' to 'age_2022' in fighter table
```
fighter_df = fighter_df.rename(columns={'looses': 'losses'}) #rename typo in losses column
fighter_df = fighter_df.rename(columns={'age': 'age_2022'}) #rename age to describe the value stored in the column more accurately
```

- Dropped 'place' column from fights
```
fights_df = fights_df.drop(columns='place') #this is not interesting
```

- Normalized all names to lowercase and removed trailing characters
```
fighter_df['name'] = fighter_df['name'].str.lower() #normalize all names to lowercase
fights_df['opponent_1'] = fights_df['opponent_1'].str.lower()
fights_df['opponent_1'] = fights_df['opponent_1'].str.strip() #since original file has a trailing whitespace which throws off .isin()
fights_df['opponent_2'] = fights_df['opponent_2'].str.lower()
```

- Split names in fighter and fights tables into first, last, middle, and surname
```
#split name in fighter table into four fields
fighter_df['first_name'] = fighter_df['name'].str.split(' ').apply(lambda x: x[0])
fighter_df['last_name'] = fighter_df['name'].str.split(' ').apply(lambda x: get_last_name(x))
fighter_df['middle_name'] = fighter_df['name'].str.split(' ').apply(lambda x: get_middle_name(x))
fighter_df['surname'] = fighter_df['name'].str.split(' ').apply(lambda x: get_surname(x))

#split names of fighters in fights table into three fields
fights_df['op1_first_name'] = fights_df['opponent_1'].str.split(' ').apply(lambda x: x[0])
fights_df['op1_last_name'] = fights_df['opponent_1'].str.split(' ').apply(lambda x: get_last_name(x))
fights_df['op1_middle_name'] = fights_df['opponent_1'].str.split(' ').apply(lambda x: get_middle_name(x))
fights_df['op1_surname'] = fights_df['opponent_1'].str.split(' ').apply(lambda  x: get_surname(x))
fights_df['op2_first_name'] = fights_df['opponent_2'].str.split(' ').apply(lambda x: x[0])
fights_df['op2_last_name'] = fights_df['opponent_2'].str.split(' ').apply(lambda x: get_last_name(x))
fights_df['op2_middle_name'] = fights_df['opponent_2'].str.split(' ').apply(lambda x: get_middle_name(x))
fights_df['op1_surname'] = fights_df['opponent_2'].str.split(' ').apply(lambda x: get_surname(x))
```

- Split date of fight in fights table into day, month, and year
```
split date of fight into 3 fields
fights_df['day'] = fights_df['date'].str.split(' ').apply(lambda x: x[0])
fights_df['month'] = fights_df['date'].str.split(' ').apply(lambda x: x[1])
fights_df['year'] = fights_df['date'].str.split(' ').apply(lambda x: x[2])
```

- Split verdict of fight into winner, decision, and round
```
fights_df['winner'] = fights_df['verdict'].str.split(' ').apply(lambda x: x[0]).str.lower()
fights_df['decision'] = fights_df['verdict'].str.split(' ').apply(lambda x: x[4] if 6 == len(x) else x[3] if 7 ==len(x) else x[4])
fights_df['round'] = fights_df['verdict'].str.split(' ').apply(lambda x: x[2] if 6 == len(x) else x[6] if 7 == len(x) else x[7])
```

- Converted winner name to op_1 or op_2 reflecting the column where the winner's name was stored in the fights table
```
fights_df.loc[(fights_df['winner'] == fights_df['op1_last_name']), 'winner'] = 'op_1'
fights_df.loc[(fights_df['winner'] == fights_df['op2_last_name']), 'winner'] = 'op_2'
```

- Removed parentheses from height and reach columns in fighter table, removed percent symbol from ko_rate column in fighter table
```
fighter_df['height'] = fighter_df['height'].str.extract(r'\(([\d.]+) m\)')
fighter_df['reach'] = fighter_df['reach'].str.extract(r'\(([\d.]+) cm\)')
fighter_df['ko_rate'] = fighter_df['ko_rate'].str.replace('%', '')
```

- Inserted NULL values into all empty spaces in tables for importation into MySQL (ie if a fighter did not have a middle name this would have a NULL value in the csv)
```
fighter_df = fighter_df.fillna('NULL')
fighter_df.replace('Unknown', 'NULL', inplace=True)
fights_df = fights_df.fillna('NULL')
```




