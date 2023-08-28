## Question
Do certain fighters have a tendency to win/lose by certain decisions, ie KO,TKO, unanimous decision, and in which round? How does this change based on opponent?

## SQL Query
```
SELECT CONCAT(f.first_name,' ', f.last_name) as fighter_name, t.win_type_name, w.num_of_wins, w.avg_round
FROM win_type t JOIN
(SELECT fighterID_winner, win_typeID, COUNT(win_typeID) as num_of_wins, AVG(round) as avg_round
FROM fight
GROUP BY fighterID_winner, win_typeID) w 
ON w.win_typeID = t.win_typeID JOIN fighter f ON w.fighterID_winner = f.fighterID
WHERE fighterID_winner IS NOT NULL
ORDER BY w.fighterID_winner;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c9b3c565-3eac-4146-91f5-7137f1836162)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/a08813a8-4424-4a25-a5cc-9857f6d2e310)


### Interpretation
The output of the SQL query indicates that certain fighters do have a tendency to win in certain ways. For example, Saul Alvarez won a majority of his fights listed in the database by KO and TKO, which supports his reputation as a power puncher. The data is limited however by the number of fights in the database. Saul Alvarez had 54 professional fights at the time the data was collected, but only 7 are listed in the database because the original dataset had compiled only recent popular fights.

## Predictive Model
No predictive model was done for this question since there are only 3 variables, fighter name, win type, and round. Thus, creating and querying a model would not provide very insightful information. It would be much easier to just create distribution for each fighter showing how often they win by each decision. As for how a decision is affected by the opponent, this is better suited for a predictive model since there are many more variables to consider, such as weight, reach advantage, differences in experience and style, etc. but this is essentially the question for [Sample Query 4](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Sample-Query-4), which does have a model.

[Key Takeaways From Modeling](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Key-Takeaways-From-Modeling)