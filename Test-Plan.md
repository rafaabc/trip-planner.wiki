# Test Plan and Strategy

Based on ISO-29119-3

*Adapted plan inspired by ISO-29119-3 concepts. It is not the official template.*

**Project: My Trip Planner (REST API + website)**

Author: Rafael Albuquerque. Date: 2026-11-18.

# 1. User Story and General Test Effort Estimate

Scope: user stories US-01 to US-05 of My Trip Planner, a simple web app and REST API to plan the budget of a trip (Node.js and Express, JWT authentication, in-memory database, React and Vite frontend). All money values are in DKK.

## US-01: Sign Up

As a traveler, I want to create an account with my details, so that I can keep my trip budgets private and come back to them later.

## US-02: Log In

As a registered traveler, I want to log in with my email and password, so that I can securely access my trip budgets.

## US-03: Manage Trip Budgets

As a traveler, I want to create, list, update and delete my trip budgets, so that I can plan the budget of each trip separately.

## US-04: Manage Budget Items

As a traveler, I want to add, list, update and delete budget items inside a trip, so that I can record what I expect to spend in each category.

## US-05: View Trip Dashboard

As a traveler, I want to see the totals and the daily budget of a trip, so that I know how much the trip costs and how much I can spend per day.

**General Effort Estimate:** Medium

