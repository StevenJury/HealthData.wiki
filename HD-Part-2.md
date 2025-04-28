Now that we have our tables linked lets start by asking some questions and seeing what we can find out with out data. 
Lets see what our total charges our by region 
```
SELECT 
c.region,
    SUM(c.charges) as totalcharges
 
FROM 
    dbo.claimsdata2 c
LEFT JOIN 
    smoker_grouped s
ON 
    c.region = s.region
	group by c.region
```
![image](https://github.com/user-attachments/assets/ed2f2220-e01e-40b1-a560-dad477c6eda0)





Now that I am thinking about it, I dont want to enter a CTE for each query, its too messy. Lets just create a new table with our corresponding state and region. 

```
CREATE TABLE dbo.state_region_mapping (
    state VARCHAR(100),
    region VARCHAR(50)
);
```

```
INSERT INTO dbo.state_region_mapping (state, region)
VALUES
    ('Connecticut', 'northeast'),
    ('Maine', 'northeast'),
    ('Massachusetts', 'northeast'),
    ('New Hampshire', 'northeast'),
    ('Rhode Island', 'northeast'),
    ('Vermont', 'northeast'),
    ('New Jersey', 'northeast'),
    ('New York', 'northeast'),
    ('Pennsylvania', 'northeast'),

    ('Delaware', 'southeast'),
    ('Florida', 'southeast'),
    ('Georgia', 'southeast'),
    ('Maryland', 'southeast'),
    ('North Carolina', 'southeast'),
    ('South Carolina', 'southeast'),
    ('Virginia', 'southeast'),
    ('West Virginia', 'southeast'),
    ('Alabama', 'southeast'),
    ('Kentucky', 'southeast'),
    ('Mississippi', 'southeast'),
    ('Tennessee', 'southeast'),
    ('Arkansas', 'southeast'),
    ('Louisiana', 'southeast'),

    ('Illinois', 'northwest'),
    ('Indiana', 'northwest'),
    ('Michigan', 'northwest'),
    ('Ohio', 'northwest'),
    ('Wisconsin', 'northwest'),
    ('Iowa', 'northwest'),
    ('Kansas', 'northwest'),
    ('Minnesota', 'northwest'),
    ('Missouri', 'northwest'),
    ('Nebraska', 'northwest'),
    ('North Dakota', 'northwest'),
    ('South Dakota', 'northwest'),

    ('Arizona', 'southwest'),
    ('Colorado', 'southwest'),
    ('Idaho', 'southwest'),
    ('Montana', 'southwest'),
    ('Nevada', 'southwest'),
    ('New Mexico', 'southwest'),
    ('Utah', 'southwest'),
    ('Wyoming', 'southwest'),
    ('Alaska', 'southwest'),
    ('California', 'southwest'),
    ('Hawaii', 'southwest'),
    ('Oregon', 'southwest'),
    ('Washington', 'southwest');
```

```
select * from dbo.claimsdata2 c
LEFT JOIN dbo.state_region_mapping m 
ON c.region = m.region
 LEFT JOIN dbo.smokerdata s 
ON m.state = s.state
WHERE Year = '1996'
```