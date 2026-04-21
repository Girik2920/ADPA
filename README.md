# ADPA - Autonomous Data Pipeline Agent

Natural language to cloud ML workflows.

ADPA is an autonomous ML pipeline platform that translates plain-English goals into fully orchestrated cloud workflows. It uses serverless AWS infrastructure to plan, execute, monitor, and recover machine learning jobs with minimal operator input.

Live demo:
- [ADPA monitor](http://adpa-frontend-083308938449-production.s3-website.us-east-2.amazonaws.com/monitor)

## What It Does

You describe the outcome you want, for example:

```text
Train a classification model on the uploaded CSV, evaluate with 5-fold cross validation,
and deploy the best version to a SageMaker endpoint.
```

ADPA translates that request into an execution graph, provisions the right workflow path, runs training and evaluation, deploys the selected model, and reports status through a monitoring layer.

## Architecture

```text
User Goal
  -> LLM goal parser
  -> Step Functions workflow
  -> SageMaker training and evaluation
  -> deployment and monitoring
  -> CloudWatch alerts and audit trail
```

## Key Metrics

| Metric | Result |
| --- | --- |
| Execution speed | 2.5x faster than local execution |
| Reliability | 99.9% SLA, up from 95% |
| Supported workloads | Classification, regression, clustering |

## Tech Stack

| Layer | Service |
| --- | --- |
| Workflow orchestration | AWS Step Functions |
| ML execution | AWS SageMaker |
| Compute glue | AWS Lambda |
| Storage | AWS S3, DynamoDB |
| Goal parsing | OpenAI / Claude APIs |
| Observability | CloudWatch, SNS |
| Security | IAM, WAF |

## Self-Healing Design

- Automatic retries with exponential backoff
- Fallback branches when preferred compute options fail
- State checkpointing so interrupted runs can resume
- Dead-letter handling for unrecoverable failures

## Author

**Girik Tripathi**  
[girik29@umd.edu](mailto:girik29@umd.edu)  
[LinkedIn](https://www.linkedin.com/in/girik-tripathi29/)  
[Portfolio](https://girik2920.github.io/girik-portfolio)
