The cleaned data, fights_clean.csv and fighters_clean.csv, were imported using the Table Data Import Wizard in MySQL and stored in tables fights_all and fighters_all, which are not part of the original database schema and are not dependent on the rest of the schema. For a description of the data cleaning see the [Data Cleaning](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Data-Cleaning) page. 
The data was then inserted into their respective tables with an SQL script found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/boxing_database_implementation.sql). 

### The following was done in the script:

- fighter country and stance were inserted into their respective tables using SELECT statements to extract the data from fighters_all
```
-- insert fighter countries into country table
INSERT INTO country (country_name)
SELECT country 
FROM fighters_all
GROUP BY country
ORDER BY country;

-- insert fighter stances into stance table
INSERT INTO stance (stance_name)
SELECT stance 
FROM fighters_all
GROUP BY stance
ORDER BY stance;
```
- middle and surname columns needed to be added into the fighter table
```
-- add middle_name and surname columns to fighter table
ALTER TABLE fighter
ADD middle_name VARCHAR(100),
ADD surname VARCHAR(100);
```

- fighter table was filled using a JOIN with country and stance to get country_ID and stance_ID
```
-- Insert data from fighters_all (imported cleaned csv) into fighter table
INSERT INTO fighter (first_name, last_name, middle_name, surname, stanceID, age_2022, height, reach, countryID) 
SELECT a.first_name, a.last_name, a.middle_name, a.surname, s.stanceID, a.age_2022, a.height, a.reach, c.countryID
FROM fighters_all a JOIN stance s ON a.stance = s.stance_name JOIN country c ON a.country = c.country_name;
```

- fighter_record was filled using a JOIN with fighter to get fighter_ID
```
-- Insert data from fighters_all (imported cleaned csv) into fighter_record table
INSERT INTO fighter_record (fighterID, wins, losses, draws, ko_rate) 
SELECT f.fighterID, a.wins, a.losses, a.draws, a.ko_rate
FROM fighters_all a JOIN fighter f ON a.first_name = f.first_name AND a.last_name = f.last_name
ORDER BY f.fighterID;
```

- fight win types were aggregated from the fights_all table and inserted into win_types table
```
-- insert fight win types into win_type table
INSERT INTO win_type (win_type_name)
SELECT decision 
FROM fights_all
GROUP BY decision
ORDER BY decision;
```

- day, month, year, op1_rounds_boxed, and op2_rounds_boxed columns were added into the fight table
```
-- add day, month and year columns to fight table
ALTER TABLE fight
ADD day INT,
ADD month VARCHAR(100),
ADD year INT;

-- add op1_rounds_boxed and op2_rounds_boxed to fight table
ALTER TABLE fight
ADD op1_rounds_boxed INT,
ADD op2_rounds_boxed INT;
```

- date column was dropped from fight
```
-- drop date column from fight table
ALTER TABLE fight
DROP COLUMN date;
```

- data was pulled from fights_all to fill fight table
```
-- Insert data from fights_all (imported cleaned csv) into fight table
INSERT INTO fight (fighterID_op1, fighterID_op2, round, win_typeID, 
op_1_punch_power, op_2_punch_power, op_1_punch_resistance, op_2_punch_resistance, op_1_durability, op_2_durability,
op_1_round_KO_percentage, op_2_round_KO_percentage, op_1_been_KOed_percentage, op_2_been_KOed_percentage,
op_1_avg_weight, op_2_avg_weight, op_1_age_at_fight, op_2_age_at_fight, day, month, year, op1_rounds_boxed, op2_rounds_boxed, op_winner) 
SELECT f.fighterID, i.fighterID, a.round, w.win_typeID, a.opponent_1_estimated_punch_power, a.opponent_2_estimated_punch_power,
a.opponent_1_estimated_punch_resistance, a.opponent_2_estimated_punch_resistance, a.opponent_1_estimated_ability_to_take_punch,
a.opponent_2_estimated_ability_to_take_punch, a.opponent_1_round_ko_percentage, a.opponent_2_round_ko_percentage,
a.opponent_1_has_been_ko_percentage, a.opponent_2_has_been_ko_percentage, a.opponent_1_avg_weight, a.opponent_2_avg_weight,
(f.age_2022 - (2022-a.year)) as op1_age_at_fight, (i.age_2022 - (2022-a.year)) as op2_age_at_fight, a.day, a.month, a.year, a.opponent_1_rounds_boxed, a.opponent_2_rounds_boxed, a.winner
FROM fights_all a 
JOIN fighter f ON a.op1_first_name = f.first_name AND a.op1_last_name = f.last_name 
JOIN fighter i ON a.op2_first_name = i.first_name AND a.op2_last_name = i.last_name
JOIN win_type w ON w.win_type_name = a.decision
JOIN fights_all b ON b.MyUnknownColumn = a.MyUnknownColumn
ORDER BY f.fighterID;
```

