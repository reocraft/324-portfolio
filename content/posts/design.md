+++
date = '2026-10-26T12:00:00-05:00'
draft = false
title = 'Design'
[menus.main]
weight = 4
+++

# Design

### Required Competencies

- **Needfinding:** Identify relevant artifacts from the human-centered design process that address the following points.
  - What techniques did you employ to discover users' needs?

    I deployed an experiment where I observed by friend playing a video game of their choice. I specificially asked them things they liked as well as disliked about the game in terms of the game system, UI, difficulty, etc. I also asked what things are really inconvenient in the game of their choice, and what sort of things can help make the user experience better. On top of that, I asked if they were to start playing a new game, what things would they want in that video game, in regards to many aspects such as theme, combat system, UI, features, etc. The notes I took from my interviewing process can be found here: <https://docs.google.com/document/d/12OzvJ-TtA61MScIh85xbVVdo4DX9uUm86VDcuhxzW08/edit?usp=sharing>


  - What did you learn about users' needs from this process that you did not know beforehand?

    My friend I interviewed played Eldenring. He said that he enjoys a game where difficulty starts out relatively easy in the beginning, but becomes progressively harder as you go further in the game. He also liked the idea of getting strong items through defeating bosses, and so taking the risk of fighting bosses will allow you to get an advantage in progressing the game. Furthermore, he had a preference for skill being a more important factor than the tools/upgrades that the player can obtain in the game. The thing in regards to the UI that he especially liked is that there were essentially hot-keys that were bound to the d-pad on the controller that allowed the player to cycle through and quickly access items without opening their inventory, which is really helpful when accessing items midcombat. Also, the interviewee seemed to really enjoy combat as a core part of the game, with preference for a real time action based combat.

- **Ideation:** Identify relevant artifacts from the human-centered design process that address the following points.
  - What techniques did you use to discover solutions to users' needs?

    Each person from the team interviewed at least one person to have a broad understanding of the users' needs. Then, we created three "personas" which best describe a broad range of different users and their different needs. Our users are Semi-casual Steve, Sylvia Skillfreak, and Roguelike Roxanne. More details on them can be found via <https://github.com/grinnell-csc324-fall-2026/game/blob/main/documents/userProfiles.pdf>.
    
    The creation of these three "personas" is ultimately what helped us discover solutions to users' needs. Creating these users required us to concretize the important needs of different users, and separating them into different categories. This separation allowed us to see what strikes as a good middleground such that all users across these breadths can enjoy the game. This is what helped us find the solutins which guided us to figure out our direction of the game.
  - From ideation, what are the must have features/components/etc. of your project? Why are they must haves?

    Our idea is to create a rogue-like game, so and we all agreed that combat is a big part of the game, although deciding on whether to go for something like a deck based strategy game or going for a 2D top down real time combat was undecided at the time. (We ultimately decided to go for the latter) We also found out that progressive difficulties is a popular idea, and so is something we definitely plan to implement in our game. We also found out that a game that rewards mechanical skill is something users want, with some level of learning curve being something users would be happy to learn. Also, this is unique to roguelikes, but users wanted a system where if the user is able to finish through the entire game, then they can "replay" the game, but with higher difficulties in that run.

- **Prototyping:** Identify relevant artifacts from the human-centered design process that address the following points.
  - What design questions did your intend to answer with your prototype(s).

    Our prototype aims to give the user a taste of what the taste of our game would be like, such that users can give us feedback on what they liked as well as what things could be improved, before we actually build the game. Also, we had two different combat systems in mind, with one being a grid based combat that happens in the overworld, with the other being a card based strategy combat, where you go into a separate combat scene and you select cards to use moves to attack with. (Think of it like a turnbased combat like Pokemon) We wanted to hear which users would prefer to help us make a decision on what our direction in combat will be.
  - How did you design your prototype(s) and subsequent user studies to address these questions?

    We created our prototypes with paper and pens, stripping down our game to the core essentials. We had not fancy but basic UI, with our focus being the combat, where we created a video demo of what the combat would look like, so users can easily follow through what the combat would look like in practice. The benefit of using paper was that components are highly modular and require little time to create, but the demerit is that they would take longer to actually run the demo, and users may not know how to play the demo. Thus, we created a video demo that aims to mitigate these cons.
  - What answers to your design questions did your efforts unveil?

    It seemed that users in general preferred the grid based combat over the card based combat, which was the most important finding in the prototyping process. In creating the demo, it made us more consciously think about the UI that would make the game intuitive for users to understand, such as setting marks on the grid that shows where the enemy's attacks will land in the next turn, giving users a warning on which tiles would be safe and which wouldn't be. Due to these efforts we realized during the creation of the prototypes, users generally found it quite easy and intuitive to navigate the game.

