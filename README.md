# 🏡 Real Estate Website with Admin Panel

## 📌 About the Project

This project is a full-stack real estate website built as part of an assignment. The idea was to recreate a given design and also build an admin panel so that the content of the website can be edited dynamically.

Instead of hardcoding everything, I focused on making the website **content-driven**, so that changes can be done from the UI itself without touching the code.

---

## 🚀 What I Built

### 👨‍💻 Frontend

* A React-based website (using Vite)
* Sections like Hero, About, Amenities, etc.
* Clean layout similar to the reference design
* Data is fetched from backend APIs instead of static content

---

### 🔐 Admin Side

* Simple login system (as per assignment)
* After login, an **Edit mode** can be enabled from the navbar
* Admin can update:

  * Hero text
  * Tags / headings
  * Other sections (structure is reusable)
* Changes are saved and reflected instantly

---

## 🔑 Admin Login

Email: [admin@gmail.com](mailto:admin@gmail.com)
Password: 1234

---

## 🛠️ Tech Stack

* **Frontend:** React (Vite)
* **Backend:** Node.js + Express
* **Database:** SQLite (using better-sqlite3)
* **Deployment:**

  * Frontend → Vercel
  * Backend → Render

---

## ⚙️ How It Works (Simple Flow)

1. Frontend calls API to get content
2. Backend fetches data from database
3. Data is rendered on UI
4. Admin logs in and enables edit mode
5. Updates are sent via POST API
6. Backend stores updated content
7. UI reflects changes immediately

---

## 📡 APIs Used

* GET `/api/content/:section` → Fetch content
* POST `/api/content/:section` → Update content
* POST `/api/auth/login` → Admin login

---

## 📁 Project Structure

real-estate-ui/
│
├── frontend/ (React app)
├── backend/ (Node + Express server)

---

## 🌍 Live Links

Frontend:
👉 https://vignharta-real-estate.vercel.app/

Backend:
👉 https://real-estate-backend-1-g1l6.onrender.com/

---

## ⚠️ Notes

* Backend is on Render free tier → may take ~30 seconds to wake up
* Images are static (as required in assignment)
* Only text content is editable from admin panel

---

## ✅ What I Focused On

* Making the UI dynamic instead of static
* Keeping backend simple but scalable
* Clean separation between frontend and backend
* Smooth editing experience for admin

---

## 📌 Assignment Coverage

This project covers all requirements mentioned in the assignment :

* Real estate page layout
* Admin panel with login
* Editable content
* Full-stack implementation
* Deployment with live URLs

---

## 🚀 If I Had More Time

* Add JWT authentication
* Create proper admin dashboard
* Add image upload functionality
* Improve validations and error handling

---

## 🙌 Final Thoughts

This project helped me understand how to connect frontend and backend properly and how to build something that is not just static but actually usable and editable.

---

Thanks for checking it out 🙂
