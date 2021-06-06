# Robot Photographer Design Doc
## MVP
The player controls a bipedal robot with an integrated camera. The player maneuvers the robot through a miniature open world and takes photographs of objects in the scene. 

The photographs contain data about the objects they depict—i.e., the game recognizes what the player has photographed.

## Concepts
### End of the World
The world is ending in one hour, and the player must preserve memories of their world by photographing people, places, and objects. These photos will be loaded onto a time capsule and blasted into space. Unfortunately, the player's camera only has so much disk space, so they can't capture everything.

With only ten photo slots and one hour till doomsday, how will you choose to preserve your world? What story will your photographs tell?

**Pros**
1. Small scope
2. Player is intrinsically motivated
3. Emotionally impactful
4. Player is able to express their values in a short amount of time by deciding for themselves what approach to take. Taxonomical? Sentimental? Something else?

**Cons**
1. Some player types will find lack of clear objectives or win condition frustrating
2. Combined pressure of time limit and limited photo slots may be stressful

### End of the World Variant: NPCs provide objectives
Same as above, but the player's camera can physically preserve the subjects of photographs, saving them from annihilation. The inhabitants of the world have their own opinions about what the player should choose to preserve: for example, Pastor Bean wants the church protected.

_Stretch Goal:_ At the end of the game, the player sees the world that they've created by choosing what to preserve. This could be playable, a cinematic, or text-only. Perhaps the impact is tremendous; having chosen to preserve one animal and not its natural predator, the world has a surplus of the animal.

**Pros**
1. More direction for player types who desire it
2. Higher stakes

**Cons**
1. NPC requests and higher stakes create extrinsic motivation/pressure on the player, constraining player's opportunity to express their values
2. Players will likely feel bad due to not being able to please everyone
3. Epilogue may be out-of-scope

### Paparazzi Robot
In the player's small town, every day is the same. In real-world time, an in-game day lasts about fifteen minutes. The player is taking photos for this month's local tabloid/newspaper, requiring them to be in certain places at certain times in order to take photos. For example, the player must be at the diner at 8am to snap a photo of Pastor Bean enjoying his morning cup of coffee. Photo assignments are handed out by the magazine/newspaper's editor-in-chief.

If the player fails to take a photo on a given day, it's no big deal because they can just go to bed and try again the next day. The player achieves mastery by internalizing the townsfolk's routines and figuring out how to quickly get from one place to another.

_Stretch Goal:_ In some cases, the player must take actions to arrange for subjects to be in a shot together. For example, distributing invitations to Sally's birthday party in order to get a shot of Sally, Juan, and Armand together.

**Pros**
1. Lighter tone, arguably "cozier"
2. Clear objectives and challenge (other ideas lack any real element of challenge)
3. More meaningful NPC interaction
4. No overarching time pressure

**Cons**
1. Higher scope, requires more NPCs with individual routines
2. Making navigation challenging and satisfying increases scope for level design and movement

### Paparazzi Robo Variant: Real-World Time
In this variant, in-game time reflects real-world time, requiring the player to log in at certain points throughout the day to capture photos.

**Pros**
1. Unique, charming

**Cons**
1. Extending NPC routines to account for 24 hours rather than 15 minutes makes artificiality more apparent (unless we add in more variety which is likely out-of-scope)
2. Requires significant player investment

## Themes
### Miniature Forest
The player is a miniature robot, small enough that leaves and blades of grass are huge and trees are unfathomably gigantic. NPCs are various cute bugs. The bugs either behave as bugs in real life do, or they are anthropomorphized and have personalities, occupations, and outfits. Either the bugs created the robot, or humans created the robot to document bugs.

## Concluding Thoughts
Personally I'm leaning toward the Paparazzi Robot concept with the Miniature Forest theme. I like the idea of the robot taking photos for a monthly newspaper/tabloid that the bugs produce about their own little community. If we go this route and our bug character models are cute enough, I think it's worth considering making the player character a little "Shutterbug" rather than a robot.