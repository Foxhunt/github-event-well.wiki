# GitHub Event Well
GitHub Events in physical space.

## Idea
Every day millions of Developers interact with GitHub to collaborate on open source software.
These Interactions create Events that can be accessed via the **[GitHub REST API](https://developer.github.com/v3/)** or **[GraphQL API](https://developer.github.com/v4/)**.

Traditionally these Events are presented to the User in a linear fashion.
Think of Timelines or News feeds or just Event lists, with Initiators and Origins in chronological order.
Endless Lists of Information.

In this Application we stick to chronological order but ditch the concept of linearity, in favor of a more physical interaction.

## Presentation
The User is presented with a two dimensional space where Events bubble to the top and fall back down.
The Events origin from the bottom of the Screen and ascend until they reach the top.
From there the Event will start to descend until it leaves the Screen.
Every Event has a unique color determined by there ID, Actor and Type.
While on Screen the User can catch a single Event and inspect it.

## Behavior
When caught the event will not just stop, its momentum will bounce it back and fourth until it comes to a rest.
To inform the User about the Event he just caught a description Card will appear.

Collapsed the card shows an avatar picture and the name of the repository that emitted the event.
It can be expanded and collapsed via a toggle button on its right side
When expanded the Card also shows the users name, the time the event got triggered and the Event-type.
More information could be shown here.
When an event has changed the code of the repository it could show the number of added deleted or altered lines.
This would require more exploration in the space of user preferences.

Events can collide with each other on there way up or down, this gives them the appearance of real physical object.

## Components

### Event

### Description Card