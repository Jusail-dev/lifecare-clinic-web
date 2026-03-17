# LifeCare+ Clinic 🏥

A professional, high-performance one-page website for medical practices. This project focuses on a seamless user experience, allowing patients to learn about services and book appointments directly to the doctor's inbox without requiring a complex database or backend server.

## ✨ Features
* **Single Page UI:** Smooth scrolling navigation for Home, Services, and About sections.
* **Email Appointments:** Integrated with **Formspree** for "no-backend" form handling.
* **Responsive Design:** Fully optimized for Mobile, Tablet, and Desktop views.
* **Vibe Coded UI:** Clean, medical-grade aesthetic using modern CSS variables and Inter typography.
* **Zero Hosting Costs:** Designed to run perfectly on Antigravity, Netlify, or GitHub Pages.

## 🚀 Tech Stack
* **Frontend:** HTML5, CSS3 (Modern Flexbox/Grid)
* **Interactions:** Vanilla JavaScript (ES6+)
* **Service:** Formspree API (Email Gateway)

## 🛠️ Setup & Deployment
1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/your-username/lifecare-clinic-web.git](https://github.com/your-username/lifecare-clinic-web.git)
    ```
2.  **Configure Formspree:**
    * Create a form at [formspree.io](https://formspree.io/).
    * Copy your unique Form ID.
    * Open `index.html` and replace `YOUR_FORMSPREE_ID` in the form action attribute.
3.  **Launch:**
    * Open `index.html` in your browser or deploy the folder to **Antigravity**.

## 📩 Appointment Logic
The booking form uses a `POST` method to send data. 
- **Fields collected:** Patient Name, Email, Preferred Date, Department, and Symptoms.
- **Output:** Submissions are delivered instantly to the registered doctor's email.

---
*Created with focus on speed, privacy, and simplicity.*
