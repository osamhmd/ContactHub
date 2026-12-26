# Contact Hub

A modern, responsive **Contact Management Web Application** built with pure HTML5, CSS3, Bootstrap 5, and Vanilla JavaScript (ES6+). Contact Hub provides full CRUD functionality with real-time search, live statistics, Favorites and Emergency quick-access sidebars, custom profile image uploads, and persistent browser storage via `localStorage`—with zero frameworks or backend required.

---

## Live Demo

* **Live Preview:** [https://osamhmd.github.io/Contact-Hub/]( https://osamhmd.github.io/ContactHub/)
* **Source Code:** [https://github.com/osamhmd/Contact-Hub](https://github.com/osamhmd/ContactHub)

*(If you deploy via Netlify or Vercel instead of GitHub Pages, replace the Live Preview URL above with your deployment link.)*

---

## Preview

| Desktop View | Mobile View |
| :---: | :---: |
|  |  |

| Add / Edit Modal | Favorites & Emergency Sidebars |
| :---: | :---: |
|  |  |

---

## Key Features

* **Full CRUD Operations:** Add, view, edit, and delete contacts smoothly through a unified Bootstrap 5 modal.
* **Smart Validation:** Real-time form validation for names (2–50 letters/spaces), Egyptian mobile numbers (`01[0125]xxxxxxxx`), email format, and duplicate phone number detection.
* **Profile Images & Fallbacks:** Upload contact photos converted to Base64 via the `FileReader` API, displayed across contact cards, sidebars, and edit previews. Automatically falls back to a colored gradient avatar with initials when no image is set.
* **Favorites & Emergency Sidebars:** Pin important or urgent contacts for instant one-click calling from dedicated side panels.
* **Real-Time Search:** Instant filtering across contacts by name, phone number, or email.
* **Live Statistics:** Dynamic counters displaying Total, Favorites, and Emergency contact counts in real time.
* **Bulk & Safe Deletion:** Delete individual contacts with SweetAlert2 confirmation dialogs, or clear the entire list with **Delete All**.
* **Polished UX & Responsiveness:** Mobile-first 2-column desktop card grid, custom CSS animations, SweetAlert2 alerts, and automatic modal and image preview resets on close.

---

## Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic page structure |
| **CSS3** | Custom styling, layout polish, and animations |
| **Bootstrap 5** | Responsive grid system, modals, and utility classes |
| **Font Awesome** | Action and UI icons |
| **Vanilla JavaScript (ES6+)** | Application logic, DOM rendering, and validation |
| **LocalStorage API** | Client-side persistent data storage |
| **FileReader API** | Converting uploaded profile images to Base64 |
| **SweetAlert2** | Styled success, error, and confirmation dialogs |

---

## How It Works

Contact Hub runs entirely in the browser with no backend server:

1. **State & Persistence:** All contacts are stored as a JSON array in `localStorage` under the `contact` key. Every create, update, toggle, or delete action updates the array, syncs to storage, and re-renders the interface.
2. **Validation Pipeline:** Before saving, the app checks name length/characters, Egyptian mobile format (`01[0125]xxxxxxxx`), email format, and prevents duplicate phone numbers.
3. **Avatar Handling:** Uploaded images are read with `FileReader.readAsDataURL()`, previewed live inside the modal, and saved inside the contact object. Missing avatars automatically render a gradient badge with the contact's initials.
4. **Live Sync & Filtering:** Searching filters the rendered contact cards in real time without mutating stored data. The Favorites sidebar, Emergency sidebar, and summary counters automatically stay in sync after every action.
5. **Modal & Alert UX:** A single reusable Bootstrap modal handles both adding and editing contacts, resetting all validation states and image previews on close, while SweetAlert2 powers confirmations and feedback.

---

## Project Structure

```text
Contact-Hub/
│
├── css/
│   ├── all.min.css              # Font Awesome icons
│   ├── bootstrap.min.css        # Bootstrap 5 styles
│   └── style.css                # Custom styles & animations
│
├── js/
│   ├── bootstrap.bundle.min.js  # Bootstrap 5 JS bundle
│   └── main.js                  # Core application logic
│
├── images/
│   ├── avatar-2.jpg             # Default navbar avatar
│   ├── preview-desktop.png      # Desktop screenshot
│   ├── preview-mobile.png       # Mobile screenshot
│   ├── preview-modal.png        # Add/Edit modal screenshot
│   └── preview-sidebars.png     # Sidebars screenshot
│
├── icon.png                     # Favicon
├── index.html                   # Main HTML file
└── README.md                    # Project documentation
```

---

## Data Model

Contacts are saved in `localStorage` under the key `"contact"`:

```json
[
  {
    "name": "string",
    "email": "string",
    "number": "string",
    "address": "string",
    "group": "Family | Friends | Work | School | Other",
    "notes": "string",
    "favorite": false,
    "emergency": false,
    "avatar": "Base64 string or empty"
  }
]
```

---

## Core Functions Overview (`js/main.js`)

* `createCard()` — Creates and persists a new contact object
* `renderCard(contact, i)` — Generates HTML markup for a contact card
* `showcontact()` — Renders all contacts into the responsive grid
* `showFavorite()` / `showEmergency()` — Renders the Favorites and Emergency sidebars
* `fav(index)` / `emar(index)` — Toggles favorite and emergency flags
* `update(index)` / `relupdate()` — Opens the edit modal pre-filled and saves changes
* `deletecart(index)` / `deleteAll()` — Removes a single contact or clears all contacts
* `search()` — Filters displayed contacts in real time
* `validName()`, `validNumber()`, `validEmail()` — Input validation helpers
* `isDuplicateNumber()` — Prevents duplicate phone entries
* `resetValidation()` — Clears validation styles and error states

---

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/osamhmd/Contact-Hub.git
   ```
2. Open the project folder:

   ```bash
   cd Contact-Hub
   ```
3. Launch `index.html` in your browser (or use the **Live Server** extension in VS Code).

No build tools, package managers, or environment variables are required.

---

## Planned Improvements

* Switch from array-index mutations to unique contact IDs (`crypto.randomUUID()`)
* Client-side image compression via `<canvas>` to optimize `localStorage` usage
* Modularize `main.js` into native ES modules (`storage.js`, `validators.js`, `ui.js`, `utils.js`)
* Group filter chips, sorting options, and Dark/Light mode toggle
* Export/Import contacts as JSON and vCard (`.vcf`)
* Accessibility enhancements (`aria-label` on icon buttons, full keyboard navigation)

---

## License

This project is open source and available under the [MIT License](https://www.google.com/search?q=https%3A%2F%2Fopensource.org%2Flicenses%2FMIT).

---

## Author

**Osama mohamed**

* GitHub: [@osamhmd](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fosamhmd)
