Okay now that we made our third table lets link everything. Im curious on our smoker percentages by region. As we saw earlier I have to change the datatype of my smoking percentages to float as the database was created with them as strings. The simplest way to look at this is to see what region has the lowest percentage of never smoked. Lets AVG out our never smoked column and group by region. 
```
select c.region, ROUND(AVG(CAST(REPLACE(s.Never_smoked, '%', '') AS FLOAT)), 0) AS avg_never_smoked_percent from dbo.claimsdata2 c
LEFT JOIN dbo.state_region_mapping m 
ON c.region = m.region
 LEFT JOIN dbo.smokerdata s 
ON m.state = s.state
WHERE Year = '1996'
group by c.region
```
![image](https://github.com/user-attachments/assets/9743fcfa-02d4-4872-9ebf-07b12a3aff10)

As we can see the Northeast has the highest percentage of people who have smoked at least once. 


Im curious about our smoker status and its impact on charges. Lets create a query to find this out. First I want to average out my charges, I am going to create a CTE with a case statement to change our 1's and 0's for smoker status into something more clear  
```
WITH claims_with_smoker_status AS (
    SELECT 
        c.region,
        CASE 
            WHEN c.smoker = 1 THEN 'Smoker' 
            WHEN c.smoker = 0 THEN 'Non Smoker'
        END AS smoker_status,
        c.charges
    FROM 
        dbo.claimsdata2 c
    LEFT JOIN 
        dbo.state_region_mapping m ON c.region = m.region
    LEFT JOIN 
        dbo.smokerdata s ON m.state = s.state
    WHERE 
        s.year = 1996
)

SELECT 
    region,
    smoker_status,
    ROUND(AVG(charges), 2) AS avg_charges
FROM 
    claims_with_smoker_status
GROUP BY 
    region,
    smoker_status
ORDER BY 
    region,
    smoker_status;
```


![image](https://github.com/user-attachments/assets/e3fd3df5-e09f-420d-b676-8094cc8a0efa)



As we can see smoking status has a pretty big correlation with charges.
