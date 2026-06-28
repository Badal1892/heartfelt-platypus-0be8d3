# CSS Selectors Assignment

## 📌 Overview

This project demonstrates the implementation of various CSS selectors in HTML and CSS without using inline styles. The assignment showcases how different selectors can be used to target and style HTML elements effectively.

---

## 🛠 Technologies Used

* HTML5
* CSS3

---

## 📂 Project Structure

```text
CSS-Selectors-Assignment/
│
├── index.html
├── style.css
└── README.md
```

---

## 🎯 CSS Selectors Implemented

### 1. Element Selector

Used to style all elements of a particular type.

```css
body{
    background-color: orange;
}

p{
    color: white;
}
```

---

### 2. Class Selector

Used to style multiple elements sharing the same class.

```css
.head{
    color: darkblue;
}
```

Applied to:

* `<h1>`
* `<h2>`
* `<h3>`

---

### 3. ID Selector

Used to style a specific element.

```css
#bglime{
    background-color: lime;
}

#para{
    color: green;
}
```

---

### 4. Descendant Selector

Used to select elements inside another element.

```css
#bglime span{
    color: red;
}

p span{
    color: black;
    font-size: 30px;
}
```

---

### 5. Direct Child Selector (`>`)

Used to select only the immediate child elements.

```css
ul > li:first-child > a{
    color: blue;
    text-decoration: underline;
}

ul > li:last-child > a{
    color: red;
    text-decoration: underline;
}
```

This selector styles:

* The first hyperlink in blue.
* The second hyperlink in red.

---

### 6. Pseudo-class Selector (`:nth-child()`)

Used to select elements based on their position.

```css
ol > li:nth-child(2){
    color: blue;
}

ol > li:nth-child(3){
    color: red;
}

ol > li:nth-child(4){
    color: green;
}

ol > li:nth-child(5){
    color: orange;
}
```

---

## ✨ Features

* Orange background for the webpage.
* Dark blue headings using class selectors.
* Lime background for a specific heading using ID selector.
* Styled nested `<span>` elements.
* Paragraph styling using element selectors.
* Hyperlinks styled without using classes or IDs.
* Ordered list items styled using pseudo-class selectors.
* Demonstrates the use of direct child selectors (`>`).

---

## 🚀 How to Run

1. Download or clone the repository.
2. Open the project folder.
3. Open `index.html` in any web browser.
4. Observe the different CSS selectors and their effects.

---

## 📚 Concepts Covered

* Element Selector
* Class Selector
* ID Selector
* Descendant Selector
* Direct Child Selector
* Pseudo-class Selector
* CSS Specificity


