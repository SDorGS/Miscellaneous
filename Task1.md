
# Comment Management System Specification

You are given a comment management system that handles basic comment operations and caching. However, the current implementation is incomplete.
Complete the comment management system and its supporting classes to meet all requirements below.



---



## Data Models

### Comment Schema:

* **id** (String) - Unique identifier (UUID)
* **content** (String) - Comment text (1-1000 characters)
* **author_id** (String) - Reference to user identifier
* **created_at** (String) - Creation timestamp
* **updated_at** (String) - Last modification timestamp
* **is_deleted** (Boolean) - Soft deletion flag



---



## CommentView Class

Core comment management functionality class:

### Required Class Attributes:

* `database`: `DatabaseInterface` instance for data operations

### Required Methods:

```python
__init__(self, database: DatabaseInterface = None) -> None
post(self, request, *args, **kwargs) -> JsonResponse
get(self, request, *args, **kwargs) -> JsonResponse
put(self, request, *args, **kwargs) -> JsonResponse
delete(self, request, *args, **kwargs) -> JsonResponse
```



---



### **POST Operation (Create Comment):**

* Validates required fields (`content`, `author_id`)
* Checks content length limits (1–1000 characters)
* Creates comment with UUID and timestamps
* Caches comment data with TTL
* Returns success response with comment data



---



### **GET Operation (Retrieve Comment):**

* Validates `comment_id` parameter (returns `'Comment ID is required'` if missing)
* Checks cache for existing data
* Retrieves from database if cache miss
* Updates cache on database hit
* Filters deleted comments (returns `'Comment has been deleted'` for deleted comments)
* Returns `'Comment not found'` for non-existent comments
* Returns comment data for successful retrieval



---



### **PUT Operation (Update Comment):**

* Validates `comment_id` parameter (returns `'Comment ID is required'` if missing)
* Checks comment existence (returns `'Comment not found'` if non-existent)
* Checks deletion status (returns `'Cannot update deleted comment'` if deleted - 400 status)
* Validates author authorization (returns `'Unauthorized to update this comment'` if unauthorized)
* Updates comment content and timestamps
* Updates cache with new data
* Returns updated comment data with message `'Comment updated successfully'`



---



### **DELETE Operation (Soft Delete Comment):**

* Validates `comment_id` parameter (returns `'Comment ID is required'` if missing)
* Checks comment existence (returns `'Comment not found'` if non-existent)
* Checks if already deleted (returns `'Comment already deleted'` if previously deleted - 400 status)
* Validates author authorization (returns `'Unauthorized to delete this comment'` if unauthorized)
* Marks comment as deleted and sets its content to placeholder string `'[deleted]'`
* Invalidates comment cache
* Returns success confirmation with message `'Comment deleted successfully'`



---



## CommentSerializer Class

Handles comment data validation and serialization.

### Required Methods:

```python
__init__(self, instance=None, data=None) -> None
is_valid(self) -> bool
save(self, **kwargs) -> dict | None
```



---



### **Content Validation:**

* Required fields: `content`, `author_id`
* Content length: 1–1000 characters after trimming
* Structured error messages in format:

  ```json
  {"field": ["error message"]}
  ```
* If content is missing or empty after trimming → `'Content field is required'`
* If author_id is missing or empty → `'Author Id field is required'`



---



### **Save Operations:**

* Creates new comment with UUID for new instances
* Updates existing comment for instance-based saves
* Handles timestamps (`created_at`, `updated_at`)
* Returns comment data dictionary



---



## DatabaseInterface Class

Abstract database operations interface.

### Required Methods:

```python
get_comment(self, comment_id: str) -> dict | None
save_comment(self, comment_data: dict) -> bool
update_comment(self, comment_id: str, comment_data: dict) -> bool
```



---



### **Database Operations:**

* Support in-memory storage using dictionaries
* Handle CRUD operations with proper error handling
* Return `None` for non-existent entities
* Return `False` for failed operations



---



## DefaultDatabase Class

In-memory database implementation (inherits from `DatabaseInterface`).

### Storage Structure:

* `_comments`: Dictionary mapping `comment_id` to comment data

### Comment Management:

* Stores comments with unique identifiers
* Supports retrieval, creation, and updates
* Handles data persistence in memory



---



## Cache Class

Cache management with TTL support.

### Required Methods:

```python
@classmethod
read_from_cache(cls, key: str) -> Optional[str]

@classmethod
write_to_cache(cls, key: str, data: str, ttl: int = 3600) -> None

@classmethod
invalidate_cache(cls, key: str) -> None
```



---



### **Cache Strategy:**

* Comment cache keys: `"comment:{comment_id}"`
* TTL: 1 hour for comments
* Invalidation on all data modifications



---



## Supporting Classes

