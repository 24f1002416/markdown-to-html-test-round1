# markdown-to-html-test

## Summary
Publish a static page that converts input.md from attachments to HTML with marked, renders it inside #markdown-output, and loads highlight.js for code blocks.

## Setup
This is a static web application. No build step required.

## Usage
1. Clone the repository
2. Open `index.html` in a web browser
3. Or deploy to GitHub Pages for online access

## Code Explanation
This application implements the following features:
- !!document.querySelector("script[src*='marked']") or marked library loaded
- !!document.querySelector("script[src*='highlight.js']") or highlight.js loaded
- document.querySelector('#markdown-output').innerHTML.includes('<h')

## License
MIT License - See LICENSE file for details
