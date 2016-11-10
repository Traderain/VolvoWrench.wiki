# VolvoWrench overlay

This is used mainly when you are grinding a semgent for a segmented speedrun.

***

## Usage
 - Load a demo into VolvoWrench (you can also just drag&drop)

![](http://i.imgur.com/1DmPfmv.png)

 - Change the hotkey settings/the overlay settings (not necessary but make sure to check the key to close it)

![](http://i.imgur.com/NAlOPDs.png)
![](http://i.imgur.com/P7QCKvZ.png)

- Launch the overlay

![](http://i.imgur.com/TJ1Ws8O.png)
***

## After that you should have something like this when you switch to your game:
![](http://i.imgur.com/XQOB7BW.png)
## Common errors
- If your game is in fullscreen mode the program can't draw the overlay so please switch it to windowed or borderless.

Try launching it with this:
```
-game hl2 -console -novid -window -noborder -w 1920 -h 1080
```
or change it in the game settings.
For old engine you can use this ahk script to make your game borderless:
```ahk
WinWait, ahk_class Valve001
IfWinExist
{
    WinSet, Style, -0xC00000 ; remove the titlebar and border(s)
    WinMove, , , 0, 0, 1920, 1080 ; move the window to 0,0 and reize it to 1024x900
}
else
{
    ExitApp
}
	
```
For everything else contact me or make an Issue here.