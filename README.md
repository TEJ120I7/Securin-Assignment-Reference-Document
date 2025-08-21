# Securin Assignment Reference Document

---

This document provides a comprehensive guide for completing the Recipe Data Collection and API Development assessment. Follow the steps below to parse the provided JSON file, store data in a database, develop a RESTful API, and create a frontend interface. The tech stack options are specified, and you can choose the combination that best suits your skills.

## Assignment Overview

**Objective**: Parse a JSON file containing recipe data, store it in a database, develop a RESTful API to expose the data, and create a React-based frontend to display and filter recipes.

**Tech Stack Options**:

- **Frontend**: React
- **Backend**: Node.js (with Express) or Spring Boot
- **Database**: SQL (e.g., PostgreSQL, MySQL) or MongoDB

**Deliverables**:

1. Source code (preferably in a Git repository) for parsing JSON, database storage, and API implementation.
2. Database schema and setup scripts.
3. Instructions for testing the API.
4. A React-based frontend to display and filter recipes.

## Steps to Complete the Assignment

### Step 1: Parse the JSON Data

- **Task**: Read and parse the provided `US_recipes.json` file, which contains recipe records.
- **Details**:
    - The JSON file includes recipes with fields like `cuisine`, `title`, `rating`, `prep_time`, `cook_time`, `total_time`, `description`, `nutrients`, `serves`, etc.
    - Handle `NaN` values for numeric fields (`rating`, `prep_time`, `cook_time`, `total_time`) by converting them to `NULL` during parsing.
