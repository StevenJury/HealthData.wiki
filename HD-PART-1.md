So now we have all of our smoker data showing with a state and a matching region. 
![image](https://github.com/user-attachments/assets/7c41f022-be11-48a5-8fc1-a2c27dd01384)


Lets join our claims data now. We are going to aggregate smoking data by region, so both tables have the same level of detail. Also, my claim data only includes one year, while smoker data is multiple years. To fix this. I am going to assume my claim data is from 1996 and put in a WHERE clause so we are only getting smokers data from that year. Also, since each state has a different percentage for smoker info, we are going to average it. This helps SQL understand what we are trying to tell it to do and also gives us some valuable insight on regional trends. To summarize we have our Claims data and our smoker data. Our claims data only includes regions while our smoker data included states. In order to link these together we need to tell SQL how they should be linked. In order to do that we entered a CTE for a temporary table to match states to regions. We then are GROUPING by region with an average so we only output one row of avg smoker data per region, and we enter our WHERE clause to keep data to one year.

```
WITH state_region_mapping AS (
    -- Northeast
    SELECT 'Connecticut' AS state, 'northeast' AS region UNION ALL
    SELECT 'Maine', 'northeast' UNION ALL
    SELECT 'Massachusetts', 'northeast' UNION ALL
    SELECT 'New Hampshire', 'northeast' UNION ALL
    SELECT 'Rhode Island', 'northeast' UNION ALL
    SELECT 'Vermont', 'northeast' UNION ALL
    SELECT 'New Jersey', 'northeast' UNION ALL
    SELECT 'New York', 'northeast' UNION ALL
    SELECT 'Pennsylvania', 'northeast'

    -- Southeast
    UNION ALL SELECT 'Delaware', 'southeast' UNION ALL
    SELECT 'Florida', 'southeast' UNION ALL
    SELECT 'Georgia', 'southeast' UNION ALL
    SELECT 'Maryland', 'southeast' UNION ALL
    SELECT 'North Carolina', 'southeast' UNION ALL
    SELECT 'South Carolina', 'southeast' UNION ALL
    SELECT 'Virginia', 'southeast' UNION ALL
    SELECT 'West Virginia', 'southeast' UNION ALL
    SELECT 'Alabama', 'southeast' UNION ALL
    SELECT 'Kentucky', 'southeast' UNION ALL
    SELECT 'Mississippi', 'southeast' UNION ALL
    SELECT 'Tennessee', 'southeast' UNION ALL
    SELECT 'Arkansas', 'southeast' UNION ALL
    SELECT 'Louisiana', 'southeast'

    -- Midwest
    UNION ALL SELECT 'Illinois', 'northwest' UNION ALL
    SELECT 'Indiana', 'northwest' UNION ALL
    SELECT 'Michigan', 'northwest' UNION ALL
    SELECT 'Ohio', 'northwest' UNION ALL
    SELECT 'Wisconsin', 'northwest' UNION ALL
    SELECT 'Iowa', 'northwest' UNION ALL
    SELECT 'Kansas', 'northwest' UNION ALL
    SELECT 'Minnesota', 'northwest' UNION ALL
    SELECT 'Missouri', 'northwest' UNION ALL
    SELECT 'Nebraska', 'northwest' UNION ALL
    SELECT 'North Dakota', 'northwest' UNION ALL
    SELECT 'South Dakota', 'northwest'

    -- West/Southwest
    UNION ALL SELECT 'Arizona', 'southwest' UNION ALL
    SELECT 'Colorado', 'southwest' UNION ALL
    SELECT 'Idaho', 'southwest' UNION ALL
    SELECT 'Montana', 'southwest' UNION ALL
    SELECT 'Nevada', 'southwest' UNION ALL
    SELECT 'New Mexico', 'southwest' UNION ALL
    SELECT 'Utah', 'southwest' UNION ALL
    SELECT 'Wyoming', 'southwest' UNION ALL
    SELECT 'Alaska', 'southwest' UNION ALL
    SELECT 'California', 'southwest' UNION ALL
    SELECT 'Hawaii', 'southwest' UNION ALL
    SELECT 'Oregon', 'southwest' UNION ALL
    SELECT 'Washington', 'southwest'
),
smoker_data_with_region AS (
    SELECT 
        s.State,
        m.region,
        s.Smoke_everyday,
        s.Smoke_some_days,
        s.Former_smoker,
        s.Never_smoked,
        s.year
    FROM 
        dbo.smokerdata s
    LEFT JOIN 
        state_region_mapping m 
    ON 
        s.State = m.state
    WHERE 
        s.year = 1996  
),
smoker_grouped AS (
    SELECT 
        region,
        FLOOR(AVG(CAST(REPLACE(Smoke_everyday, '%', '') AS FLOAT))) AS avg_smoke_everyday, 
        FLOOR(AVG(CAST(REPLACE(Smoke_some_days, '%', '') AS FLOAT))) AS avg_smoke_some_days, 
        FLOOR(AVG(CAST(REPLACE(Former_smoker, '%', '') AS FLOAT))) AS avg_former_smoker,     
        FLOOR(AVG(CAST(REPLACE(Never_smoked, '%', '') AS FLOAT))) AS avg_never_smoked        
    FROM smoker_data_with_region
    GROUP BY region
)

SELECT 
    c.age,
    c.sex,
    c.bmi,
    c.children,
    c.smoker,
    c.region,
    c.charges,
    s.avg_smoke_everyday,
    s.avg_smoke_some_days,
    s.avg_former_smoker,
    s.avg_never_smoked
FROM 
    dbo.claimsdata2 c
LEFT JOIN 
    smoker_grouped s
ON 
    c.region = s.region;
```

![image](https://github.com/user-attachments/assets/518f3c45-a67f-4a47-a3d6-d6cdde985877)


