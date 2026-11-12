+++
date = '2026-10-26T10:24:56-05:00'
draft = false
title = 'Home Page'
[menus.main]
weight = 1
+++
- [Homepage](/posts/home-page/)
- [Development](/posts/development/)
- [Verification](/posts/verification/)
- [Design](/posts/design/)
- [Engineering](/posts/engineering/)

# CSC-324 Portfolio
## Reo Saito

### The Competencies

Below you can find the required content for each of the course competencies. You must have a page for each competency on your portfolio website.

Most competencies will require you to present one or more samples of your work drawn from your group project and explain them in the context of the competency. Each sample consists of:

- A statement of where the sample is located in your project, i.e., the specific repository, files, and line numbers (when applicable). You should also include relevant code snippets and/or screenshots/images in your write-up.
- A statement of your specific contributions to the sample, in particular, if the sample is drawn from group work and/or generative AI was used to build portions of the sample. You should state what parts of the sample you built yourself and what parts you relied on others (teammates or AI) to build.
- A short description (1–2 paragraphs) of how the sample demonstrates mastery of the given development competency. This description is competency-specific, guided by a set of questions you should answer in your description. Each question should be addressed in a few (2–3 sentences) in your description.

Competencies can be viewed here: <https://osera.cs.grinnell.edu/csc324/portfolios/>


Competencies:

Things I will need to write up
needfinding
ideation
prototypibng

Self learning - do more development so I can get a better sense of bug finding
Mention hitbox collisions


Things I will need to work on:
Testing
Architecture
Move playerscript? to the characterbody2d thing? So that when we add other scripts that handle player HP for example, that can be in a separate script

Use of nodes as components -> pay attention to how different nodes/componenets are used in regards of reusability and extensibility

Abstraction: instead of hardcoding everything like hardcoding different monster, have a general notion of a monster or enemy and build an infrastructure different monsters off of that
--> ECS or Inheritence
Enemy behavior, battle systems, effects people can do during game, items that are usable / equipment, abilities
the above could be hardcoded, but make a system that makes it easy to author new instances of them
Think about modularity (FOCUS ON SECOND SPRINT)