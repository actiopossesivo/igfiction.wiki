``` ini
[config]
title=Introducting: Grinfico
keyword=gdkeyw
cover=cover.jpg
acolor=FFFF00
vbtn_width=320
hbtn_width=180
scores=clue||0|Clue|FFFFFF

[begin]
score=25
scene=s0.jpg
text=Grinfico is Graphical Interactive Fiction.
text=A software simulating environments in which players use Interface to control characters and influence the environment. Works in this form can be understood as literary narratives, either in the form of Interactive narratives or Interactive narrations. These works can also be understood as a form of video game.
text=Some call it: Visual Novel
next=1

[intro-0]
png=p3.png|500|220|180|180
text=Guru:: So apprentice, i'm here to introduct the Grinfico to you.
text=Guru:: It's easy to follow but practice makes perfect.
next=1

[intro-1]
scene=s4.jpg
png=p5.png|100|220|180|180
text=Guru:: For you there is a three door
text=Guru:: The First one, will lead you to The Storyline lessons
text=Guru:: The Second  door, will give you an Game lessons
text=Guru:: The last one, shall bring us to Grinfico nuts and bolts
next=1

[doors]
scene=s4.jpg
png=p7.png|100|220|180|180
text=Guru:: Young Apprentice, Please make your selection...
spot=lesson1|383|245|72|100
spot=lesson2|473|245|72|100
spot=lesson3|563|245|72|100
spot=clue|702|285|74|95

[clue]
condition=clue|3|clue-not
score=30
shake=1
text=Guru:: Ah!! You find this clue
text=Guru:: I'm so proud....
text=Guru:: The wiki is on https://github.com/actiopossesivo/igfiction
goto=doors

[clue-not]
text=Guru:: Learn my son... learn....
goto=doors

[lesson1]
scene=s3.jpg
png=p4.png|500|220|180|180
png=les1-title.png|200|0|400|239
button=story|Begin The lesson
button=doors|Back to classroom

[lesson2]
scene=s1.jpg
png=les2-title.png|200|0|400|239
png=p3.png|500|220|180|180
button=score|Begin The lesson
button=doors|Back to classroom

[lesson3]
scene=s2.jpg
png=les3-title.png|200|0|400|239
png=p8.png|550|120|180|180
text=Guru:: This tutorial is writen for v1.5, some features might be not shown in this tutorial.
next=1

[lesson3-topic]
png=p8.png|550|120|180|180
text=Guru:: Now apprentice, pick a sub-topic
button=feat|Features
button=sprite|Sprite
button=media|Media

[feat]
png=p9.png|550|120|180|180
text=Guru:: First, we add some lampion into the scenery.
next=1

[feat-1]
png=p4.png|550|120|180|180
png=obj2.png|60|0|140|270
text=Guru:: It's a nice transparent PNG images, Just like me.
text=Guru:: You can learn more about it in "sprite" topic
text=Guru:: But for now, we'll shake it
next=1

[feat-2]
shake=1
text=Guru:: Use it when you want deliver some surprise in your plot.
text=Guru:: Next, you shall wait in 2 seconds.
next=1

[feat-3]
png=p4.png|550|120|180|180
png=obj2.png|60|0|140|270
wait=2
text=Guru:: It's can be usefull when you want the player to examine something from the scenery first.
text=Guru:: Next, you hear a beep
next=1

[feat-4]
png=p4.png|550|120|180|180
beep=660|500
text=Guru:: Sound like you recieving something in the plot aren't they?
next=1

[feat-fin]
text=Guru:: View the Scenario.ini when the class is over for more references.
button=feat|Restart the Topic
button=lesson3-topic|Restart the Lesson
button=doors|Back to classroom

[sprite]
scene=s2.jpg
png=p9.png|550|120|180|180
text=Guru:: Me! I'm a transparent PNG images.
text=Guru:: We are more object to scenery
next=1

[sprite-1]
png=p9.png|550|120|180|180
png=obj2.png|60|0|140|270
png=obj1.png|591|205|100|110
text=Guru:: Um Grinfico um Layered um...
text=Guru:: The Lamp is inserted above me, and the lampion is before me.
text=Guru:: While the moon is on the scenery.
next=1

[sprite-2]
png=p7.png|550|120|180|180
text=Guru:: You also should notice this.
text=Guru:: You CAN'T save any progress when there is no scene define as the scenery. Which usefull when you make a sequences of scenes.
text=Guru:: The lesson of sequences in in Storyline lessons, but speaking of the devil; "Save" functions were disabled in sequences.
text=Guru:: Go ahead if you haven't know it. The Save in menu where disabled.
text=Guru:: but....
next=1

[sprite-3]
scene=s2.jpg
png=p7.png|550|120|180|180
text=Guru:: Now you can save.
text=Guru:: Since the maker set the scene back again
text=Guru:: Sprite can be also in others format
next=1

[sprite-fin]
text=Guru:: View the Scenario.ini when the class is over for more references, and You shall seek the wiki.
score=1|clue
button=sprite|Restart the Topic
button=lesson3-topic|Restart the Lesson
button=doors|Back to classroom

[media]
scene=s2.jpg
png=p2.png|550|120|180|180
text=Guru:: You could also use some other format as sprite, but let's call it media
text=Guru:: Um... Grinfico... Media um...
next=1

[media-1]
mp3=chanting.mp3
text=Guru:: Ah!!! a sound
text=Guru:: The others pupils are chanting...
next=1

[media-2]
gif=yoga-anim.gif|100|60|250|250
text=Guru:: a GIF animations
text=Guru:: but it still not working well in Grinfico 1.5
next=1

[media-3]
scene=s2.jpg
png=p2.png|550|120|180|180
vid=running.mp4|60|60|480|270
text=Guru:: a Videos
text=Guru:: In Grinfico 1.5 we use Active-X from Windows Media Player (WMP)
text=Guru:: but it still not working well in Grinfico 1.5
text=Guru:: No, you don't said.
next=1

[media-fin]
scene=s2.jpg
png=p2.png|550|120|180|180
text=Guru:: Now young apprentice, you shall seek the wiki.
score=1|clue
button=media|Restart the Topic
button=lesson3-topic|Restart the Lesson
button=doors|Back to classroom

[story]
png=p3.png|500|220|180|180
scene=s3.jpg
text=Guru:: If you select this lesson fist then you'll shall became youself master.
text=Guru:: Interactive Fictions is a storyline, a branches of story lines. A tools to never ending story.
text=Guru:: This whole tutorial is a never ending book of choices, loop of choices.
text=Guru:: And now we begun....
next=1

[story-1]
png=p1.png|500|220|180|180
text=Guru:: Me is a character in this story. You could create an images with 'myname-icon.png' and that would be 'guru-icon.png'
text=Guru:: and as you see me speaking thru the bubble box in Grinfico.
text=Guru:: thats character's things shall work, by the sum of existency of the object.
text=Guru:: So if you don't know me, you can't see me
text=Some Guru:: You see no me...
text=Some Guru:: Realy no me!
text=Guru:: Now you see me!
next=1

[story-2]
text=Guru:: In Grinfico we define everything in 'scenario.ini' it must be inside along with your sprite, medias and things.
text=Guru:: In that file, you define your plot.
text=Guru:: It's in plain english.
next=1

[story-3]
text=Guru:: This whole lesson is a whole of sequences, until the scene is defined. Event with the same scenery.
text=Guru:: So Define a scene!
next=1

[story-4]
text=Guru:: Use the force, Luke!
text=Guru:: Ups... sorry
text=Guru:: View the code my young apprentice, view the 'scenario.ini'
next=1

[story-5]
text=Guru:: Now you make a twisted plot with buttons
button=select1|Kill the guru.
button=select2|Worship him.
button=select3|Chalenge him.

[select1]
png=p9.png|500|220|180|180
text=Guru:: What??!?!
text=Guru:: I'm immortal! there is no kill me in this tutorial
goto=story-5

[select2]
png=p7.png|500|220|180|180
score=100
beep=880,200
shake=1
text=Guru:: Ah! had a bless....
text=Guru:: I give you 100. but you could only recieve it once in every turns.
goto=story-5

[select3]
png=p6.png|500|220|180|180
text=Guru:: I accepted your request. Now answer this...
text=Guru:: 2 + 2 x 3 =
hbutton=answer1|8
hbutton=answer2|12
hbutton=answer3|7

[answer1]
text=Guru:: You're right my apprentice!
score=20
goto=select3-after

[answer2]
text=Guru:: You're wrong my apprentice!
score=-20
goto=select3-after

[answer3]
text=Guru:: My apprentice, you lack of concentration is distrubing.
goto=select3

[select3-after]
text=Guru:: No matter what stupid are you...
text=You:: I answer the correct one.
text=Guru:: Whatever stuborn are you. We shall continue
next=1

[select-fin]
button=Story|Restart the Lesson
button=doors|Back to classroom

[score]
scene=s1.jpg
png=p2.png|500|220|180|180
text=Guru:: Let' me meditated first...
next=1

[score-topic]
png=p1.png|500|220|180|180
text=Guru:: What shall be thought?
button=score|Restart the Lesson
button=scoring|Scoring
button=conditions|Conditioning
button=doors|Back to classroom

[conditions]
png=p5.png|500|220|180|180
condition=score|100|score-not
text=Guru:: You could only see this because you had at least 100 in your score
text=Guru:: in 'scenario.ini' you shall find how the conditions being set.
goto=score-topic

[score-not]
png=p4.png|500|220|180|180
text=Guru:: Nope! you can't your score must be 100 to continue
goto=score-topic

[scoring]
text=Guru:: Phew!!!
next=1

[scoring1]
score=20
beep=880,200
shake=2
text=Guru:: Here a score for you.
text=Guru:: Beside the score, grinfico also record lapse and you could also defined an others score options
text=Guru:: The relationship is also can be a score point, but again that a differents kind of score
text=Guru:: It's to make conditions posible or it's not.
next=2

[scoring2]
png=p8.png|500|220|180|180
text=You:: So where is the lesson?
text=Guru:: Oh My... emptiness is something, while everything is
text=Guru:: You shall try the Wiki
score=1|clue
goto=score-topic
```