+++
date = '2026-10-26T11:07:32-05:00'
draft = false
title = 'Development'
[menus.main]
weight = 2
+++

# Development

### Required Competencies

- **Medium-scale abstraction:** Choose a part of the project that you (co-)wrote that employs medium-scale abstraction.
  - What functionality does your code sample abstract away?

    The functionality that I made is that I made generic attacks. This allows us to make a lot of new attacks very easily without touching any lines of code, thereby making it really easy and fast to create a large number of attacks in the game for the player, as well as for the enemy.
  - How does it mechanical achieve abstraction?

    The abstraction was achieved by creating a "resource" which sort of serves as a template for other attacks. By using these "resources", we are able to create .tres files, and inside of Godot, we are able to set parameters for the attack such as the damage, action cost, etc. that affect the status of the attack. This makes it very easy to create a large amount of new attacks, and we can make sure that the way each attack functions internally is consistent across all attacks, making the game more maintainable. This allows us to create new attacks easily without writing any lines of code, resulting in the abstraction.

    Source: [hog_game/Attacks/attack_resource.gd, lines 28–55](https://github.com/grinnell-csc324-fall-2026/game/blob/468668c6d1b9a0e48685b872a7a33a57c554832f/hog_game/Attacks/attack_resource.gd#L28-L55)

    ![The Attack resource script: class_name Attack extends Resource, with exported fields for display_name, damage, action_cost, pattern, min_range, max_range, and afterfx](attack_code.png)
  - What purpose does this abstraction serve in your larger program?

    Each enemy and the player needs its unique set of attacks, and if we had to manually write code to create an attack for all of them, that would be very time consuming and can potentially cause many bugs which are going to be hard to track down. Thus, since all attacks serve the basic purpose of doing damage to another entity, it would make a lot of sense to make a template for it so that we can easily create many attacks for these players and enemies. 
    
    For example, we have our hog_kick attack, which we made by creating a hog_kick.tres file, using our attack resource. Once that was done, all we have to do is fill in some fields through the Godot interface, such as the Attack name, damage, action cost, and the range of the attack. We may also optionally add sprites for the effect of the attack, which we have done in this specific case, with the red splatter looking sprite (which according to Ella isn't blood apparently?).

    ![The hog_kick.tres attack in Godot's Inspector: Display Name "Hog Kick", Damage 5, Action Cost 1, Min and Max Range 0, Description "Hog kick!!!", and a red splatter attack icon](hog_kick.png)

    To create a new attack using the resource, all we need to do is to first create a resource and give it the name you want, and then drag and drop the attack_resource.gd file into the Script field inside of the resource. Then, the fields that were created in the attack resource such as the damage, cost, sprites, etc. will show up, and we can fill them in accordingly in the Godot editor.

- **Medium-scale architecture:** Choose one of the components of your project that you (co-)designed according to its architecture, e.g., front-end versus back-end.
  - What architectural pattern does your program employ?

    Our program employs a mostly front-end focused application, given that it is a single-player video game, but with a tertiary back-end to complement it, with our main use of the backend being to show a leaderboard of a certain metric that the users can compare with other users. The front-end is where we actually have our game client being ran, where all of the code here is made and programmed inside of Godot.
  - What components result from this pattern in your program?

    Everything is basically contained inside of Godot, and the components that we have are a lot of nodes which are comparable to classes in OOP languages or other game engines. Each scene is a node, each character class is a node, the characterBody2D inside of the charcter is a sub-node inside of the node, etc.
  - What technologies and/or libraries make-up each of the components?

    The front-end uses Godot and its nodes, which can have scripts attached onto them, and these scripts use the gdscript language, which have a python like syntax. The back-end is quite standard, using nodejs with express. The back-end will be connected to a database like supabase so that any user will be able to fetch and see the leaderboard in a given time.

### Advanced Competencies

- **Domain-specific architecture:** Identify a portion of your codebase that you worked on that exemplifies domain-specific architecture.
  - What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?

    I created a random loot generator inside of our game. Our application is a rogue-like game, and a core part of a rogue-like is collecting loot so that the player can get upgrades and become stronger so that it can face stronger opposition that comes their way. The randomness allows for the game to not feel one-dimensional, by having the same upgrades appear every single time, which can allow players to come up with very specific strategies to beat the game optimally, which can be a bit uninteresting.
  - What domain-specific/technology-specific problem does your architectural choices solve?

    This then adds more spice in the loot that the player can pick up in each run, so that each run feels unique and special, and so that it doesn't feel like the player is playing the exact same game every single time.
  - How does your solution solve these issues?

    We randomly pick an item out of a pool that an item could be dropped, and so that we get a different item by chance each time, so that the player will have different strengths and weaknesses. This will then require the player to come up with different strategies on beating the game each time, since their playstyle will need to cater to the strengths that the player has obtained. We are also planning on having different "classes" that the player can take, and this can also affect the loot that is dropped.

    Below shows more details about the implementation of the loot generating algorithm.
    The loot generator basically works where we have a loot pool that is stored inside of a resource file (.tres), and in there contains the list of items as well as the "weights" associated with that item. This weight will then dictate the likelihood that a given item will be dropped. For example, if item A had a weight of 2 and item B had a weight of 3, then there is a 40% chance that item A will be dropped, and a 60% chance that item B will be dropped. More specifically, we will add up all the weights, call it SUM, and the random number generator will generate a number in the range [0, SUM), where 0 is inclusive and SUM is exclusive. Then, for this case, if a number in the range [0, 2), which would be 0 or 1, then item A would be dropped, and if we get a value in the range [2, 5), then item B would be dropped. SUM is 5 in this case, so it matches up with the range of values the random number generator will produce. If a player already possesses an item that is in the loot pool, then we will basically mark that as an item that needs to be removed, so it will not be included in the process of summing up weights and picking an item using the number generated by the sum of weights.

- **Security:** Run a threat model analysis on your project.
  - What is the "surface area" of your project, i.e., what are the potential points of interaction that users have with the system?
  - What are the possible threats against your project? State these threats in terms of actors/actions/attacks/assets/objectives?
  - Triage each threat, describing how you will handle the threat in your project (if any).
