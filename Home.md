# Welcome to the Market Mock Wiki!

Market Mock is a free, educational paper-trading platform designed by Reid Hansell, a software developer with a degree in CS from Colorado State University. This platform aims to make learning about and practicing investing a fun and engaging experience through game-like elements such as quests and leaderboards.

## Table of Contents
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Data Caching and API](#data-caching-and-api)
- [System Overview](#system-overview)
- [Contribution Process](#contribution-process)
- [Contact](#contact)

## Features
### Quests
Quests in Market Mock serve as a guide to the "game," helping users learn the ropes of investing. They start simple, such as "add a ticker to your watchlist," and progressively become more challenging, like "double your money."

### Leaderboards
Leaderboards foster a sense of competition and achievement, making the learning process more engaging.

## Technology Stack
Market Mock is built using the following technologies:
- Frontend: TypeScript, React
- Backend: Node.js
- Database: Local MySQL
- Hosting: [RackNerd](https://www.racknerd.com/)

## Data Caching and API
Market Mock utilizes data caching to optimize third-party API requests. The system checks whether up-to-date information is stored; if not, it requests more data from [Market Stack](https://marketstack.com/documentation).

## System Overview
The master diagram located in the top-level folder offers a comprehensive view of the entire system, from the database to the interface. It includes a page diagram, database diagram, and architecture diagram, providing a holistic understanding of the project's structure.

## Contribution Process
We welcome contributions! Here are the steps to contribute to Market Mock:
1. **Create an Issue:** Every change begins with creating an issue.
2. **Kanban Columns:** Follow the project through the Kanban columns: Backlog, Sprint, In Progress, QA, DevOps, Done.
3. **Pull Request:** Issues should have an associated pull request before closing.

**Issue Labels:**
- Feature
- Enhancement
- Bug
- Duplicate
- Documentation

**Feature Stories:** Features are written in story format.

## Contact
If you have any questions, suggestions, or would like to contribute to Market Mock, please send an email to [reidhansell@gmail.com](mailto:reidhansell@gmail.com) with the subject "Market Mock."

## License
The licensing for Market Mock is currently being determined. Stay tuned for updates!

