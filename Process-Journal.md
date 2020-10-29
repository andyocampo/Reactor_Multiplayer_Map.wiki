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

### First, asking which areas felt most fun and strategic:

_"Inside the buildings was the best area for cover"_

_"The top, the middle, and the side rooms"_

_"The middle part of the map and the side rooms on the first floor felt more fun"_

It was a little interesting to me seeing how everyone found the side rooms strategic/fun places. They were mostly places to connect sections but I think it makes sense as they are some of the more open areas. I'm also glad they found the middle/top fun.

### Second, asking which areas felt least fun or places you went to less:

_"I didn't get to see the basement area and i'm partly sad about it. but it's still a good map"_

_"I didn't know about the tunnels until, the end, maybe if u put a spawn point down there people would notice them easier"_

_"The stairs confused me a little but and some little rooms on the second floor"_

I think this was some of the best feedback as I hadn't put a spawn point in the tunnels and no one had been to them or knew about them until I mentioned it maybe last minute while playtesting. I will definitely be adding a spawn point down there and see how that changes things.

### Third, asking what they thought on the size of the map:

_"this was nicely sized, large enough to hide for a small bit and catch yourself, but small enough to 360 no scope from the top level."_

_"Overall I thought it was big in a good way. Maybe the side rooms could be shrunk a bit, and/or remove the tunnels"_

_"The map size is good but it can sometimes get hard to find people with only 4 players"_

I was actually surprised they thought the sizing was fine as I felt so lost in the huge map. I think the third response is somewhat how I feel about it as well. Removing the tunnels could be an option as well but I want to get some more playtesting feedback with a spawnpoint down there.

## Data visualizations

