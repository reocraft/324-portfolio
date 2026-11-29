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
  
  - How does it mechanical achieve abstraction?
  - What purpose does this abstraction serve in your larger program?
- **Medium-scale architecture:** Choose one of the components of your project that you (co-)designed according to its architecture, e.g., front-end versus back-end.
  - What architectural pattern does your program employ?
  - What components result from this pattern in your program?
  - What technologies and/or libraries make-up each of the components?

### Advanced Competencies

- **Domain-specific architecture:** Identify a portion of your codebase that you worked on that exemplifies domain-specific architecture.
  - What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?
  - What domain-specific/technology-specific problem does your architectural choices solve?
  - How does your solution solve these issues?
- **Security:** Run a threat model analysis on your project.
  - What is the "surface area" of your project, i.e., what are the potential points of interaction that users have with the system?
  - What are the possible threats against your project? State these threats in terms of actors/actions/attacks/assets/objectives?
  - Triage each threat, describing how you will handle the threat in your project (if any).



**Ideas for what to write**
- *Abstractions*
  - Isolation of functions using nodes
  - Ex. All player movement is controlled inside of the player node, and so the implementation of updating vector positions aren't something the other nodes will need to consider
  - tilemaps
  - import a big sprite that has many 16x16 tiles, and use that as building blocks to make the map, without having to design each map individually by hand.
- *Architecture*
  - Backend
  - Connecting Godot frontend with ExpressJS and SQLite DB
  - this isn't the primary part of the game, but allows us to store things like global leaderboards