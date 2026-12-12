# Bagni X Booking System
![Application banner](docs/assets/github-banner.png)

> **Archived project.** Built in 2020 as a university project and frozen at its original stack (Angular 10, Node 14, Express, MongoDB 4.4). Dependencies are intentionally not updated.

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/ASW-Project-Team/Bagni-X-Booking-System/docker-compose.yaml?label=Docker%20Compose%20CI%20Build)
![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/ASW-Project-Team/Bagni-X-Booking-System/gh-pages-cd.yaml?label=Angular%20GH%20Pages%20CD)
![Website](https://img.shields.io/website?label=GH%20Pages%20demo%20site&url=https%3A%2F%2Fasw-project-team.github.io%2FBagni-X-Booking-System)
![Top language](https://img.shields.io/github/languages/top/ASW-Project-Team/Bagni-X-Booking-System)
![GitHub repo size](https://img.shields.io/github/repo-size/ASW-Project-Team/Bagni-X-Booking-System)
[![GitHub license](https://img.shields.io/github/license/ASW-Project-Team/Bagni-X-Booking-System)](https://github.com/ASW-Project-Team/Bagni-X-Booking-System/blob/master/LICENSE)

Project for the course [Applicazioni e Servizi Web](https://www.unibo.it/it/didattica/insegnamenti/insegnamento/2020/412604), part of the master's degree in [Ingegneria e Scienze Informatiche](https://corsi.unibo.it/magistrale/IngegneriaScienzeInformatiche), Università di Bologna.

## Team members
 - [Riccardo Maldini](https://github.com/maldins46)
 - [Francesco Gorini](https://github.com/francescogorini)
 - [Thomas Angelini](https://github.com/ThomasAngeliniUnibo)
    
## Professor 
[Silvia Mirri](https://www.unibo.it/sitoweb/silvia.mirri)
 
## Project
The project aims to create a web app, designed for a generic bathhouse "Bagni X". The purpose is the **management of reservations**: customers can register, then book certain positions - umbrellas, in a given period of time.

## Final report, documentation and demo
The final report is available [here](./docs/report.pdf), in the position `/docs/report.pdf`. Further API specification is available at [this repository](https://github.com/ASW-Project-Team/Bagni-X-Api-Documentation/blob/master/swagger.yaml), or in an easy-to-read format [here](https://asw-project-team.github.io/Bagni-X-Api-Documentation/). A demo version of the project front-end (with a fake back-end) is up in the [GitHub Pages domain of the project](https://asw-project-team.github.io/Bagni-X-Booking-System) (more about how this works inside the report).

## Deploy
A makefile is provided within the project, to make the deployment of containers on Docker technology immediate. Among the most important commands:
- **`make`** (or **`make deploy`**): it deploys all containers used for database and web server (for activation in production);
- **`make server-dev`**: it generates dependencies and builds for the web server and starts a local instance of the web server directly on Node, without going through Docker containerization (useful in the server development phase). Requires a MongoDB instance running in `localhost:27017`;
- **`make client-dev`**: it generates dependencies and builds for the Angular client and launches a local instance of the development Angular server, without going through Docker containerization (useful in client development). It requires no server and database instances, basing responses on a fake backend;
- **`make integration`**: it generates dependencies and builds for the Angular client and for the web server, starting a local instance of the web server including the Angular client (useful in the client-server integration phase). Requires a MongoDB instance running in `localhost:27017`;

## Functionalities
The application provides two access points: one for the **admin** user (the bathhouse manager) and one for the **customer** user.

The admin can **customize** how bathhouse data are shown to customers, the prices per period (e.g. high and low season, midweek discounts), and the additional services offered. The admin also manages customer reservations, viewing **reservation** statistics and confirming or refusing requests. The information shown to the admin includes:
 - **predictive** insights, estimating the trend of the current season based on historical data and other relevant information;
 - **historical** insights, aggregating previous data of the current season through charts and different visualizations.

The customer can view the characteristics of the bathhouse and **make reservation requests** for given periods (half day, full day, multiple days) for one or more umbrellas. They may also request additional services (such as an extra sunbed or access to the beach volleyball court). The admin then confirms the booking through their interface.

The primary purpose of the project is a **reservation system, not a payment system**: payments are out of scope.

Beyond the original plan, the project also includes authentication handled entirely by the Node server (instead of Firebase Authentication), a configurable umbrella layout for the admin, and a customizable welcome screen for customers.

## Technologies
- **Front-end:** Angular 10 (Angular Material, ngx-charts, PWA service worker).
- **Back-end:** Node.js and Express, with Mongoose.
- **Database:** MongoDB 4.4.
- **Infrastructure:** Docker and Docker Compose, GitHub Actions for CI and for the GitHub Pages demo.
- **Process:** Scrum and GitHub Flow; UX prototyping with Adobe XD; services packaged as Docker containers.
