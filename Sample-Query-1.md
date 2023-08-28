## Question
Is there a relationship between fighter stats like height:reach ratio, 
knockout percentage, stance, country and a fighters' win rate? 

## SQL Query
```
SELECT r.ko_rate, s.stance_name, r.wins/(r.wins+r.losses+r.draws) AS win_rate, c.country_name, f.reach/(f.height*100) AS APE_index
FROM fighter f JOIN fighter_record r ON f.fighterID = r.fighterID JOIN country c ON f.countryID = c.countryID JOIN stance s ON f.stanceID = s.stanceID
WHERE r.wins > 10
ORDER BY r.ko_rate DESC;
```

<img width="789" alt="Screenshot 2023-08-28 at 12 35 47 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/bbec642a-6b72-4cd5-8b47-a49b59788d81">
<img width="797" alt="Screenshot 2023-08-28 at 12 36 56 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/f3db9cb7-e578-476e-ac0d-972076f548be">
<img width="795" alt="Screenshot 2023-08-28 at 12 37 24 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/adff1722-78f5-41a5-bf6f-107699898d84">
<img width="795" alt="Screenshot 2023-08-28 at 12 37 46 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/a8a8cd82-0bae-4012-ad90-a22aa0f820a4">


![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/beae5086-ef09-481c-bf67-c3eae4d99703)

![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/6a0ca674-6493-48c9-8c34-22de715703a9)



### Interpretation
It appears like fighters with a high ko rate have a higher win rate and vice versa. Many fighters with low win rates are from the United States and UK, but this might just be because the majority of the fighters in the database are from those countries. It is hard to see the influence of APE index on win_rate, because many fighters are missing these stats. 

## Predictive Model

### Creating Model
```
CREATE PREDICTOR mindsdb.win_rate
FROM CS61 (
    SELECT r.ko_rate, s.stance_name, r.wins/(r.wins+r.losses+r.draws) AS win_rate, c.country_name, f.reach/(f.height*100) AS APE_index
FROM fighter f JOIN fighter_record r ON f.fighterID = r.fighterID JOIN country c ON f.countryID = c.countryID JOIN stance s ON f.stanceID = s.stanceID
)
PREDICT win_rate;
```

### Querying Model

#### Reference
```
SELECT win_rate, win_rate_confidence
FROM mindsdb.win_rate
WHERE
ko_rate = 100
AND stance_name = 'Orthodox'
AND APE_index = 1
AND country = 'United States';
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/d80d8ad6-a549-4401-9dfc-dca3dde4eb37)


#### Reduced ko_rate
```
SELECT win_rate, win_rate_confidence
FROM mindsdb.win_rate
WHERE
ko_rate = 50
AND stance_name = 'Orthodox'
AND APE_index = 1
AND country = 'United States';
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/9bdce722-c9d0-4725-8ce4-9a7dac068164)


#### Different stance
```
SELECT win_rate, win_rate_confidence
FROM mindsdb.win_rate
WHERE
ko_rate = 100
AND stance_name = 'Southpaw'
AND APE_index = 1
AND country = 'United States';
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/efe8ce32-f4fb-464b-9132-345b51456abc)

#### Different country
```
SELECT win_rate, win_rate_confidence
FROM mindsdb.win_rate
WHERE
ko_rate = 100
AND stance_name = 'Orthodox'
AND APE_index = 1
AND country = 'Mexico';
```
<img width="369" alt="Screenshot 2023-08-28 at 12 16 04 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/4e0a6d5b-742c-4796-8d73-a76c327da1e3">


#### Reduced APE index
```
SELECT win_rate, win_rate_confidence
FROM mindsdb.win_rate
WHERE
ko_rate = 100
AND stance_name = 'Orthodox'
AND APE_index = 0.5
AND country = 'United States';
```
![image](https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/125224cc-a5a4-4ce7-bb9a-32e94bafc03c)


### Interpretation
By changing one attribute at a time and using the model to predict the win_rate, we can infer how each attribute affects the win_rate. We can infer the following: 
- Lowering the ko_rate has the expected effect of lowering the win_rate 
- Changing stance to Southpaw marginally increases win_rate, which could be due to the limited number of Southpaw fighters in the database. However, some say that fighting Southpaw can give the fighter an advantage over their opponent, who is used to fighting other Orthodox fighters and will therefore not be able to recognize the same patterns.
- Changing country of origin has no effect, which is to be expected
- Changing APE index has very little effect. Changing APE index to 0.5 only changes win rate by 2%, which is unrealistic since most people have an APE index very close to 1.

It is important to understand here that using the model in this way is not completely accurate. The model is fairly unconfident, most likely due to a lack of data, and just looking at singular examples in the above fashion does not consider how certain values are related. Using a predictive model to answer this question was done as an experiment, but statistical models would most likely provide a more satisfactory answer to the question.