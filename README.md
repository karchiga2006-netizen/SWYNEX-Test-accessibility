# Support Ticket Dashboard – Accessibility Testing

## Project Overview
A React-based Support Ticket Dashboard developed using React JS and Vite. This project focuses on testing keyboard accessibility, focus order, and keyboard controls.

## Features
- Display support ticket details dynamically.
- Search tickets by Ticket ID, Subject, and Assignee.
- Filter tickets by Status and Priority.
- Filter tickets by Assignee.
- Sort ticket details.
- Display ticket statistics.
- Keyboard navigation using Tab.
- Reverse keyboard navigation using Shift + Tab.
- Search interaction using the Enter key.

## Technologies Used
- HTML5
- CSS3
- JavaScript
- React JS
- Vite
- JSON Server
- Google Chrome

## Project Structure
```text
SWYNEX-Test-accessibility/
│
├── public/
├── src/
├── mock-input.json
├── data-dictionary.csv
├── validation-report.md
├── task04-screenshots/
│   ├── 01-tab-navigation.png
│   ├── 02-reverse-focus.png
│   └── 03-enter-key.png
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

1. Open the project folder in VS Code.
2. Install dependencies:

```bash
npm.cmd install
```

3. Start the Mock API server:

```bash
npm.cmd run api
```

4. Open another terminal and run:

```bash
npm.cmd run dev
```

5. Open the local URL displayed in the terminal.

## Accessibility Testing

### Test 1 – Tab Navigation
- Expected: Focus moves through interactive elements in order.
- Observed: Focus moved correctly.
- Result: PASS.

### Test 2 – Reverse Focus
- Expected: Shift + Tab moves focus backwards.
- Observed: Focus moved backwards correctly.
- Result: PASS.

### Test 3 – Enter Key
- Expected: Enter activates the selected search action.
- Observed: Search worked successfully.
- Result: PASS.

## Validation Evidence

Screenshots are available in the `task04-screenshots` folder.

1. 01-tab-navigation.png
2. 02-reverse-focus.png
3. 03-enter-key.png

## Assumptions and Limitations
- Uses synthetic practice ticket data.
- Testing was performed manually using keyboard controls.
- Testing was conducted in a local development environment.
- Screen reader compatibility was not tested.

## Conclusion
The Support Ticket Dashboard was tested for keyboard navigation, reverse focus navigation, and Enter key functionality.

## Project Details
**Internship:** Swynex React JS Development Internship

**Task:** Task 04 – Test Accessibility

**Project:** Support Ticket Dashboard