Justification: five small stories on a simple stack with seeded test data. The dashboard (daily budget calculation) is the most demanding part, and the ownership rule (404 for another user's data) cuts across US-03, US-04 and US-05.

**Assumptions and notes**

Layers: the database is in-memory and cannot be reached from outside, so the plan uses only the API and Web layers. Data checks are done through the API.

Status codes are not defined in the README, so expected results use ranges (2xx, 4xx). Exact codes are to be confirmed against swagger.yaml during execution.

TC-03-05 assumes the API rejects trip names outside the required pattern. This is to be confirmed during execution.

TC-03-13 can only show that the items are unreachable through the API. Proving that they were physically deleted would need access to the code or an integration test.

Accessibility target is WCAG level AA.

Section 6 deliberately includes negative and boundary scenarios in addition to the happy path, to show a variety of techniques within a short deadline.

# 2. User Stories and Test Effort Estimate

| **Code** | **Description** | **Effort** |
|---|---|---|
| US-01 | Sign Up | Low |
| US-02 | Log In | Low |
| US-03 | Manage Trip Budgets | Medium |
| US-04 | Manage Budget Items | Medium |
| US-05 | View Trip Dashboard | High |

# 3. Test Conditions and Layers

Layer is the application layer where the test runs (API or Web), not the test pyramid level.

## US-01: Sign Up

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-01-01 | Registration with valid name, email and password | Account is created and a success response (2xx) is returned | API |
| TC-01-02 | Registration with a missing required field | Request is rejected with a client error (4xx) and a clear message | API |
| TC-01-03 | Registration with an email that is already in use | Request is rejected and no second account is stored | API |
| TC-01-04 | Password is never exposed in the registration response | Response body has no password or hash field | API |
| TC-01-05 | Register endpoint is called without a token | Request is processed normally, no authentication error | API |
| TC-01-06 | Sign-up form on the website with valid data | Account is created and the user gets confirmation or is taken to the next screen | Web |

## US-02: Log In

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-02-01 | Login with valid credentials | Success response (2xx) with a JWT token | API |
| TC-02-02 | Login with a valid email and a wrong password | Authentication error (4xx) and no token returned | API |
| TC-02-03 | Login with an email that is not registered | Authentication error (4xx) and no token, with the same message as a wrong password | API |
| TC-02-04 | Protected endpoint called with a valid Bearer token | Request is accepted | API |
| TC-02-05 | Protected endpoint called with no token, a malformed token or an expired token | Request is rejected with an authentication error (4xx) | API |
| TC-02-06 | Login form on the website with valid credentials | User is redirected to the trips area | Web |

## US-03: Manage Trip Budgets

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-03-01 | Create a trip named “Trip budget - \[City 1\] - \[City 2\]” with valid start and end dates | Trip is created and returned with its data | API |
| TC-03-02 | Create a trip where the end date is the same day as the start date (boundary) | Trip is accepted | API |
| TC-03-03 | Create a trip where the end date is one day before the start date (boundary) | Request is rejected with a client error (4xx) | API |
| TC-03-04 | Update a trip so that the end date is one day before the start date (boundary) | Request is rejected with a client error (4xx) and the trip keeps its old dates | API |
| TC-03-05 | Create a trip with a name that does not follow the required pattern | Request is rejected with a client error (4xx) | API |
| TC-03-06 | List trips as a logged-in user | Only that user's trips are returned, never another user's | API |
| TC-03-07 | Read a single trip of the logged-in user | The trip is returned with its name and dates | API |
| TC-03-08 | Update a trip of the logged-in user | Changes are saved and returned | API |
| TC-03-09 | Delete a trip of the logged-in user | Trip is removed and no longer returned | API |
| TC-03-10 | Read a trip that belongs to another user | 404 is returned | API |
| TC-03-11 | Update a trip that belongs to another user | 404 is returned and the trip is not changed | API |
| TC-03-12 | Delete a trip that belongs to another user | 404 is returned and the trip still exists for its owner | API |
| TC-03-13 | Delete a trip that has budget items | The trip is no longer returned, and its items cannot be reached through the API | API |
| TC-03-14 | Create a trip through the website | New trip appears with the correct name and dates | Web |
| TC-03-15 | View the list of trips on the website | Only the logged-in user's trips are shown | Web |
| TC-03-16 | Edit a trip through the website | Edited values are shown | Web |
| TC-03-17 | Delete a trip through the website | Trip disappears from the list | Web |

## US-04: Manage Budget Items

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-04-01 | Create a budget item with a valid category and amount, with and without the optional description | Item is created in both cases and returned with its data | API |
| TC-04-02 | Create items using each of the seven allowed categories | Every allowed category is accepted | API |
| TC-04-03 | Create an item with a category that is not allowed (e.g. a value outside the list, or the wrong letter case) | Request is rejected with a client error (4xx) | API |
| TC-04-04 | Create an item with an amount of 0 (boundary) | Item is accepted | API |
| TC-04-05 | Create an item with a negative amount (boundary) or a non-numeric amount | Request is rejected with a client error (4xx) | API |
| TC-04-06 | List the items of an own trip | All items of that trip are returned | API |
| TC-04-07 | Read a single item of an own trip | The item is returned with its category, amount and description | API |
| TC-04-08 | Update an item of an own trip | Changes are saved and returned | API |
| TC-04-09 | Delete an item of an own trip | Item is removed and no longer returned | API |
| TC-04-10 | List the items of another user's trip | 404 is returned | API |
| TC-04-11 | Create an item in another user's trip | 404 is returned and no item is created | API |
| TC-04-12 | Update an item of another user's trip | 404 is returned and the item is not changed | API |
| TC-04-13 | Delete an item of another user's trip | 404 is returned and the item still exists for its owner | API |
| TC-04-14 | Create a budget item through the website | New item appears in the trip with the correct category and amount | Web |
| TC-04-15 | View the list of budget items of a trip on the website | All items of the trip are shown | Web |
| TC-04-16 | Edit a budget item through the website | Edited values are shown in the trip | Web |
| TC-04-17 | Delete a budget item through the website | Item disappears from the trip | Web |

## US-05: View Trip Dashboard

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-05-01 | View the dashboard of a trip with several items, including more than one item in the same category | Total per category is shown in DKK, with items of the same category summed | API |
| TC-05-02 | View the grand total of a trip | Grand total equals the sum of all seven categories | API |
| TC-05-03 | View the daily budget of a trip that lasts several days | Daily budget equals (Activities + Food + Transport + Extras) divided by the number of days, with start and end date both counted | API |
| TC-05-04 | View the daily budget of a one-day trip, where start and end date are the same (boundary) | The trip counts as 1 day and the daily budget equals the sum of the four categories | API |
| TC-05-05 | Change only Flights, Accommodation or Travel insurance amounts and compare the dashboard | Category totals and grand total change, daily budget does not | API |
| TC-05-06 | View the dashboard of a trip that has no items | Totals and daily budget are 0, with no error | API |
| TC-05-07 | Add, update or delete an item and view the dashboard again | Totals and daily budget are recalculated with the new data | API |
| TC-05-08 | View the dashboard of a trip that belongs to another user | 404 is returned | API |
| TC-05-09 | Open the dashboard of a trip on the website | Category totals, grand total and daily budget are shown in DKK and match the API | Web |

# 4. Exploratory Testing Missions

Three missions per user story, selected by highest risk.

## US-01: Sign Up

**Mission 1**

Explore the Register endpoint

*With the String Tests heuristic (long strings, accented characters, special characters, leading and trailing spaces)*

*To discover whether name and email are truncated, rejected with a crash, or stored without sanitizing, for example script tags in the name*

**Mission 2**

Explore the Register endpoint

*With the Data Type Attacks heuristic (Already Existing Name)*

*To discover whether the duplicate-email check can be bypassed with a different letter case or extra spaces, creating two accounts for the same person*

**Mission 3**

Explore the Register endpoint

*With the VADER heuristic (Data)*

*To discover whether extra fields in the body (such as id or a role) or wrong types are ignored, rejected or accepted silently*

## US-02: Log In

**Mission 1**

Explore the token validation on protected endpoints

*With the VADER heuristic (Authentication)*

*To discover whether the API accepts tokens it should reject, such as a tampered payload or signature, the none algorithm, or an expired token*

**Mission 2**

Explore the Login error responses

*With the VADER heuristic (Errors)*

*To discover whether an unknown email and a wrong password return the same message and status, and whether any response leaks a stack trace or internal detail*

**Mission 3**

Explore the trips pages of the website

*With the UI Tests heuristic (Manipulate URL, Back Button after logout)*

*To discover whether protected pages can be opened without logging in or after logging out*

## US-03: Manage Trip Budgets

**Mission 1**

Explore the trip start and end dates

*With the Data Type Attacks heuristic (Invalid Days, Date Formats)*

*To discover whether dates like February 30, 10/03/2026 or a date with a time zone are rejected, accepted or stored shifted by a day, which would change the trip length*

**Mission 2**

Explore the trip ownership

*With the Testing Wisdom heuristic (Adopt the Opposite Approach) and VADER (Data)*

*To discover whether sending another user's userId in the body, or using another user's, non-existent or malformed trip ids, lets someone take over a trip or returns inconsistent errors (404, 400 or 500)*

**Mission 3**

Explore the trip deletion

*With the Follow the Data heuristic*

*To discover whether items, the dashboard and the items list of a deleted trip return a clean 404, and whether any orphan data or reused id appears when a new trip is created afterwards*

## US-04: Manage Budget Items

**Mission 1**

Explore the item amount

*With the Data Type Attacks heuristic (0.001, 10,50 with a comma, "100" as a string, null, extremely large numbers)*

*To discover whether invalid or ambiguous amounts are rejected, silently converted or rounded, since amounts feed every dashboard total*

**Mission 2**

Explore the relationship between items and trips

*With the Follow the Data heuristic and VADER (Data)*

*To discover whether an item id from one trip can be read or changed under another trip's path, or created under a non-existent trip, and whether items can cross trips or users*

**Mission 3**

Explore the budget item form on the website

*With the ALTER FACE heuristic (Collision, Elements, Timing)*

*To discover whether a long description or a small screen breaks the layout, and whether error messages and confirmations appear and disappear as intended*

## US-05: View Trip Dashboard

**Mission 1**

Explore the daily budget day count

*With the Data Type Attacks heuristic (leap day such as 2028-02-29, month and year changes, daylight saving dates like 2026-03-29 and 2026-10-25)*

*To discover whether the number of days is wrong by one when the trip crosses these dates, for example because of time zone handling in the date division*

**Mission 2**

Explore the amounts and rounding on the dashboard

*With the Data Type Attacks heuristic (decimals like 0.1 + 0.2 and 33.33, many items, large values)*

*To discover whether floating-point errors or inconsistent rounding appear in the category totals, the grand total and the daily budget*

**Mission 3**

Explore the categories excluded from the daily budget

*With the Testing Wisdom heuristic (Adopt the Opposite Approach)*

*To discover whether Flights, Accommodation or Travel insurance leak into the daily budget, or whether a trip with only pre-trip costs still shows a daily budget*

# 5. Non-Functional Tests

## US-01: Sign Up

| **Type** | **Test** | **Expected Result** |
|---|---|---|
| Security | Register with script tags and SQL-like strings in name and email | Request is rejected or the text is stored as plain data, with no 500 error and no script running on the website |
| Security | Register with malformed JSON or an empty body | Client error (4xx) with a short message, and no stack trace or internal path in the response |
| Performance | Send a single registration request | Response in under 500 ms |
| Accessibility | Run axe DevTools on the sign-up page | No critical or serious WCAG A/AA violations; every field has a label and errors are linked to their field |

## US-02: Log In

| **Type** | **Test** | **Expected Result** |
|---|---|---|
| Security | Decode the JWT returned by login (e.g. on jwt.io) and inspect its payload | Payload has no password, hash or other sensitive data, is signed, and includes an expiration time |
| Security | Login with script tags and SQL-like strings in email and password, and with malformed JSON or an empty body | Client error (4xx) with a short message, no 500 error, and no stack trace or internal path |
| Performance | Send a single login request | Response in under 500 ms |
| Accessibility | Complete the login using only the keyboard (Tab, Shift+Tab, Enter) | All fields and the button are reachable in a logical order, with a visible focus indicator |

## US-03: Manage Trip Budgets

| **Type** | **Test** | **Expected Result** |
|---|---|---|
| Security | Call every trip endpoint (list, create, read, update, delete) with no token, a malformed token and an invalid token | Every request is rejected with an authentication error (4xx) and no trip data is returned |
| Security | Create a trip with script tags in the city names and open the trips list on the website | The text is rejected or shown as plain text, and no script runs |
| Performance | List trips after creating about 100 trips for one user | Response in under 500 ms, regardless of the number of trips |
| Accessibility | Run a Lighthouse accessibility audit on the trips list and trip form pages | Issues are recorded and none is critical for navigating or editing a trip |

## US-04: Manage Budget Items

| **Type** | **Test** | **Expected Result** |
|---|---|---|
| Security | Create an item with script tags or HTML in the description and open the trip on the website | The text is rejected or shown as plain text, and no script runs |
| Security | Send an item with a very large description (for example 1 MB) and with malformed JSON | Client error (4xx) with a short message, no crash, and no stack trace or internal path |
| Performance | List the items of a trip that has about 200 items | Response in under 500 ms, regardless of the number of items |
| Accessibility | Fill in the budget item form with a screen reader (NVDA or VoiceOver) | Field labels, the category choice and error messages are read aloud correctly |

## US-05: View Trip Dashboard

| **Type** | **Test** | **Expected Result** |
|---|---|---|
| Security | Call the dashboard endpoint with no token, a malformed token and an invalid token | Request is rejected with an authentication error (4xx) and no totals are returned |
| Security | Call the dashboard with a non-existent, malformed or very long trip id and with special characters in the id | Client error or 404 with a short message, no 500 error, and no stack trace or internal path |
| Performance | View the dashboard of a trip that has about 200 items | Response in under 500 ms, with correct totals |
| Accessibility | Check the dashboard text with Colour Contrast Analyzer and axe | Text meets the WCAG AA contrast ratio (4.5:1 for normal text) and values do not depend on colour alone |

# 6. Test Automation

Candidates for automation: happy path, negative and boundary conditions selected from Section 3. Conditions not listed here are covered by manual and exploratory testing.

## US-01: Sign Up

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-01-01 | Registration with valid name, email and password | Account is created and a success response (2xx) is returned | API |
| TC-01-02 | Registration with a missing required field | Request is rejected with a client error (4xx) and a clear message | API |
| TC-01-03 | Registration with an email that is already in use | Request is rejected and no second account is stored | API |
| TC-01-04 | Password is never exposed in the registration response | Response body has no password or hash field | API |
| TC-01-06 | Sign-up form on the website with valid data | Account is created and the user gets confirmation or is taken to the next screen | Web |

## US-02: Log In

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-02-01 | Login with valid credentials | Success response (2xx) with a JWT token | API |
| TC-02-02 | Login with a valid email and a wrong password | Authentication error (4xx) and no token returned | API |
| TC-02-03 | Login with an email that is not registered | Authentication error (4xx) and no token, with the same message as a wrong password | API |
| TC-02-04 | Protected endpoint called with a valid Bearer token | Request is accepted | API |
| TC-02-05 | Protected endpoint called with no token, a malformed token or an expired token | Request is rejected with an authentication error (4xx) | API |
| TC-02-06 | Login form on the website with valid credentials | User is redirected to the trips area | Web |

## US-03: Manage Trip Budgets

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-03-01 | Create a trip named “Trip budget - \[City 1\] - \[City 2\]” with valid start and end dates | Trip is created and returned with its data | API |
| TC-03-02 | Create a trip where the end date is the same day as the start date (boundary) | Trip is accepted | API |
| TC-03-03 | Create a trip where the end date is one day before the start date (boundary) | Request is rejected with a client error (4xx) | API |
| TC-03-04 | Update a trip so that the end date is one day before the start date (boundary) | Request is rejected with a client error (4xx) and the trip keeps its old dates | API |
| TC-03-06 | List trips as a logged-in user | Only that user's trips are returned, never another user's | API |
| TC-03-10 | Read a trip that belongs to another user | 404 is returned | API |
| TC-03-11 | Update a trip that belongs to another user | 404 is returned and the trip is not changed | API |
| TC-03-12 | Delete a trip that belongs to another user | 404 is returned and the trip still exists for its owner | API |
| TC-03-14 | Create a trip through the website | New trip appears with the correct name and dates | Web |

## US-04: Manage Budget Items

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-04-01 | Create a budget item with a valid category and amount, with and without the optional description | Item is created in both cases and returned with its data | API |
| TC-04-02 | Create items using each of the seven allowed categories | Every allowed category is accepted | API |
| TC-04-03 | Create an item with a category that is not allowed (e.g. a value outside the list, or the wrong letter case) | Request is rejected with a client error (4xx) | API |
| TC-04-04 | Create an item with an amount of 0 (boundary) | Item is accepted | API |
| TC-04-05 | Create an item with a negative amount (boundary) or a non-numeric amount | Request is rejected with a client error (4xx) | API |
| TC-04-06 | List the items of an own trip | All items of that trip are returned | API |
| TC-04-10 | List the items of another user's trip | 404 is returned | API |
| TC-04-11 | Create an item in another user's trip | 404 is returned and no item is created | API |
| TC-04-12 | Update an item of another user's trip | 404 is returned and the item is not changed | API |
| TC-04-13 | Delete an item of another user's trip | 404 is returned and the item still exists for its owner | API |
| TC-04-14 | Create a budget item through the website | New item appears in the trip with the correct category and amount | Web |

## US-05: View Trip Dashboard

| **ID** | **Condition** | **Expected Result** | **Layer** |
|---|---|---|---|
| TC-05-01 | View the dashboard of a trip with several items, including more than one item in the same category | Total per category is shown in DKK, with items of the same category summed | API |
| TC-05-03 | View the daily budget of a trip that lasts several days | Daily budget equals (Activities + Food + Transport + Extras) divided by the number of days, with start and end date both counted | API |
| TC-05-04 | View the daily budget of a one-day trip, where start and end date are the same (boundary) | The trip counts as 1 day and the daily budget equals the sum of the four categories | API |
| TC-05-05 | Change only Flights, Accommodation or Travel insurance amounts and compare the dashboard | Category totals and grand total change, daily budget does not | API |
| TC-05-06 | View the dashboard of a trip that has no items | Totals and daily budget are 0, with no error | API |
| TC-05-08 | View the dashboard of a trip that belongs to another user | 404 is returned | API |
| TC-05-09 | Open the dashboard of a trip on the website | Category totals, grand total and daily budget are shown in DKK and match the API | Web |

# 7. Test Data Mapping

Type: Static is a fixed value, Dynamic is generated at each run. Status: Available is data already in the seed documented in the README, Pending is data still to be prepared.

## US-01: Sign Up

| **Data** | **Type** | **Responsible** | **Status** |
|---|---|---|---|
| New user with unique name, email and valid password | Dynamic | QA | Pending |
| Existing user alice@example.com / alice123 (for duplicate email) | Static | QA | Available |
| Same email as an existing user with different letter case and extra spaces | Static | QA | Pending |
| Payloads with a missing name, email or password, and an empty body | Static | QA | Pending |
| Strings: 255+ characters, accented, special characters, script tags, SQL-like text | Static | QA | Pending |
| Payload with extra fields (id, role) and wrong types | Static | QA | Pending |

## US-02: Log In

| **Data** | **Type** | **Responsible** | **Status** |
|---|---|---|---|
| Seeded users Alice, Bob and Carla with their passwords | Static | QA | Available |
| Valid email with a wrong password | Static | QA | Pending |
| Email that is not registered | Static | QA | Pending |
| Valid JWT obtained from login | Dynamic | QA | Pending |
| Malformed, tampered and expired tokens (expired one made with a short JWT_EXPIRES_IN or on jwt.io) | Static | QA | Pending |
| Script and SQL-like strings for email and password | Static | QA | Pending |

## US-03: Manage Trip Budgets

| **Data** | **Type** | **Responsible** | **Status** |
|---|---|---|---|
| Seeded trips of Alice, Bob and Carla | Static | QA | Available |
| Valid trip payload (name pattern, start and end dates) | Dynamic | QA | Pending |
| Date pairs: same day, end one day before start, invalid days (Feb 30), other date formats | Static | QA | Pending |
| Names: valid pattern, invalid pattern, accented cities (Århus, São Paulo), very long, script tags | Static | QA | Pending |
| Tokens for Alice and Bob (own trip and another user's trip) | Dynamic | QA | Pending |
| Trip with budget items, for the deletion test | Dynamic | QA | Pending |
| About 100 trips for one user, for the performance test | Dynamic | QA | Pending |

## US-04: Manage Budget Items

| **Data** | **Type** | **Responsible** | **Status** |
|---|---|---|---|
| Seeded trips with items in all seven categories | Static | QA | Available |
| One valid item payload per category | Static | QA | Pending |
| Invalid categories: outside the list, wrong letter case, trailing space, empty, a number | Static | QA | Pending |
| Amounts: 0, 0.01, 0.001, 10,50, "100", -0.01, null, very large | Static | QA | Pending |
| Descriptions: missing, empty, 1 MB, HTML or script tags, emoji | Static | QA | Pending |
| Ids of Bob's trip and items, used with Alice's token | Static | QA | Available |
| About 200 items in one trip, for the performance test | Dynamic | QA | Pending |

## US-05: View Trip Dashboard

| **Data** | **Type** | **Responsible** | **Status** |
|---|---|---|---|
| Seeded trips with items in all seven categories | Static | QA | Available |
| Expected totals and daily budget calculated by hand for each seeded trip | Static | QA | Pending |
| Multi-day trip with known amounts per category | Dynamic | QA | Pending |
| One-day trip (start date = end date) with items | Dynamic | QA | Pending |
| Trip with no items, and trip with only Flights, Accommodation and Travel insurance | Dynamic | QA | Pending |
| Trips around dates 2028-02-29, 2026-03-29 and 2026-10-25 | Static | QA | Pending |
| Decimal amounts such as 0.1, 0.2 and 33.33 | Static | QA | Pending |
| Non-existent, malformed and very long trip ids, and ids with special characters | Static | QA | Pending |
| About 200 items in one trip, for the performance test | Dynamic | QA | Pending |

# 8. Known Defects

Left empty during planning. To be filled during test execution.

| **ID** | **Defect** | **Layer** |
|---|---|---|
| | | |
