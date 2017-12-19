# Grinfico Wiki

## .Ini file format
```ini
[config]
directive=...

[begin]
directive=....

[section]
directive=...
```

### Minimals Setup

Set the height and width, and the title

```ini
[config]
title=Lord of click
width=800
height=480
cover=Loc.jpg
welcome_wait=2
```

---
## Config

### Setting Directives

#### title
Default: Untitled

The Title of the fictions, for something that never end. 

#### keyword
Default: Untitled, or the title minus non-leters character

The Keywords of your works, used for saved progres, and other tagging that needed latter.

#### width
In Pixel, Default: 800

The Width of PlayArea

#### height
In Pixel, Default: 480

The Height of PlayArea

#### bgcolor
HexColor, Default: 333333

Background of PlayArea. 

#### fontname
Default: Clear Sans.

The fontname to be use, The font is on windows font list. To use the non-listed font you can embed a true-type font file inside the Work directory.

#### fontsize
In Point. Default: 11. 

*Syntax:* fontsize=point

The size of the font to be use. 

Warning: Some adjustment might needed for fontsize larger than 16.

### Covers and branding/Personalize

#### cover
No Default

*Syntax:* cover=filename.ext

The image file that act as the cover. use width and height of the Playarea. If the file doesn't exits. Grinfico will use
bgcolor and Title to make the covers.

.png,.jpg,.bmp are welcome

#### welcome_wait
Defaut: 1 

*Syntax:* welcome_wait=second(s)

How much seconds to wait in cover area. Yes, Pretty dumb. 

#### sbbgcolor
Default: none

*Syntax:* sbbgimg = 112233

HexColor. Scorebar background.

#### sbbgimg
Default: none

*Syntax:* sbbgimg = filename.png

You can replace the scorebar background with your own header/background. The default setup of scorebar size are
Width = Playarea's `Width`, Height = `FontSize` * 3

#### bgdialog_img
Default: none

*Syntax:* bgdialog_img = filename.png

The dialog background.

#### vbtn_width
Default=360

*Syntax:* vbtn_width=pixel_width

In Pixel. The width of vertical buttons (Button=). The height is 2 * fontsize.

#### hbtn_width
Default=150

*Syntax:* hbtn_width=pixel_width

In Pixel. The width of horizontal buttons (hbutton=). The height is 2 * fontsize.

#### hcolor
Default: ff00ff

In Hex-Color. The colour of the dialog's header. Usually, character's name.

#### tcolor
Default: dddddd

In Hex-Color. The colour of the dialog's text

#### scores
Default: None

*Syntax:* scores= keys | [reserved] | initial_score | Names | Colors in Scorebar

To setup custome score, please define it like this:

```ini
scores=vital||0|Gauge|FFFFFF
scores=plot||0|Plots|FFFF00
scores=Handtohand||0||
scores=Archery||0||
```

For the sample above, vital and plot will shown in scorebar because has "Names", while Handtohand and Archery are not.
Hidden score are usefull simple for story/links puzzles. 

The built-in scores can't be changed (Score, and lapse)

All The scores can be use as conditions directives in your story.

---
## Storylines

### Text

```ini
[intro-1]
scene=s4.jpg
png=p5.png|100|220|180|180
text=Guru:: For you there is a three door
text=Guru:: The First one, will lead you to The Storyline lessons
text=Guru:: The Second  door, will give you an Game lessons
text=Guru:: The last one, shall bring us to Grinfico nuts and bolts
next=1
```
#### text

*Syntax:* text=Text

To use header/character names use :: as delimeter. Only first field that will be use.

	text=Once upon a time, the guru said...
	text=Guru:: The one will lead you to The lessons

#### caption

*Syntax:* caption=Text

See Text. But caption has no prompt

### Interaction

```ini
[lesson1]
scene=s3.jpg
png=p4.png|500|220|180|180
png=les1-title.png|200|0|400|239
button=story|Begin The lesson
button=doors|Back to classroom
```

#### button

*Syntax:* button=destination|Shown text

#### hbutton

*Syntax:* hbutton=destination|Shown text

#### spot

```ini
[doors]
scene=s4.jpg
png=p7.png|100|220|180|180
text=Guru:: Young Apprentice, Please make your selection...
spot=lesson1|383|245|72|100
spot=lesson2|473|245|72|100
spot=lesson3|563|245|72|100
spot=clue|702|285|74|95
```

*Syntax:* spot=destination|left|top|width|height

To answer a circular spot; Spot was only in retangular.

### Sprites and scene

#### scene

*Syntax:* scene=filename.ext

jpg,png,bmp,gif are welcome

#### png

*Syntax:* png=filename.ext|left|top|width|height

jpg,png,bmp,gif are welcome


### Medias

#### gif

*Syntax:* gif=filename.gif|left|top|width|height

#### mp3

*Syntax:* mp3=filename.mp3

.mp3,.wav are welcome

#### vid

*Syntax:* vid=filename.mp4|left|top|width|height

### Effect

#### beep

*Syntax:* beep=frequency|duration

#### shake

*Syntax:* shake=second(s)

#### wait

*Syntax:* wait=second(s)

### Backend

```ini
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
```

#### condition

*Syntax:* condition=score_to_evaluate|score|if_not_destination

#### goto

*Syntax:* goto=destination

#### next

*Syntax:* next=(any)

Move to next section if finished (forward.)

#### nosave

*Syntax:* nosave=(any)

Disable save functions. Save only shown when scene is defined. Heres how to disabled

#### prev

*Syntax:* next=(any)

Move to previous section if finished (backward.)

#### score

*Syntax:* score=score|score_field

``` ini
score=30
```
Without `score_field` the score goes to main score

``` ini
score=30|gold
```
Score will add to `gold`