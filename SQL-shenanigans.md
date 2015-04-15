OK so I've added a function to the databases called array_agg_cust that will give the following output:  
>     athlete_id | name          | countries_represented | sports participated | olympics_participated | medal_count  
>     19841      | Chunhong Liu  | {{44,China}}          | {{46,Weightlifting}}| {{10,2004},{11,2008}} | 2  

To get the nested arrays your function will need to have something similar to the following raw sql: 

    array_agg_cust(ARRAY[CAST(countries.id AS TEXT), countries.name])

For the athletes query the following raw sql works:   
>     SELECT athletes.id AS athletes_id, athletes.first_name || ' ' || athletes.last_name,  
>     array_agg_cust(DISTINCT ARRAY[CAST(countries.id AS TEXT), countries.name]),   
>     array_agg_cust(DISTINCT ARRAY[CAST(sports.id AS TEXT), sports.name]),  
>     array_agg_cust(DISTINCT ARRAY[olympics.id, olympics.year]), 
>     count(medals.id) AS total_medals  
>     FROM athletes  
>     JOIN medals ON athletes.id = medals.athlete_id  
>     JOIN countries ON countries.id = medals.country_id   
>     JOIN events ON events.id = medals.event_id   
>     JOIN sports ON sports.id = events.sport_id  
>     JOIN olympics ON olympics.id = medals.olympic_id  
>     GROUP BY athletes.id, athletes.first_name || ' ' || athletes.last_name  


    sql = session.query(
                db.Athlete.id,
                db.Athlete.first_name + ' ' + db.Athlete.last_name,
                func.array_agg_cust(distinct(array([cast(db.Country.id, Text), db.Country.name]))),
                func.array_agg_cust(distinct(array([cast(db.Sport.id, Text),db.Sport.name]))),
                func.array_agg_cust(distinct(array([db.Olympics.id,db.Olympics.year]))),
                func.count(db.Medal.id).label('total_medals'))\
            .select_from(db.Athlete).join(db.Medal)\
            .join(db.Country)\
            .join(db.Event)\
            .join(db.Sport)\
            .join(db.Olympics)\
            .group_by(db.Athlete.id,
                db.Athlete.first_name + ' ' + db.Athlete.last_name)\
            .all()

The problem at the moment is sqlalchemy refuses to see the custom function so it will print out the sql above with along with the error 

    sqlalchemy.exc.ProgrammingError: (ProgrammingError) function array_agg_cust(text[]) does not exist

I'm still currently looking into this, but if any of y'all know of a way around this let me know. 

Search queries  
   > SELECT * , 'or' FROM complete WHERE tsv @@ to_tsquery('the | event | singles')  
   > UNION ALL  
   > SELECT *, 'and' FROM complete WHERE tsv @@ to_tsquery('the & event & singles');  