- **Implementation**:
    - Use a JSON parsing library (e.g., `JSON.parse` in Node.js, `ObjectMapper` in Spring Boot, or MongoDB's JSON utilities).
    - Check for `NaN` or invalid data using conditional logic (e.g., `isNaN()` in JavaScript or equivalent checks in Java).
    - Example (Node.js):
        
        ```jsx
        const fs = require('fs');
        const data = JSON.parse(fs.readFileSync('US_recipes.json'));
        Object.values(data).forEach(recipe => {
          recipe.rating = isNaN(recipe.rating) ? null : recipe.rating;
          recipe.prep_time = isNaN(recipe.prep_time) ? null : recipe.prep_time;
          recipe.cook_time = isNaN(recipe.cook_time) ? null : recipe.cook_time;
          recipe.total_time = isNaN(recipe.total_time) ? null : recipe.total_time;
        });
        ```
        

### Step 2: Store Data in a Database

- **Task**: Design and implement a database schema to store the specified fields: `cuisine`, `title`, `rating`, `prep_time`, `cook_time`, `total_time`, `description`, `nutrients`, `serves`.
- **Database Options**:
    - **SQL (e.g., PostgreSQL)**:
        - Create a `recipes` table with columns for each field.
        - Use `FLOAT` for `rating`, `INTEGER` for `prep_time`, `cook_time`, and `total_time`, `VARCHAR` for `cuisine`, `title`, and `serves`, `TEXT` for `description`, and `JSONB` for `nutrients`.
        - Example schema (PostgreSQL):
            
            ```sql
            CREATE TABLE recipes (
              id SERIAL PRIMARY KEY,
              cuisine VARCHAR(100),
              title VARCHAR(255),
              rating FLOAT,
              prep_time INTEGER,
              cook_time INTEGER,
              total_time INTEGER,
              description TEXT,
              nutrients JSONB,
              serves VARCHAR(50)
            );
            ```
            
        - Insert parsed JSON data, ensuring `NaN` values are stored as `NULL`.
    - **MongoDB**:
        - Create a `recipes` collection where each document mirrors the JSON structure.
        - Store `nutrients` as a nested object.
        - Example insertion (MongoDB Node.js driver):
            
            ```jsx
            const { MongoClient } = require('mongodb');
            async function insertRecipes(data) {
              const client = new MongoClient('mongodb://localhost:27017');
              await client.connect();
              const db = client.db('recipes_db');
              await db.collection('recipes').insertMany(Object.values(data));
              await client.close();
            }
            ```
            
- **Handling NaN**: Ensure `NaN` values are converted to `null` before insertion to maintain data integrity.

### Step 3: Develop the RESTful API

- **Task**: Create two API endpoints using Node.js (Express) or Spring Boot to expose the recipe data.
- **Endpoints**:
    1. **Get All Recipes (Paginated and Sorted by Rating)**:
        - **URL**: `/api/recipes`
        - **Method**: GET
        - **Query Parameters**:
            - `page` (default: 1)
            - `limit` (default: 10)
        - **Response**: JSON with `page`, `limit`, `total`, and `data` (list of recipes sorted by rating in descending order).
        - Example (Node.js/Express):
            
            ```jsx
            app.get('/api/recipes', async (req, res) => {
              const page = parseInt(req.query.page) || 1;
              const limit = parseInt(req.query.limit) || 10;
              const skip = (page - 1) * limit;
              const recipes = await db.collection('recipes')
                .find()
                .sort({ rating: -1 })
                .skip(skip)
                .limit(limit)
                .toArray();
              const total = await db.collection('recipes').countDocuments();
              res.json({ page, limit, total, data: recipes });
            });
            ```
            
    2. **Search Recipes**:
        - **URL**: `/api/recipes/search`
        - **Method**: GET
        - **Query Parameters**:
            - `calories` (e.g., `<=400`, `>=200`, `=300`)
            - `title` (partial match)
            - `cuisine` (exact match)
            - `total_time` (e.g., `<=120`)
            - `rating` (e.g., `>=4.5`)
        - **Response**: JSON with `data` (list of matching recipes).
        - Example (Spring Boot):
            
            ```java
            @GetMapping("/api/recipes/search")
            public ResponseEntity<Map<String, List<Recipe>>> searchRecipes(
                @RequestParam(required = false) String calories,
                @RequestParam(required = false) String title,
                @RequestParam(required = false) String cuisine,
                @RequestParam(required = false) String total_time,
                @RequestParam(required = false) String rating) {
              // Build query based on parameters
              // Example for SQL: Use dynamic query with LIKE for title, etc.
              // Example for MongoDB: Use $regex for title, $lte/$gte for numeric filters
              List<Recipe> recipes = recipeService.searchRecipes(calories, title, cuisine, total_time, rating);
              return ResponseEntity.ok(Map.of("data", recipes));
            }
            ```
            
- **Implementation Notes**:
    - For SQL, use parameterized queries to prevent SQL injection.
    - For MongoDB, use query operators like `$regex`, `$lte`, `$gte` for filtering.
    - Ensure proper error handling (e.g., return 400 for invalid query parameters).

### Step 4: Develop the React Frontend

- **Task**: Create a React application to display recipes in a table, support cell-level filtering, and show a detail view in a drawer.
- **Requirements**:
    1. **Table Display**:
        - Columns: `Title` (truncate if too long), `Cuisine`, `Rating` (star style), `Total Time`, `No. of People Serves`.
        - Use a library like `react-table` or `material-ui` for table rendering.
        - For star ratings, use a component like `react-rating-stars-component`.
    2. **Detail View**:
        - Open a right-side drawer when a table row is clicked.
        - Display: `Title` and `Cuisine` in the header, `Description` and `Total Time` as key/value pairs, with an expandable section for `Prep Time` and `Cook Time`.
        - Show `nutrients` in a small table (fields: `calories`, `carbohydrateContent`, `cholesterolContent`, `fiberContent`, `proteinContent`, `saturatedFatContent`, `sodiumContent`, `sugarContent`, `fatContent`).
    3. **Filtering**:
        - Implement cell-level filters that call the `/api/recipes/search` endpoint.
        - Example: Filter `title` with a text input, `rating` with a dropdown for `>=`, `<=`, or `=`, etc.
    4. **Pagination**:
        - Allow users to customize results per page (15 to 50).
        - Use query parameters `page` and `limit` to fetch data from `/api/recipes`.
    5. **Fallback Screens**:
        - Display a message (e.g., "No results found") if the search returns no data.
        - Display a message (e.g., "No data available") if the API returns no recipes.
- **Example React Component Structure**:
    - Use Tailwind CSS for styling (via CDN).
    - Example (Table and Drawer):
        
        ```jsx
        import React, { useState, useEffect } from 'react';
        import axios from 'axios';
        import Rating from 'react-rating-stars-component';
        import { Drawer, Table } from '@material-ui/core';
        
        const RecipeTable = () => {
          const [recipes, setRecipes] = useState([]);
          const [page, setPage] = useState(1);
          const [limit, setLimit] = useState(15);
          const [total, setTotal] = useState(0);
          const [selectedRecipe, setSelectedRecipe] = useState(null);
        
          useEffect(() => {
            axios.get(`/api/recipes?page=${page}&limit=${limit}`)
              .then(res => {
                setRecipes(res.data.data);
                setTotal(res.data.total);
              });
          }, [page, limit]);
        
          return (
            <div className="p-4">
              <Table>
                {/* Render columns: Title, Cuisine, Rating (stars), Total Time, Serves */}
              </Table>
              <Drawer open={!!selectedRecipe} anchor="right">
                {/* Render Title, Cuisine, Description, Total Time (expandable), Nutrients */}
              </Drawer>
              {/* Pagination controls */}
              {recipes.length === 0 && <div>No results found</div>}
            </div>
          );
        };
        ```
        

### Step 5: Testing and Submission

- **API Testing**:
    - Provide sample requests and responses for both endpoints.
    - Example:
        
        ```
        GET /api/recipes?page=1&limit=10
        Response: { "page": 1, "limit": 10, "total": 8450, "data": [...] }
        
        GET /api/recipes/search?calories=<=400&title=pie&rating=>=4.5
        Response: { "data": [...] }
        ```
        
    - Use tools like Postman or curl for testing.
- **Submission**:
    - Host code in a Git repository (e.g., GitHub).
    - Include a `README.md` with:
        - Instructions to set up the database (SQL scripts or MongoDB setup).
        - Steps to run the backend and frontend.
        - API testing instructions with sample requests.
    - Ensure the database schema and setup scripts are included in the repository.

## Tech Stack Selection

- **Frontend**: Use React with Tailwind CSS (via CDN) for styling. Include libraries like `axios` for API calls, `react-rating-stars-component` for star ratings, and `@material-ui/core` for table and drawer components.
- **Backend**:
    - **Node.js/Express**: Lightweight, easy to integrate with MongoDB or SQL. Use `express` for routing and `pg` or `mongodb` for database connectivity.
    - **Spring Boot**: Robust for enterprise applications. Use Spring Data JPA for SQL or Spring Data MongoDB for MongoDB.
- **Database**:
    - **SQL (PostgreSQL/MySQL)**: Suitable for structured data with complex queries. Use `JSONB` for `nutrients`.
    - **MongoDB**: Ideal for flexible, document-based storage, especially for JSON-like data.

## Additional Notes

- Ensure the frontend is responsive and handles edge cases (e.g., no data, invalid API responses).
- Test the application thoroughly to handle `NaN` values and missing data gracefully.
- Follow RESTful API best practices (e.g., proper status codes, error messages).
- Use version control (Git) to track changes and demonstrate a clean commit history.