### **JsonResponse Class:**

HTTP response wrapper with headers and data access.

### **ValidationError Class:**

Custom exception with `message` and `status_code` attributes.

### **CacheDuration Enum:**

Cache duration constants:

* `ONE_HOUR`: 3600 seconds

### **APIView Class:**

Base API view with dispatch functionality and error handling.



---



## Business Rules

### **Comment Management Rules:**

* Users can only edit/delete their own comments
* Deleted comments show placeholder content
* Comments require valid author identifiers
* Soft deletion preserves data integrity



---



## Validation Rules

### **Data Validation Requirements:**

* Handle missing or invalid data gracefully
* Return validation errors in structured format
* Support both instance-based and data-based serialization
* Trim whitespace from text inputs
* Enforce character limits consistently



---



## Authorization Rules

### **Access Control:**

* Comment authors can update their own comments
* Comment authors can delete their own comments
* Unauthorized access returns 403 status
* Deleted comments cannot be modified
* Non-existent resources return 404 status



---



## Error Handling

### **Required Error Scenarios and Status Codes:**

<!-- Table starts here -->
| Scenario                                     | Status Code | Message                      |
| -------------------------------------------- | ----------- | ---------------------------- |
| Missing required parameters                  | 400         | –                            |
| Validation failures                          | 400         | With field errors            |
| Non-existent resources                       | 404         | `'Comment not found'`        |
| Unauthorized access                          | 403         | `'Unauthorized...'`          |
| Deleted resource access (GET)                | 404         | `'Comment has been deleted'` |
| Operations on deleted resources (PUT/DELETE) | 400         | `'Cannot update/delete...'`  |
| Server errors                                | 500         | With error logging           |

### **System Error Handling:**

* Unexpected exceptions: 500 status
* Traceback logging for debugging
* Graceful error responses with status flags
* All methods must return `JsonResponse` objects



---



## Response Format

All API methods must return `JsonResponse` objects with consistent structure:

### **Success Response (Create):**

```json
{
    "status": true,
    "message": "Comment created successfully",
    "data": {...}
}
```

### **Success Response (Retrieve):**

```json
{
    "status": true,
    "data": {...}
}
```

### **Error Response:**

```json
{
    "status": false,
    "message": "Error description",
    "errors": {...}
}
```



---



## Required Response Messages

### **Success Messages:**

* Comment creation: `'Comment created successfully'`
* Comment update: `'Comment updated successfully'`
* Comment deletion: `'Comment deleted successfully'`

### **Error Messages:**

* Comment not found: `'Comment not found'`
* Deleted comment access: `'Comment has been deleted'`
* Missing comment ID: `'Comment ID is required'`
* Unauthorized update: `'Unauthorized to update this comment'`
* Unauthorized deletion: `'Unauthorized to delete this comment'`
* Update deleted comment: `'Cannot update deleted comment'`
* Delete already deleted comment: `'Comment already deleted'`

### **Validation Error Messages:**

* Missing content: `'Content field is required'`
* Missing author_id: `'Author Id field is required'`
* Content too long: `'Content cannot exceed 1000 characters'`



---



## Cache Configuration

### **Cache Key Patterns:**

```json
{
    "comment": "comment:{comment_id}"
}
```

### **Cache TTL Values:**

* Comments: 1 hour (3600 seconds)



---



## Utility Functions

### **now():**

Returns current UTC timestamp in ISO format.



---



## Example Usage

```python
# Initialize system
database = DefaultDatabase()
comment_view = CommentView(database)

# Create comment
comment_request = TestRequest('POST', {
    'content': 'This is a test comment',
    'author_id': 'user123'
})
comment_response = comment_view.post(comment_request)
comment_id = comment_response.data['data']['id']

# Retrieve comment
get_response = comment_view.get(
    TestRequest('GET'),
    comment_id=comment_id
)

# Update comment
update_response = comment_view.put(
    TestRequest('PUT', {
        'content': 'Updated comment',
        'author_id': 'user123'
    }),
    comment_id=comment_id
)
```



---



## Important Implementation Requirements

### **Core Constraints:**

* No external dependencies — pure Python implementation
* In-memory storage using dictionaries
* Proper error handling with status codes
* Cache invalidation on data changes
* Authorization checks for sensitive operations

### **Data Integrity:**

* UUID generation for unique identifiers
* Timestamp management for audit trails
* Soft deletion to preserve references
* Author validation for comment operations

### **Performance Considerations:**

* Efficient dictionary-based lookups
* Cache-first retrieval strategy
* Minimal data serialization overhead
* Structured error responses

### **Architecture Patterns:**

* Interface-based database abstraction
* Dependency injection for database
* Serializer pattern for validation
* Cache-aside pattern for performance
* RESTful API design principles
