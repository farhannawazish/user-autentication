# Authentication client

## Run the application

1. Start the server in a terminal. Configure its `.env` file and run `npm start` from the `server` folder.
2. In another terminal, run `npm install` and then `npm run dev` from the `client` folder.
3. Open the local URL printed by Vite.

Vite forwards `/api` requests to `http://localhost:5000`. Keep the server running while using the client.

## Pages

- `/register` creates an account.
- `/login` signs in and stores the JWT in browser storage.
- `/dashboard` is only shown when a token is present. The page sends that token to the server, which verifies it before returning the user's email, account ID, and join date.
- The **Log out** button removes the token. Expired or invalid tokens also return the user to the login page.
