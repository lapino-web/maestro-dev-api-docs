# Examples

Code samples for integrating MAESTRO Dev API.

## Bash/cURL
```bash
#!/bin/bash
MACHINE_ID="my-dev-laptop"

# Function to ask MAESTRO
ask_maestro() {
    local query="$1"
    local error_log="${2:-}"
    
    curl -X POST https://api.ai2nlp.com/api/samantha/consult \
      -H "Content-Type: application/json" \
      -d "{\"user_query\":\"$query\",\"error_log\":\"$error_log\",\"machine_id\":\"$MACHINE_ID\"}"
}

# Example usage
ask_maestro "How do I fix Docker permission errors?" "permission denied while trying to connect to the Docker daemon socket"
```

## Python
```python
import requests
import json

MAESTRO_API = "https://api.ai2nlp.com/api/samantha/consult"
MACHINE_ID = "my-python-env"

def ask_maestro(user_query, error_log=""):
    payload = {
        "user_query": user_query,
        "error_log": error_log,
        "machine_id": MACHINE_ID
    }
    
    response = requests.post(MAESTRO_API, json=payload)
    return response.json()

# Example usage
result = ask_maestro(
    "How do I handle async/await in Python?",
    "SyntaxError: 'await' outside async function"
)

print(f"AI Response: {result['response']}")
print(f"Assists Used: {result['assist_count']}/{result['assist_count'] + result['assists_remaining']}")
```

## Node.js
```javascript
const axios = require('axios');

const MAESTRO_API = 'https://api.ai2nlp.com/api/samantha/consult';
const MACHINE_ID = 'my-node-env';

async function askMaestro(userQuery, errorLog = '') {
    try {
        const response = await axios.post(MAESTRO_API, {
            user_query: userQuery,
            error_log: errorLog,
            machine_id: MACHINE_ID
        });
        
        return response.data;
    } catch (error) {
        console.error('Error calling MAESTRO:', error.message);
        throw error;
    }
}

// Example usage
(async () => {
    const result = await askMaestro(
        'How do I fix npm install errors?',
        'EACCES: permission denied'
    );
    
    console.log('AI Response:', result.response);
    console.log(`Assists: ${result.assist_count} used, ${result.assists_remaining} remaining`);
})();
```

## Go
```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
)

const (
    MAESTRO_API = "https://api.ai2nlp.com/api/samantha/consult"
    MACHINE_ID  = "my-go-env"
)

type MaestroRequest struct {
    UserQuery  string `json:"user_query"`
    ErrorLog   string `json:"error_log"`
    MachineID  string `json:"machine_id"`
}

type MaestroResponse struct {
    Status           string `json:"status"`
    Response         string `json:"response"`
    AssistCount      int    `json:"assist_count"`
    AssistsRemaining int    `json:"assists_remaining"`
    HasUnlimited     bool   `json:"has_unlimited"`
}

func askMaestro(userQuery, errorLog string) (*MaestroResponse, error) {
    payload := MaestroRequest{
        UserQuery: userQuery,
        ErrorLog:  errorLog,
        MachineID: MACHINE_ID,
    }
    
    jsonData, err := json.Marshal(payload)
    if err != nil {
        return nil, err
    }
    
    resp, err := http.Post(MAESTRO_API, "application/json", bytes.NewBuffer(jsonData))
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var result MaestroResponse
    if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
        return nil, err
    }
    
    return &result, nil
}

func main() {
    result, err := askMaestro(
        "How do I handle goroutine errors?",
        "panic: runtime error: invalid memory address",
    )
    
    if err != nil {
        fmt.Printf("Error: %v\n", err)
        return
    }
    
    fmt.Printf("AI Response: %s\n", result.Response)
    fmt.Printf("Assists: %d used, %d remaining\n", 
        result.AssistCount, result.AssistsRemaining)
}
```

## Error Handling
```python
import requests

def ask_maestro_safe(user_query, error_log="", machine_id="default"):
    try:
        response = requests.post(
            "https://api.ai2nlp.com/api/samantha/consult",
            json={
                "user_query": user_query,
                "error_log": error_log,
                "machine_id": machine_id
            },
            timeout=60
        )
        
        # Handle rate limiting
        if response.status_code == 429:
            retry_after = response.json().get('retry_after', 60)
            print(f"Rate limited. Retry after {retry_after} seconds.")
            return None
        
        # Handle usage limit
        if response.status_code == 402:
            print("Free tier limit reached. Upgrade to unlimited for $99/year.")
            print("Visit: https://ai2nlp.com/upgrade")
            return None
        
        # Handle success
        if response.status_code == 200:
            return response.json()
        
        # Handle other errors
        print(f"Error {response.status_code}: {response.text}")
        return None
        
    except requests.exceptions.Timeout:
        print("Request timed out. AI is processing a complex query.")
        return None
    except requests.exceptions.RequestException as e:
        print(f"Network error: {e}")
        return None
```

## Integration with CI/CD
```yaml
# .github/workflows/ask-maestro-on-fail.yml
name: Ask MAESTRO on Test Failure

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Run tests
        id: tests
        run: |
          pytest tests/ 2>&1 | tee test_output.log
        continue-on-error: true
      
      - name: Ask MAESTRO for help
        if: steps.tests.outcome == 'failure'
        run: |
          ERROR_LOG=$(cat test_output.log)
          curl -X POST https://api.ai2nlp.com/api/samantha/consult \
            -H "Content-Type: application/json" \
            -d "{\"user_query\":\"Tests failed in CI. How to fix?\",\"error_log\":\"$ERROR_LOG\",\"machine_id\":\"github-ci-${{ github.run_id }}\"}" \
            > maestro_suggestion.json
          
          cat maestro_suggestion.json
      
      - name: Upload MAESTRO suggestion
        if: steps.tests.outcome == 'failure'
        uses: actions/upload-artifact@v2
        with:
          name: maestro-suggestion
          path: maestro_suggestion.json
```

## More Examples

For more examples and use cases, visit:
- [API Reference](api-reference.md)
- [Quick Start Guide](quickstart.md)

## Need Help?

Contact: devs@ai2nlp.com
