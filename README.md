# Vinyl Wishlist Manager

A digital wishlist management tool built for Indie Record Store floor staff. Replaces manual paper and Excel-based systems with a fast, reliable web interface.

---

## Project Info

| Field | Detail |
|-------|--------|
| Ticket | ENG-54874 |
| Epic | Core Infrastructure Overhaul |
| Priority | P1 — High |
| Story Points | 5 |
| Tech Stack | Vite + React |

---

## Features

- Add vinyl records to the wishlist with album, artist, genre, priority, and staff notes
- Mark records as **Found** when stock arrives
- **Search** by album name, artist, or genre in real time
- **Loading indicator** simulates slow 3G connectivity
- **Empty state** shown when no records match search or list is empty
- Form validation with **red error highlights** on missing fields
- All inputs sanitized against **XSS injection**
- Analytics telemetry logged on every primary action
- Data persisted in **localStorage** — survives page refresh

---

## Folder Structure

```
src/
├── App.jsx
├── index.css
├── main.jsx
├── components/
│   ├── WishlistForm.jsx
│   ├── WishlistItem.jsx
│   └── WishlistManager.jsx
└── hooks/
    └── useWishlist.js
```

---

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev
```

App runs at **http://localhost:5173**

---

## Non-Functional Requirements Met

| Requirement | Implementation |
|-------------|---------------|
| Accessibility (a11y) | ARIA labels, `aria-required`, `aria-invalid`, `aria-live`, keyboard navigable |
| Telemetry | `console.log('[Analytics] User interacted with Vinyl Wishlist Manager')` on every action |
| Security | XSS sanitization on all text inputs before storing in state |
| Bad Connectivity | 900ms simulated delay with spinner on mount |
| Empty States | Friendly message shown when list or search result is empty |
| Invalid Inputs | Form blocks submission and highlights offending fields in red |

---

## Constraints

- Uses only `useState` and `useEffect` — no Redux, no React Router
- No real API keys or sensitive data hardcoded
- Monochromatic design system — consistent CSS variables, 16px/32px spacing
