# Habit Tracker – Vanilla JavaScript

A simple single-page habit tracker built with HTML, CSS and vanilla JavaScript. Users can add habits, tick days for the past week, and track streaks. All data is saved locally in the browser using `localStorage`. No frameworks or servers required.

---

## Key Features
- Add new habits  
- Toggle daily completion for the last 7 days  
- Automatic streak calculation  
- Data stored using `localStorage`  
- Export and import habits as JSON  
- Reset all data  
- Responsive layout using CSS Grid

---

## Tech Stack
- HTML5  
- CSS3  
- JavaScript (ES6+)  
- localStorage  

---

## Live Demo and Repo
- **Live app:** https://memvin.github.io/habit-tracker/  
- **GitHub repository:** https://github.com/memvin/habit-tracker  

---

## Running Locally

### Quick Start (Windows/macOS)
```bash
git clone https://github.com/memvin/habit-tracker.git
cd habit-tracker
```
Open `index.html` in any browser.

### VS Code + Live Server
Open folder → right-click `index.html` → **Open with Live Server**.

---

## Screenshots

![Main UI](./screenshots/habit-tracker-main.png)
![Add & Toggle](./screenshots/habit-tracker-add-toggle.png)
![Manage Data](./screenshots/habit-tracker-manage-data.png)


---

## Self-Assessment
| Criterion | Summary |
|----------|---------|
| Functionality | All required features implemented and working. |
| Code Quality | Clear structure split into HTML/CSS/JS; commented functions. |
| Vanilla JS | DOM, events, date handling and storage done without frameworks. |
| UI/UX | Responsive layout, keyboard support, ARIA labels. |
| Testing | Tested adding, toggling, deleting and persistence. |
| Deployment | Deployed via GitHub Pages. |
| Documentation | README, screenshots, reflection and video timestamps included. |

---

## Reflection

This project gave me practical experience building a complete small application using only HTML, CSS and vanilla JavaScript. I planned the structure first and kept the logic inside a single `app.js` file, which helped me understand how to manage state without using any frameworks. The biggest learning point was using a `state` object and a `render()` function to rebuild the UI based on that state, similar to how modern libraries handle updates.

Working with dates, localStorage and JSON export/import helped me understand how browsers store data and how to validate simple user data. Deploying to GitHub Pages completed the full workflow from local coding to a live site. If I expand this project, I would add analytics (such as completion percentages) and optional themes. Overall, this assignment strengthened my confidence working with vanilla JavaScript and building deployable front-end applications.

---

## Demo Video (3–5 minutes)

Submitted via Canvas

- 00:00–00:30 Intro  
- 00:30–01:15 Overview  
- 01:15–02:45 Demo (add habit, toggle days, streak, export/import)  
- 02:45–03:30 Reflection and wrap-up

---