# Backend API Routes Documentation

## Overview

This document outlines all the API endpoints for our Yelp Clone backend built with Flask and Python. The API follows RESTful conventions and supports full CRUD operations for businesses, reviews, images, and user management. All endpoints return JSON responses and use standard HTTP status codes.

**Base URL:** `http://localhost:5000/api`

---

## Authentication Routes

### Register a User

Creates a new user account and returns the user's information with authentication token.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/register
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "johndoug",
      "email": "johndoug@users.io",
      "password": "password",
      "first_name": "John",
      "last_name": "Doug"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoug",
        "email": "johndoug@users.io",
        "first_name": "John",
        "last_name": "Doug",
        "profile_image_url": null,
        "created_at": "2024-01-15T10:30:00Z"
      },
      "token": "xyzabc456wxyyzsthvrst8796ruiv..."
    }
    ```

* Error Response: User already exists
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "Email address is already in use"
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "username": "Username is required",
        "email": "Valid email is required",
        "password": "Password must be at least 6 characters",
        "first_name": "First name is required",
        "last_name": "Last name is required"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information with authentication token.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "johndoug@users.io",
      "password": "password123"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoug",
        "email": "johndoug@users.io",
        "first_name": "John",
        "last_name": "Doug",
        "profile_image_url": null,
        "created_at": "2024-01-15T10:30:00Z"
      },
      "token": "xyzabc456wxyyzsthvrst8796ruiv..."
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Log Out a User

Logs out the current user by invalidating their authentication token.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/auth/logout
  * Headers:
    * Content-Type: application/json
    * Authorization: Bearer JWT_TOKEN

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully logged out"
    }
    ```

* Error Response: Authentication required
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### Get Current User Session

Returns the current user's information if authenticated.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/auth/session
  * Headers:
    * Authorization: Bearer JWT_TOKEN

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoug",
        "email": "johndoug@users.io",
        "first_name": "John",
        "last_name": "Doug",
        "profile_image_url": null,
        "created_at": "2024-01-15T10:30:00Z"
      }
    }
    ```

* Error Response: Authentication required
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

---

## User Routes

### Get User Profile

Returns a user's public profile information.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/users/:id
  * Headers: None required

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "johndoug",
      "first_name": "John",
      "last_name": "Doug",
      "profile_image_url": "https://example.com/profile.jpg",
      "created_at": "2024-01-15T10:30:00Z"
    }
    ```

* Error Response: User not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User not found"
    }
    ```

### Update User Profile

Updates the current user's profile information.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: /api/users/:id
  * Headers:
    * Content-Type: application/json
    * Authorization: Bearer JWT_TOKEN
  * Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Doug",
      "profile_image_url": "https://example.com/new-profile.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "johndoug",
      "email": "johndoug@users.io",
      "first_name": "John",
      "last_name": "Doug",
      "profile_image_url": "https://example.com/new-profile.jpg",
      "updated_at": "2024-01-16T14:20:00Z"
    }
    ```

* Error Response: Forbidden
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Access denied. You can only edit your own profile."
    }
    ```

---

## Business Routes

### Get All Businesses

Returns all businesses with pagination.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/businesses
  * Query Parameters:
    * page (optional): Page number (default: 1)
    * limit (optional): Items per page (default: 20)
  * Headers: None required

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "businesses": [
        {
          "id": 1,
          "name": "John's Pizza",
          "description": "Best pizza in town",
          "address": "123 Main St",
          "city": "San Francisco",
          "state": "CA",
          "zip_code": "94102",
          "phone": "(555) 123-4567",
          "price_range": 2,
          "latitude": 37.7749,
          "longitude": -122.4194,
          "average_rating": 4.5,
          "review_count": 25,
          "primary_image": "https://example.com/pizza.jpg",
          "categories": ["Restaurant", "Italian"],
          "owner": {
            "id": 2,
            "username": "pizzajohn"
          },
          "created_at": "2024-01-10T09:15:00Z"
        }
      ],
      "pagination": {
        "page": 1,
        "pages": 5,
        "per_page": 20,
        "total": 87
      }
    }
    ```

### Get Business by ID

