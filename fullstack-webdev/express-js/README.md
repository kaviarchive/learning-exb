# Setup Express.js

## Installation:

```
npm install express
```

## Install nodemon for development:

Install nodemon as development dependency:

```
npm i -D nodemon
```

Define dev script in `package.json`

```
...
  "dev": "nodemon app.js"
...
```

## Hello World

Create `app.js`

```
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```

Then run the server:

```
npm run dev
```
