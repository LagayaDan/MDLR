# Project Blueprint: MDLR Logistic Services Website

## Overview

This document outlines the structure, design, and features of the MDLR Logistic Services website. The site is a modern, responsive, and user-friendly platform designed to showcase the company's services and provide an easy way for customers to get in touch. A key feature of this application is the integration of a powerful, generative AI assistant powered by Gemini to provide intelligent and conversational support to users.

## Project Structure

- `index.html`: The main landing page.
- `about.html`: A page describing the company's mission and values.
- `services.html`: A page detailing the logistics services offered.
- `contact.html`: A page with a contact form and company details.
- `style.css`: The main stylesheet for the entire website.
- `main.js`: A JavaScript file for general site-wide functionality (e.g., mobile navigation).
- `chatbot.js`: A JavaScript module that powers the AI assistant, implemented as a Web Component.
- `firebase-config.js`: A file to store the Firebase project configuration (requires user input).
- `dlogo.png`: The favicon for the website.
- `hlogo.png`: The logo used in the header.

## Design and Styling

- **Layout:** Responsive and mobile-first design, with a sticky header for easy navigation.
- **Color Palette:** A professional and modern color scheme with a primary color of `#08D9D6` (a bright teal) and an accent color of `#023047` (a dark blue).
- **Typography:** Clean and readable fonts are used throughout the site.
- **Components:** The site uses custom web components, such as the `chat-bot` component, to encapsulate functionality and promote reusability.

## Features

### Core Features

- **Responsive Navigation:** The navigation bar is responsive and collapses into a dropdown menu on smaller screens.
- **Multi-Page Layout:** The website is organized into logical pages for Home, About, Services, and Contact.
- **Contact Form:** A functional contact form allows users to send messages to the company.
- **Embedded Map:** An embedded Google Map on the contact page shows the company's location.

### AI Assistant (Powered by Gemini)

This is the most advanced feature of the website, providing a powerful and intelligent way for users to interact with the company.

- **Implementation:** The AI assistant is implemented as a Web Component (`<chat-bot>`) and is available on all pages of the site.
- **Technology:** It uses the Firebase AI SDK to connect to Google's Gemini Pro model.
- **Functionality:**
    - **Natural Language Understanding:** The assistant can understand and respond to a wide range of user queries in a conversational manner.
    - **Context-Aware Responses:** The assistant is provided with a system prompt that gives it context about MDLR Logistic Services, its offerings, and its contact information. This ensures that the responses are relevant and accurate.
    - **Generative AI:** The assistant is not limited to predefined responses. It can generate new, helpful, and human-like text on the fly.
    - **Error Handling:** The assistant has built-in error handling to gracefully manage any issues with AI initialization or response generation.
- **User Experience:**
    - **Loading Indicator:** A loading indicator provides visual feedback to the user while the AI is generating a response.
    - **Seamless Integration:** The chat widget is designed to be a non-intrusive yet easily accessible part of the user interface.

## Current Plan: AI Assistant Upgrade

This section details the plan that was executed to upgrade the AI assistant from a simple, rule-based chatbot to a generative AI powered by Gemini.

1.  **Update Project Configuration:** The `.idx/mcp.json` file was updated to include the necessary Firebase server configuration.
2.  **Add Firebase SDKs:** The Firebase and Vertex AI SDKs were added to all HTML pages (`index.html`, `about.html`, `services.html`, `contact.html`).
3.  **Create Firebase Config File:** A `firebase-config.js` file was created to hold the Firebase project credentials. **This file requires user input.**
4.  **Rewrite Chatbot Logic:** The `chatbot.js` file was completely rewritten to:
    - Initialize Firebase and the Gemini Pro model.
    - Send user input to the Gemini model for a generative response.
    - Provide a system prompt to the AI for context.
    - Include a loading indicator and error handling.
5.  **Update Blueprint:** This `blueprint.md` file was created to document the new feature and the overall project structure.
