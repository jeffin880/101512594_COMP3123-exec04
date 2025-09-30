# 101512594_COMP3123-exec04

Express.js app for COMP3123 exec04.

## Setup
```bash
npm install
npm run dev   # auto-restart with nodemon
# or
npm start     # node index.js
```

App runs at: `http://localhost:3000`

## Endpoints
- `GET /hello` → plain text: `Hello Express JS`
- `GET /user?firstname=&lastname=`  
  Defaults: `firstname=Jeffin`, `lastname=Yohannan`
- `POST /user/:firstname/:lastname`  
- `POST /users` (JSON body = array of `{ firstname, lastname }`)
- Static file: `GET /instruction.html` (served from `/public`)

### cURL examples
```bash
curl http://localhost:3000/hello
curl "http://localhost:3000/user?firstname=Jeffin&lastname=Yohannan"
curl -X POST http://localhost:3000/user/Jeffin/Yohannan
curl -X POST http://localhost:3000/users   -H "Content-Type: application/json"   -d '[{"firstname":"Jeffin","lastname":"Yohannan"},{"firstname":"Jeffin","lastname":"Yohannan"}]'
```

## Static file
Replace `public/instruction.html` with the file your professor attached to the assignment (same name). The current file is a placeholder so the route works.

## What to submit
1. GitHub repo: **101512594_COMP3123-exec04**
2. ZIP upload: **101512594_COMP3123-exec04.zip**
3. Screenshots from Postman (or curl) showing:
   - `GET /hello`
   - `GET /user` with and without query params
   - `POST /user/:firstname/:lastname`
   - `POST /users` with valid JSON array
   - The static page at `/instruction.html`
   - Include any error screenshots if applicable
