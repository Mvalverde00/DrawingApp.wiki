<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

Welcome to the Wiki. Here you will find technical documentation for the drawing app.

## Drawing App Overview
This is a realtime, room-based drawing app based on websockets, through Flask-SocketIO. I created this to tool to easily collaborate with friends on Math and Physics homework, despite living so far away. This app is ideal for tutoring and collaborating with others. Visit the live demo at http://138.197.113.251:8080/ (domain name pending). Features include:

- A myriad of tools to choose from, with customizable line thickness and color
- Undo and redo commands
- Panning (and soon hopefully zooming) the canvas
- Toggleable Cartesian Coordinate Grid to help draw accurate graphs
- Download canvas as an image, so you can save your work for later reference
- A built-in chat system
- Public and Private Rooms
- Anonymous user system

Many other features are currently under development, such as:
- A page-based canvas system
- Ability to moderate other users in room, including: kicking, muting, and whitelist-limitting drawing
- More tools
- Performance and bug fixes
- Many other miscellaneous things.