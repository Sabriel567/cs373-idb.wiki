## athletes.html ##
	img : random athlete banner
***
	form : search by name
	form : search by country
	form : search by game
***
	(default list : featured athletes)
	list : athletes
		for each athlete: 
			str : name
			str : origin country
			str : sport(s)
			str : years participated
			int : total medals won
***
## athletes.html/&lt;id&gt; ##
	img : athlete banner
***
	str : name
	str : origin country
	str : sport(s)
	str : years participated
	int : total medals won overall
	*str : bio
***
	list : top results
		str : event
		str : results
***
	list : games participated
		for each game:
			list : countries represented
			list : events
			list : results
			list : medals won G/S/B