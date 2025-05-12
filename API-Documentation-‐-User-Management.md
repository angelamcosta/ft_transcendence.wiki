# API Documentation - User Management

## Base URL
`https://user:8000/api`

## Authentication
All endpoints (except where noted) require authentication via cookies.

## User Endpoints

### Get All Users
- **Endpoint**: `GET /users/`
- **Description**: Retrieve a list of all users (only returns ID and display name)
- **Response**: 
  ```json
  [
    {
      "id": "user1",
      "display_name": "John Doe"
    },
    {
      "id": "user2",
      "display_name": "Jane Smith"
    }
  ]
  ```

### Get User by ID
- **Endpoint**: `GET /users/:id`
- **Description**: Retrieve a specific user's details
- **Response**: 
  ```json
  {
    "id": "user1",
    "display_name": "John Doe",
    "avatar": "filename.png"
  }
  ```

### Update User
- **Endpoint**: `PUT /users/:id`
- **Description**: Update user information (email and/or display name)
- **Body Parameters**:
  - `email` (string, optional)
  - `display_name` (string, optional)
- **Response**: 
  ```json
  {
    "message": "User updated successfully"
  }
  ```

### Delete User
- **Endpoint**: `DELETE /users/:id`
- **Description**: Delete a user account
- **Response**: 
  ```json
  {
    "message": "User deleted successfully"
  }
  ```

## Avatar Endpoints

### Get User Avatar
- **Endpoint**: `GET /users/:id/avatar`
- **Description**: Retrieve a user's avatar image
- **Response**: Image file

### Upload Avatar
- **Endpoint**: `PUT /users/:id/avatar`
- **Description**: Upload a new avatar image (JPEG, JPG or PNG, max 2MB)
- **Request**: Multipart form with avatar file
- **Response**: 
  ```json
  {
    "message": "Avatar uploaded successfully",
    "avatar": "newfilename.png"
  }
  ```

### Delete Avatar
- **Endpoint**: `DELETE /users/:id/avatar`
- **Description**: Remove user's avatar (reverts to default)
- **Response**: 
  ```json
  {
    "message": "Avatar deleted successfully"
  }
  ```

## Block/Unblock Endpoints

### Block User
- **Endpoint**: `POST /users/:id/block`
- **Description**: Block another user (automatically removes friendship if exists)
- **Response**: 
  ```json
  {
    "message": "User blocked successfully"
  }
  ```

### Unblock User
- **Endpoint**: `POST /users/:id/unblock`
- **Description**: Unblock a previously blocked user
- **Response**: 
  ```json
  {
    "message": "User unblocked successfully"
  }
  ```

## Friend Endpoints

### Get All Friends
- **Endpoint**: `GET /users/:id/friends`
- **Description**: Retrieve a list of all friends (accepted friendships)
- **Response**: 
  ```json
  [
    {
      "display_name": "Jane Smith",
      "avatar": "filename.png",
      "id": "user2"
    }
  ]
  ```

### Get Friend Status
- **Endpoint**: `GET /users/:id/friends/:friend_id`
- **Description**: Check friendship status with specific user
- **Response**: 
  ```json
  {
    "friend": {
      "display_name": "Jane Smith",
      "avatar": "filename.png",
      "id": "user2"
    }
  }
  ```

### Send Friend Request
- **Endpoint**: `POST /users/:id/friends/add`
- **Description**: Send a friend request to another user
- **Response**: 
  ```json
  {
    "message": "Friend request sent"
  }
  ```

### Accept Friend Request
- **Endpoint**: `PUT /users/:id/friends/accept`
- **Description**: Accept a pending friend request
- **Response**: 
  ```json
  {
    "message": "Friend request accepted"
  }
  ```

### Reject Friend Request
- **Endpoint**: `PUT /users/:id/friends/reject`
- **Description**: Reject a pending friend request
- **Response**: 
  ```json
  {
    "message": "Friend request rejected"
  }
  ```

### Remove Friend
- **Endpoint**: `DELETE /users/:id/friends`
- **Description**: Remove a friend (delete friendship)
- **Response**: 
  ```json
  {
    "message": "Friend removed"
  }
  ```

### Get Friend Requests
- **Endpoint**: `GET /users/:id/friends/requests`
- **Description**: Retrieve all pending friend requests
- **Response**: 
  ```json
  [
    {
      "user_id": "user2",
      "friend_id": "user1",
      "friendship_status": "pending"
    }
  ]
  ```

## Error Responses
All endpoints can return the following error responses:
- `401 Unauthorized` - Invalid or missing authentication
- `403 Forbidden` - User not authorized for action
- `404 Not Found` - Resource not found
- `409 Conflict` - Conflict with current state
- `500 Internal Server Error` - Server/database error

The error response format is:
```json
{
  "error": "Error message",
  "message": "Detailed error message"
}
```