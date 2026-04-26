**# CS 230 - Operating Platforms Portfolio

## Draw It or Lose It — Software Design Document

Course: CS 230 - Operating Platforms  
Institution:** SNHU

---

## About This Project

The Gaming Room is a client that wanted to expand their Android-only game, Draw It or Lose It, into a web-based application accessible on Windows, Mac, Linux, and mobile platforms. My role was to act as a technology consultant and produce a software design document covering architecture, platform evaluation, and deployment recommendations.

The software is a multi-team, real-time drawing guessing game. Teams compete across four timed rounds while stock images are rendered as clues. The design required supporting multiple concurrent game sessions, unique game and team naming, and real-time image delivery across platforms.

---

## Reflection

**What did you do particularly well in developing this documentation?**  
The platform evaluation section came out strong. Rather than giving surface-level comparisons, I addressed each platform across server-side hosting, client-side compatibility, and development tooling — including specific licensing costs and team implications. That made the analysis genuinely useful for a client making a real decision.

**What about the process of working through a design document did you find helpful when developing the code?**  
Writing out the design constraints first forced me to think through problems before writing any code. Defining the singleton and iterator patterns in the document made it clear exactly what the Java implementation needed to enforce — it removed ambiguity before I opened an IDE.

**If you could choose one part of your work to revise, what would you pick?**  
I would expand the System Architecture section with an actual architecture diagram. The written description of the three-tier architecture is accurate, but a visual showing the client, application server, database, and CDN layers communicating would communicate the design much faster to a new developer joining the project.

**How did you interpret the user's needs and implement them into your software design?**  
The client's core needs were cross-platform reach, scalability, and cost control. Every major recommendation — Linux on AWS, a responsive web front-end instead of native apps, PostgreSQL on RDS — traces back to one of those three needs. Keeping user needs central matters because a technically correct design that ignores business constraints won't get built or won't solve the actual problem.

**How did you approach designing software? What techniques or strategies would you use in the future?**  
I started with constraints before solutions — identifying what the system must do and what it must not do before choosing any technology. I used established design patterns (singleton, iterator) to solve specific, well-defined problems rather than inventing custom solutions. In the future I would also prototype the WebSocket and real-time rendering components earlier, since those were the highest-risk parts of the design and benefit most from early validation.******
