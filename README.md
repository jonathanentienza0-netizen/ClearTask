# ClearTask
 Project Name: ClearTask

# Technology Stack:
- HTML
- Javascript
- Supabase
- Vercel
- GitHub

# Installation and Setup
1. clone the repository:
https://github.com/jonathanentienza0-netizen/ClearTask.git
2. Open the downloaded ClearTask folder in Visual Studio Code
3. Open the frontend folder and locate index.html
4. Right-click index.html then select Open with Live Server.
5. The website will open in your default browser using the local address provided by the Live Server.

# Backend Configuration 
ClearTask uses Supabase for authentication, database operations, and file storage.

The Supabase project configuration is currently referenced by the frontend JavaScript file. The .env.example file documents the required configuration variable names. Since the current frontend is a static HTML/CSS/JavaScript application, copying values into a .env file alone will not automatically make them available to browser JavaScript.

Important: Never include a Supabase service role key in the frontend or public repository

# Deployment

ClearTask is deployed using Vercel and connected to the GitHub repository.

Production Website: https://cleartask-ecru.vercel.app

Changes pushed to the main branch are automatically deployed through Vercel.