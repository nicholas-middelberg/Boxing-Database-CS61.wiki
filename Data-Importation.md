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



