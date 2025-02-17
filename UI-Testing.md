# UI Testing


## 1. UI Testing with Playwright
* https://playwright.dev/

Start application
```
$docker compose build
$docker compose up -d banking
$docker compose ps
```

Open app in web browser
* http://localhost:8080

Create playwright project
```
$npm init playwright@latest
```

Run test with docker
```
$docker compose up ui_testing_playwright --abort-on-container-exit --build
```
Test report in folder `./ui-testing-playwright-report`



## 2. UI Testing with Robot framework and SeleniumLibrary
* https://robotframework.org/
* https://github.com/robotframework/SeleniumLibrary/
