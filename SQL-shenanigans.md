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

@app.route('/athletes/')
def athletes():

    """
    renders athletes.html with the requested database data
    returns the rendered athletes.html page
    """
    # Get a database session from SQLAlchemy
    session = db.loadSession()

    # [{"athlete_id" : id, "athlete_name" : name, "country_id" : id, "country_name" : name, 
    #                   "sports" : [{"sport_id" : id, "sport_name" : name}], "olympics" : [{"olympic_id" : id, "olympic_year" : year}], "num_medal" : total medals}]
    all_athletes_list = []

    result = session.query(
                db.Athlete.id,
                db.Athlete.first_name + ' ' + db.Athlete.last_name,
                db.Country.id,
                db.Country.name,
                db.Sport.id,
                db.Sport.name,
                db.Olympics.id,
                db.Olympics.year,
                func.count(db.Medal.id).label('total_medals'))\
            .select_from(db.Athlete).join(db.Medal)\
            .join(db.Country)\
            .join(db.Event)\
            .join(db.Sport)\
            .join(db.Olympics)\
            .group_by(db.Athlete.id,
                db.Athlete.first_name + ' ' + db.Athlete.last_name,
                db.Country.id,
                db.Country.name,
                db.Sport.id,
                db.Sport.name,
                db.Olympics.id,
                db.Olympics.year)\
            .all()
    
    all_athletes_dict = dict()
    
    # Make an entry for every athlete in a dictionary and
    #   update their data when their row repeats
    for row in result:
        athlete_id = row[0]

        if athlete_id not in all_athletes_dict:
            all_athletes_list_index = len(all_athletes_list)
            
            all_athletes_dict[athlete_id] = all_athletes_list_index
            
            all_athletes_list.append({
                'athlete_id':athlete_id,
                'athlete_name':row[1],
                'country_id': row[2],
                'country_name': row[3],
                'sports':[{'sport_id':row[4], 'sport_name':row[5]}],
                'olympics':[{'olympic_id':row[6], 'olympic_year':row[7]}],
                'num_medal':row[8],
                'latest_year':row[7]})
        else:
            all_athletes_list_index = all_athletes_dict[athlete_id]
            
            athlete = all_athletes_list[all_athletes_list_index]
            
            if athlete['latest_year'] >= row[7]:
                athlete['latest_year'] = row[7]
                athlete['country_id'] = row[2]
                athlete['country_name'] = row[3]
                
            athlete['sports'].append({'sport_id':row[4], 'sport_name':row[5]})
            athlete['olympics'].append({'olympic_id':row[6], 'olympic_year':row[7]})

    # Close the database session from SQLAlchemy
    session.close()

    # Get the rendered page
    rendered_page = render_template('athletes.html', athletes=all_athletes_list)

    assert(rendered_page is not None)

    return rendered_page

