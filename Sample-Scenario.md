# scenario.ini 

	[config]
	title=The Example
	width=800
	height=480
	fontsize=11
	bgcolor =333333
	color = dddddd
	bgimage=00.jpg
	
	[begin]
	scene=01.jpg
	text=This is a beginning scene of your interactive fictions, a visual novell.
	text=Non-linear branching storylines are a common interactive fictions, which frequently use multiple branching storylines to achieve multiple different endings, allowing non-linear freedom of choice along the way. Decision points within a visual novel often present players with the option of altering the course of events during the game, leading to many different possible outcomes.
	next=yes
	
	[sq1]
	scene=01.jpg
	png=luc6.png|0|80|400|400
	text=Julia:: Now What you want to test?
	vbutton=scoring|score
	vbutton=spoting|hotspot
	vbutton=choice|choices
	
	[scoring]
	scene=02.jpg
	score=10
	png=luc7.png|0|80|400|400
	text=Julia:: We added 10 to your score.
	text=Julia:: When you score being added IGFE also record the section you being rewarded so it will only happened once each game. You can also set the value negative as penalty.
	button=scoring2|Ok, Let me had the penalty
	button=sq1|Other Topic please...
	
	[scoring2]
	score=-5
	png=luc4.png|0|80|400|400
	text=Julia:: Ok, We deducate -5 from your score
	text=Julia:: Remmember it will happend once each game.
	button=sq1|Other Topic please...
	
	[spoting]
	scene=07.jpg
	png=luc5.png|230|80|400|400
	text=Julia:: Behind me you see Two doors, it's a hotspot image. So you could feel like exporing the scene right?
	text=Julia:: Sorry... just move your mouse to each door and click it.
	spot=room1|145|105|139|256
	spot=room2|560|60|137|408
	
	[room1]
	scene=08-0.jpg
	button=room1-on|Turn on light
	button=spoting|Back to hallway
	button=sq1|Other Topic please...
	
	[room1-on]
	scene=08-1.jpg
	score=10
	button=room1|Turn off light
	button=spoting|Back to hallway
	button=sq1|Other Topic please...
	
	[room2]
	scene=09.jpg
	button=room2-ex|Explore this room
	button=spoting|Back to hallway
	button=sq1|Other Topic please...
	
	[room2-ex]
	scene=09.jpg
	score=10
	png=ang2.png|400|80|400|400
	text=Angel:: Hey! You!!!
	next=yes
	
	[room2-ex-act]
	png=ang4.png|400|80|400|400
	Text=Angel:: Don't you knock?
	button=spoting|Back to hallway
	button=sq1|Other Topic please...
	
	[choice]
	scene=04.jpg
	png=luc2.png|0|80|400|400
	text=choice demo
	vbutton=begin|Starting over
	