# 🔐 Login Form Animated

A modern **Sign In / Sign Up** interface with a sliding panel animation — built with pure **HTML, CSS & JavaScript**. Flat, minimal and gradient-free design with smooth micro-interactions. Zero dependencies, one file.

<p align="center">
  <img width="1366" height="636" alt="image" src="https://github.com/user-attachments/assets/070a0267-85fc-45eb-a162-bb4051ea1b6c" />

</p>

## 🚀 Live Demo

> 🔗 [View Live Demo](https://khdxsohee.web.app/projects/login1.html)

## ✨ Features

- 🎬 **Sliding overlay panel** that transitions between Sign In and Sign Up
- 🧩 **Staggered fade-in** animations on form switch
- 📱 **Responsive mobile layout** with an animated segmented toggle
- 🔒 Password visibility toggle (eye button)
- 💪 Live **password strength meter** (weak / good / strong)
- ✅ Inline validation with **error shake animation**
- ⏳ Button loading spinner → animated **success state**
- 🎨 Flat, gradient-free design — warm paper palette with a pine-green accent
- 🖱️ Button ripple + hover micro-interactions
- ♿ Accessible: keyboard navigable, `inert` on hidden forms, `prefers-reduced-motion` support
- 🚫 Zero dependencies — pure vanilla JS

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Sliding panel & animations |
| JavaScript (Vanilla) | Validation & interactions |
| Google Fonts (Inter + Space Grotesk) | Typography |

## 📦 Getting Started

### Prerequisites
Just a browser — no installation needed.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/khdxsohee/login-form-animated.git
```

2. Navigate to the project folder:
```bash
cd login-form-animated
```

3. Open `index.html` in your browser:
```bash
open index.html   # or just double-click the file
```

## ⚙️ Connecting a Real Backend

Authentication is currently simulated (`fakeAuth()`). To make it functional, replace it with your own logic:

**Option 1 — REST API:**
```js
async function fakeAuth(btn) {
  const res = await fetch("/api/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email, password }),
  });
  if (res.ok) { /* redirect or show success */ }
}
```

**Option 2 — Firebase:**
```js
import { signInWithEmailAndPassword, createUserWithEmailAndPassword } from "firebase/auth";
```

**Option 3 — Supabase:**
```js
const { data, error } = await supabase.auth.signInWithPassword({ email, password });
```

## 📁 Project Structure

```
login-form-animated/
├── index.html      # Full app (HTML + CSS + JS in one file)
├── assets/
│   └── screenshot.png
└── README.md
```

## 🤝 Contributing

Contributions are welcome!
1. Fork the repository
2. Create a branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

Released under the **MIT License**.

## 👤 Author

**khdxsohee**
- GitHub: [@khdxsohee](https://github.com/khdxsohee)

---

⭐ If you found this project useful, consider giving it a star!
