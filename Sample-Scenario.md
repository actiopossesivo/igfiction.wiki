# scenario.ini 

	[config]
	title=The Example
	width=800
	height=480
	bgcolor =333333
	tcolor = DDDDDD
	acolor = FFFF00
	hbtn_width=180
	vbtn_width=300
	bgimage=00.jpg
	dialog_bgr=dark-tr.png
	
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
	text=Julia:: When you score being added Grinfico also record the section you being rewarded so it will only happened once each game. You can also set the value negative as penalty.
	button=scoring2|Ok, Let me had the penalty
	button=sq1|Other Topic please...
	
	[scoring2]
	score=-5
	png=luc4.png|0|80|400|400
	text=Julia:: Seriously? Well.. We take 5 from your score now.
	text=Julia:: Remmember it will happend once in each game sessions.
	button=sq1|Other Topic please...
	
	[spoting]
	scene=07.jpg
	png=luc5.png|230|80|400|400
	text=Julia:: Behind me you see Two doors, it's a hotspot image. So you could feel like exporing the scene right?
	text=Julia:: Now, just move your mouse to each door and click it.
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
	text=Girl:: Hey! You!!!
	next=yes
	
	[room2-ex-act]
	png=ang4.png|400|80|400|400
	Text=Girl:: Don't you knock?
	button=room2-ex-act2|Sorry, I kinda new around here....
	button=spoting|Back to hallway
	button=sq1|Other Topic please...
	
	[room2-ex-act2]
	png=ang1.png|400|80|400|400
	Text=Girl:: By the way, I'm Angel
	Text=Angel:: Do you like this demo?
	Text=You:: What Demo?
	next=1
	
	[room2-ex-act3]
	png=ang3.png|300|80|400|400
	png=luc3.png|30|80|400|400
	Text=Julia:: So you already meet each other?
	button=begin|I Like to Start over
	button=choice|Just Look arround
	
	[choice]
	scene=06.jpg
	png=luc2.png|0|80|400|400
	text=Well, here we are....
	text=What do you like to know more?
	vbutton=begin|Starting over
	vbutton=menus|Shop Menu
	vbutton=act1|The girl...
	
	[menus]
	scene=02.jpg
	png=luc9.png|0|80|400|400
	text=Julia:: Let me call my assistant for you
	next=1
	
	[menus2]
	scene=02.jpg
	png=ang6.png|0|80|400|400
	text=Angel:: What can I do for you?
	button=menus3|I like to read the menus
	button=act1|Can you show me arround?
	button=tell|Tell me about the process.
	
	[menus3]
	scene=03.jpg
	text=Well it's a ordinarry cofee shop menus.
	text=you found nothing specials.
	text=except....
	prev=1
	
	[tell]
	png=ang5.png|100|80|400|400
	text=Angel:: This is not an actual games if you like to play.
	text=Angel:: It's a fictions, and this is just so dumb
	text=Angel:: Well... this demo.
	next=1
	
	[tell2]
	scene=06.jpg
	png=ang7.png|100|80|400|400
	text=Angel:: *sigh*
	text=Angel:: May be latter...
	goto=begin
	
	[act1]
	scene=06.jpg
	png=ang8.png|0|80|400|400
	text=Angel:: What can I do for you?
	button=choice|Just Look arround