🧪 Interactive Periodic Table
A lightweight, responsive, and interactive Periodic Table of Elements built with HTML5, CSS Grid, and Vanilla JavaScript. This project is designed to be a clean educational reference and a foundation for chemistry-related web applications.

Features
Complete Data: Includes all 118 elements, from Hydrogen to Oganesson.

CSS Grid Layout: Uses a custom grid system to maintain the standard 18-column chemical layout.

Color-Coded Categories: Elements are visually categorized by their chemical properties:

Alkali Metals, Noble Gases, Transition Metals, Lanthanides, etc.

Mobile Friendly: A table-wrapper ensures the table is scrollable on small screens without breaking the layout.

Interactive Hooks: Each element is clickable, logging the selection details to the browser console.

Technology StackComponentTechnologyStructureHTML5StylingCSS3 (Grid & Flexbox)LogicJavaScript (ES6+)

Project Structure
Bash
├── index.html   # Main structure and interactivity
├── style.css    # Layout and color definitions
└── README.md    # Project documentation

Getting Started
Clone the Repo

Bash
git clone https://github.com/your-username/periodic-table.git

Run Locally
Open index.html in your preferred browser. No server or installation is required.

View Selection Details
Press F12 (or Cmd + Option + I on Mac) and open the Console tab. Click any element to see its name and symbol logged.

CSS Logic
The layout relies on specific classes for grid positioning:

.c1 through .c18: Used to force elements into specific columns.

.lanthanide-row & .actinide-row: Used to offset the f-block elements at the bottom.

Future Roadmap
[ ] Detail Modals: Show atomic mass, density, and melting points on click.

[ ] Search & Filter: Highlight specific groups (e.g., "Show only Halogens").

[ ] Dark Mode: Add a toggle for easier viewing at night.

[ ] Quiz Mode: A "Hide and Seek" mode to test element placement knowledge.

📄 License
This project is open-source and available under the MIT License.

Note: Ensure your style.css file contains the corresponding class definitions for .periodic-table, .element, and the color categories to see the table in its full glory!
