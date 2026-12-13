+++
date = '2026-10-26T12:00:00-05:00'
draft = false
title = 'Engineering'
[menus.main]
weight = 5
+++

# Engineering

### Required Competencies

- **Infrastructure:**
  - What development tools did you use through process to help write code and automate the build/deployment process?

    The Godot editor and GDScript was one that we definitely used a lot throughout this process. If we used something more barebones like Love2D, doing things like creating a scene would be a lot harder since we have to build everything from the ground up, but using Godot allowed us to take advantage of its nodes that allow us to create new scenes, CharacterBody2D, or other things that would be important in a video game. Furthermore, git and github was a huge part of this project given that we have to work as a group. Previously, I had mostly only used very basic features of git, such as git add, git commit, git push, and git pull. However, in this group project, we started using git alongside github in a more professional manner, by creating branches whenever someone was to work on something to make a change, and used pull requests that must be approved by other people before they can be merged into main. This felt tedious initially, but feels quite natural to do now, and I can definitely see many merits in doing this, and I now understand why it is so essential to allow for parallel asynchronous work amongst multiple people, as well as finally putting them all together. Furthermore, I use the GutTesting library, where Gut stands for Godot Unit Testing, and it allows us to perform unit tests like with other languages and frameworks but in Godot. They help test how certain functions work and see if we get our expected behavior.
  - What is one specific problem (e.g., debugging and issue) that you encountered while writing code and how did your tools help or hinder your ability to address that problem?

    In a loot generator, we should think about the player being able to pick up an item they already own or not, and so we wanted to test how they would behave under both conditions. The actual game plans on having it such that the player cannot get loot that they already have, but when we tested the other setting, we got an error. This was due to the fact that our `roll()` function takes an `Array[PackedScene]` as our argument, but in this setting, it passes an empty array that wasn't typed as the `Array[PackedScene]` properly, resulting in our error. However, the test case did catch that.

- **Self-learning:** Identify a portion of your tech tutorial that you developed.
  - Describe the technology that the tutorial addresses and how it fits into your project.

    The tech tutorial that I worked on was for Godot. This differs to other groups where they each did a presentation on one layer of the application, such as focusing on the front-end with react, or just presenting about the database. For our application, over 90% of what we do will be strictly within Godot, so our group was responsible for explaning the Godot itself, rather than a certain part of it. This is in fact the game engine that we are working on to make our video game, and most of our work is done on the client side, so Godot takes up all of this.
  - Evaluate how useful the tool was in your work. What were its strengths and weaknesses, especially in comparison with other tools you have used.

    I have had previous experience working with a game engine like Unity, and I personally really disliked Godot in the sense that it uses GDScript as its main language, and it shares syntax similar to that of Python, and I passionately hate Python. So, I definitely didn't love GDScript, compared to C# which I was used to using in Unity. However, the good thing with Godot was that it is definitely a lot lighter to run than Unity, which is really heavy, and takes forever to open, and is mostly focused on creating a high quality 3D game, rather than the kind of game we are making, which is an entirely 2D game with relatively simple graphics. I do believe that Godot overall is somewhat simple to navigate, which I particularly enjoy, but compared to Unity, the pure number of tutorials that can be online isn't as vast, making it hard to find a tutorial for the exact thing you are trying to achieve.
  - Identify one particular sticking point to using this technology that you would want your team to know about when adopting the tool and how you resolved it.

    One issue about Godot is that by default, GDScript, the language we use is dynamically typed, and so we may run into issues where type mismatches occur that won't be caught until run-time, like you may see in Javascript. However, it is possible to write in GDScript in a way such that we get static-typing, essentially similar to upgrading to Typescript over Javascript, so such issues could be resolved. Also, if we give functions/methods we write a certain name, it can have specific behaviors that would not be achievable with any other name, which I thought was really weird and confusing. However, they were helpful when I wanted to test the behavior of a feature I had just implemented.

