# Responsive Landing Page

A modern, mobile-friendly landing page for Elevate Labs, built with HTML5 and CSS3. It showcases IT services, e-learning solutions, and internship programs with clean design and responsive layouts.

## 🚀 Features

- **Responsive Design** – Works across all screen sizes
- **Modern Layouts** – Built using Flexbox and CSS Grid
- **Animated UI** – Smooth transitions and hover effects
- **Mobile Navigation** – Hamburger menu for smaller devices
- **Accessible Structure** – Semantic HTML for better usability
- **Custom Branding** – Gradients, icons, and typography consistent with branding

## 📁 Project Structure

```
elevate-labs-landing/
├── index.html       # Main HTML file
├── style.css        # Custom CSS styles
└── README.md        # Project documentation
```

## 🧱 Tech Stack

- **HTML5** – Semantic structure
- **CSS3** – Layouts, variables, animations
- **Flexbox & Grid** – Modern responsive layout systems
- **Font Awesome** – Icon integration
- **JavaScript** – Mobile menu toggle & smooth scrolling

## 🖥️ Responsive Breakpoints

| Device        | Width           |
|---------------|-----------------|
| Desktop       | ≥ 1200px        |
| Tablet        | 768px – 1199px  |
| Mobile        | ≤ 767px         |

## 💡 CSS Highlights

### Flexbox Usage

```css
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

### CSS Grid for Sections

```css
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```

### Media Queries for Responsiveness

```css
@media (max-width: 768px) {
  .nav-links {
    position: fixed;
    flex-direction: column;
  }
}
```

## 📦 Getting Started

### Requirements

- VS Code (or any editor)
- Live Server extension
- Modern browser

### Setup Instructions

1. Clone or download the project
2. Open in VS Code
3. Right-click `index.html` → **Open with Live Server**
4. View on `http://127.0.0.1:5500`

## 🧪 Test Checklist

- [x] Mobile menu toggle
- [x] Hero section responsiveness
- [x] Footer adapts to screen sizes
- [x] Navigation smooth scroll
- [x] Hover and animation effects work

## 📘 Learning Focus

- Semantic HTML layout
- Flexbox and Grid positioning
- Responsive design principles
- Styling with CSS variables
- Interactive UI without frameworks



