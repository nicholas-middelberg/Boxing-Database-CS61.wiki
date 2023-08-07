Welcome to the Boxing-Database-CS61 wiki!

This is a project written in MySQL for Dartmouth CS61 in Summer 2023. Two boxing datasets containing data on fighters and popular bouts were downloaded from Kaggle. These can be found under the following [link](https://www.kaggle.com/datasets/iyadelwy/boxing-matches-dataset-predict-winner?select=fighters.csv). The data included in these datasets was scraped from [this website](https://boxstat.co/), which contains documentation explaining specific statistics.

A database was then created in MySQL to represent this data to answer the following example questions:

1. Is there a relationship between fighter stats like height:reach ratio, knockout percentage, stance, country and a fighters' win rate?
2. What about knockout percentage and country (different boxing styles)
3. Do certain fighters have a tendency to win/lose by certain decisions, ie KO,TKO, unanimous decision, and in which round? How does this change based on opponent?
4. How does weight difference, age, and record affect a bout decision

Ultimately one might use this database to retrieve data on a fighters' physical qualities, record, or specific fights. One could also compare a fighter to others with similar qualities. Another use that could be implemented is a model to predict the outcomes of fights based on stats on both fighters and the outcomes of similar fights.
