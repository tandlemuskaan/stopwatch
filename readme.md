# JavaScript Stopwatch

A simple and beginner-friendly **Stopwatch** built using **HTML** and **JavaScript**. This project allows users to **start**, **stop**, and **reset** a timer that displays elapsed time in **minutes and seconds**.

---

## About the Project

This stopwatch is a basic timing application that updates every second. It demonstrates how JavaScript can be used to control time-based events and dynamically update webpage content.

The project is ideal for beginners learning about JavaScript timers, functions, and DOM manipulation.


## Features

Start the stopwatch
Stop the stopwatch
Reset the stopwatch
Displays time in **MM:SS** format
Automatically updates every second
Prevents multiple timers from running simultaneously


## Technologies Used

- HTML5
- JavaScript (ES6)


## Project Structure

```
StopWatch/
│
├── index.html
├── index.js
└── README.md
```


## How to Run

### Method 1: Open in Browser

1. Clone this repository.

```bash
git clone https://github.com/your-username/your-repository.git
```

2. Open the project folder.

3. Double-click **index.html** or open it in your favorite web browser.

4. Use the buttons to control the stopwatch.

---

## How It Works

### 1. Store the Elapsed Time

A variable keeps track of the number of seconds that have passed.

```javascript
let secondsElapsed = 0;
```

---

### 2. Store the Timer

The `interval` variable stores the timer created by `setInterval()`.

```javascript
let interval = null;
```

This allows the timer to be stopped later using `clearInterval()`.

---

### 3. Format the Time

The `padStart()` function ensures that single-digit numbers always have a leading zero.

Example:

```
5  → 05
9  → 09
15 → 15
```

Function:

```javascript
String(value).padStart(2, "0")
```

---

### 4. Convert Seconds to Minutes

The stopwatch converts the total number of elapsed seconds into minutes and remaining seconds.

```javascript
const minutes = Math.floor(secondsElapsed / 60);
const seconds = secondsElapsed % 60;
```

Example:

| Seconds Elapsed | Display |
|----------------:|:-------:|
| 5 | 00:05 |
| 45 | 00:45 |
| 60 | 01:00 |
| 75 | 01:15 |
| 120 | 02:00 |

---

### 5. Display the Time

The formatted time is displayed on the webpage.

```javascript
time.innerHTML = `${padStart(minutes)}:${padStart(seconds)}`;
```

---

### 6. Update Every Second

The `timer()` function increases the elapsed time by one second and updates the display.

```javascript
function timer() {
    secondsElapsed++;
    setTime();
}
```

---

### 7. Start the Stopwatch

When the **Start** button is clicked, the stopwatch begins counting every second.

```javascript
interval = setInterval(timer, 1000);
```

`1000` represents **1000 milliseconds**, which equals **1 second**.

---

### 8. Stop the Stopwatch

The stopwatch stops updating when `clearInterval()` is called.

```javascript
clearInterval(interval);
```

---

### 9. Reset the Stopwatch

Resetting the stopwatch:

- Stops the timer
- Sets elapsed time back to zero
- Updates the display to `00:00`

---

## Concepts Covered

- Variables
- Functions
- DOM Manipulation
- `document.getElementById()`
- Template Literals
- `setInterval()`
- `clearInterval()`
- `Math.floor()`
- Modulus Operator (`%`)
- String Conversion
- `padStart()`
- Event Handling
- Time Formatting

---

## Example

### Initial State

```
00:00
```

---

### After Clicking Start

```
00:01
00:02
00:03
...
```

---

### After One Minute

```
01:00
```

---

### After Stopping

The displayed time remains unchanged until **Start** is clicked again.

---

### After Reset

```
00:00
```

---

## What You'll Learn

By building this project, you'll learn how to:

- Create an interactive web application
- Use JavaScript timers
- Format numbers with leading zeros
- Update webpage content dynamically
- Convert seconds into minutes and seconds
- Handle button click events
- Build a simple stopwatch from scratch

---

## Beginner Notes

### What is `setInterval()`?

`setInterval()` repeatedly runs a function after a specified amount of time.

Example:

```javascript
setInterval(timer, 1000);
```

This calls the `timer()` function every **1 second**.

---

### What is `clearInterval()`?

`clearInterval()` stops a timer created by `setInterval()`.

Example:

```javascript
clearInterval(interval);
```

---

### Why use `Math.floor()`?

`Math.floor()` rounds a number **down** to the nearest whole number.

Example:

```javascript
Math.floor(75 / 60)
```

Output:

```
1
```

---

### Why use the Modulus Operator (`%`)?

The modulus operator returns the remainder after division.

Example:

```javascript
75 % 60
```

Output:

```
15
```

This gives the remaining seconds after calculating the minutes.

---

### Why use `padStart()`?

`padStart()` adds leading zeros so the timer always displays two digits.

Examples:

```
3  → 03
7  → 07
12 → 12
```

Without it, the timer would display:

```
1:5
```

With `padStart()`, it displays:

```
01:05
```

---

## Future Improvements

Here are some features you can add later:

Display hours (`HH:MM:SS`)
Add Lap functionality
Improve the design with CSS
Add Dark Mode
Make the stopwatch responsive
Play a sound after a certain time
Add keyboard shortcuts
Add smooth button animations
