We're building a secure, modern API!<br>
https://scotch.io/tutorials/building-and-securing-a-modern-backend-api

## Config Vars
We don't want to store the Client ID & secret in GitHub, so instead we'll add them as environment variables on Heroku.<br>
https://devcenter.heroku.com/articles/config-vars

To access an environment variable in Node, use `process.env`
```javascript
const aws = require('aws-sdk')

let s3 = new aws.S3({
  accessKeyId: process.env.S3_KEY,
  secretAccessKey: process.env.S3_SECRET
})
```