@app.route('/athletes/<int:athlete_id>')
def athlete_id(athlete_id):

    """
    renders athletes.html with the requested athletes data using the given athlete_id
    returns the rendered athletes.html page
    """
    # Get a database session from SQLAlchemy
    session = db.loadSession()

    # top events list - [{"sport_id" : id, "sport" : name, "event_id" : id, "event" : name, "num_gold" : golds, "num_silver" : silvers, "num_bronze" : bronzes}] 
    top_events_list = []

    # olympics dict - {olympic_year : [{"olympic_id" : id, "country_id" : id, "country_name" : name, 
    #                   "event_id" : id, "event_name" : name, "sport_id" : id, "sport_name" : name, "medal_rank" : rank}]}
    olympics_dict = dict()


    # athletes dict - {"athlete_id" : id, "athlete_name" : name, "athlete_gender" : gender, "country_id" : rep. country id, 
    #                   "country_name" : rep. country name,
    #                   "sports" : [{'sport_id': id, 'sport_name': name }],
    #                   "olympics" : [{'olympic_id' : id, 'olympic_year' : year}],
    #                   "num_medal" : total medals, "athlete_top_events" : top_events_list, "athlete_olympics" : olympics_dict}
    athletes_dict = dict()

    # Make a subquery to get the athlete's latest country represented
    get_athlete_sub = session.query(
        db.Medal.athlete_id,
        db.Country.id,
        db.Country.name)\
        .select_from(db.Medal)\
        .join(db.Country)\
        .join(db.Olympics)\
        .filter(db.Medal.athlete_id==athlete_id)\
        .order_by(db.Olympics.year.desc())\
        .limit(1)\
        .subquery()

    # Make a query to get the athlete's data
    athlete_data = session.query(
                db.Athlete.id,
                db.Athlete.first_name,
                db.Athlete.last_name,
                db.Athlete.gender,
                get_athlete_sub.c.id,
                get_athlete_sub.c.name,
                db.Sport.id,
                db.Sport.name,
                db.Olympics.id,
                db.Olympics.year,
                func.count(db.Medal.id))\
            .select_from(db.Athlete)\
            .join(db.Medal)\
            .join(get_athlete_sub, db.Athlete.id==get_athlete_sub.c.athlete_id)\
            .join(db.Event)\
            .join(db.Sport)\
            .join(db.Olympics)\
            .group_by(
                db.Athlete.id,
                db.Athlete.first_name,
                db.Athlete.last_name,
                db.Athlete.gender,
                get_athlete_sub.c.id,
                get_athlete_sub.c.name,
                db.Sport.id,
                db.Sport.name,
                db.Olympics.id,
                db.Olympics.year)\
            .all()
    
    # Make a query to get the top events for the athlete
    top_events_query = session.query(
            db.Event.id,
            db.Event.name,
            db.Sport.id,
            db.Sport.name,
            func.sum(case([(db.Medal.rank=='Gold', 1)], else_=0)).label('gold'), func.sum(case([(db.Medal.rank=='Silver', 1)], else_=0)).label('silver'), func.sum(case([(db.Medal.rank=='Bronze', 1)], else_=0)).label('bronze')
        )\
        .select_from(db.Event)\
        .join(db.Medal)\
        .join(db.Sport)\
        .filter(db.Medal.athlete_id==athlete_id)\
        .group_by(
            db.Event.id,
            db.Event.name,
            db.Sport.id,
            db.Sport.name)\
        .order_by('gold', 'silver', 'bronze')\
        .limit(3)\
        .all()
    
    # Put the results in a list of dictionaries
    top_events_list = [{
        'sport_id':r[2],
        'sport_name': r[3],
        'event_id':r[0],
        'event_name': r[1],
        'num_gold': r[4],
        'num_silver': r[5],
        'num_bronze': r[6]
        } for r in top_events_query]
    
    # Make a query to get the games participated for the athlete
    games_part = session.query(
            db.Olympics.id,
            db.Olympics.year,
            db.Country.id,
            db.Country.name,
            db.Event.id,
            db.Event.name,
            db.Event.id,
            db.Sport.name,
            db.Medal.rank
        )\
        .select_from(db.Olympics)\
        .join(db.Medal)\
        .join(db.Event)\
        .join(db.Sport)\
        .join(db.Country)\
        .filter(db.Medal.athlete_id==athlete_id)\
        .all()

    for row in games_part:
        olympic_year = row[1]
        
        if olympic_year not in olympics_dict:
            olympics_dict[olympic_year] = [{
                'olympic_id': row[0],
                'country_id': row[2],
                'country_name': row[3],
                'event_id': row[4],
                'event_name': row[5],
                'sport_id': row[6],
                'sport_name': row[7],
                'medal_rank': row[8]}]
        else:
            olympics_dict[olympic_year].append({
                'olympic_id': row[0],
                'country_id': row[2],
                'country_name': row[3],
                'event_id': row[4],
                'event_name': row[5],
                'sport_id': row[6],
                'sport_name': row[7],
                'medal_rank': row[8]})
    
    # athletes dict - {"athlete_id" : id, "athlete_name" : name, "athlete_gender" : gender, "country_id" : rep. country id, 
    #                   "country_name" : rep. country name, "num_medal" : total medals, "athlete_top_events" : top_events_list, "athlete_olympics" : olympics_dict}
    
    athlete_dict = {
        'athlete_id': athlete_data[0][0],
        'athlete_name': athlete_data[0][1] + ' ' + athlete_data[0][2],
        'athlete_gender': athlete_data[0][3],
        'country_id':athlete_data[0][4],
        'country_name':athlete_data[0][5],
        'sports': [{'sport_id': x[0], 'sport_name': x[1]} for x in {(r[6],r[7]) for r in athlete_data}],
        'olympics': [{'olympic_id': r[8], 'olympic_year': r[9]} for r in athlete_data],
        'num_medals':athlete_data[0][10],
        'athlete_top_events': top_events_list,
        'athlete_olympics': olympics_dict
        }
    
    # Close database session from SQLAlchemy
    session.close()

    # Get the rendered page
    rendered_page = render_template('athletes.html', **athlete_dict)

    assert(rendered_page is not None)

    return rendered_page

@app.route('/countries/')
def countries():  
    """
    renders countries.html with the requested database data
    returns the rendered countries.html page
    """
    # Get a database session from SQLAlchemy
    session = db.loadSession()

    # featured countries - [{"country_id" : id, "country_name" : name, "years_hosted" : [{"olympic_id" : id, "olympic_year" : year}], 
    #                        "num_medal" : total country medals, "num_medalist" : total country medalists}] 
    featured_countries = []

    # TODO: somehow get the olympic id with the olympic years

    # all_countries - [{"country_id" : id, "country_name" : name, "years_hosted" : [{"olympic_id" : id, "olympic_year" : year}], 
    #                   "num_medal" : total country medals, "num_athlete" : total country athletes}]
    all_countries = []

    countries = session.query(db.Country.id, 
                                db.Country.name,  
                                func.array_agg(distinct(db.Olympics.year)),
                                func.count(db.Medal.id), 
                                func.count(distinct(db.Medal.athlete_id)))\
                                .select_from(db.Country)\
                                .join(db.City)\
                                .join(db.Olympics)\
                                .join(db.Medal)\
                                .group_by(db.Country.name, db.Country.id)\
                                .all()

    # pick top 3 countries for featured_countries
    while len(featured_countries) < 3:
        country = countries[randint(0, len(countries)) - 1]
        if country not in featured_countries:
            featured_countries.append({'country_id': country[0], 'country_name': country[1], 'years_hosted': {'olympic_year':y for y in country[2]}, 'num_medal': country[3], 'num_medalist':country[4]})
    
    for country in countries:
        all_countries.append({'country_id': country[0], 'country_name': country[1], 'years_hosted': {'olympic_year':y for y in country[2]}, 'num_medal': country[3], 'num_athlete':country[4]}) 

    # Close the database session from SQLAlchemy
    session.close()

    # Get the rendered page
    rendered_page = render_template('countries.html',
                            all_countries = all_countries,
                            featured_countries = featured_countries)

    assert(rendered_page is not None)

    return rendered_page