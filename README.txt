README

Project Overview:
This assignment contains a single HTML file that adapts to two completely different layouts depending on the linked CSS file. The goal was to practice CSS positioning, Flexbox, and standard box model properties without altering the HTML structure.

Files Included:
- index.html: The core markup file containing a wrapper div and six child elements (labeled A through F).
- styleA.css: Implements the "Vertical Layout". It utilizes CSS Flexbox to vertically distribute the elements evenly across the viewport height.
- styleB.css: Implements the "Horizontal Layout". It uses inline-block display for the elements and fixed positioning for the final element to keep it anchored to the bottom-right corner.

Implementation Details & Challenges:
1. Dynamic Spacing (Style A): Achieved using `justify-content: space-evenly` on the flex container, which ensures the gaps adjust automatically when resizing the window.
2. Preventing Wrap (Style B): Used `white-space: nowrap` on the container to ensure boxes stay in a single row even on smaller screens.
3. Box F Positioning: In Style A, it required centering the text both vertically and horizontally (solved with internal flexbox), while in Style B, it required `position: fixed` to stay visible at the bottom right.