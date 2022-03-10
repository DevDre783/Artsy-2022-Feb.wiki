# API Routes 
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Listings
 * A logged in user I can create/read/update/delete a listing with visible confirmation without causing a refresh/redirect.
   * `GET /api/listings`
   * `POST /api/listings/new`
   * `PUT /api/listings/:id` 
   * `DELETE /api/listings/:id`  

## Comments
 * A logged in user I can create/read/update/delete comment(s) from a specific listings detail page with visible confirmation without causing a refresh/redirect.
   * `GET /api/comments`
   * `POST /api/comments/new`
   * `PUT /api/comments/:id`
   * `DELETE /api/comments/:id`
