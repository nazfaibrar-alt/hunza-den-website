# Hunza Den Website

A responsive restaurant website built with Node.js, Express, HTML, CSS and vanilla JavaScript.

## Run locally

1. Install [Node.js](https://nodejs.org/) if it is not already installed.
2. Open this folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   npm start
   ```

5. Open http://localhost:3000 in your browser.

## Project structure

```text
hunza-den-website/
├── public/
│   ├── assets/
│   │   ├── menu-den-smokehouse.jpg
│   │   └── menu-food.jpg
│   ├── index.html
│   ├── style.css
│   └── script.js
├── server.js
├── package.json
└── README.md
```

## Before publishing

- Confirm the address and opening hours shown in the Visit section.
- Add the restaurant's official phone number / WhatsApp ordering link.
- Replace the sample Unsplash food and interior photos with approved Hunza Den photographs if desired.
- Add the official Instagram profile URL.
- Review the menu images and current prices.

## Publish to GitHub

Create a new empty repository on GitHub. In this project folder's terminal, run:

```bash
git init
git add .
git commit -m "Create Hunza Den restaurant website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the URL with your own GitHub repository URL.

Note: GitHub stores the source code, but it does not run the Express server. To put this Node.js website online, deploy it to a Node.js host such as Render or Railway and connect your GitHub repository.
