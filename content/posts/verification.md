+++
date = '2026-10-26T12:00:00-05:00'
draft = false
title = 'Verification'
[menus.main]
weight = 3
+++

# Verification

### Required Competencies

- **Testing strategies:** Identify a component of your project that you were responsible for testing.
  - According to code coverage tools, what aspects of this component are covered with tests?

    The part of our code that have testing are where there are interactions between one entity and another, such as our attacks or the loot generator. I focused on the loot generator so that will be what I will be mostly talking about. The loot generator has extensive testing, since it is one of the more complex mechanisms in our game that can lead to unpredictable behavior.
  - What kinds of tests are they?

    They are what we call GUT testing, which is just a fancy name for unit testing in Godot. In Godot, there are much less tools for advanced testing compared to web frameworks, so most of our testing will be done via GUT testing. These GUT tests aim to rn the behavior of the loot generator under many handpicked scenarios and see whether they behave the way they are supposed to, such as only item B dropping when the pool has a 0% of A and 100% of B to drop.
  - For code that is not covered by tests, why did you not cover them?

    A core part of the game mechanics that we spent implementing are things where the behavior can easily be observed with the human eye, and test playing them serves as the best way to test those, rather than making unit tests since the things that can be checked in a unit test can be checked by playing the game much more quickly. Also, since we spent a good chunk of our time making the core components tha make our game work at its barebones, it is quite hard to just isolate one thing (node and/or script), since the full scene with many nodes and scripts are often involved. Also, since there are much less tools that allow for end-to-end coverage, I believe we don't nearly have as much testing coverage in our game. An example of something we chose to not really implement unit tests are our grid based movement. Orignally, our movement was quite buggy, but we stricted the ways the player can move drastically, so that they can only move from one grid to the next, so it makes a lot more sense to observe its behavior in many scenarios in game, by actually moving the player and observing what happens, rather than writing unit tests to observe behavior. Usually, when something weird happens, it is a lot easier to understand what is going on when you can visually see the player moving in a weird manner rather than a having a unit test give us an error, so this is where it made little sense to use testing but rather test it ourselves directly in game.

- **Testing infrastructure:** Identify relevant components from your development infrastructure (IDE, build, etc.) that you use to test your project.
  - How have you automated your tests so that they both take "1-click" to run and run automatically as part of build validation.

    Once GUT testing is set up properly, we are able to press one button that runs all of the tests that are in that script, and see which tests passed or failed. Once again, here we have much less tools compared to web development that allows us to do end-to-end testing across our entire application, but this is the best we can work with for now.
  - Describe a specific occurrence in which your testing infrastructure saved you and/or your team work?

    I don't know if it necessarily saved me in the short run, but running the GUT test found that my loot generator had a bug when running in a certain setting. Currently, I have two settings, where an item that we own can be dropped or it cannot be dropped. I have it set so that the item that the player already owns cannot be dropped, so it was working just fine. However, when I ran tests for when the item that the player owns can be dropped, it caused errors. So, if I ever needed to implement the other setting down the line, I would have faced hiccups that were prevented thanks to the GUT tests. More about this issue can be found in the bug report here: https://github.com/grinnell-csc324-fall-2026/game/issues/90



### Advanced Competencies

- **Testing technologies:** Identify a portion of your test suite that utilizes advanced testing tools or techniques.
  - What advanced testing tool or technology did you employ in your code?

  The testing tool I used for advanced testing is called GdUnit4. This is a more advanced testing library that can be used for the Godot game engine and GdScript, and a test that can be done that goes beyond unit testing is the fuzz test, or fuzzing. In fuzzing, each test is ran hundreds or thousands of times with random inputs. Instead of a unit test which has an expected value which is compared to the actual value, fuzzing checks for a rule which has to be true regardless of the input given. I had a good conceptual understanding of how Fuzz testing works, but less so in the implementation side using GdUnit4, so Opus 5.5 was used to assist the implementation of the fuzz tests written in [hog_game/fuzz_tests/loot_fuzz_test.gd](https://github.com/grinnell-csc324-fall-2026/game/blob/9b7585ec17b76ff3aff3e0fb176ee34b5001a24f/hog_game/fuzz_tests/loot_fuzz_test.gd).

  - What did this tool/technology validate in your program?

  I ran the fuzz tests on the loot generator that I created because this is somewhat of a complicated system which would require testing to make sure there aren't bugs that might be hard to spot. Certain rules that must hold at all times regardless of the input was put to the test.
  For example, a rule that can be tested for my loot generator is that the loot generator should not spawn any items when the player already owns all the set of items that can be spawned from that loot generator. Another test is that currently, our loot generator always spawns 0 or 1 item, and the item is never the item that the player already owns. These rules that must always hold is checked to make sure that they are never violated.

  - How effective was it in this task?

  I think this was definitely helpful, as running fuzz tests a few thousands times is a lot easier than playing the game and recreating a specific scenario the same number of times. We already had some bugs that were caught in the unit tests, and fuzzing was implemented after all of those had been solved, so our fuzz tests didn't catch any bugs, but this definitely gave me more confidence that this is in a usable state, opposed to when I just had unit tests, since unit tests can cover only so much.

  - In what contexts did you envision yourself utilizing this tool/technology in the future?

  I definitely like the idea of having a rule that must hold true at all times, since that kind of reminds me of loop invariants that we used in CSC-301 to do proofs. Using these properties that must hold true to "prove" that something does the intended behavior shares resemblence with mathematical proofs, which are very clean and elegant.
