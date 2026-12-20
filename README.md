# CS-230-Final-Project
Software Design Document for my Operating Platforms Class

# Draw It or Lose It — Software Design Overview

**Client:** The Gaming Room  
**Prepared by:** Creative Technology Solutions (CTS)  
**Version:** 1.0  

## Overview
**Draw It or Lose It** is a multiplayer team guessing game where stock drawings are revealed over 60 seconds (fully drawn at the 30-second mark). If the active team fails to guess correctly in time, opposing teams each get one 15-second guess. 

Currently available only as a native Android app, this project transitions the game into a cross-platform, web-based application powered by an object-oriented Java backend.

---

## Core Requirements & Domain Model
* **Multi-Platform Reach:** Accessible across Windows, macOS, Linux, iOS, and Android via a single responsive HTML5/CSS/JavaScript web client (with support to update the existing Android app to use the same API).
* **Hierarchy & Entities:** `Game`, `Team`, and `Player` classes inherit shared `id` and `name` properties from a base `Entity` class.
* **Design Patterns:**
  * **Singleton Pattern:** A single `GameService` instance manages active games and generates unique identifiers across the application.
  * **Iterator Pattern:** Searches existing collections before creation to enforce unique game, team, and player names.

---

## Recommended System Architecture

### 1. Operating Platform & Runtime
* **Server OS:** Ubuntu Server 26.04 LTS (cloud-hosted) running Linux Kernel 7.0.
* **Backend Stack:** OpenJDK 25, Spring Boot with embedded Tomcat, behind an Nginx reverse proxy.
* **Networking:** JSON over HTTPS (REST API for account/lobby actions) and Secure WebSockets (for real-time round timers, guesses, and score updates).

### 2. Storage & Memory Management
* **Relational Database (PostgreSQL 18):** Stores persistent data (games, teams, players, scores, accounts) with database sequences and unique constraints to prevent race-condition duplicates.
* **In-Memory Cache (Redis):** Tracks live round state, authoritative server timers, and active sessions.
* **Asset Delivery (Cloud Object Storage + CDN):** Serves the stock drawing library quickly to clients without loading image files onto the Java server heap.
* **JVM Optimization:** Uses G1 (or low-pause ZGC) garbage collection and removes completed/abandoned games from `GameService` memory once persisted to PostgreSQL.

### 3. Security & Privacy
* **Encryption:** TLS 1.3 for all traffic in transit (HTTPS/WSS) and encryption at rest for databases, disks, and backups.
* **Authentication:** OpenID Connect or salted Argon2id password hashing, MFA for administrators, and `Secure`, `HttpOnly`, `SameSite` session cookies.
* **Application Hardening:** Server-side input validation, parameterized SQL queries, rate limiting, WebSocket origin checks, and strict server authority over round timers and puzzle answers.

---

## Known Constraints & Pre-Release Checklist
* [ ] **Concurrency:** Replace standard counters and collections in `GameService` with atomic counters and thread-safe collections prior to public launch.
* [ ] **Persistence:** Wire `GameService` to PostgreSQL and Redis so active game state survives server restarts.
* [ ] **Scaling:** Launch with one active server instance and a standby replica; coordinate distributed timer ownership in Redis before scaling horizontally.
* [ ] **Compliance:** Confirm whether players under 13 will be permitted to determine COPPA parental consent requirements.
