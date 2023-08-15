The tables fighters.csv and popular_matches.csv were cleaned in python using pandas. 


The following data was dropped:
- Fighters removed for not having any fights: 842 (1918 left)
- Fights removed for having a fighter listed not in the fighter table, after removing those fighters with no fights: 74 (78 left)

Other changes:
- Renamed 'looses' column to 'losses' and 'age' to 'age_2022' in fighter table
- Dropped 'place' column from fights
- Normalized all names to lowercase
- Split names in fighter and fights tables into first, last, middle, and surname
- Split date of fight in fights table into day, month, and year
- Split verdict of fight into winner, decision, and round
- Converted winner name to op_1 or op_2 reflecting the column where the winner's name was stored in the fights table
- Removed parentheses from height and reach columns in fighter table, removed percent symbol from ko_rate column in fighter table
- Inserted NULL values into all empty spaces in tables for importation into MySQL (ie if a fighter did not have a middle name this would have a NULL value in the csv)

Python script can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/clean_fighters_table.py).
Output file fighters_clean.csv can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/fighters_clean.csv), and fights_clean.csv can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/fights_clean.csv).