![Overall Enjoyment](https://cdn.discordapp.com/attachments/345436017261805581/768589857207222292/unknown.png)

This is the overall enjoyment the testers had with the map, I'm glad that the numbers are relatively high.

![Difficulty Learning Layout](https://media.discordapp.net/attachments/345436017261805581/768589887808733194/unknown.png)

This chart is one I want to think about as I think the layout is pretty big and therefore can be confusing, I think adding some more notable landmarks and other things can help players figure out where they are exactly.

![Difficulty Finding Players](https://media.discordapp.net/attachments/345436017261805581/768589904299950080/unknown.png)

This one surprised me as I really had some difficulty finding players when playing the map. I didn't expect the numbers to be this low but I still feel that it can be improved.

![Spawn Points](https://media.discordapp.net/attachments/345436017261805581/768589926551257118/unknown.png)

Now I'm not completely sure if player 3 genuinely had a rough time when spawning or if the accidentally chose the highest value, but the other two seemed to think the spawn points were relatively safe, which is good to know. I'll probably move around spawn points to see if I can make them safer.

There was other data for pickups but I didn't include those as at the time of playtesting there were no pickups in the map.

# Updating Map Based on feedback (8:00am October 21, 2020)

So I really wanted to make the map a lot smaller so the first thing I did was scale it down in its entirety. Of course, this caused a lot of issues such as brushes being mildly off grid and some geometry getting really messed up. I took some time to fix all that and then added some more contrasting textures to help differentiate each of the different elements of the map.

![Map feedback](https://cdn.discordapp.com/attachments/345436017261805581/768805564876587049/unknown.png)

# Adding More Architectural Elements (5:00am October 22, 2020)

Here's some of the architectural elements that I added to the map, some have actual gameplay purposes like ledges that allow the player to pick up items and jump around the map easier while others are simply there for aesthetics.

### Before
![Before Pillars](https://media.discordapp.net/attachments/345436017261805581/768807138851422208/unknown.png?width=720&height=483)

### After
![After Pillars](https://media.discordapp.net/attachments/345436017261805581/768807622811713566/unknown.png?width=720&height=481)

I think the pillars look a lot nicer this way and add a sense of realistic structure to them, as extra supports. I was gonna have them connect all around with another pair of the supports but for some reason it would cause visual glitches when compiling.

### Before
![Before Ledges 1](https://media.discordapp.net/attachments/345436017261805581/768807189208498206/unknown.png?width=720&height=388)

### After
![After Ledges 1](https://media.discordapp.net/attachments/345436017261805581/768807800552816640/unknown.png?width=720&height=336)

I really like this addition cause not only does it add a layer to the map, but it allows players to quickly go down to the center of the map without taking damage. It also adds an armor pickup, and when they go on the ledge, players are very vulnerable!

### Before
![Before Ledge 2](https://media.discordapp.net/attachments/345436017261805581/768807240324087838/unknown.png)

### After
![After Ledge 2](https://media.discordapp.net/attachments/345436017261805581/768807876482826280/unknown.png)

I also really like this ledge addition as it lets players go from one of the rooms to the center by jumping forward. It's also a little area to shoot at other players, but it's very open and makes the player standing on it vulnerable. One reason I implemented this ledge specifically is because during playtesting, one of the testers kept jumping on the window and shooting from on top of it, but would always fall to the lava if they moved too much. This will give them a little area to stand and shoot.

### Before
![Before Ledge 3](https://media.discordapp.net/attachments/345436017261805581/768807303050428466/unknown.png)

### After
![After Ledge 3](https://media.discordapp.net/attachments/345436017261805581/768807931465826304/unknown.png)

This is the ledge opposite of the previous ledge, and I wanted to do some symmetry with it just so it seemed more balanced, except that on this ledge you cannot make it to the center unlike the other. You can maybe make it to a ramp that connects the rooms, but not to the center.

### Before
![Before Tunnels](https://media.discordapp.net/attachments/345436017261805581/768807396712775680/unknown.png?width=720&height=477)

### After
![After Tunnels](https://media.discordapp.net/attachments/345436017261805581/768808071597522974/unknown.png?width=720&height=476)

So for these I just wanted some simple pillars just because I was feeling that the tunnels were a little too dry and I felt that this would be a decent addition just to add more variety. There are four pillars stationed around the center of the tunnel and give more cover for those trying to get some of the better items in down there.

# Playtesting 2 (7:00pm - October 22, 2020)
This time around I didn't get a full session of 4 player deathmatch because one of the testers was a little too busy fixing their map to play mine, and another one was lagging real bad that they couldn't really test and enjoy the level, but I think I narrowed down the issues that I had with the map.

Some of the feedback I got was that the tunnels didn't really add much to the level as no one would ever go there. The tester who was lagging said they avoided the central area because they would fall into the lava far too often.

### Least fun area:

_"Underground tunnel. Mostly because nobody went there. The inclusion of that really strong armor made me go there to pick it up but nobody went there."_

_"I tried to avoid the center because of all the lava."_

### Thoughts on size of map:

_"A bit too big for 4 players. If we had 6-8 players it would be better."_

_"Seemed far too large for 2-4 players."_

### Difficulty finding players (1 - easy, 10 - difficult):

![Difficulty finding players 2](https://media.discordapp.net/attachments/345436017261805581/771371240023392296/unknown.png)

Much of the data I got this week was not that different from last weeks except this specific question as last playtest most players said they had a fairly easy time finding other players but this time the players found it way more difficult, choosing 7 and 8 on a scale of 10 respectively. This may just be because of the missing tester, but it encouraged me to make the map even smaller than it was.

# Updating based on feedback Pt. 2 (2:00pm October 26, 2020)

Just a quick update, I updated the map to be a lot smaller scale and a bunch of geometry issues appeared which is not surprising considering that most of the map is off grid now but I've managed to fix the areas with broken vertices and areas leading to the void.

# Texturing (5:00pm October 27, 2020)
Started texturing and began to realize that so many of my brushes are way more off grid than I thought so everything will be a bit more complex than I had imagined it to be. This is what I have as of now:

![Texture 1](https://media.discordapp.net/attachments/345436017261805581/771343636910571550/unknown.png)

I want it to feel very metallic to keep that same nuclear reactor theme as the main component of the map. I Added borders here and there to make the change of textures feel less harsh.

# Lighting (6:30am October 29th, 2020)
I spent all day texturing yesterday and now I have been tackling lighting. I want it to be bright but not too bright. The lava sets a lot of the mood for the center area while the light pillars also provide light. I've basically finished lighting the map but I keep running into several issues where torches don't light the correct areas and are not textured. I think this has to do with the map basically being off grid but I'm no entirely sure. 

![torches broke](https://media.discordapp.net/attachments/345436017261805581/771343014710870026/unknown.png)

This is what the lighting looks like so far:

![Lighting](https://media.discordapp.net/attachments/345436017261805581/771345241696501780/unknown.png?width=1239&height=701)

### 7:00am update
I also added a skybox from dumptruck_ds and fog to make the map have more depth!

# Finished Map!!! (8:00am October 29th, 2020)
Here's a [video walkthrough](https://www.youtube.com/watch?v=l1sGD6cOrhM&feature=youtu.be) of the finished map, _Reactor_.