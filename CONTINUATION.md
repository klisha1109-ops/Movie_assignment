# Continuation notes

This implementation completes the core assignment:

- Express loads `server/movies_metadata.json`.
- `GET /api/movies` returns list data for the responsive movie grid.
- `GET /api/movies/:id` returns a single movie record.
- The React app displays a list screen and a detail screen.
- Detail dates are localized in the browser and runtime is shown in minutes.

With more time, I would add:

- Unit tests for the API routes and the date formatting helper.
- Pagination or search for larger movie datasets.
- A dedicated router such as React Router for richer URL handling.
- More defensive validation if the data file can contain malformed rows.
