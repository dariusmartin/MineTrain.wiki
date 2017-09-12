<a href="https://github.com/Slaymd/MineTrain/wiki"><img width="100px" src="https://i.goopics.net/Y8XqZ.png" alt="Logo"/></a>

# Creating your own public transit network

## Imagine it!

Suppose your goal is to create 2 light-rail lines with 3 stations following this example map:

<img src="https://i.goopics.net/AdZ4A.png" alt="Example lightrail map"/>

## Build it!

Now your network is drawed, you need to build it: Stations, tunnels, tracks...

If you need inspiration I created for you some [station examples here](https://github.com/Slaymd/MineTrain/wiki/Design#station-designs).

## MineTrain it!

This part is the fastest, you just need to follow the **ingame step-by-step editor**! 
> No redstone, no config, no code. - MineTrain slogan

### Create your lines.

First - following our example -, you need to make _two lines_. 
Start the line editor by that command:

`/mtn create line`

and follow the instructions:
* Line type: _tramway_
* Line name: _&9Line 1_ (you can completely personalize colors)
* (optional) Line acronym: _&9L1_

Repeat that for all lines you need to create. 😛 

### Create your stations.

Now your lines are created, you need to make - following our example - _three stations_.

⚠️ Make sure your stations have 2 tracks stops, and a spot to set the "minecart call" button. Here an illustration: 

<img src="https://i.goopics.net/7Xd3J.png" alt="station schema" width="510px"/>

After, type this command:

`/mtn create station`

and follow the instructions:
* Station name: _City Hall_
* Minecart launcher(s) / Terminus:
    * Station track (where the minecart will be stopped)
    * Direction track (where the minecart will be launched / if it's a terminus, click on the station track [detector rail])
    * Line: _Line 1_
* Minecart call button(s) (a button will be placed, dont place it before)

Repeat that for all stations you need to create. :wink: 

***

Station creation video demo:

[![Station creation demo](https://img.youtube.com/vi/C-loL7AA7Kw/0.jpg)](https://www.youtube.com/watch?v=C-loL7AA7Kw "Station creation demo")