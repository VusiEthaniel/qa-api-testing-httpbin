## API Test Scenarios

### Scenario 1: Verify basic GET request
- Send GET request to /get
- Validate status code is 200
- Verify response contains request URL

### Scenario 2: Verify query parameter handling
- Send GET request with query parameters
- Validate returned parameters match input values

### Scenario 3: Verify POST request with JSON body
- Send POST request with JSON payload
- Validate status code is 200
- Verify request data is reflected in response

### Scenario 4: Verify error handling
- Send GET request to /status/404
- Validate status code is 404
