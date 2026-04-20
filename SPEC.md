## View

- The page has a black background.
- The display is centered horizontally and vertically.
- The display consists of two lines of monospaced text, size 32px.
- The first line shows the current date encoded as a proquint number using the formula: `(year << 16) + (month << 10) + day`.
- The second line shows the current time encoded as a proquint number using the formula: `((hours << 10) + minutes) << 16 + seconds`.
- The display updates on page load and every second.
