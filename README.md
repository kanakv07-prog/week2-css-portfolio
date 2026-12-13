/* ===== Google Font & Global Reset ===== */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background-color: #f8fafc;
  color: #1e293b;
  line-height: 1.6;
  transition: background-color 0.3s ease, color 0.3s ease;
}

/* ===== Header & Navigation Bar ===== */
header {
  background: linear-gradient(135deg, #0f172a, #1e293b);
  color: #ffffff;
  text-align: center;
  padding: 2rem 1rem;
  border-bottom: 4px solid #0f766e;
}

.header-top {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 0.35rem;
}

header h1 {
  font-size: 2rem;
  font-weight: 700;
}

header p {
  color: #cbd5e1;
  font-size: 0.95rem;
  margin-bottom: 1.1rem;
}

#theme-toggle {
  background-color: #0f766e;
  color: #ffffff;
  border: 1px solid #5eead4;
  padding: 0.45rem 0.95rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.25s ease, transform 0.2s ease;
}

#theme-toggle:hover {
  background-color: #115e59;
  transform: scale(1.04);
}

nav ul {
  list-style: none;
  display: flex;
  justify-content: center;
  gap: 1.2rem;
  flex-wrap: wrap;
}

nav a {
  color: #ffffff;
  text-decoration: none;
  font-weight: 500;
  padding: 0.45rem 1rem;
  border-radius: 6px;
  transition: background-color 0.25s ease, color 0.25s ease;
}

nav a:hover {
  background-color: #0f766e;
  color: #ffffff;
}

/* ===== Main Sections, About & Skills ===== */
main {
  max-width: 1080px;
  margin: 1.8rem auto;
  padding: 0 1.2rem;
}

section {
  background: #ffffff;
  padding: 1.7rem;
  margin-bottom: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
}

h2 {
  color: #0f172a;
  font-size: 1.35rem;
  margin-bottom: 1rem;
  border-left: 4px solid #0f766e;
  padding-left: 0.65rem;
}

.about-content {
  display: flex;
  align-items: center;
  gap: 1.4rem;
  flex-wrap: wrap;
}

#about img {
  width: 150px;
  height: 150px;
  max-width: 100%;
  border-radius: 50%;
  border: 3px solid #0f766e;
  object-fit: cover;
}

#skills ul {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
}

#skills li {
  background-color: #e6fffa;
  color: #0f766e;
  border: 1px solid #99f6e4;
  padding: 0.45rem 0.95rem;
  border-radius: 20px;
  font-size: 0.88rem;
  font-weight: 500;
}

/* ===== Projects Flexbox Row (Side-by-Side on Laptop) ===== */
.projects-container {
  display: flex;
  justify-content: space-between;
  gap: 1.2rem;
}

#projects article {
  flex: 1;
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1.1rem;
  transition: transform 0.25s ease, box-shadow 0.25s ease, background-color 0.3s ease;
}

#projects article:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 18px rgba(15, 118, 110, 0.15);
  border-color: #0f766e;
}

#projects h3 {
  font-size: 1.08rem;
  margin-bottom: 0.5rem;
}

#projects img {
  width: 100%;
  height: auto;
  border-radius: 6px;
  margin: 0.5rem 0 0.75rem;
}

/* ===== Contact Form, Validation & Footer ===== */
form {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  max-width: 520px;
}

label {
  font-weight: 500;
  font-size: 0.92rem;
}

input,
textarea {
  width: 100%;
  padding: 0.65rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-family: inherit;
  font-size: 0.92rem;
  transition: border-color 0.25s ease, background-color 0.3s ease, color 0.3s ease;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #0f766e;
}

.error-msg {
  color: #dc2626;
  font-size: 0.84rem;
  font-weight: 500;
  display: none;
}

.submit-btn {
  background-color: #0f766e;
  color: #ffffff;
  border: none;
  padding: 0.75rem 1.35rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  margin-top: 0.3rem;
  transition: background-color 0.25s ease, transform 0.2s ease;
}

.submit-btn:hover {
  background-color: #115e59;
  transform: scale(1.02);
}

/* ===== Back to Top Floating Button ===== */
#backToTop {
  position: fixed;
  bottom: 24px;
  right: 24px;
  background-color: #0f766e;
  color: #ffffff;
  border: none;
  padding: 0.7rem 1rem;
  border-radius: 50px;
  font-family: inherit;
  font-weight: 600;
  font-size: 0.88rem;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.25);
  opacity: 0;
  visibility: hidden;
  transform: translateY(12px);
  transition: opacity 0.25s ease, visibility 0.25s ease, transform 0.25s ease, background-color 0.25s ease;
}

#backToTop.show {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

#backToTop:hover {
  background-color: #115e59;
}

footer {
  background-color: #0f172a;
  color: #cbd5e1;
  text-align: center;
  padding: 1.3rem;
  font-size: 0.85rem;
}

/* ===== Dark Mode Styles ===== */
body.dark-mode {
  background-color: #0b1120;
  color: #e2e8f0;
}

body.dark-mode section {
  background-color: #1e293b;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
}

body.dark-mode h2 {
  color: #f8fafc;
}

body.dark-mode #projects article {
  background-color: #0f172a;
  border-color: #334155;
}

body.dark-mode #skills li {
  background-color: #134e4a;
  color: #99f6e4;
  border-color: #0f766e;
}

body.dark-mode input,
body.dark-mode textarea {
  background-color: #0f172a;
  color: #f8fafc;
  border-color: #475569;
}

/* ===== Mobile Responsive Media Query ===== */
@media (max-width: 768px) {
  header h1 {
    font-size: 1.5rem;
  }

  nav ul {
    flex-direction: column;
    align-items: center;
    gap: 0.45rem;
  }

  .about-content {
    flex-direction: column;
    text-align: center;
  }

  .projects-container {
    flex-direction: column;
  }

  section {
    padding: 1.2rem;
  }
}
