# Backend Routes

## API Endpoints

### Users
* `GET /api/users` - returns user information based on search query and filters
* `GET /api/users/:userId` - shows profile page of the specified user
* `POST /api/users` - create a new account
* `PATCH /api/users/` - update user's profile information

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Passions
* `GET /api/passions` - returns an index of "passions" that users can pick from
* `GET /api/passions/:passionId/events` - returns an index of upcoming events for that associated passion

### Conversations
* `GET /api/conversations` - returns an index of the user's conversations with others
* `POST /api/conversations` - initiates a new conversation with another user

### Messages
* `GET /api/conversations/:conversationId/messages` - returns all messages for that specific conversation
* `POST /api/conversations/:conversationId/messages` - send a new message

### Questions
* `GET /api/questions` - returns index of answered questions
* `POST /api/questions/:questionId` - form for answering to a question
* `PATCH /api/questions/:questionId` - form for updating the answer to a question
* `GET /api/:userId/questions` - returns questions that a user has answered and their responses