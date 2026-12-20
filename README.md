# CS-230-Final-Project
Software Design Document for my Operating Platforms Class

# Draw It or Lose It — Software Architecture & Design Reflection

**Client:** The Gaming Room  
**Course:** CS 230 — Operating Platforms  
**Role:** Technology Consultant, Creative Technology Solutions (CTS)

---

## 1. Client & Software Requirements
**The Gaming Room** is a game company offering *Draw It or Lose It*—a multiplayer team guessing game where stock drawings are revealed over 60 seconds—previously available only as an Android app. They asked for the design of a **cross-platform, web-based version** built with an object-oriented Java backend so players can join from any desktop or mobile browser.

Key requirements included:
* **Multi-Platform Reach:** A single responsive web application accessible across Windows, macOS, Linux, iOS, and Android, alongside a clear setup path for a development team without an existing web environment.
* **Domain & Memory Integrity:** A single active `GameService` instance in memory enforcing unique identifiers and unique names across all games, teams, and players.

---

## 2. What Went Particularly Well
The strongest aspect of this design documentation was **aligning platform evaluations with real-world operational constraints**. Rather than evaluating operating systems in isolation, the architecture tied every recommendation directly to performance, cost, and team skill requirements—such as pairing an Ubuntu Server 26.04 LTS backend with a responsive HTML5/CSS/JavaScript frontend, Redis for authoritative server timers, and a CDN to offload large drawing files from server memory and mobile connections.

---

## 3. How the Design Document Helped With Development
Working through the **domain model and UML class diagram** before coding established clear object boundaries and prevented duplicated logic. Defining the `Entity` base class alongside `Game`, `Team`, and `Player` up front made inheritance straightforward, while planning the **Singleton** and **Iterator** patterns in advance simplified implementing `GameService` and enforcing unique name checks during development.

---

## 4. Areas for Future Revision & Improvement
If I were to revise one part of the documentation, I would flesh out the **System Architecture View** (left optional in the project template) with a visual network topology diagram. Although the text details how Nginx, Spring Boot, Redis, PostgreSQL, and the CDN interact, a dedicated diagram would make the boundary between public client requests and private backend infrastructure immediately clear to stakeholders and developers.

---

## 5. Interpreting & Implementing User Needs
Because The Gaming Room needed to minimize costs while onboarding a staff without an established development environment, the design prioritized **free, open-source tools** (OpenJDK, Spring Boot, PostgreSQL, and Ubuntu) and a **single responsive web codebase** rather than separate native iOS and Android teams. Considering the user's needs is critical because well-engineered software still fails if the client cannot afford its licensing, lacks the expertise to maintain it, or finds it sluggish on everyday mobile devices.

---

## 6. Software Design Approach & Future Strategies
I approached the project top-down:
1. Translated business goals into functional requirements and distributed system constraints.
2. Modeled core entities, relationships, and design patterns in UML.
3. Evaluated operating platforms, storage tiers, memory management, and security layers holistically.
