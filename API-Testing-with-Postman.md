# API Testing with Postman
* [Postman](https://www.postman.com/downloads/)
* Postman CLI => [Newman](https://www.npmjs.com/package/newman)

## Step 1 :: Run postman collection with newman
```
$npm install -g newman
$newman run collection.json -r cli,junit
```

Install [newman htmlextra report](https://www.npmjs.com/package/newman-reporter-htmlextra)
```
$npm install -g newman-reporter-htmlextra
```

Run
```
$newman run collection.json -r cli,htmlextra
```

## Step 2 :: Run with Docker
```
$docker compose up api_testing --abort-on-container-exit --build
```

Test report in folder `./api-testing-report`