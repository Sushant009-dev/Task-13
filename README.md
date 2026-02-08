# Task-13
1) Understand how REST APIs work (GET, POST, PUT, DELETE)

REST APIs are how apps talk to backend servers using HTTP.

✅ Common HTTP methods

GET → Fetch data
Example:
GET /api/users/101

POST → Create new data
Example:
POST /api/users

PUT → Update full data (replace)
Example:
PUT /api/users/101

PATCH → Update partial data
Example:
PATCH /api/users/101

DELETE → Delete data
Example:
DELETE /api/users/101

REST API structure

A request usually contains:

URL endpoint: /api/users/101

Headers: Authorization, Content-Type

Body (for POST/PUT/PATCH)

A response contains:

HTTP status code

Response headers

JSON output

2) Configure an API in Postman (URL, headers, body)
✅ In Postman do this:

Click New → HTTP Request

Select method: GET / POST / PUT / DELETE

Add endpoint URL:

https://example.com/api/users


Add headers:

Content-Type: application/json

Authorization: Bearer <token> (if required)

Add body (POST/PUT):

Select Body → raw → JSON
Example:

{
  "name": "Sushant",
  "email": "sushant@test.com"
}

3) Test API authentication (valid + invalid credentials)

This step checks if login/auth is properly enforced.

Example:

POST /api/login

Valid request:

{
  "email": "user@test.com",
  "password": "Password123"
}


Expected response:

200 OK

token returned

Invalid credentials test:

wrong password

random email

empty password

Expected secure response:

401 Unauthorized

error message should be generic:
✅ "Invalid credentials"
❌ not "User not found" (user enumeration risk)

4) Remove authentication headers and resend requests

This checks broken authentication.

Example:

GET /api/profile

Test:

Send request with token → works

Remove Authorization header → resend

Expected secure behavior:

401 Unauthorized
or 403 Forbidden

Vulnerable if:
✅ API still returns private data without auth

5) Modify resource identifiers (Broken Authorization / IDOR)

This is BOLA/IDOR (one of the most common API vulnerabilities).

Example:

GET /api/orders/5001

Test:

Login as User A

Get your order:
GET /api/orders/5001

Change order ID:
GET /api/orders/5002

Expected secure behavior:

403 Forbidden
or

404 Not Found (some apps hide existence)

Vulnerable if:
✅ you can access other user’s order details

6) Send malformed/unexpected inputs (Input validation testing)

This checks:

SQL Injection

XSS

Command injection

server crashes

weak validation

Examples of bad input:
Instead of integer ID:

GET /api/users/abc

Expected:

400 Bad Request

SQLi test:

GET /api/users/1 OR 1=1

Expected:

400

or safe error message

Vulnerable signs:
❌ 500 Internal Server Error
❌ SQL error in response
❌ returns all users