- winner_fighterID was updated using op_winner column, which had either "op_1", "op_2", or "draw" listed
```
-- update fighterID_winner column based on op_winner column
UPDATE fight
SET fighterID_winner = CASE
    WHEN op_winner = 'op_1' THEN fighterID_op1
    ELSE fighterID_op2
END;

-- drop op_winner column from fight table
ALTER TABLE fight
DROP COLUMN op_winner;
```


### Issues
#### Problem 1
Originally, when the data was imported using the Table Data Import Wizard, not all of the data was imported. MySQLWorkbench would not return any errors, so testing was done manually on the csv files. 

#### Testing and Solution
Since some rows were deleted from the pandas dataframe in the data cleaning process, the indices assigned automatically by pandas were out of order. These indices were reassigne in order and make it easier to see which rows were not being imported into MySQL using the following  statement:
```
df = df.reset_index(drop=True)
```

Then some of the rows not imported were manually looked at, where it became apparent that those rows had missing values in some columns. This caused those rows to not be imported by the Import Wizard. The following statement was used to replace those missing values with the string 'NULL', which could be read as an SQLkeyword in the ImportWizard:
``` 
df = df.fillna('NULL')
```
After this the fights table was able to be fully imported.

#### Problem 2
The fighters table still only imported 368 lines out of 1918, even after missing values were filled with 'NULL'. 

#### Testing and Solution
To find the problem, a file test.csv was created in python, and the next 100 lines from where the importation had stopped were pasted into test.csv. This was then imported with the ImportWizard. The following error was thrown: 'Unhandled exception: 'ascii' codec can't decode byte 0xc3 in position 5559: ordinal not in range(128)'. Thus, the same process was repeated with smaller increments of rows (think binary search) until the problematic row was found in a group of 10 rows. One of the fighters' names had a character that could not be read by the Import Wizard, 'í', so this was fixed manually for two fighters using a text editor. Afterwards, the fighters table was able to be fully imported.

Then the current data was deleted from the tables so that the original insert statements could be rerun with the updated data:
```
SET SQL_SAFE_UPDATES = 0;
DELETE FROM fighter_record;
DELETE FROM fight;
DELETE FROM fighter;
SET SQL_SAFE_UPDATES = 1;
```
The SQL file containing the commands that were used for this can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/boxingdb_implementation_edited.sql).

#### Problem 3
When inserting the data from the imported csvs into the tables, some data was not inserted. 

#### Testing and Solution
After manually looking at a row that was not imported, it was determined that this was because of rows where some attributes had NULL values. For example, data would be inserted using a JOIN ON first-, middle-, last-, and surname of a fighter, but since many fighters did not have a middle and surname, those attributes had NULL values. However, SQL does not consider NULL to be equal to NULL with a JOIN so these NULL attributes had to be changed to 'NA'.

Example JOIN:
```
fighters_all a JOIN fighter f ON a.first_name = f.first_name AND a.last_name = f.last_name AND a.middle_name = f.middle_name AND a.surname = f.surname
```

#### Problem 4
Some fighters had the same names, which was a problem because when inserting fighter records into the fighter_record table, a JOIN (as shown in Problem 3) would match those names even though they were different people. There were three instances with 2 fighters each.

#### Testing and Solution
- Duplicate fighters removed: Al Mccoy, Edwin Rodriguez, Ricardo Lopez (1915 left). For each pair of duplicated fighters there happened to be  one fighter was missing information. These fighters were deleted. If there were to be more data added to the database, this could become a more significant problem. Thus, in the future, the JOIN statement would have to match on more attributes. This would be a simple fix, but because those fighters removed were missing a lot of information, it was decided that they were not particularly relevant to the database.






