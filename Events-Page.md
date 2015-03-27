## events.html ##
	img : stock events banner
***
	list : featured events
		for each event : 
			img : event image
			str : event name

## events.html/&lt;id&gt; ##
	img : stock events banner
***
	*list : current world record
		*str : results
		*img : athlete photo
		*str : athlete name
		*str : event
		*str : country + year
***
	list : top medalists
		str : game (includes country + year)

		list : gold medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results

		list : silver medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results

		list : gold medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results
***
	str : link to all medalists

## events.html/&lt;id&gt;/&lt;all_medalists&gt; ##
	list : all medalists
		str : game (includes country + year)
		str : event

		list : gold medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results

		list : silver medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results

		list : bronze medalist
			img : athlete photo
			str : athlete name
			str : origin country
			*str : results