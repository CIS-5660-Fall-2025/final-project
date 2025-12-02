# Final Project!

## Design Doc

### Introduction
- After learning how to procedurally build a house in Houdini in my previous homework project, I began thinking about generating other structures procedurally. I considered what types of things can be procedurally generated and what kind of scene would best showcase procedurally built structures. This led me to the idea of procedurally generating a city.

### Goal
- The goal is to procedurally generate a city using Houdini.

### Inspiration/reference:
- Pictures:
    - ![Cities Skyline online sample](./Cities-Skylines-sample.jpg)
    - ![map sample](./map-sample.png)
- Videos:
    - [Procedural City](https://www.youtube.com/watch?v=xRqlCYz4I6I)
    - [City Generator](https://www.youtube.com/watch?v=ligKs9aXKsA)

### Specification:
- Procedurally generate layout of the city.
- Generate roads and buildings based on the layout.
- Optional: other urban features like grass and trees, people and cars

### Techniques:
- Houdini (the software to use)
- Noise functions and other toolbox functions
- Other procedural tools, such as L-systems

### Design:
- `generation engine` $\rightarrow$ `city's layout` $\downarrow$
- `components of roads and buildings` $\longrightarrow$ `procedurally generated city`

### Timeline:
- Week 1: Prepare materials and components, such as basic building models and road systems. Create a simple demo to explore combinations of different road layouts and buildings.
- Week 2: Develop the procedural generation engine for basic structures.
- Week 3: Refine the city generation by adding roads and buildings. Test and optimize the engine.
- Week 4: Finalize the project, addressing any remaining issues and removing unfinished elements.

## Milestone #1 (11/12)

Progress:

* Components are partially done. This is not totally done as I fail to figure out what are the components that I'm going to put into my city.

    After asking Adam for suggestions today (Wednesday, 11/12), I'm now somehow more clear and plan to make different block structures (with each one pretty simple) and then procedurally replace the white boxes and road models with those new structures.

* Procedural generator is basically working well. As the roads and boxes may generate on the grid dynamically now.

Here's the example output of my current procedural city generator.

![milestone1](./Milestone1.png)

## Milestone #2 or 3 (11/24)

Progress:

* Basic components are mostly done, coloring are in progress. The whole generator is mostly done.

    As suggested by Professor Rachel, more different types of structures should be added, and the buildings should have some kinds of random heights if possible. So these are the final goals I'm trying to accomplish before final submission.

* In progress generator (click to see demo video):

    [![milestone2](./Milestone2.png)](https://drive.google.com/file/d/1rmhWqaHGfh11qDIfBGuMA3ZY-csSYwmD/view?usp=drive_link)

## Final submission (12/1)

Here are some pictures of my final project:

![final1](./Final1.png)

![final2](./Final2.png)

![final3](./Final3.png)

![final4](./Final4.png)

![final5](./Final5.png)

* Overall, my project has been progressing well. I’ve been completing it step by step, week by week. Thanks to the feedback and suggestions I’ve received along the way, I’ve been able to refine and improve my generator each time I present it to others.

* At the beginning, I set several goals for myself. For instance, I wanted the generator to create a connected roadmap and include a mix of large and small structures within the city. Now, I’m really happy to see that my generator can achieve that, and I’ve even been able to make the buildings vary in height depending on their location. Throughout this final project, I'm also more familiar with Houdini, and would like to develop more with this software.

* My main goal is to create a city generator that allows users to generate various types of cities by adjusting parameters like the city's width and length. Even with the same general settings, users can still get different layouts by changing the random seed. However, I feel that the randomness can still be a bit too much at times. If I continue developing this in the future, I’d like to break the city down into different functional blocks. That way, the layout will be more organized, and the generator will avoid producing truly strange, random results—unless users intentionally provide unusual parameters.

[link to presentation slides](https://docs.google.com/presentation/d/1nZNIJcllmGgjVZ1Bhxvl2acZk_5uicZUQRb2bR058-M/edit?usp=sharing)