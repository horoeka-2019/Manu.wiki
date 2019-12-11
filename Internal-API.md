In **server/routes/birds.js**
Server side routes for:
 - Get `/api/v1/birds`, calls getBirds function, responds with array of birds in json
 - Put `/api/v1/:id` calls foundBird function, responds with 1 (number).
 - Put `/api/v1/reset` calls resetBirds function, responds with 0 (number).
