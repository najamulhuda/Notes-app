# 📝 Notes App

A simple and elegant notes application built with vanilla JavaScript, HTML, and CSS. Create, edit, and delete notes with persistent storage using localStorage.

## ✨ Features

- **Create Notes**: Add new notes with a single click
- **Edit Notes**: Click on any note to edit its content
- **Delete Notes**: Remove unwanted notes easily
- **Persistent Storage**: All notes are saved in localStorage and persist across sessions
- **Responsive Design**: Beautiful gradient background with a clean, modern interface
- **Line Break Support**: Press Enter to add line breaks within notes

## 🚀 Demo

The app features:
- A stunning gradient background (purple to blue)
- Editable note cards with contenteditable functionality
- Auto-save functionality on every keystroke
- Delete button on each note for easy removal

## 📋 Prerequisites

No special prerequisites needed! Just a modern web browser that supports:
- localStorage
- ES6 JavaScript
- CSS3

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/notes-app.git
```

2. Navigate to the project directory:
```bash
cd notes-app
```

3. Create an `images` folder and add the required images:
   - `notes.png` - Icon for the header
   - `edit.png` - Icon for the create button
   - `delete.png` - Icon for the delete button

4. Open `index.html` in your browser:
```bash
open index.html
# or simply double-click the index.html file
```

## 📁 Project Structure

```
notes-app/
│
├── index.html          # Main HTML file
├── style.css           # Styling and layout
├── script.js           # Application logic
├── images/             # Image assets folder
│   ├── notes.png
│   ├── edit.png
│   └── delete.png
└── README.md           # Project documentation
```

## 💻 Usage

1. **Creating a Note**: Click the "Create Notes" button to add a new note
2. **Editing a Note**: Click inside any note to start typing or editing
3. **Deleting a Note**: Click the delete icon (🗑️) in the bottom-right corner of any note
4. **Line Breaks**: Press Enter to add a new line within a note

All changes are automatically saved to your browser's localStorage!

## 🎨 Customization

### Change Color Scheme

Edit the gradient in `style.css`:
```css
background: linear-gradient(135deg, #cf9aff, #95c0ff);
```

### Modify Note Dimensions

Adjust the note box size in `style.css`:
```css
.input-box {
    max-width: 500px;
    min-height: 150px;
}
```

### Change Font

The app uses 'Poppins' from Google Fonts. You can change it in `style.css`:
```css
font-family: 'Your-Font-Name', sans-serif;
```

## 🔧 Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling, gradients, and layout
- **JavaScript (ES6)**: Application logic and DOM manipulation
- **localStorage API**: Data persistence

## 🌟 Key Features Explained

### LocalStorage Integration
All notes are automatically saved to localStorage, ensuring your notes persist even after closing the browser.

### ContentEditable
Uses the HTML5 `contenteditable` attribute for inline editing without form inputs.

### Event Delegation
Efficiently handles click events on dynamically created notes using event delegation.

## 🐛 Known Issues

- Images must be present in the `images/` folder for the app to display properly
- No server-side storage (uses only browser localStorage)
- Notes are device-specific (not synced across devices)

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Future Enhancements

- [ ] Add note categories/tags
- [ ] Implement search functionality
- [ ] Add color customization for individual notes
- [ ] Export notes as PDF or text file
- [ ] Cloud sync capabilities
- [ ] Dark mode toggle
- [ ] Rich text formatting options

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Najam ul Huda - [@najamulhuda]
Project Link: [https://github.com/najamulhuda/notes-app](https://github.com/najamulhuda/notes-app)

## 🙏 Acknowledgments

- Font: [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts
- Inspiration: Classic note-taking applications

---

⭐ If you found this project helpful, please give it a star!
