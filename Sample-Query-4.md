## Question
How does weight difference, age, and record affect a bout decision


## SQL Query
```
SELECT (f.op_1_avg_weight - f.op_2_avg_weight) as weight_diff, 
(f.op_1_age_at_fight - f.op_2_age_at_fight) as age_diff, 
(f.op1_rounds_boxed - f.op2_rounds_boxed) as experience_diff,
(r1.wins - r2.wins) as win_diff,
CASE
        WHEN f.fighterID_winner = fighterID_op1 THEN 'op1'
        WHEN f.fighterID_winner = fighterID_op2 THEN 'op2'
        ELSE 'draw'
    END AS winner
FROM fight f JOIN fighter_record r1 ON f.fighterID_op1 = r1.fighterID 
JOIN fighter_record r2 ON f.fighterID_op2 = r2.fighterID
ORDER BY winner;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/3e196d6c-d747-4b4e-832c-a9b6f96a36c0)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/1f46bcfc-8618-4965-ae08-0686844cff91)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/233d2efb-bd73-4579-8d87-90711bd21a3e)



### Interpretation
The fights table lists the two fighters as opponent 1 and opponent 2, so the winner column in the query output follows the same convention. The differences in the output table are calculated in reference to the first opponents' statistics, meaning that a negative value for weight difference indicates that the first opponent is lighter than the second. Experience difference refers to the difference in number of rounds the fighters have boxed, and win difference refers to the difference in fights won.

There does not appear to be a clear trend between any of the variables and the winner of the fight. A statistical test off of this data or a predictive model would be better suited for this. However, one might expect that a lighter, younger fighter would have an advantage, or conversely, that a slighly older, more experienced fighter with more wins would in fact win.

## Predictive Model
```
CREATE PREDICTOR mindsdb.predict_winner
FROM CS61 (
    SELECT (f.op_1_avg_weight - f.op_2_avg_weight) as weight_diff, 
(f.op_1_age_at_fight - f.op_2_age_at_fight) as age_diff, 
(f.op1_rounds_boxed - f.op2_rounds_boxed) as experience_diff,
(r1.wins - r2.wins) as win_diff,
CASE
        WHEN f.fighterID_winner = fighterID_op1 THEN 'op1'
        WHEN f.fighterID_winner = fighterID_op2 THEN 'op2'
        ELSE 'draw'
    END AS winner
FROM fight f JOIN fighter_record r1 ON f.fighterID_op1 = r1.fighterID 
JOIN fighter_record r2 ON f.fighterID_op2 = r2.fighterID
ORDER BY winner
)
PREDICT winner;
```

### Querying Model

#### Reference: Opponent 1 is lighter, younger, more experienced and has more wins
```
SELECT winner
FROM mindsdb.predict_winner
WHERE
weight_diff = -5
AND age_diff = -5
AND experience_diff = 50
AND win_diff = 10;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/434bf48a-8129-4543-9787-606653c4dea4)

#### Opponent 2 is older and heavier but has more experience and wins
```
SELECT winner
FROM mindsdb.predict_winner
WHERE
weight_diff = -5
AND age_diff = -5
AND experience_diff = -100
AND win_diff = -10;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/6068b019-dec2-4646-bbed-6c42734ed55f)

#### Opponent 2 is older and heavier, has a lot of experience but only a few more wins
```
SELECT winner
FROM mindsdb.predict_winner
WHERE
weight_diff = -5
AND age_diff = -5
AND experience_diff = -50
AND win_diff = -3;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/434bf48a-8129-4543-9787-606653c4dea4)

