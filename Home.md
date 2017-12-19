# Grinfico Wiki

## Config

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
Background of PlayArea. HexColor, Default: 333333

#### fontname
The fontname to be use, The font is on windows font list. Default: Clear Sans.

To use the non-listed font you can embed a true-type font file inside the Work directory.

#### fontsize
In Point. Default: 11. 

The size of the font to be use. 

Warning: Some adjustment might needed for fontsize larger than 16.

### Covers and branding/Personalize

#### cover
No Default

The image file that act as the cover. use width and height of the Playarea. If the file doesn't exits. Grinfico will use
bgcolor and Title to make the covers.

#### welcome_wait
Defaut: 1 

How much seconds to wait in cover area. Yes, Pretty dumb. 

#### sbbgcolor
Default: none

Scorebar background.

#### sbbgimg
Default: none

You can replace the scorebar background with your own header/background. The default setup of scorebar size are
Width = Playarea's `Width`, Height = `FontSize` * 3

#### bgdialog_img
Default: none

The dialog background.

#### vbtn_width
Default=360

The width of vertical buttons (Button=)
#### hbtn_width
Default=150

the width of horizontal buttons (hbutton=)

#### hcolor
Default: ff00ff
In Hex-Color. The colour of the dialog's header. Usually, character's name.

#### tcolor
Default: dddddd
In Hex-Color. The colour of the dialog's text

#### scores
Default: None
To setup custome score, please define:
```ini
scores=vital||0|Gauge|FFFFFF
scores=plot||0|Plots|FFFF00
scores=Handtohand||0||
scores=Archery||0||
```
Syntax: keys | [reserved] | initial_score | Names | Colors in Scorebar

## Sections

#### beep
#### button
#### caption
#### condition
#### gif
#### goto
#### hbutton
#### mp3
#### next
#### nosave
#### png
#### prev
#### scene
#### score
#### shake
#### spot
#### text
#### vid
#### wait