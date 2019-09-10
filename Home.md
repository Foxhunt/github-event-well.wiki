# GitHub Event Well
GitHub Events in physical space.

## Idea
Every day millions of Developers interact with GitHub to collaborate on open source software.
These Interactions create Events that can be accessed via the **[GitHub REST API](https://developer.github.com/v3/)** or **[GraphQL API](https://developer.github.com/v4/)**.

Traditionally these Events are presented to the User in a linear fashion.
Think of Timelines or Newsfeeds that list Events, there Initiators and there Origin in chronological order.
Endless Lists of Information.

In this Application we stick to chronological order but ditch the concept of linearity, in favor of a different User Experience.

## Presentation
The User is presented with a two dimensional physic space that is being inhabited by Events.
The Events origin from the bottom of the Screen and travel atop until they reach the top. From there the Event-Icons will start to fall and leave the Screen again. While on Screen the User can catch a single Event and inspect it.

When caught the Event will be pinned to its current position and a description Card will appear. The Card can be expanded and collapsed via a toggle button on its right side.

In its collapsed state the card only shows the avatar picture of the user who triggered the event and the name of the repository that emitted the event. When expanded the Card also shows the users name, the time the event got triggered and the Event-type.
* more Icons
* less text
* physical appearance
* haptic
* momentum

## Components