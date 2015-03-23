## games.html
	img : random game banner
***
	list : all games
		for each game :
			img : host country banner
			str : hosting country + year
***
	*list: top countries that year 
		for each country :
			int : total medals
			int : total gold
			int : total silver
			int : total bronze
***
	*list : top athletes that year
		for each athlete :
			int : total gold
			int : total silver
			int : total bronze
			str : best event
***
	*list : all events that year 
***
	*list : all countries that year 

## games.html/&lt;id&gt; ##
	img : random event photo banner (from game) 
***
	img : host country banner
	str : hosting country
	str : year
***
	*int : total medals
	*int : total gold
	*int : total silver
	*int : total bronze
***
	list : top athletes in game
		for each athlete : 
			str : athlete name 
			str : represented country
			int : total gold
			int : total silver
			int : total bronze
			list : events
				for each event :
					str : results
***
	list : top countries in game
		for each country : 
			str : country name
			int : countries total gold medals
			int : countries total silver medals
			int : countries total bronze medals
***
	list : all results
***
	list : all events
***
	list : all countries