All of the client side routing is being handled in App.jsx
4 routes:
 - `/` renders Perching component view
 - `/instructions` renders Instructions component view
 - `/profile/:id` renders BirdProfile component view for bird with matching `id` in the db
 - `/profile/:id/info` renders BirdInfo component view for bird with matching 'id' in the db
These are designed to render exclusively of one another.