Returns detailed information about a specific business.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/businesses/:id
  * Headers: None required

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John's Pizza",
      "description": "Best pizza in town with fresh ingredients",
      "address": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip_code": "94102",
      "country": "USA",
      "phone": "(555) 123-4567",
      "website": "https://johnspizza.com",
      "email": "info@johnspizza.com",
      "price_range": 2,
      "latitude": 37.7749,
      "longitude": -122.4194,
      "hours": {
        "monday": "9:00 AM - 10:00 PM",
        "tuesday": "9:00 AM - 10:00 PM",
        "wednesday": "9:00 AM - 10:00 PM",
        "thursday": "9:00 AM - 10:00 PM",
        "friday": "9:00 AM - 11:00 PM",
        "saturday": "10:00 AM - 11:00 PM",
        "sunday": "10:00 AM - 9:00 PM"
      },
      "average_rating": 4.5,
      "review_count": 25,
      "categories": ["Restaurant", "Italian"],
      "owner": {
        "id": 2,
        "username": "pizzajohn",
        "first_name": "John",
        "last_name": "Doug"
      },
      "created_at": "2024-01-10T09:15:00Z",
      "updated_at": "2024-01-15T16:45:00Z"
    }
    ```

* Error Response: Business not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business not found"
    }
    ```

### Create a Business

Creates a new business listing.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/businesses
  * Headers:
    * Content-Type: application/json
    * Authorization: Bearer JWT_TOKEN
  * Body:

    ```json
    {
      "name": "John's Pizza",
      "description": "Best pizza in town",
      "address": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip_code": "94102",
      "country": "USA",
      "phone": "(555) 123-4567",
      "website": "https://johnspizza.com",
      "email": "info@johnspizza.com",
      "price_range": 2,
      "latitude": 37.7749,
      "longitude": -122.4194,
      "hours_monday": "9:00 AM - 10:00 PM",
      "hours_tuesday": "9:00 AM - 10:00 PM",
      "hours_wednesday": "9:00 AM - 10:00 PM",
      "hours_thursday": "9:00 AM - 10:00 PM",
      "hours_friday": "9:00 AM - 11:00 PM",
      "hours_saturday": "10:00 AM - 11:00 PM",
      "hours_sunday": "10:00 AM - 9:00 PM",
      "category_ids": [1, 3]
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John's Pizza",
      "description": "Best pizza in town",
      "address": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip_code": "94102",
      "country": "USA",
      "phone": "(555) 123-4567",
      "website": "https://johnspizza.com",
      "email": "info@johnspizza.com",
      "price_range": 2,
      "latitude": 37.7749,
      "longitude": -122.4194,
      "hours": {
        "monday": "9:00 AM - 10:00 PM",
        "tuesday": "9:00 AM - 10:00 PM",
        "wednesday": "9:00 AM - 10:00 PM",
        "thursday": "9:00 AM - 10:00 PM",
        "friday": "9:00 AM - 11:00 PM",
        "saturday": "10:00 AM - 11:00 PM",
        "sunday": "10:00 AM - 9:00 PM"
      },
      "categories": ["Restaurant", "Italian"],
      "owner_id": 2,
      "created_at": "2024-01-16T10:30:00Z"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "name": "Business name is required",
        "address": "Address is required",
        "city": "City is required",
        "state": "State is required",
        "zip_code": "ZIP code is required",
        "price_range": "Price range must be between 1 and 4"
      }
    }
    ```

### Search Businesses

