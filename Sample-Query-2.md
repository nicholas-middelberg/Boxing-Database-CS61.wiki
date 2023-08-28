## Question
Is there a relationship between knockout percentage and country (different boxing styles)?


## SQL Query
```
SELECT AVG(r.ko_rate) AS average_ko_rate, SUM(r.wins) AS total_country_wins, c.country_name
FROM fighter f JOIN fighter_record r ON f.fighterID = r.fighterID JOIN country c ON f.countryID = c.countryID
GROUP BY c.country_name
ORDER BY AVG(r.ko_rate) DESC;
```

The average of the ko_rate was taken for each country to determine if a country's overall style led to more ko_rates, reducing the perceived affect from fighters' individual attributes or styles. Furthermore, only fighters with many wins were included in the query, since it would be easy for a fighter to have a 100% or conversely a 0% ko_rate if they only fought very few fights, which would skew average ko_rate drastically. The wins of these fighters were then summed for each country to illustrate the accuracy of the average ko_rate; a country with relatively few total wins from its fighters might be taken with a grain of salt, for example. Finally the output was ordered by average ko_rate, to make it easier to visualize those countries with high average versus those with low average. The output can be seen below:

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c781ef4d-b365-4ce4-9748-f8654550e241)

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/c8b5ae8c-aba6-4d2a-8da9-ddec5cbcfe3e)

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/5fdaa91a-f9f7-431b-94a2-8fe88851cc66)


### Interpretation
Given the output, it appears that certain countries do have a much higher average ko_rate than others, even with relatively high amounts of fights for the fighters. For example, many Mexican-style fighters are known for being very aggressive and always pushing forward, which might explain a higher average ko rate. However, it is hard to conclude concretely whether style really affects ko_rate from the query. Other factors such as size play a factor, and a fighter from a certain country might not actually use the style that country is known for. Furthermore, certain countries have very few total fights since there are not many fighters from there in the database. It might be interesting to see the duration of fights given fighters from a certain country as a supplemental query, since some styles are known to wait back and fight more technically while others push forward quickly.

## Predictive Model