- **Process:**
  - What software engineering practices did your group employ to manage, distribute, and execute on their work?

    We used git with github. We made sure to create new branches whenever someone was working on implementing something new, and tried our best that the files we were touching had minimal overlap, to minimize merge conflicts. Then, when we wanted to merge our changes back onto main, we created pull requests, where 2 people had to approve, meaning that all 3 of us in the team had to have approved the changes. This mostly prevented us from having any issues when merging our progress after working on them asynchronously.
  - In your estimation, how well did your group follow through on using these processes throughout the semester?

    I think we did a very good job, by utilizing our weekly meetings as a good time to approve our pull requests and merge the changes onto main. Except for one time that I was unavailable due to attending a recruiting event in Boston, the team made sure that every single one of us approved our pull requests before merging them to main, and stayed true to our procedure we outlined in the beginning of the semester.
  - What, if anything, got in the way of integrating these process into your workflow?

    I think in a way it forced us to have more in person meetings each week outside of class, where we would be doing the bulk of these, since when working asynchronously and texting each other, it is hard to get immediate feedback and things won't operate as smoothly compared to meeting in person and asking our group mates to look at the pull request I just made.

- **Collaboration:** Identify four different instances where you participated in collaborative work with your team as identified by specific commits, pull requests, and/or issue numbers on Github. These instances should not simply be "committing code" but situations that required back and forth with your peers, e.g., a substantial bug or a code review. You should have one instance each of (1) filing and/or resolving a bug, (2) filing a pull request, and (3) performing a code review of a pull request.

