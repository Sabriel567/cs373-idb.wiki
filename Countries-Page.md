## countries.html ##
	img : stock globe banner
***
	form : search by name
	form : search by country
	form : search by game
***
	list : featured countries
		for each country: 
			img : country banner/flag
			str : country name
			list : years hosted
			str : top medalists
			int : total medals overall
			int : number of athletes

## countries.html/&lt;id&gt;  ##
	img : country banner
***
	img : country flag
	str : country name
	int : total gold medals
	int : total medals overall
	int : total athletes
***	
	*Embed : google map/image of location
***	
	list : years country hosted
		int : year
***
	list : country's top medalists
***
	list : country's top years
		for each year:
			int  : year
			int : total medals 
		for each medalist:
			str : athlete name
			int : number of gold
			int : number of silver
			int : number of bronze
***
	list : country's top events
		for each event
			int : total medals for event
***
	*list : all athletes

## countries.html/\<id\>/\<all_athletes\>  ##
	form : search by name
	form : search by country
	form : search by game
***
	list : sports
		list : all athletes