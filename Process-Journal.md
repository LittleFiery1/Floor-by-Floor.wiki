# 23 April, 2020
So originally, I thought I could create a sort of sequel to the multiplayer map I made recently (seen [here](https://github.com/LittleFiery1/Maintenance-Shaft) ) where a player would climb up a series of layouts similar to the layouts available in "Maintenance Shaft" (though expanded upon in comparison). Even so, I've decided this would be too derivative. I would like to still hold onto the idea of climbing a tower, and each floor will probably take a small amount of inspiration from the Maintenance Shaft layouts. I also want a surreal element, perhaps achieved through "misplaced" used of the skybox texture or through what the player sees out the window. For now, I'm going to consider how each floor will look.

# 23 April, 2020 (later)
The top-down maps of the stage are complete, and can be found [here](https://github.com/LittleFiery1/Floor-by-Floor/wiki/2d-Top-Down-maps), along with more information.

# 30 April, 2020
Had a lot of issues of the greybox, and it was down to one thing; it was too damn big. This created two issues; the game design problem where it would take forever to both furnish and play through; and the technical issue, where I discovered that if the player walks too far in a certain direction, the camera wraps back to the other side, though the collider is apparently unaffected. There was a simple fix for it, that being Trenchbroom's scaling tool. I shrunk it by about half, and surprisingly nothing has broken. That I've seen. Also, I had to break away from my top-down map in the case of the office, as seen here:
![alt-text](https://github.com/LittleFiery1/Floor-by-Floor/blob/master/SP_Greybox_04.png)

The rest of the images featuring how the greybox looks can be found [here](https://github.com/LittleFiery1/Floor-by-Floor/wiki/Greybox-Progress).
Plus, a video that goes a little more into how the stage works can be found [here](https://youtu.be/0oBZZwZ4F4o).

# 8 May, 2020
Spread this message far and wide to other new Quake level designers: Do NOT have doors touching in their default position under any circumstances.

Other than that, things are starting to feel a bit more complicated now that I've added enemies into this stage. Testing has somewhat forced me to reconsider how I'll lay out the stages. For instance, I've reduced the number of the demons in the sacrificial chamber room.

More extreme changes may lie ahead in the future, to be honest. For instance, on the Office floor, when the elevator reaches the top, almost every single knight is alerted to the player's presence at once. Given the layout, that means that there's a chance they can all find their way around to the elevator area, meaning the player might be corned by all of them rather than facing them gradually. If shuffling them around or reducing their numbers doesn't do the trick, I may end up altering the layout to be more circular, so that the player can at least back away from then constantly rather than hitting a wall at the very start. It may be for the best, anyway.

The biggest sticking point when I was testing the stage was the final floor. What happened (after being stuck with broken doors for a solid hour or so) was that enemies on the outside would get stuck on the geometry, since it's all angular. So to rectify this, I placed all of them on top of the walls instead of the outside, so they would land on flat terrain. But then came more issues. For one thing, placing the demons on top of the wall prevented it from moving (again). Then there was the matter of the room being too big (look at this and imagine enemies being on the very edge:) ![alt-text](https://github.com/LittleFiery1/Floor-by-Floor/blob/master/SP_Greybox_04.png)

I tried setting them to trigger when the doors go down, but then the knights would all be alerted at once when the zombies were alerted, and they'd run a mile to try to attack me, and the demons to the left wouldn't see me unless I got too close anyway, etc. 

Given all of this, the two changes I'm going to make is A) bring the walls much closer to the player, and B) scatter enemies all over the place instead of placing them outside the wall. That will make a much better stage, as instead of facing a swarm the challenge will be to reach the exit without getting killed.
[Here's](https://youtu.be/Un5GyPfFbWw) a recording of the stage in it's current state.

# May 14, 2020
Okay, so first off, turns out there are some instances when you want doors touching. Like if you have one door made of two door entities that split apart, you would want them touching so they would activate at the same time.

As for the map, I've given it textures and lighting. Possibly "alpha" textures and lighting, as if I continue this map a lot of it is subject to change. One huge mistep I made was not focusing on the setting. The office area is the prime example of this:
![alt-text](https://github.com/LittleFiery1/Floor-by-Floor/blob/master/SP_Textured_03.png)

Notice how it doesn't really look like an office. Sure, that's not exactly a thing in the original Quake, but even so, I could have created PC's with some of the computer-y textures, or at least selected not-so-medieval textures. At the time I thought going with stone and old wood would match what I'd picked for the sewers, forgetting that sewers were often made of stone and concrete anyway. I also did not consider the implication of using the futuristic sliding door in this setting either, as that just clashes with the rest of it:
![alt-text](https://github.com/LittleFiery1/Floor-by-Floor/blob/master/SP_Textured_02.png)

It's back there in the dark, see it?

As for the lighting, I'm mixed on how it is. On one hand, a lot of the areas are lit without any visible light sources. I preferred placing the light entity in the center of corridors, where torches wouldn't really look proper to sit. Also, the sunlight on the exterior doesn't cast many shadows on the hilly terrain. Perhaps I could have increased the angle.

On the other hand, a spontaneous decision that I really liked was having the ceiling in a lot of these rooms be impossible to see, obscured by the dark. That, I feel, fits into the theme of the stage, where the player is tasked with ascending despite not really being able to see the top. Also, I like certain areas being obscured by darkness (though I tried to keep enemies as visible as possible on the given path). I probably didn't hit that right balance, but it's a start.

Overall, despite my complaints, I'm kinda proud of what I've made in this time limit. As I said, I'm considering moving forward with this during summer, but there are other things I'd like to do.

[Here's](https://github.com/LittleFiery1/Floor-by-Floor/wiki/Textured-Map) the rest of the screenshots for the textured areas.

And [here's](https://youtu.be/4jJYKzoNr0E) a link to the Youtube video if you want a more off-the-cuff version of this.

# 28 May, 2020
I've decided to keep this up for a bit over summer. Although updates will certainly be less frequent. Also, videos won't be happening again unless major changes occur all at once. They take forever to upload I swear. Same goes for a fully VIS'd stage. I don't know if larger stages typically take this long or if it's because of how the landscape is set up. 

The recent push is mainly changing the lighting to be more diagetic. I went for more modern lighting for most of it, fluorescent lights and whatnot. I also messed around with the lighting; it turned out I'd mislabeled the parameter that would get lighting working properly. So now there are shadows across the landscape. They look a little splotchy on the outside, so I may look into ways to alleviate that. Smooth lighting doesn't help all that much, but ericw's compiler may have some tricks I don't know about.

Good night then :)

# 15 May, 2021
So I was looking for Trenchbroom on my PC and in the process realized I hadn't left a final update for this. To put it short, I fell off the project over the course of last summer. The hiatus was made much longer by the upcoming senior year of college. All I'm here to say is that this project is basically discontinued. But I hope that if someone for some reason find this, they enjoy the map :)

# 22 July, 2021
Well this is embarrassing. I was going through some of the files here, and I discovered that the level in the repository was missing some of the details of the level saved elsewhere on my hard drive. I just pushed that version right now, so it should be up to date.
[Here's](https://github.com/LittleFiery1/Floor-by-Floor/wiki/Details) screenshots capturing details added, some of which you may or may not have already seen.