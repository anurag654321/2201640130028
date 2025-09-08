
# URL Shortener Web Application

## Installation
To run the URL Shortener Web Application locally, follow these steps:

1. Clone the repository:

2. Install dependencies for both frontend and backend:
   
```cd server```
```npm install```
```cd client```
```npm install```

4. Set up environment variables:
- Create a `.env` file in the root directory and add the following:
  ```
  MONGODB_URI=your-mongodb-uri
  PORT=your-port-number
  ```

4. Start the development server:

  -Server ```npm start```
  -Client ```npm run dev```

The URL Shortener Web Application will be running on `http://localhost:your-port-number`.

## Usage
1. Access the application at `http://localhost:your-port-number` in your web browser.
2. Enter the long URL you want to shorten in the input field.
3. Click the "Shorten URL" button to generate the shortened version.
4. The shortened URL will be displayed in the output field, and it will be automatically copied to your clipboard for easy sharing.

## Technologies Used
- Frontend:
- React
- Chakra UI
- React Router
- Axios

- Backend:
- Node.js
- Express
- MongoDB (via Mongoose)





