# 📝 Real Time Character Counter

A simple and interactive JavaScript application that counts the number of characters entered into a textarea in real time. The app automatically updates the character count as the user types, limits input to 50 characters using JavaScript, and changes the counter text to red when the maximum limit is reached.

## 📌 Features

- Count characters in real time
- Automatically updates the character counter while typing
- Limits user input to **50 characters**
- Prevents additional characters beyond the limit using JavaScript
- Changes the character count text to **red** when the limit is reached
- Clean and responsive user interface

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

## 📂 Project Structure

```
real-time-character-counter/
│── index.html
│── styles.css
│── script.js
└── README.md
```

## 🚀 How It Works

1. The user types into the textarea.
2. A JavaScript `input` event listener detects every keystroke.
3. The application counts the number of characters entered.
4. If the input exceeds 50 characters, the extra characters are automatically removed.
5. The character counter is updated instantly.
6. When the count reaches 50 characters, the counter text changes to red.

## 📖 JavaScript Concepts Practiced

- DOM Manipulation
- Event Listeners
- Arrow Functions
- Variables (`const`)
- String Properties
- String Methods (`slice()`)
- Conditional Statements (`if...else`)
- Template Literals
- `textContent`
- Inline Style Manipulation

## ▶️ Running the Project

1. Clone this repository.

```bash
git clone https://github.com/your-username/real-time-character-counter.git
```

2. Open the project folder.

3. Open `index.html` in your preferred web browser.

4. Start typing inside the textarea to see the character counter update in real time.

## 📚 What I Learned

Through this project, I learned how to:

- Listen for user input using the `input` event.
- Access and manipulate DOM elements.
- Update webpage content dynamically with `textContent`.
- Count characters using the `length` property.
- Restrict user input using JavaScript instead of HTML attributes.
- Use the `slice()` method to trim excess characters.
- Apply dynamic styling with JavaScript.
- Build interactive web applications using vanilla JavaScript.

## 🎯 Future Improvements

- Add a remaining characters counter.
- Display a warning when the user is close to the limit.
- Support both light and dark themes.
- Add a progress bar showing character usage.
- Include word count alongside character count.
- Save the user's text using Local Storage.

## 👨‍💻 Author

**Collins Mwangi**

Software Engineering graduate passionate about front-end development, JavaScript, and building interactive web applications.

---

This project was completed as part of the **freeCodeCamp JavaScript Algorithms and Data Structures Certification**.