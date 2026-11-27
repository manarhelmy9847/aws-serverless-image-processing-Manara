# Serverless Image Processing Pipeline on AWS

[![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/) [![Architecture](https://img.shields.io/badge/Architecture-Serverless-FF9900)](#architecture-diagram) [![Project Status](https://img.shields.io/badge/Status-Architecture%20Design-blue)](#project-status)

An event-driven architecture for uploading, validating, resizing, watermarking, and delivering images using AWS managed services.

**AWS Solutions Architect – Associate | Graduation Project 2**

[Solution Overview](#solution-overview) | [Architecture Diagram](#architecture-diagram) | [Deployment Guide](#proposed-deployment) | [AWS Documentation](https://docs.aws.amazon.com/)

## Table of Contents

- [Solution Overview](#solution-overview)
- [Key Features](#key-features)
- [Architecture Diagram](#architecture-diagram)
  - [How It Works](#how-it-works)
  - [AWS Services](#aws-services)
- [Repository Structure](#repository-structure)
- [Proposed Deployment](#proposed-deployment)
  - [Prerequisites](#prerequisites)
  - [Deployment Steps](#deployment-steps)
  - [Validation Plan](#validation-plan)
  - [Cleanup](#cleanup)
- [Security](#security)
- [Reliability and Scalability](#reliability-and-scalability)
- [Monitoring and Logging](#monitoring-and-logging)
- [Cost Optimization](#cost-optimization)
- [Learning Outcomes](#learning-outcomes)
- [Project Status](#project-status)
- [References](#references)

## Solution Overview

The Serverless Image Processing Pipeline on AWS is a proposed architecture for automating image processing in web and mobile applications. It separates image uploads from background processing and content delivery, enabling each part of the system to scale independently without managing dedicated servers.

Users upload images directly to a private Amazon S3 bucket using short-lived pre-signed URLs. Amazon SQS buffers incoming upload events, while AWS Step Functions coordinates image validation, resizing, watermarking, and storage through AWS Lambda functions. The proposed image-processing functions use the Pillow library, packaged as a Lambda layer.

Processed images are stored in a separate private S3 bucket and delivered through Amazon CloudFront. Amazon DynamoDB maintains image metadata and processing status, while Amazon SNS publishes job completion and failure notifications.

> **Note:** This repository documents the proposed architecture. It does not contain an application implementation or infrastructure-as-code templates. The solution has not been deployed or tested on AWS.

## Key Features

The design provides the following planned capabilities:

- **Direct image uploads:** Short-lived S3 pre-signed PUT URLs generated through an API Gateway endpoint and Lambda.
- **Asynchronous processing:** An SQS queue decouples image ingestion from workflow execution.
- **Automated image transformations:** Validate image files, generate thumbnail and full-size variants, apply watermarks, and extract metadata using Pillow.
- **Workflow orchestration:** Step Functions Standard workflows coordinate processing stages and handle retries and failures.
- **Metadata tracking:** DynamoDB records image identifiers, dimensions, upload times, output keys, and processing status.
- **Global content delivery:** CloudFront caches and serves processed images from a private S3 origin using Origin Access Control (OAC).
- **Failure handling:** A dead-letter queue isolates repeated dispatch failures, and SNS reports processing outcomes.
- **Operational visibility:** CloudWatch logs, metrics, and alarms support troubleshooting and monitoring.

## Architecture Diagram

The following diagram illustrates the proposed serverless architecture and its four main stages: upload, event ingestion, image processing, and delivery.

![Serverless Image Processing Pipeline on AWS architecture diagram](architecture.png)

[Editable draw.io diagram](architecture.drawio) | [SVG version](architecture.svg)

### How It Works

1. **Request an upload URL:** A web or mobile client calls the proposed `POST /upload-url` endpoint in Amazon API Gateway. A Lambda function returns a short-lived S3 pre-signed PUT URL.
2. **Upload the original image:** The client uploads the file directly to the private source S3 bucket using the pre-signed URL.
3. **Queue the upload event:** An S3 `ObjectCreated` event notification sends a message to an SQS standard queue.
4. **Start the workflow:** A dispatcher Lambda consumes the message and starts a Step Functions Standard workflow. Repeated dispatch failures are routed to the SQS dead-letter queue (DLQ).
5. **Process the image:** Step Functions invokes Lambda tasks to validate file type, size, and dimensions; generate thumbnail and full-size images; and apply a watermark. A Pillow layer supplies image-processing dependencies. Intermediate files can use a temporary S3 prefix; workflow state passes object keys instead of image bytes.
6. **Store the results:** The workflow writes processed images to the destination S3 bucket, extracts metadata, and updates the DynamoDB record. SNS receives a success or failure notification.
7. **Deliver the image:** A viewer requests the processed image through CloudFront over HTTPS. CloudFront accesses the private destination bucket using OAC.

### AWS Services

| AWS service | Role in the solution |
| --- | --- |
| [Amazon S3](https://aws.amazon.com/s3/) | Stores original and processed images, generates upload events, and manages object lifecycle rules. |
| [Amazon API Gateway](https://aws.amazon.com/api-gateway/) | Exposes the endpoint for requesting upload URLs. |
| [AWS Lambda](https://aws.amazon.com/lambda/) | Generates pre-signed URLs, dispatches workflows, and performs image-processing tasks. |
| [Amazon SQS](https://aws.amazon.com/sqs/) | Buffers upload events and isolates repeated dispatcher failures through a DLQ. |
| [AWS Step Functions](https://aws.amazon.com/step-functions/) | Orchestrates validation, resizing, watermarking, metadata extraction, storage, and failure handling. |
| [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) | Stores image metadata and job status. |
| [Amazon CloudFront](https://aws.amazon.com/cloudfront/) | Delivers processed images using a content delivery network (CDN). |
| [Amazon SNS](https://aws.amazon.com/sns/) | Publishes job completion and failure notifications. |
| [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) | Provides logs, metrics, and alarms. |
| [AWS IAM](https://aws.amazon.com/iam/) | Controls access through least-privilege roles and policies. |

## Repository Structure

```text
.
├── README.md
├── architecture.drawio   # Editable architecture diagram
├── architecture.png      # Architecture preview used in this README
└── architecture.svg      # Scalable vector version
```

## Proposed Deployment

The following guide describes the planned implementation sequence. It is not an automated deployment procedure: Lambda source code, a Step Functions definition, and deployable infrastructure templates must first be developed. Resource names, region, runtime versions, and configuration values are not finalized in this repository.

### Prerequisites

- An AWS account with appropriate permissions to provision the required services.
- Access to the AWS Management Console or a configured [AWS CLI](https://aws.amazon.com/cli/).
- A selected AWS Region that supports the required services.
- Python and a [Pillow](https://pillow.readthedocs.io/) layer compatible with the chosen Lambda runtime and processor architecture.
- [diagrams.net](https://app.diagrams.net/) (optional, for editing the architecture diagram).

### Deployment Steps

#### 1. Configure Amazon S3

Create private source and destination buckets. Enable encryption, block public access, and define lifecycle rules for temporary processing files.

#### 2. Configure Amazon DynamoDB

Create a metadata table with the image ID as its partition key. Use the table to track processing status, image dimensions, upload time, and processed object keys. On-demand capacity is the proposed initial capacity mode.

#### 3. Configure Amazon SQS

Create a standard queue and a dead-letter queue with a redrive policy. Restrict the queue policy to the source S3 bucket and AWS account, and configure the source bucket to send `ObjectCreated` notifications to the main queue.

#### 4. Configure AWS Lambda and IAM

Implement the upload URL generator, workflow dispatcher, and image-processing functions. Package Pillow as a compatible Lambda layer and grant each function only the permissions it needs.

#### 5. Configure AWS Step Functions

Define a Standard workflow that coordinates the validation, resizing, watermarking, metadata extraction, and storage tasks. Configure `Retry` and `Catch` handling to update job status and publish failure notifications.

#### 6. Configure the Upload API and Event Source Mapping

Expose the proposed `POST /upload-url` endpoint through API Gateway and connect it to the pre-signed URL Lambda function. Configure the SQS event source mapping for the dispatcher with appropriate visibility timeout and partial batch failure reporting.

#### 7. Configure CloudFront, SNS, and CloudWatch

Create a CloudFront distribution with the private destination bucket as its origin and configure OAC. Create an SNS topic for job result notifications and configure CloudWatch alarms for queue backlog, DLQ messages, and failed workflows.

#### 8. Validate the Solution

Once the implementation is available and deployed, perform the following tests to verify functionality, security, and failure handling.

### Validation Plan

| Test scenario | Expected result |
| --- | --- |
| Upload a valid JPEG or PNG | Processed image variants appear in the destination bucket and the job status becomes completed. |
| Upload invalid image data | Validation rejects the image and reports a processing failure. |
| Deliver a duplicate S3 event | No duplicate logical job or inconsistent metadata. |
| Cause repeated dispatcher failures | The message is moved to the DLQ. |
| Cause an image-processing failure | Step Functions retries or handles the failure, updates status, and publishes an SNS notification. |
| Attempt direct anonymous S3 access | Access is denied. |
| Request an output through CloudFront | The image is delivered according to the configured viewer access policy. |

**Testing status:** These are expected outcomes, not recorded test results. No AWS runtime validation has been performed.

### Cleanup

After testing, remove unused resources to avoid ongoing charges. For a dedicated project environment, the proposed cleanup sequence is to disable new uploads and event triggers, allow in-flight processing to finish, disable and delete the CloudFront distribution, and remove the project-specific API, workflows, Lambda functions, queues, SNS topic, alarms, logs, DynamoDB table, and IAM roles or policies. Empty and delete project S3 buckets only after preserving any required data. Do not remove shared resources.

## Security

The architecture proposes the following security controls:

- **Private storage:** Enable S3 Block Public Access and encryption at rest for both image buckets.
- **Secure upload:** Use HTTPS, short-lived pre-signed URLs, unique object keys, and restricted IAM permissions. Authenticate and throttle the upload API before issuing URLs in production.
- **Input validation:** Verify actual image format, file size, and image dimensions before processing.
- **Secure delivery:** Use CloudFront OAC to prevent direct public access to the destination bucket. Configure signed viewer URLs when processed images require private access.
- **Least privilege:** Scope IAM permissions to required actions and resources. Restrict the SQS queue policy to the source bucket and AWS account.

## Reliability and Scalability

SQS decouples incoming uploads from processing and absorbs traffic bursts. Lambda provides managed compute that can scale with demand, subject to configured limits and service quotas. Step Functions manages the multi-stage processing lifecycle.

Because S3 notifications and standard SQS messages may be delivered more than once, use a stable job identifier based on object identity and version, deterministic workflow execution names, and conditional DynamoDB updates. Configure partial batch failure reporting and a dispatcher-appropriate queue visibility timeout.

Two distinct failure paths are proposed:

| Failure type | Proposed handling |
| --- | --- |
| Dispatcher cannot start a workflow | SQS retries the message and eventually moves it to the DLQ if dispatch keeps failing. |
| Image processing fails after a workflow starts | Step Functions applies `Retry` and `Catch`, updates DynamoDB status, and publishes a failure notification to SNS. |

## Monitoring and Logging

Use CloudWatch to observe system behavior and detect operational issues. The proposed monitoring configuration includes:

- Lambda logs, invocation errors, and processing duration.
- SQS queue age, backlog, and DLQ message alarms.
- Step Functions execution status and failed-workflow alarms.

DynamoDB provides per-image job status, while SNS publishes completion and failure notifications. Alarm thresholds and notification subscriptions are to be configured during implementation.

## Cost Optimization

The architecture is designed around managed services and usage-based pricing. Proposed cost controls include:

- Right-size Lambda memory and execution timeouts.
- Use DynamoDB on-demand capacity for variable traffic.
- Expire temporary objects using S3 lifecycle rules.
- Use CloudFront caching to reduce repeated origin requests.
- Delete unused resources after validation.

Actual charges depend on the AWS Region, request volume, image sizes, storage duration, data transfer, and workflow transitions. No cost estimate or free-tier guarantee is provided. Use the [AWS Pricing Calculator](https://calculator.aws/) to estimate costs before deployment.

## Learning Outcomes

This graduation project demonstrates the design of an AWS event-driven architecture, including:

- Serverless computing and direct-to-S3 image uploads.
- Asynchronous messaging, decoupling, retries, and dead-letter queues.
- Workflow orchestration and image-processing pipelines.
- Least-privilege IAM, private storage, and CDN-based delivery.
- Reliability, observability, scalability, and cost optimization trade-offs.

## Project Status

| Deliverable | Status |
| --- | --- |
| Architecture design | Documented |
| Architecture diagram (draw.io, PNG, SVG) | Included |
| Solution documentation | Included |
| Application source code | Not included |
| Infrastructure-as-code templates | Not included |
| AWS deployment | Not performed |
| Runtime testing | Not performed |

## References

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) — the editable diagram uses built-in AWS4 stencils; the PNG and SVG use AWS-style service pictograms.
- [Dynamic Image Transformation for Amazon CloudFront](https://github.com/aws-solutions/dynamic-image-transformation-for-amazon-cloudfront/) — reference for README organization and related AWS image-processing concepts. This project is a separate architecture design, not an implementation of that AWS solution.
- AWS Solutions Architect – Associate Graduation Project Ideas, Project 2 (course handout).

---

*Architecture and documentation project for AWS Solutions Architect – Associate. No software license has been specified in the supplied repository.*
