There is not good way to support close to tray that's acceptable for inclusion in KDocker. It's been tried, many times.

The close button on the window decoration is handled by the window manager. When clicked, it will send a close request to the window which gives the app a chance to cancel the request. You see with text editors where they ask if you want to save your work. KDocker would need to in to intercept this message and stop it from reaching the application.

There is a technology called XEmbed which allows embedding a window into another. KDocker could create a window, and put the target application inside of it. Then KDocker would be sent the close event and could decide to reject it and iconify, or let it through to the application being embedded.

There are a few issues trying to do this
1. Drag and Drop gets broken. Even using XDND we've had issues when we've tried it.
2. This doesn't work with applications that don't use the window manager window decorations. The close button on these applications is part of the app itself. There is no interception possible.

The best you can do for working around number 2 is to embed in a boarder less window then create a floating button that will be drawn over the apps close button. Which has its now set of issues.

First and foremost, just look at what happens when you move the window.

![follow the window](https://private-user-images.githubusercontent.com/8826552/359645856-08f77398-5363-4161-a34c-dfe24e1eb24e.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQyOTA3MjEsIm5iZiI6MTcyNDI5MDQyMSwicGF0aCI6Ii84ODI2NTUyLzM1OTY0NTg1Ni0wOGY3NzM5OC01MzYzLTQxNjEtYTM0Yy1kZmUyNGUxZWIyNGUuZ2lmP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgyMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MjJUMDEzMzQxWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZTM1ODFkMTJhZmE1MWRkNDM3YjhiMzlkMWU0ODM5NjUxYTYyMGMyOTAxZmVlYzBmZGE3OTc0ZTczMzVhMmYzZiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.gD7RM6QhM37GerLAA-PzFiLASAN26-ahvaC96VCsT2Y)

Second issue is where should the floating close button go. In this example it's pretty straightforward but what if the button is on the left side of the window. Or if it's further to from the side. Getting the floating close button to line up right is nearly impossible. Not to mention what about size. It's also not feasible to get the size right on every possible window that needs this.

At this point no one has been able to get it fully working and everyone who's tried has given up and considers it not possible. If you'd like to try it yourself, go right ahead and if you get it fully working please open a pull request.