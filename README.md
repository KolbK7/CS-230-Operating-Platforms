# CS 230 Operating Platforms

**Southern New Hampshire University — Computer Science Portfolio**

## Project Overview

The Gaming Room was a client of Creative Technology Solutions (CTS) that wanted to expand its existing Android game, *Draw It or Lose It*, to additional operating platforms. The game involves teams competing to identify images as they are gradually displayed. The client needed a distributed, web-based application that could support multiple games, teams, and players while maintaining unique identifiers, reliable performance, and secure user access.

## Reflection

### What did I do particularly well in developing this documentation?

I think one of my strengths was organizing the technical information in a way that would be understandable to both the client and the development team. I evaluated Linux, Windows, macOS, and mobile platforms, considering their advantages, limitations, licensing costs, and development requirements. I also explained why Linux would be a practical server platform for the application. My instructor's feedback on Projects One and Two reinforced that my documentation was clear, thorough, and well organized.

### What about working through a design document did I find helpful when developing the code?

Developing the software design document helped me understand the application's requirements before implementing its functionality. Creating the UML diagram allowed me to visualize how classes such as GameService, Game, Team, Player, and Entity relate to one another. It also helped me understand where the Singleton and Iterator design patterns would be useful. Having that structure established made the coding process more manageable because I could see how the different components were supposed to interact.

### If I could revise one part of my work, what would I improve?

I would expand the distributed systems portion of the design to include more detailed strategies for handling unexpected network interruptions and server failures. Although I addressed scalability and fault tolerance, I think adding specific recovery procedures, monitoring requirements, and diagrams showing how requests move between clients and servers would make the design more useful to a development team implementing the application.

### How did I interpret the user's needs and implement them into my software design?

I started by identifying the client's most important requirements, including cross-platform compatibility, support for multiple simultaneous games, unique game and team names, and secure access. I then connected those requirements to specific design decisions. For example, the Singleton pattern provides a single shared GameService instance within the Java application, while the Iterator pattern allows the application to search existing collections and prevent duplicate entries. I also recommended a browser-based client-server architecture so users could access the game from different operating systems without requiring entirely separate application backends. Considering user needs is important because software can be technically functional while still failing to solve the actual problem it was designed to address.

### How did I approach designing software, and what strategies would I use in the future?

My approach involved identifying requirements, comparing possible solutions, documenting the architecture, and testing the implementation. I used object-oriented design principles, UML diagrams, and established software design patterns to organize the application. For future projects, I would continue using this process while placing additional emphasis on security, scalability, and testing earlier in development. I would also use iterative development to validate assumptions and make adjustments as requirements change. This course reinforced that good software design involves more than writing functional code; it requires understanding how the application will operate, how users will interact with it, and how it can be maintained over time.

## Portfolio Artifact

The completed Software Design Document included in this repository demonstrates my ability to evaluate operating platforms, document software requirements, and recommend an architecture for a distributed application.
