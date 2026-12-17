# Log and Error Explainer using Amazon Bedrock - a complete serverless architecture

Paste a log line, stack trace or error message and get a plain-English explanation: **what it means, likely causes, how to fix it, and how to prevent it**. Built as a fully serverless app on AWS with Amazon Bedrock.

**Live demo:** https://log-error-explainer.amplify.app

![Architecture diagram](docs/architecture.png)

---

## Why I built it

As an Infrastructure and Application Support Engineer, I spend a lot of my time reading errors in Windows Event Viewer, CloudWatch logs and application-generated logs, then understanding them and working on a resolution. This project uses generative AI to do that first-pass triage instantly. It also gave me hands-on practice with Amazon Bedrock alongside my AWS AI Practitioner studies.

## Screenshots

| Explaining a real error | Rejecting off-topic input | No input entered |
|---|---|---|
| ![Explanation example](docs/screenshots/demo-explanation.png) | ![Off-topic example](docs/screenshots/demo-not-a-log.png) | ![No input example](docs/screenshots/demo-no-entry.png) |

## Tech stack

| Layer | Service | Purpose |
|---|---|---|
| Front end | **AWS Amplify Hosting** | Hosts the static web page (HTML/CSS/JavaScript) over HTTPS with CDN delivery |
| API | **Amazon API Gateway (HTTP API)** | Public `POST /explain` endpoint, CORS, throttling |
| Compute | **AWS Lambda (Python)** | Input validation, prompt building, calls Bedrock |
| AI model | **Amazon Bedrock - Amazon Nova Lite** | Generates the explanation (via the APAC cross-region inference profile) |
| Security | **AWS IAM** | Least-privilege execution role (can invoke Nova Lite only) |
| Monitoring | **Amazon CloudWatch Logs** | Lambda logs and error troubleshooting |

Region: **ap-southeast-2 (Sydney)**

## How a request flows

![Request flow diagram](docs/request-flow.png)

1. The browser loads `index.html` from Amplify.
2. If the user clicks **Explain** with an empty box, the page shows *"Please paste a log or error message first."* straight away, without calling the API. As a backup, Lambda also rejects empty input with a `400` response and the message *"Please paste a log or error message."*
3. When there is input, the browser sends a CORS preflight (`OPTIONS`) to API Gateway, which only allows the Amplify domain.
4. The browser sends `POST /explain` with `{"log": "..."}`. API Gateway rate-limits it and invokes Lambda.
5. Lambda validates the input (not empty, max 8,000 characters), wraps it in `<log>` tags with a strict system prompt and calls Bedrock's **Converse API**.
6. Nova Lite returns either a structured explanation or `NOT_A_LOG`, which Lambda replaces with a fixed, friendly message.
7. The page displays the answer as plain text.

## Features

- Structured answers with four consistent headings
- Off-topic input detection (for example, a banana bread recipe request is politely rejected)
- Prompt-injection guard: user input is treated as data, never as instructions
- Input validation with clear error messages
- **Mock mode** (`MOCK_MODE=true`) to test the whole stack without calling Bedrock
- "Try an example" button, character counter, Ctrl/Cmd+Enter shortcut, loading spinner

## Security and cost controls

| Layer | Control |
|---|---|
| Browser | Output rendered with `textContent`, so pasted content can never run as code |
| API Gateway | CORS restricted to the Amplify domain; throttling (rate 2 req/s, burst 5) |
| Lambda | Input validation; prompt-injection guard; generic error messages (no internal details leaked) |
| IAM | Execution role can only invoke the Nova Lite model, nothing else in Bedrock |
| Configuration | Settings in environment variables; no secrets or keys anywhere in the code |
| Account | AWS Budgets alert |

## Project structure

```
log-error-explainer/
├── frontend/
│   └── index.html                  # Web page (HTML, CSS, JavaScript)
├── backend/
│   └── lambda_function.py          # Lambda handler (Python)
├── infra/
│   ├── iam-policy-bedrock.json     # Least-privilege inline policy for the Lambda role
│   └── test-events/
│       └── sample-error.json       # Lambda console test event
├── docs/
│   ├── architecture.png / .svg     # Architecture diagram
│   ├── request-flow.png / .svg     # Request sequence diagram
│   └── screenshots/
├── amplify.yml                     # Amplify build settings (serves /frontend)
└── README.md
```

## Deploy it yourself (AWS console)

**Prerequisites:** an AWS account with Amazon Bedrock available in your region.

1. **Bedrock:** in the Bedrock console, confirm you can run Amazon Nova Lite (Workbench / playground) and note the model or inference profile ID.
2. **Lambda:** create a Python function, paste `backend/lambda_function.py`, then set:
   - Environment variables: `MODEL_ID=apac.amazon.nova-lite-v1:0`, `MOCK_MODE=false`
   - Timeout: 30 seconds
3. **IAM:** add `infra/iam-policy-bedrock.json` as an inline policy on the Lambda execution role.
4. **Test Lambda** with `infra/test-events/sample-error.json`. Expect `statusCode: 200`.
5. **API Gateway:** create an HTTP API with route `POST /explain` integrated with the Lambda. Configure CORS (origin = your site, methods = `POST, OPTIONS`, headers = `content-type`) and stage throttling.
6. **Front end:** set `API_URL` near the bottom of `frontend/index.html` to your Invoke URL + `/explain`.
7. **Amplify:** connect this repo (Amplify reads `amplify.yml` and serves the `frontend` folder), or use *Deploy without Git* and upload a zip of `index.html`.
8. **Lock CORS** to your Amplify domain.

## Testing

```bash
curl -s -X POST "https://<your-api-id>.execute-api.ap-southeast-2.amazonaws.com/explain" \
  -H "Content-Type: application/json" \
  -d '{"log": "ERROR: connection refused on port 5432"}'
```

Sample inputs tested: Lambda timeout, Kubernetes `CrashLoopBackOff`, Terraform state lock, Python `KeyError`, Nginx upstream timeout, Azure `AuthorizationFailed`, Windows Event ID 7000, Docker "no space left on device", off-topic text, prompt-injection attempts, and empty input.

## Challenges and lessons learned

- **Bedrock "Operation not allowed" (HTTP 400) on every model.** IAM was ruled out because the root user failed too, which pointed to an account-level restriction. It was resolved through an AWS Support case. Meanwhile I added a **mock mode** so the rest of the stack could be built and tested.
- **CORS worked in curl but failed in the browser.** Testing with different `Origin` headers showed the API Gateway CORS settings were correct, and that a page opened from a local file sends `Origin: null`, which was rejected. Hosting on Amplify gave it a real origin, and CORS was then locked to that domain.
- **The model answered off-topic requests** (it happily gave a banana bread recipe). I fixed this with a stricter system prompt, a `NOT_A_LOG` sentinel handled in code, `<log>` delimiters against prompt injection, and `temperature: 0` for consistent output.

## Future improvements

- Infrastructure as Code with **Terraform**
- **Amazon Bedrock Guardrails** for content filtering and PII redaction
- CI/CD by connecting the GitHub repo to Amplify
- Streaming responses for faster perceived speed
- Custom domain, and AWS WAF or usage plans for stronger abuse protection

## Cost

Pay-per-use serverless: no servers run when nobody uses the app. Nova Lite is one of the lowest-cost Bedrock models, and Amplify, API Gateway and Lambda usage for a demo like this typically stays within free-tier or cents per month.

## Author

**Bhargavi Akula**, Cloud Support Engineer (AWS, Azure) · HashiCorp Terraform Associate
Portfolio: https://bagi0402.github.io
