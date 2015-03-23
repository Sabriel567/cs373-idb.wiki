## sports.html ##
	img : stock sports banner
***
	list : featured sports
***
	list : sports

## sports.html/&lt;id&gt; ##
	img : sports banner
***
	list : top medalists
		for each medalist :
			str : name
			str : origin country
			str : results
			str : year
***
	list : men's events
		str : event name
***
	list : women's events
		str : event name
***
	list : mixed events
		str : event name
***
	*list : all athletes
		for each athlete :
			str : name
			str : origin country
			str : sport(s)
			str : years participated
			int : total medals won