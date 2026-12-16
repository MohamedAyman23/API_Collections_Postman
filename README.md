# API Testing Collections (Postman)

Four Postman collections for practicing REST API testing. Each request includes test scripts (`pm.test`) that check status codes and response data, and collection variables are used for base URLs, IDs and tokens.

## Collections

| File | API | Requests | What it covers |
| --- | --- | --- | --- |
| `Grocery Store.json` | Grocery Store API | 16 | Products, carts, cart items and orders, with GET, POST, PUT, PATCH and DELETE |
| `Simple Book.json` | Simple Book API | 8 | Books and orders, API client registration and token authentication |
| `Reqres.in_API.json` | Reqres.in | 6 | Listing and fetching users, and create, update and delete requests |
| `Mock Server.json` | Mock API | 5 | Employee create, read, update and delete against a mock server |

## Using the collections

1. In Postman, choose **Import** and select one of the JSON files.
2. Set the collection variables before running, for example the base URL (`BaseURL`, `BaseUrl`, `Reqres_api` or `Mockapi`) and any `Token` the API requires.
3. Run single requests, or run the whole collection with the Collection Runner to see the test results.
