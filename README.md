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

This restyle relies on **CSS variables**, making it easy to adjust
colors to match your design system.

Example:

```css
.toaster {
  --success-re-bg: hsl(143, 85%, 96%);
  --success-re-border: hsl(145, 92%, 87%);
  --success-re-text: hsl(140, 100%, 27%);
}
```

You can override any variable in your global CSS to customize the
appearance of the toasts.

#### Supported variables

```css
--normal-re-bg
--normal-re-border
--normal-re-text

--success-re-bg
--success-re-border
--success-re-text

--info-re-bg
--info-re-border
--info-re-text

--warning-re-bg
--warning-re-border
--warning-re-text

--error-re-bg
--error-re-border
--error-re-text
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
