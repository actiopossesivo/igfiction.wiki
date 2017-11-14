Welcome to the igfiction wiki!

## Minimal

### Config  
    [config]
    width=960
    fontsize=14
    title=The Sample

* width = windows width, and also picture width. Picture **Height** would be 9/16 of **width**. So, if your width 960 px, then your height would be 540 px. Windows height shall using your desktop height.
* fontize = Font Base Size.
* Title = Your Fiction Title

### Initial Content
    [title]
    pic=00.jpg
    text=This is a text was an intro to your interactive fictions. 
    next=1
    act=start|Click here to start or click the forward button



[start]
text=... And, you are in some coffe shop. Seem that there is nobody here.
next=1

[start2]
pic=01.jpg
text=Hotspot, add some hotspot into your image for you interaction
hotspot=sq1|0|0|300|540
hotspot=sq2|660|0|300|540

[sq1]
pic=02.jpg
act=act1|Make some cofee
act=act2|Open the drawer
act=start2|Look around

[act1]
text=Everyting is locked.
act=sq1|Well...

[act2]
text=You don't had a key
act=sq1|Well...

[sq2]
pic=03.jpg
text=The interior look nice, but still nobody here.
act=act3|Sit Down and wait...

[act3]
pic=04.jpg
text=At least this chair is comfortable for everyone including me...
text=...you falling into sleep...
next=1

[act4]
pic=blank.jpg
text=ZZZZZ.... ZZZ... ZZZZ.....
next=1
prev=1

[act4a]
text=ZZZZZ.... ZZZ... ZZZZ..... *Bruk*
next=1
prev=1

[act5]
pic=05.jpg
text=You wake and you see someone entering this cofee shop
next=1

[sq3]
pic=06.jpg
text=You say:
act=talk1|Oh Hello... who are you
act=talk2|Are you working here?
act=talk3|Girls, what is your name?

[talk1]
pic=07.jpg
text=She reply: 'and you are?'
act=talk2|I'm igf tester.
act=talk3|I'm nobody.

[talk2]
pic=07.jpg
text=She reply: I'm a visitor in here, and you are?
act=talk3|Your name first...
act=talk4|I'm igf tester.

[talk3]
pic=08.jpg
text=She reply: Sorry, I'm kinda hurry.
text=See you around stanger.
text=-The End-
[talk4]
pic=09.jpg
text=Well done sir! Here is my number: 555-112233
text=You a great tester! By the way, my name is Alicia
text=See ya soon...
`