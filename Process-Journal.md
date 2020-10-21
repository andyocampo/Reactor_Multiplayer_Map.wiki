# Top down map creation (11:00pm - October 7, 2020)
After finishing all my other work for the day, I can finally begin on designing this map. Before I began designing I had already thought of a bottomless pit, or a death pit being stationed straight in the middle of the map. This idea reminded me of nuclear reactors, and while the map is not underwater, it has a similar layout:

![Nuclear Reactor Image](https://cdn.discordapp.com/attachments/345436017261805581/763721980301672488/nuclear-reactor-881888-1599118259.png)

So I thought to myself, well maybe I can do something that looks like this.

## Top down map finished (5:27am - October 8, 2020)
I've been up all night now complete this and am so ready to go to bed. Here's what I came up with:

![Base](https://media.discordapp.net/attachments/345436017261805581/763721352456437780/QuakeMapBase.png?width=702&height=702)
![Top](https://media.discordapp.net/attachments/345436017261805581/763721354997530644/QuakeMapTop.png?width=702&height=702)
![Bottom](https://media.discordapp.net/attachments/345436017261805581/763721352481472512/QuakeMapBottom.png?width=702&height=702)

Alright, that's all for today.

# Grayboxing first day (7:10pm - October 11, 2020)
Went back home for the weekend so I had to move everything to my laptop and get it set up for grayboxing. Going to start some of the level now, but with the amount of work I have this week it may not come out as perfect as I would like but we'll see how it goes. As of right now, I've made a big box to be able to compile and test the map frequently and not have any leaks of the void.

![Graybox day 1](https://cdn.discordapp.com/attachments/345436017261805581/765004549084676132/unknown.png)
## 9:20pm update
Getting re-used to the trenchbroom controls and shortcuts, but everything is moving pretty smoothly. So far the thing that took the longest was trying to replicate a cylinder in the middle to be a "reactor". Using some external tools I measured a pentadecagon and created it in trenchbroom. It has a lot of triangles and vertices so hopefully, it doesn't cause too much slowing down.

![Graybox Update 1](https://cdn.discordapp.com/attachments/345436017261805581/765036156878192650/unknown.png)

## 12:30am update (October 12, 2020)
I had to scrap everything because the pentadecagon in the center caused a lot of problems with the grid and was just hard to build around in general so I decided to re-do it using a dodecagon instead, which is a lot easier to manipulate and uses a LOT fewer triangles.

![Update 2](https://media.discordapp.net/attachments/380889734769016832/765085736978350110/unknown.png?width=785&height=701)

## 3:00am update
This is probably all I'm doing for tonight, had lots of setbacks because of resizing and remeasuring issues and at one point I made a hexagon instead of an octagon like I had in my original top-down map.

![Graybox 1](https://cdn.discordapp.com/attachments/345436017261805581/765125820162768926/unknown.png)

# Grayboxing second day (4:25pm - October 13, 2020)
Finished the rest of the base floor layout and now starting to do walls. I want it so that there are several opens that allow players to see the center reactor so that players are never really safe when they are in the middle.

![Graybox day 2](https://cdn.discordapp.com/attachments/345436017261805581/765686885355749416/unknown.png)

## 11:50pm Update
I've began adding the top floor and ran into some issues with vertices and ghost collisions but was able to find a work around for them. Here's what the top floor looks like so far:

![Top Floor Graybox](https://media.discordapp.net/attachments/345436017261805581/765858412146720798/unknown.png?width=720&height=211)

Players on the top floor can aim at those on the bottom and vice versa. This will be interesting to playtest to see whether or not those on high ground have an advantage to those at the bottom.

# Grayboxing final day (4:25am - October 15, 2020)
It took a lot longer than I expected but I managed to get all the walls up and most of the ares sealed off, there's still some tweaks I will probably make here and there but as of now the graybox is looking decent. I might fix the lava a bit so its closed in but I can do that when I have more time. One thing I am a little afraid of is how the actual textures will work since this level contains really complex and unorthodox shapes.

![Graybox finish](https://media.discordapp.net/attachments/345436017261805581/766267912042053652/unknown.png?width=1030&height=701)

Also, here's a [video walkthrough](https://youtu.be/0pw0EXH3CGE) of the map.

# Playtesting (7:00pm - October 15, 2020)
Today we did some playtesting and I got some really good feedback. The first thing I noticed was that the map was really, really big for a 4 player deathmatch map. Compared to the other maps we tested today, this map had the smallest amount of kills. That might be in part because it was sort of hard to find others.

I'll be breaking apart some of the data I got from the playtests.

**First, asking which areas felt most fun and strategic:**

_"Inside the buildings was the best area for cover"_

_"The top, the middle, and the side rooms"_

_"The middle part of the map and the side rooms on the first floor felt more fun"_

It was a little interesting to me seeing how everyone found the side rooms strategic/fun places. They were mostly places to connect sections but I think it makes sense as they are some of the more open areas. I'm also glad they found the middle/top fun.

**Second, asking which areas felt least fun or places you went to less:**

_"I didn't get to see the basement area and i'm partly sad about it. but it's still a good map"_

_"I didn't know about the tunnels until, the end, maybe if u put a spawn point down there people would notice them easier"_

_"The stairs confused me a little but and some little rooms on the second floor"_

I think this was some of the best feedback as I hadn't put a spawn point in the tunnels and no one had been to them or knew about them until I mentioned it maybe last minute while playtesting. I will definitely be adding a spawn point down there and see how that changes things.

**Third, asking what they thought on the size of the map:**

_"this was nicely sized, large enough to hide for a small bit and catch yourself, but small enough to 360 no scope from the top level."_

_"Overall I thought it was big in a good way. Maybe the side rooms could be shrunk a bit, and/or remove the tunnels"_

_"The map size is good but it can sometimes get hard to find people with only 4 players"_

I was actually surprised they thought the sizing was fine as I felt so lost in the huge map. I think the third response is somewhat how I feel about it as well. Removing the tunnels could be an option as well but I want to get some more playtesting feedback with a spawnpoint down there.

**Data visualizations**

![Overall Enjoyment](https://cdn.discordapp.com/attachments/345436017261805581/768589857207222292/unknown.png)

This is the overall enjoyment the testers had with the map, I'm glad that the numbers are relatively high.

![Difficulty Learning Layout](https://media.discordapp.net/attachments/345436017261805581/768589887808733194/unknown.png)

This chart is one I want to think about as I think the layout is pretty big and therefore can be confusing, I think adding some more notable landmarks and other things can help players figure out where they are exactly.

![Difficulty Finding Players](https://media.discordapp.net/attachments/345436017261805581/768589904299950080/unknown.png)

This one surprised me as I really had some difficulty finding players when playing the map. I didn't expect the numbers to be this low but I still feel that it can be improved.

![Spawn Points](https://media.discordapp.net/attachments/345436017261805581/768589926551257118/unknown.png)

Now I'm not completely sure if player 3 genuinely had a rough time when spawning or if the accidentally chose the highest value, but the other two seemed to think the spawn points were relatively safe, which is good to know. I'll probably move around spawn points to see if I can make them safer.

There was other data for pickups but I didn't include those as at the time of playtesting there were no pickups in the map.