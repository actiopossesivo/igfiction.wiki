# IGFE Wiki

## Minimal

	[config]
	title=The Example
	keyword=sample
	bgimage=cover.jpg

	[begin]
	scene=00.jpg
	text=This is a beginning scene of your interactive fictions, a visual novell.

	[end]
	text=the end

Try this
	
## Basic Structure

	[config]
	
	[begin]
	next=yes
	
	[section1]
	text=it's actually start here
	button=room1|select room1
	button=room1|select room1
	
	[section2]
	text=this is section2
	text=you see nothing, so you move on
	goto=section3
	
	[room1]
	text=you see room1
	button=section1|back to section1

	[room2]
	text=you see room2
	button=section1|back to section1
	
	[section3]
	scene=01.jpg
	png=julia.png|0|80|400|400
	text=Julia:: Now What you want to test?
	button=section1|back to section1

	
As for now, the creativity has no limit.

## Directives

See: [[Sample-Scenario]]

### Config options

	[config]
	width		= 800
	height		= 480
	vidheight	= 400
	title		= The Story Title
	bgcolor		= 000000
	color		= ffffff
	bgimage		= cover.jpg
	fontname	= Tahoma
	fontsize	= 11
	keyword		= sample

* title
* keyword
* width
* height
* vidheight
* bgcolor
* color
* bgimage
* fontname
* fontsize

### Scene
	
* scene
* text
* png
* vid

### Interaction (Story Line)

* spot
* button
* vbutton
* next
* prev
* goto

### Game

* score
