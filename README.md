# Authors API Testing with Postman

API test collection for the **Authors** endpoints of [FakeRestAPI](https://fakerestapi.azurewebsites.net/index.html), created in 2022 as part of the **FWD Scholarship** program, in collaboration with the Ministry of Communications and Information Technology (Egypt) and Udacity, within the Back-End Testing Nanodegree.

## Test Cases

Each request in the collection has Postman test scripts (assertions). Results below are the ones recorded in 2022 in `FWD project.txt`.

| # | Endpoint | Test case | Expected | Result |
|---|---|---|---|---|
| 1 | `GET /api/v1/Authors` | Response status is 200 OK | 200 | Pass |
| 2 | `GET /api/v1/Authors` | Response objects contain `id`, `idBook`, `firstName`, `lastName` | 200 | Pass |
| 3 | `POST /api/v1/Authors` | Register a new valid author | 200 / 202 | Pass |
| 4 | `POST /api/v1/Authors` | `firstName` is mandatory | 400 | Fail (returned 200) |
| 5 | `POST /api/v1/Authors` | `lastName` is mandatory | 400 | Fail (returned 200) |
| 6 | `GET /api/v1/Authors/authors/books/{idBook}` | Search by a valid `idBook` returns the related data | 200 | Pass |
| 7 | `PUT /api/v1/Authors/5` | Author's data is updated | Updated `firstName` and `lastName` returned | Pass |
| 8 | `GET /api/v1/Authors/5` | Updated data is returned after the PUT | `firstName` = Dodo, `lastName` = Amin | Not recorded |

## Notes

Cases 4 and 5 failed because the API accepted the request and returned `200 OK` instead of rejecting it with `400`.

## Files

| File | Description |
|---|---|
| `New Collection.postman_collection.json` | The Postman collection |
| `New Environment.postman_environment.json` | Environment (`currentId`) |
| `workspace.postman_globals.json` | Globals (`BaseUrl`) |
| `FWD project.txt` | Test cases with expected and actual results |

## Run

1. Import the collection, environment and globals files into Postman.
2. Make sure `BaseUrl` is `https://fakerestapi.azurewebsites.net`.
3. Run the collection with the Collection Runner.
