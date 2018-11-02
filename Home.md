# Drawing App Overview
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

### Technologies Used
This project is written in Python and JavaScript.  The primary library used in the development of this application was Flask, along with numerous helper Flask-Libraries for things such as connecting to a database (Flask-SQLAlchemy) or responding to requests in realtime (Flask-SocketIO).  On the JavaScript side of things, no libraries are essential to the core functionality of the whiteboard-- the entire system was built on top of the vanilla JavaScript Canvas by me.  There are some libraries which assist with the GUI, such as RaphaelJS for the colorwheel (see https://jweir.github.io/colorwheel/ ), and JQuery for interacting with the DOM in some places.