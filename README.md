# API Testing using Postman

This project demonstrates basic API testing using Postman on JSONPlaceholder APIs.

## APIs Tested
- GET /posts/1
- POST /posts
- PUT /posts/1
- DELETE /posts/1

## Validations Performed
- Status code checks (200, 201)
- Response structure validation
- Field validation (id, title)

## Tools Used
- Postman
- JavaScript (test scripts)

## Sample Test
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
