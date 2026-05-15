# G3_NguyenMinhThanh_XB-DN26-034

## Overview

This project migrates an existing Express application to AWS Lambda with minimal code changes.

The Express app is still kept framework-pure in `app.js`, and local development still runs through `server.js`.
AWS Lambda uses `lambda.js` as a thin adapter entrypoint.

## Live API

API Gateway URL:

```text
https://bkors24ac1.execute-api.us-east-1.amazonaws.com
```

GitHub repository:

```text
https://github.com/mthanh12/G3_NguyenMinhThanh_XB-DN26-034
```

## AWS Lambda Screenshot

![AWS Lambda function connected to API Gateway](assets/aws-lambda-api-gateway.png)

## Strategy

Chosen strategy: `serverless-http`.

Reason:

- Requires the fewest code changes.
- Keeps `app.js` as a normal Express app.
- Keeps `server.js` working for local development.
- Only adds one dependency and one Lambda adapter file.
- Makes local behavior easy to compare with Lambda behavior.

Request flow:

```text
API Gateway HTTP API -> Lambda handler (lambda.js) -> Express app (app.js)
```

## Main Files

- `app.js`: existing Express application and routes.
- `server.js`: local runner for `npm start`.
- `lambda.js`: Lambda adapter using `serverless-http`.
- `template.yaml`: AWS SAM template with `Handler: lambda.handler`.
- `package.json`: project dependencies and start script.

## Local Run

Install dependencies:

```bash
npm install
```

Start local server:

```bash
npm start
```

Local URL:

```text
http://localhost:3000
```

## Test Endpoints

Root endpoint:

```bash
curl https://bkors24ac1.execute-api.us-east-1.amazonaws.com/
```

Hello endpoint:

```bash
curl https://bkors24ac1.execute-api.us-east-1.amazonaws.com/api/hello/Lan
```

Echo endpoint:

```bash
curl -X POST https://bkors24ac1.execute-api.us-east-1.amazonaws.com/api/echo \
  -H "Content-Type: application/json" \
  -d '{"hi":"there"}'
```

Expected responses:

- `GET /` returns status `200`.
- `GET /api/hello/Lan` returns status `200`.
- `POST /api/echo` returns status `201`.

## AWS Deployment

Deployment method: AWS CLI with a zip package.

AWS resources:

- Region: `us-east-1`
- Lambda function: `byol-node-express`
- IAM role: `byol-node-express-role`
- HTTP API Gateway: `byol-node-express-http-api`

## Cold Start

Cold start was measured from CloudWatch Logs on 2026-05-15.

```text
Init Duration: 342.09 ms
```

Observed report summary:

```text
Duration: 30.81 ms | Init Duration: 342.09 ms | Memory Size: 512 MB
```
