# ForumHub 💬

A community forum where users post text, images and videos, comment and react, with an admin panel for moderation.

## Features
- Sign up, log in and password reset (JWT and bcrypt)
- Create, edit and delete posts with image or video uploads
- Comments, likes and dislikes, search and category filters
- Public or private posts
- Admin dashboard for managing users and content

## Stack
React, Vite, Bootstrap, Chart.js, Node.js, Express, MongoDB

## Run locally
Server (copy `.env.example` to `.env` and fill it in):

    cd server
    npm install
    npm run seed:admin
    npm run dev

The admin login is `admin@example.com` with your `ADMIN_PASSWORD`.

Client:

    cd client
    npm install
    npm run dev