Search and filter businesses by various criteria.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/businesses/search
  * Query Parameters:
    * q (optional): Search query (business name)
    * category (optional): Category name
    * price_range (optional): Price range (1-4)
    * city (optional): City name
    * latitude (optional): Latitude for location search
    * longitude (optional): Longitude for location search
    * radius (optional): Search radius in miles (default: 5)
    * page (optional): Page number (default: 1)
    * limit (optional): Items per page (default: 20)
  * Headers: None required

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "businesses": [
        {
          "id": 1,
          "name": "John's Pizza",
          "description": "Best pizza in town",
          "address": "123 Main St",
          "city": "San Francisco",
          "state": "CA",
          "price_range": 2,
          "average_rating": 4.5,
          "review_count": 25,
          "primary_image": "https://example.com/pizza.jpg",
          "categories": ["Restaurant", "Italian"],
          "distance": 1.2
        }
      ],
      "search_criteria": {
        "query": "pizza",
        "category": "Restaurant",
        "price_range": 2,
        "city": "San Francisco"
      },
      "pagination": {
        "page": 1,
        "pages": 2,
        "per_page": 20,
        "total": 23
      }
    }
    ```

---

## Review Routes

### Get Business Reviews

Returns all reviews for a specific business.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/businesses/:id/reviews
  * Query Parameters:
    * page (optional): Page number (default: 1)
    * limit (optional): Items per page (default: 10)
    * sort (optional): Sort by 'newest', 'oldest', 'highest', 'lowest' (default: 'newest')
  * Headers: None required

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reviews": [
        {
          "id": 1,
          "rating": 5,
          "title": "Amazing pizza!",
          "content": "This place has the best pizza I have ever had. The crust was perfect and the toppings were fresh.",
          "created_at": "2024-01-15T10:30:00Z",
          "updated_at": "2024-01-15T10:30:00Z",
          "user": {
            "id": 3,
            "username": "foodlover",
            "first_name": "James",
            "last_name": "Smith"
          },
          "images": [
            {
              "id": 1,
              "image_url": "https://example.com/pizza-review.jpg",
              "caption": "Delicious margherita pizza"
            }
          ]
        }
      ],
      "business": {
        "id": 1,
        "name": "John's Pizza"
      },
      "pagination": {
        "page": 1,
        "pages": 3,
        "per_page": 10,
        "total": 25
      }
    }
    ```

* Error Response: Business not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business not found"
    }
    ```

### Create a Review

Creates a new review for a business.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/businesses/:id/reviews
  * Headers:
    * Content-Type: application/json
    * Authorization: Bearer JWT_TOKEN
  * Body:

    ```json
    {
      "rating": 5,
      "title": "Amazing pizza!",
      "content": "This place has the best pizza I've ever had. The crust was perfect and the toppings were fresh."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "rating": 5,
      "title": "Amazing pizza!",
      "content": "This place has the best pizza I've ever had. The crust was perfect and the toppings were fresh.",
      "user_id": 3,
      "business_id": 1,
      "created_at": "2024-01-16T10:30:00Z"
    }
    ```

* Error Response: Review already exists
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You have already reviewed this business"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "rating": "Rating must be between 1 and 5",
        "content": "Review content cannot be empty"
      }
    }
    ```

---

## Image Routes

### Upload Business Image

Uploads an image for a business.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/businesses/:id/images
  * Headers:
    * Content-Type: multipart/form-data
    * Authorization: Bearer JWT_TOKEN
  * Body: Form data
    * image: [Image file]
    * caption: "Beautiful storefront" (optional)
    * is_primary: false (optional)

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "image_url": "https://example.com/uploads/business-123.jpg",
      "caption": "Beautiful storefront",
      "is_primary": false,
      "business_id": 1,
      "uploaded_by_user_id": 2,
      "created_at": "2024-01-16T10:30:00Z"
    }
    ```

* Error Response: Invalid file type
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid file type. Only JPEG, PNG, and GIF files are allowed"
    }
    ```

### Upload Review Image

Uploads an image for a review.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/reviews/:id/images
  * Headers:
    * Content-Type: multipart/form-data
    * Authorization: Bearer JWT_TOKEN
  * Body: Form data
    * image: [Image file]
    * caption: "Delicious food" (optional)

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "image_url": "https://example.com/uploads/review-456.jpg",
      "caption": "Delicious food",
      "review_id": 1,
      "uploaded_by_user_id": 3,
      "created_at": "2024-01-16T10:30:00Z"
    }
    ```

* Error Response: Access denied
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You can only upload images to your own reviews"
    }
    ```
## Status Codes

- **200 OK** - Successful GET, PUT requests
- **201 Created** - Successful POST requests
- **204 No Content** - Successful DELETE requests
- **400 Bad Request** - Validation errors, malformed requests
- **401 Unauthorized** - Authentication required
- **403 Forbidden** - Access denied
- **404 Not Found** - Resource not found
- **409 Conflict** - Duplicate resource (e.g., user already reviewed business)
- **500 Internal Server Error** - Server errors