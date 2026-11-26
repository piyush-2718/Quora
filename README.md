# Quora

A Quora-style posting app built with **Node.js, Express and EJS**. Users can view all posts, create a new post, open a post in detail, edit a post and delete a post. It is a hands-on project to practise **RESTful routing and CRUD operations**.

<!-- Add a screenshot: ![Quora Clone screenshot](screenshots/home.png) -->

## Features

- View all posts on one page
- Create a new post with a username and content
- View a single post in detail
- Edit an existing post
- Delete a post
- Unique post IDs generated with `uuid`
- `PATCH` and `DELETE` requests from HTML forms using `method-override`

## Tech Stack

| Area | Technology |
|------|------------|
| Runtime | Node.js |
| Server framework | Express.js |
| Templating | EJS |
| Styling | HTML, CSS |
| Utilities | uuid, method-override |

## REST Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Landing page |
| GET | `/posts` | List all posts |
| GET | `/posts/new` | Form to create a post |
| POST | `/posts` | Create a post |
| GET | `/posts/:id` | View one post in detail |
| GET | `/posts/:id/edit` | Form to edit a post |
| PATCH | `/posts/:id` | Update a post |
| DELETE | `/posts/:id` | Delete a post |

## Project Structure

```
Quora-Clone/
├── index.js          # Express server and routes
├── package.json
├── public/
│   └── style.css     # Static styles
└── views/
    ├── home.ejs      # Landing page
    ├── index.ejs     # All posts
    ├── new.ejs       # Create post form
    ├── show.ejs      # Post detail
    └── edit.ejs      # Edit post form
```

## Getting Started

**Prerequisites:** [Node.js](https://nodejs.org/) installed.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Quora-Clone.git
cd Quora-Clone

# 2. Install dependencies
npm install

# 3. Start the server
node index.js
```

Open **http://localhost:8080** in your browser.

## Notes

Posts are stored in an in-memory array, so they reset whenever the server restarts. There is no database or user login yet.

## Future Improvements

- Store posts in a database (MySQL or MongoDB) so they persist
- Add user authentication
- Add answers, comments and likes
- Improve the UI and make it responsive

## Author

**Piyush Kumar**, B.Tech IT student at BPIT, Delhi
[GitHub](https://github.com/<your-username>) · [LinkedIn](<your-linkedin-url>)
