# Users

 
1 | POST | /auth/register | Register new user |UserInfo  | 204 | done
-- | -- | -- | -- | -- | -- | --
2 | GET | /users/{userId} | Get user profile |UserId  | UserProfile  | done
3 | GET | /users/all | Get all users  |UserInfo  |  | done
4 | PUT | /users/{userId} | Update user profile | UserId  |  | done
5 | DELETE | /users/{userId} | Delete user account |UserId  | 204 | done
6 | GET | /users/search | Search users by username |UserName  | List matching userName | Done
7 | GET | /auth/health | Health check | -  | returns status | done

 
# Books

| Method | Endpoint | Description | Status 
|--------|----------|-------------|--------|
| POST | /api/books/add-book | Create a new book | Done |
| GET | /api/books/{bookId} | Get book by ID | Done 
| GET | /api/books/all | Get all books (paginated) | Done
| GET | /api/books/search/title | Search by title (case-insensitive) | Done
| GET | /api/books/search/author | Search by author (case-insensitive) | Done
| PUT | /api/books/{bookId} | Update book details | Done
| DELETE | /api/books/{bookId} | Delete book | Done 


# Reviews 

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/reviews | Create a review |
| GET | /api/reviews/{reviewId} | Get review by ID |
| PUT | /api/reviews/{reviewId} | Update review |
| DELETE | /api/reviews/{reviewId} | Delete review |
| GET | /api/reviews/all | Get all reviews (paginated) |
| GET | /api/reviews/books/{bookId} | Get reviews by book (paginated) |
| GET | /api/reviews/users/{userId} | Get reviews by user (paginated) |
| GET | /api/reviews/books/{bookId}/average-rating | Get average rating for a book |