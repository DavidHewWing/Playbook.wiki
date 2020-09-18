## Purpose

The purpose of this page is to layout different options in how to set-up the whiteboard.

## Problem

The problem is that we know how to locate the X and Y position of the cursor. However, if we set-up the whiteboard according to screen size we will have situations where one user of a team will be placing a point outside the FOV of another user, due to the fact there the screen sizes vary.

For example, Screen A is 1000x1000 px. we place the point at 1000x, 1000y. Screen B is 800x800, and therefore we will not be able to see the point from Screen A on Screen B.

## Solutions

### Grid

One solution here to use a grid type whiteboard. This will make the use experience more restrictive, however from a code stand point is much, simpler. Something I am able to do with my expertise. 

We need to find:

1. Good library to use
2. Scalable icons that will allow for grid items to not over lap.

Using some library, I believe I'll be able to divide the screen into multiple grid cells. The user flow would look like this:

1. Click part in grid
2. Click point they want
3. Point will appear.

#### Pros

- Doable: I think I'll be able to do this, with my skillset of React. 

#### Cons
- Worse Usability

### Drag/Drop with Canvas

This is another solution. This involves many things. Drag/Drop functionality, scaling of x/y position, scaling of grid size.

We could have a fixed size canvas, but then we would have to implement a drag and drop for users with screens under the threshold.

I don't think this is doable with my skillset rn.