# Assignment 4 – API Testing (JSONPlaceholder)

QA internship assignment: functional API testing with Postman and basic performance
testing with Apache JMeter, against the public [JSONPlaceholder](https://jsonplaceholder.typicode.com) REST API.

## Files in this submission


 `JSONPlaceholder_API_Testing.postman_collection.json` : Postman collection — GET, POST, PUT, PATCH and DELETE requests with automated test scripts |
 `JSONPlaceholder.postman_environment.json` : Postman environment — `baseUrl` and `postId` variables |
 `JSONPlaceholder_LoadTest.jmx` : JMeter test plan — Thread Group (10 users / 5s ramp-up / 5 loops) hitting `/posts` and `/posts/1` |
 `README.md` 

## Postman

### 1. Setup
1. Open Postman → **Import** → select both:
   - `JSONPlaceholder_API_Testing.postman_collection.json`
   - `JSONPlaceholder.postman_environment.json`
2. Select the **"JSONPlaceholder - Assignment 4"** environment from the environment dropdown (top-right).

The collection is organized into four folders, matching the assignment tasks:

- **1. GET Requests**
  - `GET All Posts` to validate array of 100 posts, field types (`userId`, `id`, `title`, `body`)
  - `GET Single Post (id=1) ` to validate schema and field values for `https://jsonplaceholder.typicode.com/posts/1`
  - `GET Single Post - negative test, expects `404`
- **2. POST Requests**
  - `POST Create New Post`- creates a post, validates `201` and echoed fields
  - `POST Create Post - Missing Body (Negative Test)` — edge case with a partial payload
- **3. PUT Requests**
  - `PUT Update Post`- full update, validates `200` and updated fields
  - `PATCH Partially Update Post`- partial update
- **4. DELETE Requests**
  - `DELETE Post`- validates `200` and empty response body

Every request includes a **collection-level test** (runs after each request) checking response time (<2000ms) and
`Content-Type: application/json`, plus **request-level tests** for:
- Status code validation
- Response structure / schema validation (`pm.expect(...).to.have.all.keys(...)`)
- Field value and type validation

### 2. Run manually
Open any request in the collection → **Send** → check the **Test Results** tab at the bottom — all assertions
should pass with a green check.

### 3. Run the whole collection (Collection Runner)
1. Click the collection name → **Run** (or the "Runner" button).
2. Select the **JSONPlaceholder - Assignment 4** environment.
3. Click **Run JSONPlaceholder API Testing - Assignment 4**.
---

## Apache JMeter

### 1. Setup
1. Install JMeter (requires Java 8+): download from https://jmeter.apache.org/download_jmeter.cgi and unzip it
   (e.g. to `C:\apache-jmeter-5.6.3` on Windows, or `~/apache-jmeter-5.6.3` on Mac/Linux).
2. Open a terminal/command prompt, `cd` into that extracted folder's `bin` directory, then launch JMeter:
   - **Windows:** `cd C:\apache-jmeter-5.6.3\bin` then run `jmeter.bat`
   - **Mac/Linux:** `cd ~/apache-jmeter-5.6.3/bin` then run `./jmeter.sh`
3. Open `JSONPlaceholder_LoadTest.jmx` via **File → Open**.

### 2. Test plan structure
- **Thread Group – 10 Users**
  - Threads (Users): **10**
  - Ramp-Up Period: **5 seconds**
  - Loop Count: **5**  → 50 total iterations per sampler
- **HTTP Request Defaults** — protocol `https`, domain `jsonplaceholder.typicode.com`
- **HTTP Header Manager** — `Accept: application/json`
- **Samplers:**
  - `GET Single Post` → `GET /posts/1` (with a Response Code Assertion = 200 and a Duration Assertion < 2000ms)
  - `GET All Posts` → `GET /posts` (with a Response Code Assertion = 200)
- **Constant Timer** — 300ms think-time between requests, to simulate more realistic user pacing
- **Listeners:**
  - `View Results Tree` → saves to `results/view_results_tree.jtl`
  - `Summary Report` → saves to `results/summary_report.jtl`
  - `Aggregate Report` (bonus) → saves to `results/aggregate_report.jtl`

### 3. Run via GUI
Click the green **Start** (▶) button.
Open the **View Results Tree** listener to inspect individual requests/responses.
Open the **Summary Report** / **Aggregate Report** listeners for aggregated metrics.

## Tools used
- Postman (collection + environment, `pm.test` assertions)
- Apache JMeter 5.6.3
- Target API: https://jsonplaceholder.typicode.com