**Instance 1 ([PR #33](https://github.com/grinnell-csc324-fall-2026/game/pull/33)):**
  - Identify the work you did in each of these instances.

    This is when we had a movable player in the game, but the movement was very fluid, and it had unpredictable behavior when interacting with objects with hitboxes. I was working to try to fix the movement system.
  - Describe the difficulties that necessitated communication with your peers in each instance.

    There's obviously the technical part of fixing an issue, but there's also the human side when dealing with issues like this, especially for something like movement, which is a core part of the game. After discussing with my group mates in person, I suggested that we implement a more rigid movement that snaps onto the closest grid in the direction that you are moving towards. I believed this would fix our issues where hitbox collisions were very inconsistent and unpredictable, where if you were hitting the object diagonally, you were able to get a lot closer to the object than when you are moving in cardinal directions. Also, with fluid movement, with the way if, else if worked, certain keys had priority over other keys, which made the feel of the game quite weird. Then, the next time, I came back with the fix, but it turns out that what Cora was working on required the movement be working properly, so she had implemented her own fix as well. This caused some trouble when we had to merge our changes back to main, where we had duplicate movement fixes which broke our movement intially. So, we had to delete one of the implementation and that solved our issue.
  - Did you encounter any difficulties in collaboration with team during these instances? If so, how did you resolve those difficulties?

    When the group was merging our changes from our branch back into main, we didn't thoroughly check our pull requests enough, and ended up merging our changes, accepting all the changes when we had merge conflicts. There, we weren't actually sure what had broken our movement since it was working just fine on my branch earlier. Then, after doing discussions with the group, I finally heard from Cora that she needed working movement to work on her part of code, so she had implemented her own movement fix alongside mine. Since we accepted both changes, we basically had double working movement which when together, didn't work out so nicely. Once we came to that realization, we went to delete one implementation and got it working again, but if the merging was done asynchronously and not in person, I think this would have given us a lot more hiccups.

**Instance 2 ([PR #60](https://github.com/grinnell-csc324-fall-2026/game/pull/60)):**
  - Identify the work you did in each of these instances.

    One time, we all had some implementations that we wrote in our own branches, and we met in our weekly meeting to merge them together. Then, our game broke, where our character didn't appear in our game anymore. In this situation, I helped come up with a good solution that isn't a temporary fix, but something that will fix such issue from happening in the future, and gave a suggestion that can be used for other things as well.
  - Describe the difficulties that necessitated communication with your peers in each instance.

    Essentially, after we merged our changes back onto main, our character didn't appear at all. It's not that the character had disappeared, but we had to change the order that certain things were to be rendered, so the player had now been rendered before the scene had been rendered, so the player was hidden beneath our stage. We tried to come up with ways to reverse the order, but then that would have caused other issues, so we felt like we were kind of on a dead end. But, I remembered something, which was that when I made 2D games in Unity, I utilized the idea of a Z-axis so that certain things will be rendered above something, even though we don't actually have the dimensionality to express the Z-axis. I suggested this idea, hoping that it was a feature in Godot, and to my surprise, it was, so we were able to increase the Z-axis of the player to be higher than the scene, and that solved our problems without having to touch any lines of code. This type of issue could resurface in later points of our game, but with this in mind now, we can use the same technique to quickly solve them, and also if something new was to be rendered in the scene, we would no longer have any chances of the player hiding again once entering a new scene, which could have still happened if we tried to just mess with the ordering of the render.
  - Did you encounter any difficulties in collaboration with team during these instances? If so, how did you resolve those difficulties?

    For a solid 5 minutes or so, we felt sort of lost and wasn't sure what to do to fix the issue, so we got quiet for a few minutes, but then I came up with the idea, and we were able to quickly put that into work to make the fix, and since we were all there in person, we felt like we needed to make the fix as soon as possible, which helped solve our issue on the spot rather than leaving that for later and hoping we would figure it out some time.

**Instance 3 ([PR #58](https://github.com/grinnell-csc324-fall-2026/game/pull/58)):**
  - Identify the work you did in each of these instances.

    We faced a bug where the game suddenly stopped opening properly after mergin. I read through the issues that Godot gave us, and tried to read through the files which could be causing the issue. We then saw that on startup, the Global.player needs to be non-null, but since the player hadn't been initiated yet at that time, it was set to NULL which prevented our game from opening.
  - Describe the difficulties that necessitated communication with your peers in each instance.

    This was a bit more confusing to figure out what the issue was since when we tried to open the game, nothing showed up and we had less clues than when something behaved differently and some of the clues that Godot gave us wasn't clear enough and so we all had to read through to try to figure out the issue. It was hard to parallize this task and split it amongst each other, so we all read through it all in hopes that someone would figure it out.
  - Did you encounter any difficulties in collaboration with team during these instances? If so, how did you resolve those difficulties?

    We didn't have any issues, but it was just a bit tedious to figure out where the issue was and then creating a new branch to make the change, make a poull request, and merge onto main, because the first time, the "fix" we made didn't actually fix things, so we had to repeat the process again. We didn't have a solution, but with 3 brains working to fix an issue, it was definitely faster until we found a solution that worked and fixed our bug.

**Instance 4 ([PR #63](https://github.com/grinnell-csc324-fall-2026/game/pull/63)):**
  - Identify the work you did in each of these instances.

    I made a pull request when I created my attack template that could be used by the player or enemy that my group mates created.
  - Describe the difficulties that necessitated communication with your peers in each instance.

    Since I used a resource in Godot which I hadn't used up until this point, it was definitely not so clear how the resource worked, so I had to clearly communicate how the resource worked, and how we can use this resource to create new attacks off of it without writing lines of code.
  - Did you encounter any difficulties in collaboration with team during these instances? If so, how did you resolve those difficulties?

    My teammates were mostly used to using nodes as their way of abstraction, and same for myself leading to that point, so they were a bit confused on how they work, so we had to spend a bit of time in our meeting going over how it works, especially since my group mates had to incorporate attacks in what they were making, which were players and enemies, which obviously require attacks.

### Advanced Competencies

- **Quality:** Imagine that you were up for promotion and your case rests on the quality of your project's codebase. Provide an overall evaluation its quality.
  - In what ways does your codebase exemplify engineering excellence? Be exhaustive as possible in your analysis.
  - In what ways does it fall short? How would you addressed these issues if given more time?
