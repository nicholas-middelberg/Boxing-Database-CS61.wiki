## Question
Is there a relationship between knockout percentage and country (different boxing styles)?


## SQL Query
```
SELECT AVG(r.ko_rate) AS average_ko_rate, SUM(r.wins) AS total_country_wins, c.country_name
FROM fighter f JOIN fighter_record r ON f.fighterID = r.fighterID JOIN country c ON f.countryID = c.countryID
GROUP BY c.country_name
ORDER BY AVG(r.ko_rate) DESC;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/abfd75a4-5269-4854-8d98-ea585c99d7e6)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/4b9a521a-5776-432c-ad3b-528b4330b879)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/db9d46b3-4c5e-4279-979e-84e575384288)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/a4985aa3-2291-45ca-ab0e-ba24ae0b96f8)
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/7c640c21-0c10-4a8d-afd8-2dd0dc0efeaa)


The average of the ko_rate was taken for each country to determine if a country's overall style led to more ko_rates, reducing the perceived affect from fighters' individual attributes or styles. Furthermore, only fighters with many wins were included in the query, since it would be easy for a fighter to have a 100% or conversely a 0% ko_rate if they only fought very few fights, which would skew average ko_rate drastically. The wins of these fighters were then summed for each country to illustrate the accuracy of the average ko_rate; a country with relatively few total wins from its fighters might be taken with a grain of salt, for example. Finally the output was ordered by average ko_rate, to make it easier to visualize those countries with high average versus those with low average. The output can be seen below:

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c781ef4d-b365-4ce4-9748-f8654550e241)

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c8b5ae8c-aba6-4d2a-8da9-ddec5cbcfe3e)

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/5fdaa91a-f9f7-431b-94a2-8fe88851cc66)


### Interpretation
Given the output, it appears that certain countries do have a much higher average ko_rate than others, even with relatively high amounts of fights for the fighters. For example, many Mexican-style fighters are known for being very aggressive and always pushing forward, which might explain a higher average ko rate. However, it is hard to conclude concretely whether style really affects ko_rate from the query. Other factors such as size play a factor, and a fighter from a certain country might not actually use the style that country is known for. Furthermore, certain countries have very few total fights since there are not many fighters from there in the database. It might be interesting to see the duration of fights given fighters from a certain country as a supplemental query, since some styles are known to wait back and fight more technically while others push forward quickly.

## Predictive Model
```
CREATE PREDICTOR mindsdb.ko_percentage_new
FROM CS61 (
    SELECT f.countryID, r.ko_rate, r.wins, r.losses, r.draws
FROM fighter f JOIN fighter_record r ON f.fighterID = r.fighterID
)
PREDICT ko_rate;
```

### Querying Model

#### Reference
```
SELECT ko_rate
FROM mindsdb.ko_percentage_new
WHERE
wins = 30
AND losses = 0
AND draws = 0
AND country = 55;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/9e1c750b-ce3d-4177-9c60-49354d66e639)

#### Increased wins
```
SELECT ko_rate
FROM mindsdb.ko_percentage_new
WHERE
wins = 100
AND losses = 0
AND draws = 0
AND country = 55;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/107fca62-6426-48d9-80f7-220151092c32)

#### Increased losses
```
SELECT ko_rate
FROM mindsdb.ko_percentage_new
WHERE
wins = 30
AND losses = 10
AND draws = 0
AND country = 55;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/9dfb8d88-8339-4f48-b09a-e497ea3527f0)

#### Increased draws
```
SELECT ko_rate
FROM mindsdb.ko_percentage_new
WHERE
wins = 30
AND losses = 0
AND draws = 2
AND country = 55;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c3d5e53e-0478-4e1e-bfe1-d29224806196)


#### Different country
```
wins = 30
AND losses = 0
AND draws = 0
AND country = 55;
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/3a4f0f87-4989-4967-b71d-ca053966bf5e)


### Interpretation
By changing one attribute at a time and using the model to predict the win_rate, we can infer how each attribute affects the win_rate. We can infer the following: 
- Increasing the number of wins has the somewhat expected effect of lowering the ko rate 
- Increasing number of losses decreases ko rate, which is also expected, since a fighter with a lot of losses is likely to have a lower ko rate than one who doesn't
- Increasing draws lowers ko rate. This makes sense because by definition of a draw there is no KO. This implicates perhaps that the fighter usually takes fights to decision instead of knocking out the opponent
- Country has no effect on ko rate. This does not appear to be true despite the results. Only one prediction with a different country is shown here but many countries were tested and all had the same problem. This indicates that there is a problem with how the model is interpreting the country data, and perhaps because it is not recognized, the model assigns all country values as "Unknown". This could maybe be fixed by manually forcing the model to use a Categorical Encoder for example, but because of time constraints on the project, this was not done.

Like with the other queries using a model here does not provide definitive answers and statistics would be better suited for this application. However that is not within the scope of the project.
[Key Takeaways From Modeling](https://github.com/nicholas-middelberg/Boxing-Database-CS61/wiki/Key-Takeaways-From-Modeling)