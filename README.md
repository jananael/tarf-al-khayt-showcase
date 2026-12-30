# Tarf Al-Khayt (طرف الخيط)

A prototype platform for tracking municipal requests, so citizens and managers always know who is responsible, where a request is, and why it stopped.

**Winner at the MUNIVERSE Hackathon (2026):** one of 6 winning solutions from 43 ideas.

**Live demo:** [taraf-al-khait.netlify.app](https://taraf-al-khait.netlify.app/) (test logins are shown on the sign-in page)

![Citizen home page](screenshots/citizen-home.jpg)

## The problem

A municipal request moves between several departments. When it stops, it is often unclear who is responsible or why.

## What it does

- **One owner per step:** each stage has a responsible department and employee
- **Clear path:** citizens follow their request step by step, with time limits
- **Reason for every pause:** an employee must write why the clock was stopped
- **Escalation:** late requests are flagged to the department and the manager
- **26 municipal services**, each with its own route, and a builder for adding new ones
- **Three workspaces:** citizen, employee, and manager
- **Citizen assistant:** a chatbot that answers questions about requests and services

## Screenshots

| Request tracking | Employee workspace |
|---|---|
| ![Request tracking](screenshots/request-tracking.jpg) | ![Employee workspace](screenshots/employee.jpg) |

| Manager dashboard | Services and routes |
|---|---|
| ![Manager dashboard](screenshots/manager-dashboard.jpg) | ![Services and routes](screenshots/services.jpg) |

| Mobile |
|---|
| <img src="screenshots/mobile.jpg" alt="Citizen home page on a phone" width="260"> |

The interface is in Arabic (right to left). All people, requests, and numbers are demo data.

## Built with

React 18, JavaScript, CSS, Netlify, Netlify Functions

## Links

- [Source code](https://github.com/Razan-Shalabi/tarf-al-khait) (team repository)
- [Interactive simulator](https://github.com/jananael/tarf-al-khayt-simulator): follow one request in 9 short steps

## Team

Built by Razan Shalabi, Lina Hamad and Jana Hijaz. The team shared the idea, design, programming, and pitch.