- **Evaluation:** Identify relevant artifacts from the human-centered design process that address the following points.
  - What was the design of your user study to evaluate your artifact?

    Part of the design was to have some user play through our paper prototype with minimal assistance from us to guide them on how to play the game. This aimed to see if our UI and instructions were intuitive enough such that users can figure out how to navigate themselves through the game on their own minimal external help. Another part was showing the video demo in front of the entire class, so a greater number of users can take a look at our game, to find things they either liked or disliked, as further input to help us decide how we can improve the game before we actually build it. Students who proactively ask questions are very welcome in this process.
  - What were the results of this user study?

    We were only able to have oure game be tested by one person, but from those results, the user was able to navigate their way through the demo and figure out how to play the game, and seemed to have enjoyed the prototype, so we are happy with the result. As for presenting the video demo in front of the class, most of the classmates seemed to be happy, which implies that there were no major issues in our design. However, we received little input on how we could make it better, so that was a little bit underwhelming.
  - What were the main points of future development that you took away from this activity?

    I think the main takeaway was definitely understanding the human side of a "system". The actual program that we make is obviously really important, but the user that interacts with the program is just as important, and the prototypes allowed me to realize such importance, realizing they are a part of the system too. This helped me realize the importance of user interfaces, and visual queues in the game which can indicate a message without explicitly displaying words, such as showing a big red X in the grid where the user would take damage if they do not move out. These visual indicators that we can intuitively and instinctively understand is really important, since some of these instinctive feelings are something humans can do unconsciously, and these type-1 unconscious actions are something users are able to do with minimal effort.

### Advanced Competencies

- **User interface design:** Identify a portion of the user interface that you designed.
  - How does your design adhere to UI guidelines specific to your domain (e.g., Android design guidelines)?
  - How does your design adhere to one or more of the principles of interaction design discussed in class?
  - What alternative designs did you consider (describe at least one) and why did the current design prevail, appealing to the principles of interaction design?
- **Accessible design:** Identify a portion of the user interface that you designed.
  - How does your design adhere to one or more of the principles of accessible design?

  I have worked on being able to remap keybinds in the game, which adheres to mobility accessibility. I not only gave the player an option to change the keybind, but I even added support for primary and secondary keybinds, so there can be multiple keys associated with one action, so that it can easily cater multiple users with different motor abilities who want to play the same game without having to switch key binds every single time.

  The other thing I implemented adheres to visual accessibility and mobility accessibility. Before this change, it was very hard to know what keys you could press to do certain actions in the game without going to the settings and checking the keybinds manually. However, I now made it so the player can see the main keybinds on screen, and when the user presses that key, it highlights that key so the user can clearly see what the pressed. This helps in a visual sense where there is a visual indicator on the screen which navigates the user, but also, it makes the keybinds very clear, since it may be difficult for some players to remember all of the main keybinds if they play from time to time.

  - How did you use validation tools (if at all) to ensure that your design was accessible?
  
  Validation tools were not used to verify that the design was accessible. However, remapping keybinds, as well as giving users the option to have secondary keybinds is a standard accessibility feature that is implemented in many modern games. This article further explains the importance of being able to remap keys. https://gaming.devignlb.com/news/input-accessibility-goes-beyond-remapping

  For the visual indicator for the key binds, I have conducted a user-ran test, where all possible keys were pressed, including both primary and secondary keybinds and verified that the keys were highlighted. Also, when the keybinds were changed through the settings, the changes were indeed reflected in the visual indicator, showing the new keybinds.

