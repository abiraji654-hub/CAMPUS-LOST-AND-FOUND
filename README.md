# 🏫 Campus Lost and Found Management System

A beginner-friendly, lightweight, and modern **Campus Lost and Found Management System** built with pure **HTML5, CSS3, and Vanilla JavaScript**.

---

## 🌟 Key Features

1. **Clean Campus Navigation**
   - Sticky navbar with brand logo (`CampusFind`).
   - Active scroll-spy highlights which section you are viewing.
   - Responsive mobile navigation with hamburger drawer.
   - Quick header action buttons for `+ Report Lost` and `+ Report Found`.

2. **Engaging Hero & Real-Time Stats**
   - High-contrast headline and call-to-actions.
   - Live campus statistics counters (Items Listed, Reunited with Owners, Recovery Rate).
   - Interactive live preview card of recently found belongings.

3. **Live Search & Filter Directory**
   - **Text Search**: Real-time matching across item title, campus location, category, and description.
   - **Type Filter**: Switch between *All Items*, *Lost Only*, and *Found Only*.
   - **Category Pills**: Quick one-click category filtering (Electronics, ID & Cards, Books, Clothing, Keys, Bottles, Others).
   - **Sorting**: Easily sort between *Newest First* and *Oldest First*.
   - **Empty State**: Friendly reset prompt when no items match search terms.

4. **Interactive Modals & Data Persistence**
   - **Report Item Modal**: Simple form with date picker, category dropdown, campus location, description, and contact info.
   - **Item Detail & Claim Modal**: Displays complete item specifications and allows marking an item as *Claimed / Reunited*.
   - **LocalStorage Persistence**: Any item you report or claim is automatically stored in your browser's local storage.
   - **Toast Notifications**: Clean visual feedback upon submitting reports or claiming items.

---

## 📁 Project Structure

```text
CampusLostAndFound/
├── index.html     # Semantic HTML5 layout (Nav, Hero, Search, Directory, Modals)
├── style.css      # Clean, well-commented CSS with CSS variables and responsive rules
├── script.js      # Vanilla JavaScript logic (State, LocalStorage, Search/Filter, Modals)
└── README.md      # Documentation and guide
```

---

## 🚀 How to Run

1. **Directly in Browser**:
   - Double-click `index.html` or right-click and choose **Open with > Chrome / Edge / Firefox**.
   - No server or command-line installation is required.

2. **Using VS Code Live Server (Optional)**:
   - If using VS Code, install the "Live Server" extension, right-click `index.html`, and select **Open with Live Server**.

---

## 💡 How Beginners Can Customize It

- **Change Theme Colors**: Open `style.css` and tweak `:root` variables like `--primary: #4f46e5;` to your university's official color.
- **Add More Categories**: In `index.html`, add `<option>` entries inside `#categoryFilter` and `#itemCategory`, and add an emoji mapping in `script.js` -> `getCategoryEmoji()`.
- **Change University Name / Contacts**: Update the text inside `index.html` under the `#contact` and `<footer>` sections.