#### Opponent 2 is much older but has a lot more wins
```
SELECT winner
FROM mindsdb.predict_winner
WHERE
weight_diff = -5
AND age_diff = -20
AND experience_diff = -50
AND win_diff = -10;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/6068b019-dec2-4646-bbed-6c42734ed55f)

### Interpretation
We see some of what we expect here: a younger lighter fighter with more experience and wins is predicted to win, and a slightly older and heavier fighters with more experience and wins is predicted to win. Interestingly, an older and heavier opponent with very few extra wins ends up losing, and an opponent who is much older but still has a lot more wins will win. This indicates that a fighters' record is indicative of their ability and experience, and can trump disadvantages from being older. Of course, the model being trained on more data would provide even more accurate results.


## More Extensive Predictive Model
The theory behind this model is to include as many different factors as possible, to hopefully accurately predict the outcomes of fights. Note that repeated names like wins, losses, etc. must be given an alias even though they are written as r1.wins, r2.wins since MindsDB allows querying of the model using just wins = #.
```
CREATE PREDICTOR mindsdb.predict_winner_advanced
FROM CS61 (
    SELECT f.op_1_avg_weight, f.op_2_avg_weight, 
f.op_1_age_at_fight, f.op_2_age_at_fight, 
f.op1_rounds_boxed, f.op2_rounds_boxed,
r1.wins AS r1_wins, r1.losses AS r1_losses, r1.ko_rate AS r1_ko_rate,
r2.wins AS r2_wins, r2.losses AS r2_losses, r2.ko_rate AS r2_ko_rate,
i1.height AS i1_height, i1.reach AS i1_reach,
i2.height AS i2_height, i2.reach AS i2_reach,
f.op_1_punch_power, f.op_2_punch_power, 
f.op_1_punch_resistance, f.op_2_punch_resistance, 
f.op_1_durability, f.op_2_durability,
f.op_1_round_KO_percentage, f.op_2_round_KO_percentage, 
f.op_1_been_KOed_percentage, f.op_2_been_KOed_percentage,
f.round, w.win_type_name,
CASE
        WHEN f.fighterID_winner = fighterID_op1 THEN 'op1'
        WHEN f.fighterID_winner = fighterID_op2 THEN 'op2'
        ELSE 'draw'
    END AS winner
FROM fight f JOIN fighter_record r1 ON f.fighterID_op1 = r1.fighterID 
JOIN fighter_record r2 ON f.fighterID_op2 = r2.fighterID
JOIN win_type w ON f.win_typeID = w.win_typeID
JOIN fighter i1 ON f.fighterID_op1 = i1.fighterID
JOIN fighter i2 ON f.fighterID_op2 = i2.fighterID
)
PREDICT winner;
```

### Querying Model

#### Canelo Alvarez vs GGG in 2018 (they had 3 matches)
```
SELECT winner
FROM mindsdb.predict_winner_advanced
WHERE
op_1_avg_weight = 152.71
AND op_2_avg_weight = 154.61
AND op_1_age_at_fight = 28
AND op_2_age_at_fight = 36
AND op1_rounds_boxed = 364
AND op2_rounds_boxed = 184
AND r1_wins = 54
AND r1_losses = 1
AND r1_ko_rate = 63.82
AND r2_wins = 41
AND r2_losses = 1
AND r2_ko_rate = 83.7
AND i1_height = 1.75
AND i1_reach = 179
AND i2_height = 1.79
AND i2_reach = 178
AND op_1_punch_power = 72
AND op_2_punch_power = 72
AND op_1_punch_resistance = 59.7
AND op_2_punch_resistance = 67.3
AND op_1_durability = 85
AND op_2_durability = 84
AND op_1_round_KO_percentage = 9.34
AND op_2_round_KO_percentage = 18.48
AND op_1_been_KOed_percentage = 0
AND op_2_been_KOed_percentage = 0
;
```
<img width="302" alt="Screenshot 2023-08-28 at 6 48 35 PM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/79267d78-0c86-41f7-9ca0-d0fcf4c61800">

#### Same fight Canelo vs GGG but minus unintuitive stats punch power, punch resistance, durability, round KO percentage, been KOed percentage
```
SELECT winner
FROM mindsdb.predict_winner_advanced
WHERE
op_1_avg_weight = 152.71
AND op_2_avg_weight = 154.61
AND op_1_age_at_fight = 28
AND op_2_age_at_fight = 36
AND op1_rounds_boxed = 364
AND op2_rounds_boxed = 184
AND r1_wins = 54
AND r1_losses = 1
AND r1_ko_rate = 63.82
AND r2_wins = 41
AND r2_losses = 1
AND r2_ko_rate = 83.7
AND i1_height = 1.75
AND i1_reach = 179
AND i2_height = 1.79
AND i2_reach = 178
;
```

#### Recent 2023 fight between Errol Spence Jr and Terence Crawford
```
SELECT winner
FROM mindsdb.predict_winner_advanced
WHERE
SELECT winner
FROM mindsdb.predict_winner_advanced
WHERE
op_1_avg_weight = 147
AND op_2_avg_weight = 146.5
AND op_1_age_at_fight = 33
AND op_2_age_at_fight = 35
AND op1_rounds_boxed = 151
AND op2_rounds_boxed = 233
AND r1_wins = 28
AND r1_losses = 1
AND r1_ko_rate = 75.9
AND r2_wins = 40
AND r2_losses = 0
AND r2_ko_rate = 77.5
AND i1_height = 1.78
AND i1_reach = 183
AND i2_height = 1.73
AND i2_reach = 178
;
```

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/a85a60c1-6e73-480e-a09f-93c8bc0418c0)

### Interpretation
The first query using stats from a fight listed in the database between Canelo (Saul Alvarez) and GGG (Gennady Golovkin) returned GGG as the winner, when in fact Canelo won. However, this is maybe understandable, since in their first fight was a draw and the one in question was a majority decision, meaning that both fighters were very evenly matched. When removing some of the unintuitive stats that were provided by the original data but have little documentation, the model predicts a draw, which is very close to the actual outcome. It seems reasonable that the model might fail on a close fight, but what about one that was not close? To answer this question a recent 2023 fight between Terence Crawford and Errol Spence Jr was used. This fight was not in the database and Crawford dominated the entire fight to win by KO in the 9th round. The model predicted Crawford to win, which aligned with the actual outcome. 

[Key Takeaways From Modeling](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Key-Takeaways-From-Modeling)