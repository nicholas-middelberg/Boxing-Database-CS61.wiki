The cleaned data, fights_clean.csv and fighters_clean.csv, were imported using the Table Data Import Wizard in MySQL and stored in tables fights_all and fighters_all, which are not part of the original database schema and are not dependent on the rest of the schema. For a description of the data cleaning see the [Data Cleaning](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Data-Cleaning) page. 
The data was then inserted into their respective tables with an SQL script found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/boxing_database_implementation.sql). The following was done in the script:

- fighter country and stance were inserted into their respective tables using SELECT statements to extract the data from fighters_all
- middle and surname columns needed to be added into the fighter table
- fighter table was filled using a JOIN with country and stance to get country_ID and stance_ID
- fighter_record was filled using a JOIN with fighter to get fighter_ID

- fight win types were aggregated from the fights_all table and inserted into win_types table
- day, month, year, op1_rounds_boxed, and op2_rounds_boxed columns were added into the fight table
- date column was dropped from fight
- data was pulled from fights_all to fill fight table
- winner_fighterID was updated using op_winner column, which had either "op_1", "op_2", or "draw" listed

Originally, when the data was imported using the Table Data Import Wizard, not all of the data was imported. MySQLWorkbench would not return any errors, so testing was done manually on the csv files. Since some rows were deleted from the pandas dataframe in the data cleaning process, the indices assigned automatically by pandas were out of order. To reassign the indices in order and make it easier to see which rows were not being imported into MySQL, the statement df = df.reset_index(drop=True) was used, where df was given the respective dataframe name. Then some of the rows not imported were manually looked at, where it became apparent that those rows had missing values in some columns. This caused those rows to not be imported by the Import Wizard. Using the statement df = df.fillna('NULL'), those missing values were replaced with the string 'NULL', which could be read as an SQLkeyword in the ImportWizard. 

After this fix the fights table was fully imported, but the fighters table still only imported 368 lines out of 1918. To find the problem, a file test.csv was created in python, and the next 100 lines from where the importation had stopped were pasted into test.csv. This was then  imported with the ImportWizard. The following error was thrown: 'Unhandled exception: 'ascii' codec can't decode byte 0xc3 in position 5559: ordinal not in range(128)'. Thus, the same process was repeated with smaller increments of rows (think binary search) until the problematic row was found in a group of 10 rows. One of the fighters' names had a character that could not be read by the Import Wizard, 'í', so this was fixed manually for two fighters using a text editor. Afterwards, the fighters table was able to be fully imported.

Then the current data was deleted from the tables so that the original insert statements could be reused with the updated data. The SQL file containing the commands that were used for this can be found [here](https://github.com/nicholas-middelberg/Boxing-Database-CS61/blob/main/boxingdb_implementation_edited.sql).

When inserting the data from the imported csvs, some data was not inserted. This was because of rows where some attributes had NULL values. For example, data would be inserted using a JOIN ON first-, middle-, last-, and surname of a fighter, but since many fighters did not have a middle and surname, those attributes had NULL values. However, SQL does not consider NULL to be equal to NULL with a JOIN so these NULL attributes had to be changed to 'NA'.

- Duplicate fighters removed: Al Mccoy, Edwin Rodriguez, Ricardo Lopez (1915 left). There were two fighters listed under the same name for each of these instances, and coincidentally, for each duplicated name one fighter was missing information. Thus those fighters missing information were deleted.






