# 🏡 Real Estate Website with Admin Panel

## About the Project

This is a full-stack real estate website built as part of an assignment. The goal was to recreate a given UI and also build an admin panel to make the content editable.

Instead of hardcoding text, the website is designed to be **content-driven**, so updates can be made directly from the UI without touching the code.

---

## What I Built

###  Frontend

* React-based UI (using Vite)
* Sections like Hero, About, Amenities, etc.
* Clean layout similar to the reference design
* Fetches data from backend APIs

---

### Admin Panel

* Simple login system (as required)
* Edit mode toggle from navbar
* Admin can update:

  * Hero section text
  * Tags and headings
  * Other sections (scalable structure)
* Changes reflect instantly after saving

---

##  Admin Login

Email: [admin@gmail.com](mailto:admin@gmail.com)
Password: 1234

---

##  Tech Stack

* **Frontend:** React (Vite)
* **Backend:** Node.js + Express
* **Database:** SQLite (better-sqlite3)
* **Deployment:**

  * Frontend → Vercel
  * Backend → Render

---

##  How It Works

1. Frontend fetches content using API
2. Backend reads data from database
3. Content is rendered on UI
4. Admin logs in and enables edit mode
5. Updates are sent via POST API
6. Backend stores updated data
7. UI reflects changes immediately

---

##  API Endpoints

* GET `/api/content/:section` → Fetch content
* POST `/api/content/:section` → Update content
* POST `/api/auth/login` → Admin login

---

##  Project Structure

real-estate-ui/
│
├── frontend/ (React app)
├── backend/ (Node + Express server)
├── screenshots/
└── README.md

---

## Live Links

Frontend:
👉 https://vignharta-real-estate.vercel.app/

Backend:
👉  https://real-estate-backend-1-g1l6.onrender.com/

---

##  Notes

* Backend is on Render free tier → may take ~30–50 seconds to wake up
* Images are static (as per assignment)
* Only text content is editable

---

## Screenshots

### Homepage (Hero Section)

Main landing section with dynamic heading and tags controlled from backend.

![Hero Section](./screenshots/hero_section.png)

---

###  Admin Login

Simple login interface for admin access.

![Admin Login](./screenshots/adminlogin.png)

---

###  Edit Mode (CMS Functionality)

Edit mode allows updating content directly from UI.

![Edit Mode](./screenshots/edit_cms_sample.png)

---

###  About Section

Displays project information with reusable structure.

![About](./screenshots/about.png)

---

###  Amenities Section

Shows available amenities with structured layout.

![Amenities](./screenshots/amenities.png)

---

### Explore Section

Additional visual section for extended UI layout.

![Explore](./screenshots/explore.png)





---

## Assignment Detail requirements applied

This project covers all requirements mentioned in the assignment:

* Real estate page replication
* Admin panel with login
* Editable content
* Full-stack implementation
* Deployment with live URLs

---

## What I Focused On

* Making UI dynamic instead of static
* Keeping backend simple and reusable
* Clean separation of frontend and backend
* Smooth admin editing experience

---

## Future Improvements

* JWT authentication
* Proper admin dashboard
* Image upload support
* Better validation and error handling

---

## Final Thoughts

This project helped me understand how to build a complete full-stack application where frontend and backend work together, and how to make content editable in a structured way.

---

Thanks for checking it out!
