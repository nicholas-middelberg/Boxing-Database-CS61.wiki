The construction of the database will take place in 4 steps:

1. The data is cleaned using a python script to delete some datapoints that are not included in the database schema, split multivalued attributes, and ensure that all dependencies in the logical schema are met, i.e. having fighter stats on both fighters for every fight in the fights_table. Specifically, the following tasks are to be done:
* delete the location of the fights
* split verdict column into winner, decision, and round
* estimate the age of each opponent at the time of the bout by calculating the difference between the year the database was created, 2022 and the year the fight took place, and then subtracting that difference from the age of the fighter given in 2022.
* split fighter name into first and last
* delete fighters with zero wins, losses, and draws (means they have never fought and are therefore uninteresting for the database)
* delete fights where one or both fighters do not exist in the fighters table

2. Convert the ERD into a database schema using the forward engineer tool in MySQL Workbench.
3. Import the csvs containing cleaned data into the database using the Data Import Wizard.
4. Use SELECT statements to insert the values from the imported tables into their respective tables as dictated by the schema. In order to satisfy foreign key constraints, the tables are filled in the following order: country, stance, fighter, fighter_record, win_type, fight.

