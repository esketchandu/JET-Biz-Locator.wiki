# Database Schema Documentation

## Overview

This document outlines the complete database schema for our Yelp clone application. The schema is designed to support a full-featured business review platform where users can discover local businesses, write reviews, upload images, and connect with friends. 

The database consists of 7 core tables that handle user management, business listings, reviews, categorization, and image storage. Key features supported include business CRUD operations, user reviews with ratings, search and filtering by name/category/price, image management for both businesses and reviews, Google Maps integration for location services, and a friendship system for social features.

The schema follows relational database best practices with proper normalization, foreign key constraints, and indexing for optimal performance. All tables include timestamp tracking for audit purposes and are designed to scale efficiently as the platform grows.

## Database Schema Diagram

*Entity Relationship Diagram showing all tables and their relationships*

<img width="1730" height="1796" alt="db_schema_diagram" src="https://github.com/user-attachments/assets/00679317-962d-4f91-ab6a-3fa0ac0a0812" />



## Tables

## users

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| username | VARCHAR(50) | Not Null, Unique |
| email | VARCHAR(100) | Not Null, Unique |
| password_hash | VARCHAR(255) | Not Null |
| first_name | VARCHAR(50) | Not Null |
| last_name | VARCHAR(50) | Not Null |
| profile_image_url | VARCHAR(255) | Nullable |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |

## businesses

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| owner_id | INTEGER | Not Null, Foreign Key → users.id |
| name | VARCHAR(100) | Not Null |
| description | TEXT | Nullable |
| address | VARCHAR(255) | Not Null |
| city | VARCHAR(100) | Not Null |
| state | VARCHAR(50) | Not Null |
| zip_code | VARCHAR(20) | Not Null |
| country | VARCHAR(50) | Default: 'USA' |
| phone | VARCHAR(20) | Nullable |
| website | VARCHAR(255) | Nullable |
| email | VARCHAR(100) | Nullable |
| price_range | INTEGER | Nullable, Check: 1-4 (1=$, 2=$$, 3=$$$, 4=$$$$) |
| latitude | DECIMAL(10,8) | Nullable, Google Maps coordinates |
| longitude | DECIMAL(11,8) | Nullable, Google Maps coordinates |
| hours_monday | VARCHAR(50) | Nullable, Format: "9:00 AM - 9:00 PM" or "Closed" |
| hours_tuesday | VARCHAR(50) | Nullable |
| hours_wednesday | VARCHAR(50) | Nullable |
| hours_thursday | VARCHAR(50) | Nullable |
| hours_friday | VARCHAR(50) | Nullable |
| hours_saturday | VARCHAR(50) | Nullable |
| hours_sunday | VARCHAR(50) | Nullable |
| is_active | BOOLEAN | Default: true |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |

## categories

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| name | VARCHAR(100) | Not Null, Unique |
| description | TEXT | Nullable |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |


## businessCategories

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| business_id | INTEGER | Not Null, Foreign Key → businesses.id |
| category_id | INTEGER | Not Null, Foreign Key → categories.id |

**Constraints:**
- Unique constraint on (business_id, category_id)

## reviews

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| user_id | INTEGER | Not Null, Foreign Key → users.id |
| business_id | INTEGER | Not Null, Foreign Key → businesses.id |
| rating | INTEGER | Not Null, Check: 1-5 stars |
| title | VARCHAR(100) | Nullable |
| content | TEXT | Nullable |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |

**Constraints:**
- Unique constraint on (user_id, business_id) - one review per user per business

## businessImages

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| business_id | INTEGER | Not Null, Foreign Key → businesses.id |
| uploaded_by_user_id | INTEGER | Not Null, Foreign Key → users.id |
| image_url | VARCHAR(255) | Not Null |
| caption | TEXT | Nullable |
| is_primary | BOOLEAN | Default: false, Primary business photo for listings |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |

## reviewImages

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | INTEGER | Primary Key, Auto Increment |
| review_id | INTEGER | Not Null, Foreign Key → reviews.id |
| uploaded_by_user_id | INTEGER | Not Null, Foreign Key → users.id |
| image_url | VARCHAR(255) | Not Null |
| caption | TEXT | Nullable |
| is_primary | BOOLEAN | Default: false, Primary review photo for display |
| created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Default: CURRENT_TIMESTAMP |


