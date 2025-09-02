# Code a Pookalam 🌸🌼🌺

## Description
A web-based dynamic pookalam (floral rangoli) made using HTML, CSS, and JavaScript.

- Inspired by the Onam festival of Kerala.
- Features colorful flowers arranged in circular patterns with animations.
- Landing page has a vibrant background, glowing "Happy Onam" message, and a button to view the pookalam.
- Includes Maveli illustration in the background and festive vibes.

## Features
- Rotating pookalam with multiple flower emojis: 💐🌸💮☀️🪷🌹🌼🌻🌷🍀🌺🪻🏵️
- Dynamic flower arrangement (not static images).
- Vibrant animated gradient background.
- "View Pookalam" button to enter pookalam page and "Go Back" button to return.
- Background music (`onam.mpeg`) that starts when you click "View Pookalam" and
  pauses/resets on "Go Back".
- Responsive design, works on all screen sizes.

## Tech Stack
- HTML
- CSS (animations, gradient backgrounds)
- JavaScript

## How to Run
1. Clone or download the repository.
2. Save all files including `maveli.png` and `onam.mpeg` in the same folder.
3. Open `index.html` in a browser.

### Music behavior and customization
- The audio element is defined in `index.html` with `id="bgMusic"` and does not
  autoplay on load. It starts on user interaction when "View Pookalam" is
  clicked, and stops when "Go Back" is clicked.
- To replace the music, swap the `onam.mpeg` file in the project root or change
  the `<source src="onam.mpeg" type="audio/mpeg" />` path in `index.html`.
- If you prefer autoplay on page load (not recommended due to browser policies),
  add the `autoplay` attribute to the `<audio id="bgMusic" ...>` tag.

## Future Improvements
- Option to customize flowers and colors.
- Export pookalam as an image.

## Acknowledgements
- Created for the "Code a Pookalam" competition.
- Inspired by the cultural festival Onam 🎉
