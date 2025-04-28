For this project I have two new databases. One shows healthcare charges and demographic info. The other database shows smoking statistics by location. I want to join these two databases together but looking at my columns, there are no easy primary keys to connect my data. I noticed that my one table has a region column, and my smoker table has a state column. I am going to create a temporary table to link these two columns together. I can do this by using a CTE and union to link regions and states. For example, I can link Connecticut to match with the Northeast region. 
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
)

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
JOIN 
    state_region_mapping m 
ON 
    s.State = m.state;

```