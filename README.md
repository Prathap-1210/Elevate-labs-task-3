# Books REST API

**Elevate Labs Web Development Internship — Task 3**

A small REST API built using Node.js and Express to manage books. Each book has an `id`, `title`, and `author`. Books are stored in memory, so restarting the server clears the list and resets the ID counter. A frontend and database are not required for this task.

## Setup

From the `books-api` folder:

```bash
npm install
node server.js
```

The API runs at `http://localhost:3000`.

## Endpoints

| Method | Endpoint | Description | Success status |
| --- | --- | --- | --- |
| GET | `/books` | Return all books | 200 OK |
| POST | `/books` | Create a book | 201 Created |
| PUT | `/books/:id` | Update a book by ID | 200 OK |
| DELETE | `/books/:id` | Remove a book by ID | 204 No Content |

POST and PUT accept JSON in the request body:

```json
{
  "title": "The Hobbit",
  "author": "J. R. R. Tolkien"
}
```

Missing title or author returns `400 Bad Request`; updating or deleting an ID that does not exist returns `404 Not Found`.

## Testing

Tested with Postman using 21 book records. GET returned the books, POST created *The Hobbit* as ID 22, PUT updated ID 22 to *The Lord of the Rings*, DELETE returned 204 for ID 22, and a final GET showed the original 21 books. Screenshots are in [`screenshots/`](screenshots/).

| Screenshot | What it shows |
| --- | --- |
| [01-get-books.webp](screenshots/01-get-books.webp) | GET `/books` with the initial records |
| [02-post-book.webp](screenshots/02-post-book.webp) | POST `/books`, 201 Created |
| [03-put-book.webp](screenshots/03-put-book.webp) | PUT `/books/22`, 200 OK |
| [04-delete-book.webp](screenshots/04-delete-book.webp) | DELETE `/books/22`, 204 No Content |
| [05-final-get.webp](screenshots/05-final-get.webp) | GET `/books` after deletion |

## Repository files

Place this README, `.gitignore`, and the `screenshots` folder alongside your own `server.js`, `package.json`, and `package-lock.json`. The `.gitignore` excludes `node_modules/`; reinstall dependencies using `npm install` after cloning.
