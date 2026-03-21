# Auth

S.no | Method | Endpoint | Description | Input | code | Status 
-- | -- | -- | -- | -- | -- | --
1 | POST | /api/auth/login | Register new user |UserInfo  | 204 | done
2 | POST | api/auth/login  | Login |UserInfo  | 204 | done


# Users

S.no | Method | Endpoint | Description | Input | code | Status 
-- | -- | -- | -- | -- | -- | --
1 | POST | /auth/register | Register new user |UserInfo  | 204 | done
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

| Method | Endpoint | Description | Status |
|--------|----------|-------------| --------|
| POST | /api/reviews | Create a review | Done |
| GET | /api/reviews/{reviewId} | Get review by ID | Done |
| PUT | /api/reviews/{reviewId} | Update review | Done |
| DELETE | /api/reviews/{reviewId} | Delete review | Done |
| GET | /api/reviews/all | Get all reviews (paginated) | Done |
| GET | /api/reviews/books/{bookId} | Get reviews by book (paginated) | Done |
| GET | /api/reviews/users/{userId} | Get reviews by user (paginated) | Done |
| GET | /api/reviews/books/{bookId}/average-rating | Get average rating for a book | Done |


# Reading_Status

| Method | Endpoint | Description |Status
|--------|----------|-------------|-------|
| POST | /api/reading-status | Create reading status | Done |
| GET | /api/reading-status/{statusId} | Get reading status by ID | Dpne
| PUT | /api/reading-status/{statusId} | Update reading status | DONE(fix bugs)
| DELETE | /api/reading-status/{statusId} | Delete reading status | Done
| GET | /api/reading-status/all | Get all reading statuses (paginated) | Done
| GET | /api/reading-status/users/{userId} | Get statuses by user (paginated) | Done
| GET | /api/reading-status/books/{bookId} | Get statuses by book (paginated) | Done
| GET | /api/reading-status/users/{userId}/books/{bookId} | Get status for a user-book pair | Done

# Lists

| Method | Endpoint | Description | Status
|--------|----------|-------------| ------
| POST | /api/lists | Create a new list | Done
| GET | /api/lists/{listId} | Get list by ID | Done 
| PUT | /api/lists/{listId} | Update list title and description | Done
| DELETE | /api/lists/{listId} | Delete a list | Done
| GET | /api/lists/all | Get all lists (paginated) | Done
| GET | /api/lists/users/{userId} | Get lists by user (paginated) | Done
| POST | /api/lists/{listId}/books/{bookId} | Add book to list | Done
| DELETE | /api/lists/{listId}/books/{bookId} | Remove book from list | Done
| GET | /api/lists/{listId}/books | Get books in a list (paginated) | Done
| GET | /api/lists/{listId}/books/count | Get book count in a list | Done

# Follower

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/followers/{followerId}/follow/{followingId} | Follow a user |
| DELETE | /api/followers/{followerId}/unfollow/{followingId} | Unfollow a user |
| GET | /api/followers/{userId}/followers | Get all followers of a user |
| GET | /api/followers/{userId}/following | Get all users a user is following |
| GET | /api/followers/{userId}/followers/count | Get follower count |
| GET | /api/followers/{userId}/following/count | Get following count |