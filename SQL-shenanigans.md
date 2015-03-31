--This is gross don't use right now plz
SELECT athletes.id AS athletes_id, athletes.last_name, array_agg(ARRAY[sports.id::text, sports.name]::text),array_agg(ARRAY[olympics.id, olympics.year]::text) FROM athletes 
JOIN medals ON athletes.id = medals.athlete_id 
JOIN countries ON countries.id = medals.country_id 
JOIN events ON events.id = medals.event_id 
JOIN sports ON sports.id = events.sport_id 
JOIN olympics ON olympics.id = medals.olympic_id 
GROUP BY athletes.id, athletes.first_name || ' ' || athletes.last_name, countries.id, countries.name 
order by athletes.id


