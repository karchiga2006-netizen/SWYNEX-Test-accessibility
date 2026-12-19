# Task 04 – Accessibility Testing Report

## Project
Support Ticket Dashboard

## Objective
To test keyboard accessibility, focus order and keyboard controls.

## Test Environment
- Browser: Google Chrome
- Application: React JS Support Dashboard
- Input: Synthetic practice data

## Validation Cases

### Test 1 – Tab Navigation
- Expected Result: Keyboard focus should move through interactive elements in the correct order.
- Observed Result: Focus moved correctly using the Tab key.
- Status: PASS
- Evidence: 01-tab-navigation.png

### Test 2 – Reverse Focus
- Expected Result: Shift + Tab should move focus to the previous interactive element.
- Observed Result: Focus moved backwards correctly.
- Status: PASS
- Evidence: 02-reverse-focus.png

### Test 3 – Enter Key
- Expected Result: Pressing Enter should activate the selected search action.
- Observed Result: Search operation worked successfully.
- Status: PASS
- Evidence: 03-enter-key.png

### Test 4 – Empty Search
- Expected Result: All tickets should display.
- Observed Result: All tickets displayed.
- Status: PASS
- Evidence: 04-empty-search.png

### Test 5 – Invalid Search
- Expected Result: No matching tickets should be displayed.
- Observed Result: No results message displayed.
- Status: PASS
- Evidence: 05-invalid-search.png

## Assumptions
- All practice records are synthetic.
- Testing was performed in a local development environment.

## Limitations
- Testing was performed manually using keyboard controls.
- Screen reader compatibility was not tested.

## Conclusion
The dashboard passed five manual accessibility and search validation tests.