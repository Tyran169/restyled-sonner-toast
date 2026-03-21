# ✨ Restyled Sonner Toast

A **small visual restyle** of the **default toast** from **[Sonner](https://sonner.emilkowal.ski/)** — the toast library used by **[shadcn/ui](https://ui.shadcn.com/)**.

This project applies **a few minimal CSS overrides** to improve visual
consistency while keeping the original behavior and API untouched.

---

### 🚀 Features

- **Minimal CSS overrides**
- **Theme-aware** (light / dark)
- **Consistent variant colors**
- **Improved action and cancel button styles**

---

### 🎨 What changed

- **Refined colors** for the default toast
- **Default icon** for toasts without a type
- **Cleaner button styles** for action and cancel buttons
- **Better visual consistency** across toast variants
- **Improved light and dark theme support**

---

### 🧩 Toast variants

The following toast types are supported:

- ✅ `success`
- ℹ️ `info`
- ⚠️ `warning`
- ❌ `error`
- ⏳ `loading`

Each variant has its own **background**, **border**, and **text colors**
for clearer visual feedback.

---

### 🎛 Customization

All styles are powered by **CSS variables**, so you can easily override them.

Example:

```css
.rst-toaster {
  --rst-success-bg: hsl(143, 85%, 96%);
  --rst-success-border: hsl(145, 92%, 87%);
  --rst-success-text: hsl(140, 100%, 27%);

  --rst-cancel-btn-success-bg: rgba(0, 138, 46, 0.18);
}
```

### Available variables

```css
--rst-normal-bg
--rst-normal-border
--rst-normal-text

--rst-success-bg
--rst-success-border
--rst-success-text

--rst-info-bg
--rst-info-border
--rst-info-text

--rst-warning-bg
--rst-warning-border
--rst-warning-text

--rst-error-bg
--rst-error-border
--rst-error-text

--rst-cancel-btn-normal-bg
--rst-cancel-btn-success-bg
--rst-cancel-btn-info-bg
--rst-cancel-btn-warning-bg
--rst-cancel-btn-error-bg
```
---

### 💡 Why

The default styles from **Sonner** are already excellent.\
This project simply adds a few **small visual tweaks** to make the
toasts feel more consistent with a modern design system.

---

### 📝 Notes

- This is **only a visual restyle** of the default toast used by
  **shadcn/ui**.
- **No functionality or behavior from Sonner is modified.**
- It works with the **default Sonner markup and class names**.

---
