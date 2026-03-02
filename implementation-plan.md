# Serverless Architecture - Implementation Plan

## Overview

A phased learning plan for practicing serverless architecture on AWS. Each phase builds on the previous one, progressing from foundational concepts to advanced patterns. Projects alternate between **Terraform**, **AWS CloudFormation**, and **AWS CDK (Java)** for infrastructure provisioning, and between **Java**, **Python**, and **Node.js** for Lambda runtimes.

### Prerequisites

- AWS Account (Free Tier eligible)
- AWS CLI v2 installed and configured (`aws configure`)
- Terraform >= 1.5 installed
- AWS CDK v2 installed (`npm install -g aws-cdk`)
- JDK 17+ (for Java Lambdas and CDK)
- Python 3.11+ and pip
- Node.js 20+ and npm
- Docker Desktop (for local testing with SAM CLI)
- AWS SAM CLI installed
- Git
- IDE: IntelliJ IDEA (recommended, given your Java background)

**Testing Tools:**
- Python: `pytest`, `moto` (AWS service mocking), `pytest-cov`
- Java: JUnit 5, Mockito, `aws-sdk-java-v2` test utilities
- Node.js: Jest, `aws-sdk-client-mock`
- Integration/E2E: Testcontainers (LocalStack), `requests` (Python) / `supertest` (Node.js)
- LocalStack (via Docker) for local AWS service emulation
- Artillery or k6 for load testing (optional)

---

## Phase 1: Foundations - Hello World Lambdas & Manual Console Deployment

**Goal:** Understand the basics of AWS Lambda, IAM roles, and API Gateway by deploying simple functions through the AWS Console first, then moving to CLI.

### Project 1.1: Hello World Lambda (Console - Python)

**What you will learn:** Lambda basics, execution model, IAM roles, CloudWatch Logs.

1. **Create a Lambda function via AWS Console**
   - Runtime: Python 3.11
   - Handler: `lambda_function.lambda_handler`
   - Code:
     ```python
     import json

     def lambda_handler(event, context):
         name = event.get("name", "World")
         return {
             "statusCode": 200,
             "body": json.dumps({"message": f"Hello, {name}!"})
         }
     ```
   - Use the default execution role (Lambda creates one automatically)
2. **Test the function**
   - Create a test event in the Console: `{"name": "Khoa"}`
   - Observe the response, execution duration, memory used, and billed duration
3. **View CloudWatch Logs**
   - Navigate to CloudWatch > Log Groups > `/aws/lambda/<function-name>`
   - Understand log streams, log events, and the `START`/`END`/`REPORT` lines
4. **Add an API Gateway trigger (Console)**
   - Create an HTTP API (API Gateway v2)
   - Attach it to the Lambda
   - Test the public endpoint with `curl` or a browser

**Key Concepts:** Cold start, execution context, event object, context object, IAM execution role, CloudWatch log groups.

### Project 1.2: Hello World Lambda (Console - Java)

**What you will learn:** Java Lambda packaging, handler interface, cold start impact with Java.

1. **Create a Maven project locally**
   - Add dependency: `com.amazonaws:aws-lambda-java-core:1.2.3`
   - Add dependency: `com.amazonaws:aws-lambda-java-events:3.11.4`
   - Implement `RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent>`
2. **Build a deployment JAR**
   - Use `maven-shade-plugin` to create an uber JAR
   - Upload the JAR to Lambda via Console
   - Set handler to `com.example.Handler::handleRequest`
3. **Configure memory and timeout**
   - Set memory to 512 MB (Java needs more than Python)
   - Set timeout to 30 seconds
   - Test and compare cold start times vs the Python function
4. **Add API Gateway trigger** (same as 1.1)

### Project 1.3: Hello World Lambda (Console - Node.js)

**What you will learn:** Node.js Lambda runtime, async handlers, ES modules.

1. **Create a Lambda function via Console**
   - Runtime: Node.js 20.x
   - Code:
     ```javascript
     export const handler = async (event) => {
       const name = event.queryStringParameters?.name || "World";
       return {
         statusCode: 200,
         body: JSON.stringify({ message: `Hello, ${name}!` }),
       };
     };
     ```
2. **Test via API Gateway with query parameters**
   - URL: `https://<api-id>.execute-api.<region>.amazonaws.com/?name=Khoa`

**Deliverable:** Three working Lambda functions (Python, Java, Node.js) each exposed via API Gateway, with logs visible in CloudWatch.

---

## Phase 2: Infrastructure as Code - Terraform Basics

**Goal:** Re-create Phase 1 resources using Terraform. Learn HCL syntax, state management, and the Terraform workflow.

### Project 2.1: Lambda + API Gateway with Terraform (Python)

**IaC Tool:** Terraform
**Lambda Runtime:** Python 3.11

1. **Project structure:**
   ```
   phase2-terraform-basics/
   ├── main.tf
   ├── variables.tf
   ├── outputs.tf
   ├── providers.tf
   ├── lambda/
   │   └── hello.py
   └── terraform.tfvars
   ```
2. **`providers.tf`** - Configure AWS provider with region
3. **`main.tf`** - Define resources:
   - `aws_iam_role` - Lambda execution role
   - `aws_iam_role_policy_attachment` - Attach `AWSLambdaBasicExecutionRole`
   - `data "archive_file"` - Zip the Python source
   - `aws_lambda_function` - The Lambda function
   - `aws_apigatewayv2_api` - HTTP API
   - `aws_apigatewayv2_integration` - Lambda integration
   - `aws_apigatewayv2_route` - `GET /hello`
   - `aws_apigatewayv2_stage` - `$default` stage with auto-deploy
   - `aws_lambda_permission` - Allow API Gateway to invoke Lambda
4. **`variables.tf`** - Define `aws_region`, `function_name`, `environment`
5. **`outputs.tf`** - Output the API endpoint URL
6. **Commands to learn:**
   ```bash
   terraform init
   terraform plan
   terraform apply
   terraform destroy
   terraform state list
   terraform output
   ```

**Key Concepts:** HCL syntax, providers, resources, data sources, state file, plan vs apply, `terraform.tfstate`.

### Project 2.2: Lambda + API Gateway with Terraform (Java)

**IaC Tool:** Terraform
**Lambda Runtime:** Java 17

1. **Extend the Terraform project** to deploy the Java Lambda from Phase 1
2. **Add a `null_resource`** with `local-exec` provisioner to build the Maven project:
   ```hcl
   resource "null_resource" "build_java_lambda" {
     triggers = {
       source_hash = filemd5("${path.module}/java-lambda/src/main/java/com/example/Handler.java")
     }
     provisioner "local-exec" {
       command     = "cd java-lambda && mvn clean package -q"
       working_dir = path.module
     }
   }
   ```
3. **Configure Lambda** with higher memory (512 MB) and timeout (30s)

**Key Concepts:** `null_resource`, `local-exec` provisioner, `depends_on`, file hashing for change detection.

### Project 2.3: Remote State with S3 Backend

1. **Create an S3 bucket and DynamoDB table** for Terraform state locking
2. **Configure the S3 backend:**
   ```hcl
   terraform {
     backend "s3" {
       bucket         = "your-terraform-state-bucket"
       key            = "phase2/terraform.tfstate"
       region         = "us-east-1"
       dynamodb_table = "terraform-locks"
       encrypt        = true
     }
   }
   ```
3. **Migrate local state** to remote: `terraform init -migrate-state`

**Key Concepts:** Remote state, state locking, S3 backend, DynamoDB for locking.

---

## Phase 3: Infrastructure as Code - CloudFormation & CDK

**Goal:** Learn CloudFormation template syntax and AWS CDK (Java) as alternative IaC tools.

### Project 3.1: Lambda + API Gateway with CloudFormation (Node.js)

**IaC Tool:** AWS CloudFormation
**Lambda Runtime:** Node.js 20.x

1. **Create a CloudFormation template** (`template.yaml`):
   ```yaml
   AWSTemplateFormatVersion: '2010-09-09'
   Transform: AWS::Serverless-2016-10-31
   Description: Hello World Node.js Lambda

   Resources:
     HelloFunction:
       Type: AWS::Serverless::Function
       Properties:
         Handler: index.handler
         Runtime: nodejs20.x
         CodeUri: ./src
         Events:
           HelloApi:
             Type: HttpApi
             Properties:
               Path: /hello
               Method: get

   Outputs:
     ApiEndpoint:
       Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com/hello"
   ```
2. **Deploy using SAM CLI:**
   ```bash
   sam build
   sam deploy --guided
   ```
3. **Understand the SAM transform** and how it expands to full CloudFormation resources

**Key Concepts:** CloudFormation template anatomy, SAM transform, `!Sub`, `!Ref`, `!GetAtt`, stack outputs, change sets.

### Project 3.2: Lambda + API Gateway with AWS CDK (Java)

**IaC Tool:** AWS CDK v2 (Java)
**Lambda Runtime:** Java 17

1. **Initialize a CDK project:**
   ```bash
   mkdir phase3-cdk-java && cd phase3-cdk-java
   cdk init app --language java
   ```
2. **Define the stack** in `src/main/java/.../CdkStack.java`:
   ```java
   Function helloFunction = Function.Builder.create(this, "HelloHandler")
       .runtime(Runtime.JAVA_17)
       .handler("com.example.Handler::handleRequest")
       .code(Code.fromAsset("lambda/target/lambda.jar"))
       .memorySize(512)
       .timeout(Duration.seconds(30))
       .build();

   HttpApi api = HttpApi.Builder.create(this, "HelloApi")
       .defaultIntegration(new HttpLambdaIntegration("HelloIntegration", helloFunction))
       .build();

   CfnOutput.Builder.create(this, "ApiUrl")
       .value(api.getApiEndpoint())
       .build();
   ```
3. **CDK commands to learn:**
   ```bash
   cdk synth       # Generate CloudFormation template
   cdk diff        # Preview changes
   cdk deploy      # Deploy the stack
   cdk destroy     # Tear down
   ```

**Key Concepts:** CDK constructs (L1, L2, L3), `cdk synth` generates CloudFormation, CDK context, CDK bootstrap.

---

## Phase 4: DynamoDB CRUD API

**Goal:** Build a full REST API backed by DynamoDB. Practice Lambda-DynamoDB integration, API Gateway REST routes, and error handling.

### Project 4.1: User Management API (Terraform + Python)

**IaC Tool:** Terraform
**Lambda Runtime:** Python 3.11

1. **Architecture:**
   ```
   Client → API Gateway (REST) → Lambda → DynamoDB
   ```
2. **DynamoDB Table:** `Users` with partition key `userId` (String)
3. **Lambda functions** (one per operation):
   - `POST /users` → `create_user` (generates UUID, stores user)
   - `GET /users/{userId}` → `get_user`
   - `PUT /users/{userId}` → `update_user`
   - `DELETE /users/{userId}` → `delete_user`
   - `GET /users` → `list_users` (with pagination using `LastEvaluatedKey`)
4. **Terraform resources:**
   - `aws_dynamodb_table`
   - `aws_lambda_function` (one per CRUD operation)
   - `aws_apigatewayv2_api` with routes for each endpoint
   - `aws_iam_policy` granting DynamoDB access to Lambda
5. **Error handling:**
   - Return proper HTTP status codes (400, 404, 500)
   - Use structured JSON error responses
   - Add `try/except` blocks around DynamoDB calls
6. **Terraform modules:**
   - Create a reusable module for Lambda function + IAM role
   - Use `for_each` to reduce repetition across CRUD functions

7. **Unit Tests (pytest + moto):**
   - **Project structure:**
     ```
     lambda/
     ├── create_user.py
     ├── get_user.py
     └── ...
     tests/
     ├── __init__.py
     ├── conftest.py          # Shared fixtures
     ├── unit/
     │   ├── __init__.py
     │   ├── test_create_user.py
     │   └── test_get_user.py
     └── requirements-test.txt  # pytest, moto, pytest-cov
     ```
   - **`conftest.py`** - Shared fixtures for mocking DynamoDB:
     ```python
     import pytest
     import boto3
     from moto import mock_aws

     @pytest.fixture
     def aws_credentials(monkeypatch):
         """Mock AWS credentials for moto."""
         monkeypatch.setenv("AWS_ACCESS_KEY_ID", "testing")
         monkeypatch.setenv("AWS_SECRET_ACCESS_KEY", "testing")
         monkeypatch.setenv("AWS_DEFAULT_REGION", "us-east-1")

     @pytest.fixture
     def dynamodb_table(aws_credentials):
         with mock_aws():
             dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
             table = dynamodb.create_table(
                 TableName="Users",
                 KeySchema=[{"AttributeName": "userId", "KeyType": "HASH"}],
                 AttributeDefinitions=[{"AttributeName": "userId", "AttributeType": "S"}],
                 BillingMode="PAY_PER_REQUEST",
             )
             yield table
     ```
   - **`test_create_user.py`** - Unit test example:
     ```python
     from moto import mock_aws
     from create_user import lambda_handler

     @mock_aws
     def test_create_user_success(dynamodb_table):
         event = {
             "body": '{"name": "Khoa", "email": "khoa@example.com"}'
         }
         response = lambda_handler(event, None)
         assert response["statusCode"] == 201
         # Verify item was written to DynamoDB
         items = dynamodb_table.scan()["Items"]
         assert len(items) == 1
         assert items[0]["name"] == "Khoa"

     @mock_aws
     def test_create_user_missing_fields(dynamodb_table):
         event = {"body": "{}"}
         response = lambda_handler(event, None)
         assert response["statusCode"] == 400
     ```
   - **Run tests:** `pytest tests/unit/ -v --cov=lambda --cov-report=term-missing`

**Key Concepts:** DynamoDB single-table design basics, partition keys, `boto3` DynamoDB client, API Gateway path parameters, Terraform modules, `for_each`, mocking AWS services with `moto`.

### Project 4.2: Product Catalog API (CDK Java + Java Lambda)

**IaC Tool:** AWS CDK (Java)
**Lambda Runtime:** Java 17

1. **Same CRUD pattern** as 4.1 but for a `Products` table
2. **Java Lambda using AWS SDK v2:**
   ```java
   DynamoDbClient dynamoDb = DynamoDbClient.create();
   ```
3. **CDK constructs:**
   - Use `Table` construct for DynamoDB
   - Grant permissions using `table.grantReadWriteData(function)`
   - Use `LambdaRestApi` for REST API Gateway

4. **Unit Tests (JUnit 5 + Mockito):**
   - **Project structure:**
     ```
     java-lambda/
     ├── src/
     │   ├── main/java/com/example/
     │   │   ├── handler/
     │   │   │   ├── CreateProductHandler.java
     │   │   │   └── GetProductHandler.java
     │   │   ├── service/
     │   │   │   └── ProductService.java
     │   │   └── model/
     │   │       └── Product.java
     │   └── test/java/com/example/
     │       ├── handler/
     │       │   ├── CreateProductHandlerTest.java
     │       │   └── GetProductHandlerTest.java
     │       └── service/
     │           └── ProductServiceTest.java
     └── pom.xml
     ```
   - **Separate business logic from handler:** Extract a `ProductService` class that takes a `DynamoDbClient` as a constructor parameter (dependency injection for testability)
   - **`ProductServiceTest.java`:**
     ```java
     @ExtendWith(MockitoExtension.class)
     class ProductServiceTest {

         @Mock
         private DynamoDbClient dynamoDbClient;

         private ProductService productService;

         @BeforeEach
         void setUp() {
             productService = new ProductService(dynamoDbClient);
         }

         @Test
         void createProduct_shouldPutItemInDynamoDB() {
             Product product = new Product("prod-1", "Widget", 9.99);

             productService.createProduct(product);

             ArgumentCaptor<PutItemRequest> captor =
                 ArgumentCaptor.forClass(PutItemRequest.class);
             verify(dynamoDbClient).putItem(captor.capture());
             assertEquals("Products", captor.getValue().tableName());
         }

         @Test
         void getProduct_shouldReturnProduct_whenExists() {
             Map<String, AttributeValue> item = Map.of(
                 "productId", AttributeValue.fromS("prod-1"),
                 "name", AttributeValue.fromS("Widget"),
                 "price", AttributeValue.fromN("9.99")
             );
             when(dynamoDbClient.getItem(any(GetItemRequest.class)))
                 .thenReturn(GetItemResponse.builder().item(item).build());

             Product result = productService.getProduct("prod-1");

             assertEquals("Widget", result.getName());
         }

         @Test
         void getProduct_shouldThrow_whenNotFound() {
             when(dynamoDbClient.getItem(any(GetItemRequest.class)))
                 .thenReturn(GetItemResponse.builder().item(Map.of()).build());

             assertThrows(ProductNotFoundException.class,
                 () -> productService.getProduct("nonexistent"));
         }
     }
     ```
   - **`CreateProductHandlerTest.java`** - Test the handler layer separately:
     ```java
     @ExtendWith(MockitoExtension.class)
     class CreateProductHandlerTest {

         @Mock
         private ProductService productService;

         private CreateProductHandler handler;

         @BeforeEach
         void setUp() {
             handler = new CreateProductHandler(productService);
         }

         @Test
         void handleRequest_shouldReturn201_onSuccess() {
             APIGatewayProxyRequestEvent event = new APIGatewayProxyRequestEvent()
                 .withBody("{\"name\": \"Widget\", \"price\": 9.99}");

             APIGatewayProxyResponseEvent response =
                 handler.handleRequest(event, mock(Context.class));

             assertEquals(201, response.getStatusCode());
         }

         @Test
         void handleRequest_shouldReturn400_onInvalidBody() {
             APIGatewayProxyRequestEvent event = new APIGatewayProxyRequestEvent()
                 .withBody("invalid json");

             APIGatewayProxyResponseEvent response =
                 handler.handleRequest(event, mock(Context.class));

             assertEquals(400, response.getStatusCode());
         }
     }
     ```
   - **Maven test dependencies:**
     ```xml
     <dependency>
         <groupId>org.junit.jupiter</groupId>
         <artifactId>junit-jupiter</artifactId>
         <version>5.10.2</version>
         <scope>test</scope>
     </dependency>
     <dependency>
         <groupId>org.mockito</groupId>
         <artifactId>mockito-core</artifactId>
         <version>5.11.0</version>
         <scope>test</scope>
     </dependency>
     <dependency>
         <groupId>org.mockito</groupId>
         <artifactId>mockito-junit-jupiter</artifactId>
         <version>5.11.0</version>
         <scope>test</scope>
     </dependency>
     ```
   - **Run tests:** `mvn test`
   - **Design pattern:** Always separate handler (request/response mapping) from service (business logic) from repository (data access) to make each layer independently testable

**Key Concepts:** AWS SDK for Java v2, CDK permission grants, REST API vs HTTP API, dependency injection for testability, Mockito argument captors, layered architecture (handler/service/repository).

---

## Phase 5: S3 Event-Driven Processing

**Goal:** Practice event-driven architecture with S3 triggers. Learn Lambda layers and environment variables.

### Project 5.1: Image Thumbnail Generator (Terraform + Node.js)

**IaC Tool:** Terraform
**Lambda Runtime:** Node.js 20.x

1. **Architecture:**
   ```
   S3 Upload (source bucket) → S3 Event → Lambda → S3 (thumbnail bucket)
   ```
2. **Implementation:**
   - S3 event notification triggers Lambda on `s3:ObjectCreated:*` for `images/` prefix
   - Lambda uses `sharp` library to resize images to 200x200
   - Processed thumbnails saved to a separate S3 bucket under `thumbnails/` prefix
3. **Lambda Layer:**
   - Package `sharp` as a Lambda Layer (since it has native dependencies)
   - Define the layer in Terraform: `aws_lambda_layer_version`
4. **Environment variables:**
   - `THUMBNAIL_BUCKET` - destination bucket name
   - `THUMBNAIL_SIZE` - resize dimensions
5. **Terraform resources:**
   - Two S3 buckets (source + thumbnail)
   - `aws_s3_bucket_notification` for event trigger
   - `aws_lambda_layer_version` for `sharp`
   - `aws_lambda_function` with layer attached

**Key Concepts:** S3 event notifications, Lambda layers, event-driven invocation, asynchronous Lambda execution.

### Project 5.2: CSV File Processor (CloudFormation + Python)

**IaC Tool:** CloudFormation (SAM)
**Lambda Runtime:** Python 3.11

1. **Architecture:**
   ```
   S3 Upload (.csv) → Lambda → DynamoDB (parsed records)
   ```
2. **Implementation:**
   - Upload a CSV file to S3
   - Lambda parses CSV rows and batch-writes to DynamoDB
   - Handle large files with streaming reads from S3
3. **CloudWatch metrics:**
   - Add custom metrics: records processed, processing time
   - Use `aws-embedded-metrics` library for structured metrics

**Key Concepts:** S3 event structure, batch writing to DynamoDB, custom CloudWatch metrics, embedded metrics format.

---

## Phase 6: SQS and SNS Integration

**Goal:** Learn asynchronous messaging patterns with SQS and SNS. Practice dead-letter queues and fan-out.

### Project 6.1: Order Processing Pipeline (Terraform + Python)

**IaC Tool:** Terraform
**Lambda Runtime:** Python 3.11

1. **Architecture:**
   ```
   API Gateway → Lambda (submit order) → SQS → Lambda (process order) → DynamoDB
                                          ↓ (on failure)
                                         DLQ (Dead Letter Queue)
   ```
2. **Implementation:**
   - `POST /orders` Lambda validates and sends message to SQS
   - SQS triggers a processing Lambda (batch size 10)
   - Processing Lambda writes order to DynamoDB
   - Failed messages go to DLQ after 3 retries
   - CloudWatch alarm on DLQ message count > 0
3. **Terraform resources:**
   - `aws_sqs_queue` (main queue + DLQ)
   - `aws_lambda_event_source_mapping` (SQS → Lambda trigger)
   - `aws_cloudwatch_metric_alarm` (DLQ alarm)

**Key Concepts:** SQS standard vs FIFO, visibility timeout, batch processing, dead-letter queues, CloudWatch alarms.

### Project 6.2: Notification Fan-Out (CDK Java + Node.js)

**IaC Tool:** AWS CDK (Java)
**Lambda Runtime:** Node.js 20.x

1. **Architecture:**
   ```
   SNS Topic → SQS Queue 1 → Lambda (send email via SES)
             → SQS Queue 2 → Lambda (send SMS via SNS SMS)
             → SQS Queue 3 → Lambda (log to DynamoDB)
   ```
2. **Implementation:**
   - Publish a notification event to SNS
   - Three SQS queues subscribe to the SNS topic
   - Each queue triggers a different Lambda for different notification channels
3. **CDK constructs:**
   - `Topic`, `Queue`, `SqsSubscription`
   - `Function` with `SqsEventSource`

**Key Concepts:** Fan-out pattern, SNS-SQS subscription, message filtering, pub/sub architecture.

---

## Phase 7: AWS Step Functions - Workflow Orchestration

**Goal:** Learn Step Functions for orchestrating multi-step serverless workflows. Practice state machine definition, error handling, and parallel execution.

### Project 7.1: Order Fulfillment Workflow (Terraform + Python)

**IaC Tool:** Terraform
**Lambda Runtime:** Python 3.11

1. **Architecture:**
   ```
   API Gateway → Step Function (Standard)
     ├── Step 1: Validate Order (Lambda)
     ├── Step 2: Check Inventory (Lambda + DynamoDB)
     ├── Step 3: Process Payment (Lambda - simulated)
     ├── Step 4: Ship Order (Lambda - simulated)
     └── Step 5: Send Confirmation (Lambda + SNS)
   ```
2. **State machine definition** (Amazon States Language - ASL):
   - `Task` states for each Lambda invocation
   - `Choice` state: if inventory < requested quantity → fail
   - `Catch` and `Retry` on payment step (simulate transient failures)
   - `Parallel` state: send email + update DynamoDB simultaneously
   - `Wait` state: simulate shipping delay
3. **Terraform resources:**
   - `aws_sfn_state_machine` with ASL definition in JSON
   - `aws_iam_role` for Step Functions with Lambda invoke permissions
   - `aws_apigatewayv2_integration` with Step Functions integration
4. **Testing:**
   - Use the Step Functions Console to visualize execution flow
   - Test success path and failure path (insufficient inventory, payment failure)

**Key Concepts:** ASL (Amazon States Language), Task/Choice/Parallel/Wait/Fail states, error handling with Catch/Retry, standard vs express workflows.

### Project 7.2: Data Processing Pipeline (CDK Java + Java/Python mixed)

**IaC Tool:** AWS CDK (Java)
**Lambda Runtimes:** Java 17 + Python 3.11

1. **Architecture:**
   ```
   S3 Upload → Step Function (triggered by EventBridge)
     ├── Step 1: Validate File Format (Python Lambda)
     ├── Step 2: Parse and Transform (Java Lambda)
     ├── Step 3: Map state - Process each record in parallel
     │     └── Write to DynamoDB (Python Lambda)
     ├── Step 4: Generate Report (Python Lambda)
     └── Step 5: Send Notification (SNS)
   ```
2. **Advanced Step Functions features:**
   - `Map` state for parallel processing of records
   - `ResultPath` and `OutputPath` for data flow control
   - `InputPath` to select specific fields
   - Intrinsic functions: `States.Format`, `States.JsonToString`
3. **CDK Step Functions constructs:**
   ```java
   LambdaInvoke validateStep = LambdaInvoke.Builder.create(this, "Validate")
       .lambdaFunction(validateFunction)
       .resultPath("$.validation")
       .build();

   Chain chain = Chain.start(validateStep)
       .next(transformStep)
       .next(mapState)
       .next(reportStep)
       .next(notifyStep);

   StateMachine.Builder.create(this, "Pipeline")
       .definitionBody(DefinitionBody.fromChainable(chain))
       .build();
   ```

**Key Concepts:** Map state, data flow (InputPath/OutputPath/ResultPath), EventBridge triggers, mixed-language workflows.

---

## Phase 8: Monitoring, Logging & Observability

**Goal:** Set up comprehensive monitoring, structured logging, custom dashboards, and alarms using CloudWatch. Practice X-Ray tracing.

### Project 8.1: Add Observability to Existing Projects (Terraform)

**IaC Tool:** Terraform
**Applies to:** Projects from Phases 4-7

1. **Structured Logging:**
   - **Python:** Use `aws-lambda-powertools` for structured JSON logging
     ```python
     from aws_lambda_powertools import Logger
     logger = Logger(service="order-service")

     @logger.inject_lambda_context
     def handler(event, context):
         logger.info("Processing order", order_id=order_id)
     ```
   - **Java:** Use `aws-lambda-powertools-java` with Log4j2
   - **Node.js:** Use `@aws-lambda-powertools/logger`
2. **CloudWatch Dashboard (Terraform):**
   ```hcl
   resource "aws_cloudwatch_dashboard" "serverless" {
     dashboard_name = "serverless-monitoring"
     dashboard_body = jsonencode({
       widgets = [
         {
           type   = "metric"
           properties = {
             metrics = [
               ["AWS/Lambda", "Invocations", "FunctionName", "order-processor"],
               ["AWS/Lambda", "Errors", "FunctionName", "order-processor"],
               ["AWS/Lambda", "Duration", "FunctionName", "order-processor"],
             ]
             period = 300
             title  = "Order Processor Lambda Metrics"
           }
         }
       ]
     })
   }
   ```
3. **CloudWatch Alarms:**
   - Lambda error rate > 5% → SNS notification
   - Lambda duration p99 > 10 seconds → SNS notification
   - DynamoDB throttled requests > 0 → SNS notification
   - Step Function execution failure → SNS notification
4. **AWS X-Ray Tracing:**
   - Enable active tracing on Lambda functions
   - Add X-Ray SDK to trace DynamoDB, SQS, and S3 calls
   - View service map in X-Ray Console
   - Terraform: `tracing_config { mode = "Active" }`
5. **CloudWatch Logs Insights:**
   - Write queries to analyze Lambda performance:
     ```
     filter @type = "REPORT"
     | stats avg(@duration), max(@duration), min(@duration) by bin(1h)
     ```
   - Query structured log fields

**Key Concepts:** Structured logging, Lambda Powertools, CloudWatch dashboards, metric alarms, X-Ray tracing, service maps, Logs Insights.

---

## Phase 9: Testing Strategy - Unit, Integration & End-to-End

**Goal:** Build a comprehensive testing strategy for serverless applications. Learn how to test Lambda functions in isolation (unit), test service integrations locally using LocalStack (integration), and validate deployed infrastructure end-to-end.

### Testing Pyramid for Serverless

```
        ╱  E2E Tests  ╲          Few, slow, expensive - test deployed stack
       ╱───────────────╲
      ╱ Integration Tests╲       Medium - test with real/emulated AWS services
     ╱─────────────────────╲
    ╱     Unit Tests         ╲   Many, fast, cheap - test business logic
   ╱───────────────────────────╲
```

- **Unit Tests:** Test business logic in isolation. Mock all AWS SDK calls. Fast, no AWS credentials needed.
- **Integration Tests:** Test Lambda code against real (or locally emulated) AWS services. Use LocalStack or Testcontainers.
- **End-to-End (E2E) Tests:** Test the fully deployed stack. Call real API Gateway endpoints, verify data in real DynamoDB tables.

### Project 9.1: Unit Tests Across All Languages

**Applies to:** Phase 4-7 projects

#### 9.1a: Python Unit Tests (pytest + moto)

Refer to Phase 4.1 for the base example. Additional patterns:

1. **Testing SQS message publishing (Phase 6):**
   ```python
   from moto import mock_aws
   import boto3
   import json

   @mock_aws
   def test_submit_order_sends_to_sqs():
       # Arrange - create mock SQS queue
       sqs = boto3.client("sqs", region_name="us-east-1")
       queue = sqs.create_queue(QueueName="orders-queue")
       queue_url = queue["QueueUrl"]
       os.environ["QUEUE_URL"] = queue_url

       # Act - invoke the handler
       event = {"body": json.dumps({"item": "Widget", "qty": 2})}
       response = submit_order_handler(event, None)

       # Assert - verify message was sent
       assert response["statusCode"] == 202
       messages = sqs.receive_message(QueueUrl=queue_url)["Messages"]
       assert len(messages) == 1
       body = json.loads(messages[0]["Body"])
       assert body["item"] == "Widget"
   ```

2. **Testing SNS publishing (Phase 6):**
   ```python
   @mock_aws
   def test_notification_published_to_sns():
       sns = boto3.client("sns", region_name="us-east-1")
       topic = sns.create_topic(Name="notifications")
       os.environ["TOPIC_ARN"] = topic["TopicArn"]

       # Subscribe an SQS queue to capture the message
       sqs = boto3.client("sqs", region_name="us-east-1")
       queue = sqs.create_queue(QueueName="test-capture")
       queue_url = queue["QueueUrl"]
       queue_arn = sqs.get_queue_attributes(
           QueueUrl=queue_url, AttributeNames=["QueueArn"]
       )["Attributes"]["QueueArn"]
       sns.subscribe(TopicArn=topic["TopicArn"], Protocol="sqs", Endpoint=queue_arn)

       send_notification_handler({"orderId": "123", "status": "shipped"}, None)

       messages = sqs.receive_message(QueueUrl=queue_url)["Messages"]
       assert len(messages) == 1
   ```

3. **Testing Step Function Lambda steps (Phase 7):**
   ```python
   def test_validate_order_step_valid():
       """Each Step Function step is just a Lambda - test its input/output contract."""
       event = {
           "orderId": "ord-123",
           "items": [{"productId": "p1", "qty": 2}],
           "customerId": "cust-456"
       }
       result = validate_order_handler(event, None)
       assert result["validation"]["isValid"] is True
       assert result["orderId"] == "ord-123"  # Pass-through for next step

   def test_validate_order_step_missing_items():
       event = {"orderId": "ord-123", "items": [], "customerId": "cust-456"}
       result = validate_order_handler(event, None)
       assert result["validation"]["isValid"] is False
       assert "at least one item" in result["validation"]["error"]
   ```

#### 9.1b: Java Unit Tests (JUnit 5 + Mockito)

Refer to Phase 4.2 for the base example. Additional patterns:

1. **Testing S3 event handlers (Phase 5):**
   ```java
   @ExtendWith(MockitoExtension.class)
   class CsvProcessorHandlerTest {

       @Mock private S3Client s3Client;
       @Mock private DynamoDbClient dynamoDbClient;

       @Test
       void handleRequest_shouldParseAndStoreCsvRecords() {
           // Arrange - mock S3 GetObject response with CSV content
           String csvContent = "name,email\nAlice,alice@test.com\nBob,bob@test.com";
           ResponseInputStream<GetObjectResponse> stream =
               new ResponseInputStream<>(
                   GetObjectResponse.builder().build(),
                   AbortableInputStream.create(
                       new ByteArrayInputStream(csvContent.getBytes())
                   )
               );
           when(s3Client.getObject(any(GetObjectRequest.class))).thenReturn(stream);

           // Build an S3Event
           S3Event event = buildS3Event("my-bucket", "data/users.csv");

           // Act
           handler.handleRequest(event, mock(Context.class));

           // Assert - verify 2 items written to DynamoDB
           verify(dynamoDbClient, times(2)).putItem(any(PutItemRequest.class));
       }
   }
   ```

2. **Testing handler input/output contract for Step Functions:**
   ```java
   @Test
   void checkInventory_shouldReturnAvailability() {
       // Step Function passes structured input - test the contract
       Map<String, Object> input = Map.of(
           "orderId", "ord-123",
           "productId", "prod-1",
           "requestedQty", 5
       );

       when(productService.getStock("prod-1")).thenReturn(10);

       Map<String, Object> result = handler.handleRequest(input, mock(Context.class));

       assertEquals(true, result.get("inStock"));
       assertEquals(10, result.get("availableQty"));
   }
   ```

#### 9.1c: Node.js Unit Tests (Jest + aws-sdk-client-mock)

1. **Setup:**
   ```bash
   npm install --save-dev jest @aws-sdk/client-dynamodb aws-sdk-client-mock
   ```
2. **Testing DynamoDB operations:**
   ```javascript
   // tests/unit/getUser.test.js
   import { mockClient } from "aws-sdk-client-mock";
   import { DynamoDBClient, GetItemCommand } from "@aws-sdk/client-dynamodb";
   import { handler } from "../../src/getUser.js";

   const ddbMock = mockClient(DynamoDBClient);

   beforeEach(() => {
     ddbMock.reset();
   });

   test("returns user when found", async () => {
     ddbMock.on(GetItemCommand).resolves({
       Item: {
         userId: { S: "user-1" },
         name: { S: "Khoa" },
         email: { S: "khoa@example.com" },
       },
     });

     const event = { pathParameters: { userId: "user-1" } };
     const result = await handler(event);

     expect(result.statusCode).toBe(200);
     const body = JSON.parse(result.body);
     expect(body.name).toBe("Khoa");
   });

   test("returns 404 when user not found", async () => {
     ddbMock.on(GetItemCommand).resolves({ Item: undefined });

     const event = { pathParameters: { userId: "nonexistent" } };
     const result = await handler(event);

     expect(result.statusCode).toBe(404);
   });
   ```
3. **Testing SQS message handler:**
   ```javascript
   // tests/unit/processOrder.test.js
   import { mockClient } from "aws-sdk-client-mock";
   import { DynamoDBClient, PutItemCommand } from "@aws-sdk/client-dynamodb";
   import { handler } from "../../src/processOrder.js";

   const ddbMock = mockClient(DynamoDBClient);

   test("processes SQS batch and writes to DynamoDB", async () => {
     ddbMock.on(PutItemCommand).resolves({});

     const event = {
       Records: [
         { body: JSON.stringify({ orderId: "ord-1", item: "Widget" }) },
         { body: JSON.stringify({ orderId: "ord-2", item: "Gadget" }) },
       ],
     };
     const result = await handler(event);

     expect(result.batchItemFailures).toHaveLength(0);
     expect(ddbMock.calls()).toHaveLength(2);
   });

   test("returns failed message IDs on partial failure", async () => {
     ddbMock
       .on(PutItemCommand)
       .resolvesOnce({})
       .rejectsOnce(new Error("Throttled"));

     const event = {
       Records: [
         { messageId: "msg-1", body: JSON.stringify({ orderId: "ord-1" }) },
         { messageId: "msg-2", body: JSON.stringify({ orderId: "ord-2" }) },
       ],
     };
     const result = await handler(event);

     expect(result.batchItemFailures).toEqual([
       { itemIdentifier: "msg-2" },
     ]);
   });
   ```

**Key Concepts:** Mocking AWS SDKs, testing event contracts (API GW, SQS, S3, Step Functions), partial batch failure handling, code coverage.

### Project 9.2: Integration Tests with LocalStack

**What you will learn:** Test Lambda code against locally emulated AWS services without deploying to AWS. Validate that your code correctly interacts with DynamoDB, SQS, S3, and SNS.

1. **LocalStack setup with Docker Compose:**
   ```yaml
   # docker-compose.test.yml
   services:
     localstack:
       image: localstack/localstack:latest
       ports:
         - "4566:4566"        # All services on one port
       environment:
         - SERVICES=dynamodb,sqs,sns,s3,lambda,stepfunctions
         - DEBUG=0
         - DOCKER_HOST=unix:///var/run/docker.sock
       volumes:
         - "/var/run/docker.sock:/var/run/docker.sock"
   ```

2. **Python integration tests with LocalStack:**
   ```python
   # tests/integration/conftest.py
   import pytest
   import boto3
   import subprocess
   import time

   LOCALSTACK_ENDPOINT = "http://localhost:4566"

   @pytest.fixture(scope="session", autouse=True)
   def localstack():
       """Start LocalStack before tests, stop after."""
       subprocess.run(
           ["docker", "compose", "-f", "docker-compose.test.yml", "up", "-d"],
           check=True,
       )
       # Wait for LocalStack to be ready
       client = boto3.client("dynamodb", endpoint_url=LOCALSTACK_ENDPOINT)
       for _ in range(30):
           try:
               client.list_tables()
               break
           except Exception:
               time.sleep(1)
       yield
       subprocess.run(
           ["docker", "compose", "-f", "docker-compose.test.yml", "down"],
           check=True,
       )

   @pytest.fixture
   def dynamodb_client():
       return boto3.client("dynamodb", endpoint_url=LOCALSTACK_ENDPOINT)

   @pytest.fixture
   def sqs_client():
       return boto3.client("sqs", endpoint_url=LOCALSTACK_ENDPOINT)

   @pytest.fixture
   def users_table(dynamodb_client):
       dynamodb_client.create_table(
           TableName="Users",
           KeySchema=[{"AttributeName": "userId", "KeyType": "HASH"}],
           AttributeDefinitions=[{"AttributeName": "userId", "AttributeType": "S"}],
           BillingMode="PAY_PER_REQUEST",
       )
       yield "Users"
       dynamodb_client.delete_table(TableName="Users")
   ```

   ```python
   # tests/integration/test_user_crud.py
   import json
   from create_user import lambda_handler as create_handler
   from get_user import lambda_handler as get_handler
   from delete_user import lambda_handler as delete_handler

   def test_create_and_get_user(users_table, monkeypatch):
       """Integration test: create a user then retrieve it."""
       monkeypatch.setenv("TABLE_NAME", "Users")
       monkeypatch.setenv("AWS_ENDPOINT_URL", "http://localhost:4566")

       # Create
       create_event = {"body": json.dumps({"name": "Khoa", "email": "khoa@test.com"})}
       create_resp = create_handler(create_event, None)
       assert create_resp["statusCode"] == 201
       user_id = json.loads(create_resp["body"])["userId"]

       # Get
       get_event = {"pathParameters": {"userId": user_id}}
       get_resp = get_handler(get_event, None)
       assert get_resp["statusCode"] == 200
       body = json.loads(get_resp["body"])
       assert body["name"] == "Khoa"

   def test_delete_user_removes_from_table(users_table, dynamodb_client, monkeypatch):
       """Integration test: delete user should remove from DynamoDB."""
       monkeypatch.setenv("TABLE_NAME", "Users")
       monkeypatch.setenv("AWS_ENDPOINT_URL", "http://localhost:4566")

       # Seed data directly
       dynamodb_client.put_item(
           TableName="Users",
           Item={"userId": {"S": "u-1"}, "name": {"S": "Test"}}
       )

       delete_event = {"pathParameters": {"userId": "u-1"}}
       resp = delete_handler(delete_event, None)
       assert resp["statusCode"] == 204

       # Verify deletion
       result = dynamodb_client.get_item(
           TableName="Users", Key={"userId": {"S": "u-1"}}
       )
       assert "Item" not in result
   ```

3. **Java integration tests with Testcontainers + LocalStack:**
   ```xml
   <!-- pom.xml test dependencies -->
   <dependency>
       <groupId>org.testcontainers</groupId>
       <artifactId>localstack</artifactId>
       <version>1.19.7</version>
       <scope>test</scope>
   </dependency>
   <dependency>
       <groupId>org.testcontainers</groupId>
       <artifactId>junit-jupiter</artifactId>
       <version>1.19.7</version>
       <scope>test</scope>
   </dependency>
   ```
   ```java
   // tests/integration/ProductServiceIntegrationTest.java
   @Testcontainers
   class ProductServiceIntegrationTest {

       @Container
       static LocalStackContainer localstack = new LocalStackContainer(
               DockerImageName.parse("localstack/localstack:latest"))
           .withServices(LocalStackContainer.Service.DYNAMODB);

       private static DynamoDbClient dynamoDbClient;
       private ProductService productService;

       @BeforeAll
       static void beforeAll() {
           dynamoDbClient = DynamoDbClient.builder()
               .endpointOverride(localstack.getEndpointOverride(
                   LocalStackContainer.Service.DYNAMODB))
               .region(Region.of(localstack.getRegion()))
               .credentialsProvider(StaticCredentialsProvider.create(
                   AwsBasicCredentials.create(
                       localstack.getAccessKey(), localstack.getSecretKey())))
               .build();

           // Create the table
           dynamoDbClient.createTable(CreateTableRequest.builder()
               .tableName("Products")
               .keySchema(KeySchemaElement.builder()
                   .attributeName("productId").keyType(KeyType.HASH).build())
               .attributeDefinitions(AttributeDefinition.builder()
                   .attributeName("productId")
                   .attributeType(ScalarAttributeType.S).build())
               .billingMode(BillingMode.PAY_PER_REQUEST)
               .build());
       }

       @BeforeEach
       void setUp() {
           productService = new ProductService(dynamoDbClient);
       }

       @Test
       void createAndGetProduct_shouldRoundTrip() {
           Product product = new Product(null, "Widget", 9.99);

           String productId = productService.createProduct(product);
           Product retrieved = productService.getProduct(productId);

           assertEquals("Widget", retrieved.getName());
           assertEquals(9.99, retrieved.getPrice());
       }

       @Test
       void deleteProduct_shouldRemoveFromTable() {
           String productId = productService.createProduct(
               new Product(null, "Temp", 1.00));

           productService.deleteProduct(productId);

           assertThrows(ProductNotFoundException.class,
               () -> productService.getProduct(productId));
       }
   }
   ```

4. **Node.js integration tests with LocalStack:**
   ```javascript
   // tests/integration/userApi.integration.test.js
   import { DynamoDBClient, CreateTableCommand } from "@aws-sdk/client-dynamodb";
   import { handler as createHandler } from "../../src/createUser.js";
   import { handler as getHandler } from "../../src/getUser.js";

   const ENDPOINT = "http://localhost:4566";

   beforeAll(async () => {
     process.env.AWS_ENDPOINT_URL = ENDPOINT;
     process.env.TABLE_NAME = "Users";

     const client = new DynamoDBClient({ endpoint: ENDPOINT });
     await client.send(new CreateTableCommand({
       TableName: "Users",
       KeySchema: [{ AttributeName: "userId", KeyType: "HASH" }],
       AttributeDefinitions: [{ AttributeName: "userId", AttributeType: "S" }],
       BillingMode: "PAY_PER_REQUEST",
     }));
   });

   test("create then get user round-trip", async () => {
     const createEvent = {
       body: JSON.stringify({ name: "Khoa", email: "khoa@test.com" }),
     };
     const createResp = await createHandler(createEvent);
     expect(createResp.statusCode).toBe(201);

     const { userId } = JSON.parse(createResp.body);
     const getResp = await getHandler({ pathParameters: { userId } });
     expect(getResp.statusCode).toBe(200);

     const body = JSON.parse(getResp.body);
     expect(body.name).toBe("Khoa");
   });
   ```

5. **Integration test for SQS → Lambda → DynamoDB pipeline (Python):**
   ```python
   # tests/integration/test_order_pipeline.py
   def test_order_pipeline_end_to_end(sqs_client, dynamodb_client, monkeypatch):
       """Test: submit order → SQS → process order → DynamoDB."""
       # Create queue and table
       queue = sqs_client.create_queue(QueueName="orders")
       queue_url = queue["QueueUrl"]
       dynamodb_client.create_table(
           TableName="Orders",
           KeySchema=[{"AttributeName": "orderId", "KeyType": "HASH"}],
           AttributeDefinitions=[{"AttributeName": "orderId", "AttributeType": "S"}],
           BillingMode="PAY_PER_REQUEST",
       )
       monkeypatch.setenv("QUEUE_URL", queue_url)
       monkeypatch.setenv("TABLE_NAME", "Orders")
       monkeypatch.setenv("AWS_ENDPOINT_URL", "http://localhost:4566")

       # Step 1: Submit order (sends to SQS)
       from submit_order import lambda_handler as submit_handler
       submit_event = {"body": json.dumps({"item": "Widget", "qty": 2})}
       resp = submit_handler(submit_event, None)
       assert resp["statusCode"] == 202

       # Step 2: Read from SQS and invoke processor
       messages = sqs_client.receive_message(QueueUrl=queue_url)["Messages"]
       assert len(messages) == 1

       from process_order import lambda_handler as process_handler
       sqs_event = {"Records": [{"body": messages[0]["Body"]}]}
       process_handler(sqs_event, None)

       # Step 3: Verify in DynamoDB
       result = dynamodb_client.scan(TableName="Orders")
       assert len(result["Items"]) == 1
       assert result["Items"][0]["item"]["S"] == "Widget"
   ```

**Key Concepts:** LocalStack, Testcontainers, endpoint override pattern, integration test fixtures, test isolation, Docker Compose for test infrastructure.

### Project 9.3: End-to-End Tests Against Deployed Stack

**What you will learn:** Validate the fully deployed AWS stack works correctly. These tests run against real AWS services after `terraform apply` or `cdk deploy`.

1. **Strategy:**
   - Deploy to a dedicated `test` environment (not prod)
   - Read API endpoint URL from Terraform/CDK outputs
   - Run E2E tests as a post-deployment step
   - Tear down the `test` environment after tests pass

2. **Python E2E tests (pytest + requests):**
   ```python
   # tests/e2e/conftest.py
   import pytest
   import subprocess
   import json

   @pytest.fixture(scope="session")
   def api_url():
       """Get API URL from Terraform output."""
       result = subprocess.run(
           ["terraform", "output", "-json", "api_endpoint"],
           capture_output=True, text=True,
           cwd="../../infra/environments/test"
       )
       return json.loads(result.stdout).strip('"')
   ```
   ```python
   # tests/e2e/test_user_api_e2e.py
   import requests
   import uuid

   class TestUserApiE2E:
       """E2E tests against the deployed User Management API."""

       def test_full_user_lifecycle(self, api_url):
           """Test create → get → update → delete user flow."""
           # Create
           user_data = {
               "name": f"TestUser-{uuid.uuid4().hex[:8]}",
               "email": "e2e-test@example.com"
           }
           create_resp = requests.post(f"{api_url}/users", json=user_data)
           assert create_resp.status_code == 201
           user_id = create_resp.json()["userId"]

           # Get
           get_resp = requests.get(f"{api_url}/users/{user_id}")
           assert get_resp.status_code == 200
           assert get_resp.json()["name"] == user_data["name"]

           # Update
           update_resp = requests.put(
               f"{api_url}/users/{user_id}",
               json={"name": "Updated", "email": "updated@example.com"}
           )
           assert update_resp.status_code == 200

           # Verify update
           get_resp2 = requests.get(f"{api_url}/users/{user_id}")
           assert get_resp2.json()["name"] == "Updated"

           # Delete
           delete_resp = requests.delete(f"{api_url}/users/{user_id}")
           assert delete_resp.status_code == 204

           # Verify deletion
           get_resp3 = requests.get(f"{api_url}/users/{user_id}")
           assert get_resp3.status_code == 404

       def test_create_user_validation(self, api_url):
           """Test that invalid input returns 400."""
           resp = requests.post(f"{api_url}/users", json={})
           assert resp.status_code == 400

       def test_get_nonexistent_user(self, api_url):
           resp = requests.get(f"{api_url}/users/nonexistent-id")
           assert resp.status_code == 404
   ```

3. **Node.js E2E tests (Jest + axios):**
   ```javascript
   // tests/e2e/userApi.e2e.test.js
   import axios from "axios";
   import { execSync } from "child_process";

   const API_URL = execSync(
     "terraform output -raw api_endpoint",
     { cwd: "../../infra/environments/test" }
   ).toString().trim();

   describe("User API E2E", () => {
     let userId;

     test("POST /users creates a user", async () => {
       const resp = await axios.post(`${API_URL}/users`, {
         name: "E2E-Test",
         email: "e2e@test.com",
       });
       expect(resp.status).toBe(201);
       userId = resp.data.userId;
       expect(userId).toBeDefined();
     });

     test("GET /users/:id returns the created user", async () => {
       const resp = await axios.get(`${API_URL}/users/${userId}`);
       expect(resp.status).toBe(200);
       expect(resp.data.name).toBe("E2E-Test");
     });

     test("DELETE /users/:id removes the user", async () => {
       const resp = await axios.delete(`${API_URL}/users/${userId}`);
       expect(resp.status).toBe(204);
     });
   });
   ```

4. **E2E tests for async workflows (SQS pipeline):**
   ```python
   # tests/e2e/test_order_pipeline_e2e.py
   import requests
   import time
   import boto3

   def test_order_pipeline_e2e(api_url):
       """Submit order via API, wait, then verify it was processed in DynamoDB."""
       # Submit order
       resp = requests.post(f"{api_url}/orders", json={
           "item": "Widget", "qty": 3, "customerId": "cust-e2e"
       })
       assert resp.status_code == 202
       order_id = resp.json()["orderId"]

       # Poll DynamoDB for the processed order (async processing takes time)
       dynamodb = boto3.resource("dynamodb")
       table = dynamodb.Table("Orders")

       for attempt in range(10):
           response = table.get_item(Key={"orderId": order_id})
           if "Item" in response:
               assert response["Item"]["status"] == "PROCESSED"
               return
           time.sleep(2)

       pytest.fail(f"Order {order_id} was not processed within 20 seconds")
   ```

5. **E2E tests for Step Functions:**
   ```python
   # tests/e2e/test_step_function_e2e.py
   import boto3
   import json
   import time

   def test_order_fulfillment_workflow_success(api_url):
       """Start Step Function execution and verify it completes successfully."""
       sfn = boto3.client("stepfunctions")

       # Get state machine ARN from Terraform output
       state_machine_arn = get_terraform_output("state_machine_arn")

       # Start execution
       execution = sfn.start_execution(
           stateMachineArn=state_machine_arn,
           input=json.dumps({
               "orderId": "e2e-ord-1",
               "items": [{"productId": "p1", "qty": 1}],
               "customerId": "cust-1"
           })
       )

       # Poll for completion
       for _ in range(30):
           desc = sfn.describe_execution(
               executionArn=execution["executionArn"]
           )
           if desc["status"] in ("SUCCEEDED", "FAILED", "TIMED_OUT", "ABORTED"):
               break
           time.sleep(2)

       assert desc["status"] == "SUCCEEDED"
       output = json.loads(desc["output"])
       assert output["confirmation"]["sent"] is True

   def test_order_fulfillment_workflow_insufficient_inventory(api_url):
       """Step Function should fail gracefully when inventory is insufficient."""
       sfn = boto3.client("stepfunctions")
       state_machine_arn = get_terraform_output("state_machine_arn")

       execution = sfn.start_execution(
           stateMachineArn=state_machine_arn,
           input=json.dumps({
               "orderId": "e2e-ord-fail",
               "items": [{"productId": "p1", "qty": 999999}],
               "customerId": "cust-1"
           })
       )

       for _ in range(30):
           desc = sfn.describe_execution(
               executionArn=execution["executionArn"])
           if desc["status"] != "RUNNING":
               break
           time.sleep(2)

       assert desc["status"] == "FAILED"
       error = json.loads(desc["cause"])
       assert "insufficient inventory" in error["message"].lower()
   ```

### Project 9.4: Terraform / CDK Infrastructure Tests

**What you will learn:** Validate your IaC definitions before deployment.

1. **Terraform validation and testing:**
   ```bash
   # Syntax and config validation
   terraform validate

   # Linting with tflint
   tflint --init
   tflint

   # Security scanning with checkov
   checkov -d . --framework terraform

   # Policy testing with OPA/Conftest (optional advanced)
   conftest test --policy policy/ .
   ```

2. **CDK assertion tests (Java):**
   ```java
   // test/java/com/example/CdkStackTest.java
   import software.amazon.awscdk.assertions.Template;
   import software.amazon.awscdk.assertions.Match;

   class CdkStackTest {

       private Template template;

       @BeforeEach
       void setUp() {
           App app = new App();
           CdkStack stack = new CdkStack(app, "TestStack");
           template = Template.fromStack(stack);
       }

       @Test
       void shouldCreateLambdaFunction() {
           template.hasResourceProperties("AWS::Lambda::Function", Map.of(
               "Runtime", "java17",
               "MemorySize", 512,
               "Timeout", 30
           ));
       }

       @Test
       void shouldCreateDynamoDBTable() {
           template.hasResourceProperties("AWS::DynamoDB::Table", Map.of(
               "KeySchema", Match.arrayWith(List.of(
                   Match.objectLike(Map.of(
                       "AttributeName", "productId",
                       "KeyType", "HASH"
                   ))
               )),
               "BillingMode", "PAY_PER_REQUEST"
           ));
       }

       @Test
       void shouldGrantLambdaAccessToDynamoDB() {
           // Verify IAM policy allows DynamoDB actions
           template.hasResourceProperties("AWS::IAM::Policy", Match.objectLike(Map.of(
               "PolicyDocument", Match.objectLike(Map.of(
                   "Statement", Match.arrayWith(List.of(
                       Match.objectLike(Map.of(
                           "Action", Match.arrayWith(List.of(
                               "dynamodb:PutItem",
                               "dynamodb:GetItem"
                           )),
                           "Effect", "Allow"
                       ))
                   ))
               ))
           )));
       }

       @Test
       void shouldHaveApiGateway() {
           template.resourceCountIs("AWS::ApiGatewayV2::Api", 1);
       }
   }
   ```

3. **Run CDK tests:** `mvn test` (CDK tests are standard JUnit tests)

**Key Concepts:** `terraform validate`, tflint, checkov, CDK assertions (`Template.fromStack`), `Match` utilities, snapshot testing, policy-as-code.

### Testing Cheat Sheet

| Test Type | Speed | AWS Needed? | What It Validates | Tools |
|-----------|-------|-------------|-------------------|-------|
| **Unit** | ~seconds | No | Business logic, input/output contracts | moto, Mockito, aws-sdk-client-mock |
| **IaC** | ~seconds | No | Infrastructure definitions are correct | CDK assertions, terraform validate, checkov |
| **Integration** | ~30s-2min | No (LocalStack) | Lambda ↔ AWS service interactions | LocalStack, Testcontainers, Docker Compose |
| **E2E** | ~1-5min | Yes (deployed) | Full stack works in real AWS | requests/axios, boto3, AWS CLI |

### Recommended Test Commands

```bash
# Python
pytest tests/unit/ -v --cov=src                    # Unit tests
pytest tests/integration/ -v                       # Integration (needs LocalStack running)
pytest tests/e2e/ -v --env=test                    # E2E (needs deployed stack)

# Java
mvn test                                           # Unit + CDK assertion tests
mvn verify -Pintegration-tests                     # Integration tests (Testcontainers)
mvn verify -Pe2e-tests                             # E2E tests

# Node.js
npm test                                           # Unit tests (Jest)
npm run test:integration                           # Integration tests
npm run test:e2e                                   # E2E tests

# IaC
terraform validate && tflint && checkov -d .       # Terraform checks
cdk synth && mvn test                              # CDK synth + assertion tests
```

---

## Phase 10: CI/CD Pipeline for Serverless Deployment

**Goal:** Automate infrastructure and application deployment using CI/CD pipelines with GitHub Actions. Integrate unit, integration, and E2E tests into the pipeline.

### Project 10.1: Terraform CI/CD Pipeline (GitHub Actions)

1. **Repository structure:**
   ```
   repo/
   ├── .github/
   │   └── workflows/
   │       ├── terraform-plan.yml    (on PR)
   │       └── terraform-apply.yml   (on merge to main)
   ├── infra/
   │   ├── environments/
   │   │   ├── dev/
   │   │   │   ├── main.tf
   │   │   │   └── terraform.tfvars
   │   │   └── prod/
   │   │       ├── main.tf
   │   │       └── terraform.tfvars
   │   └── modules/
   │       ├── lambda/
   │       ├── api-gateway/
   │       └── dynamodb/
   └── src/
       └── lambda/
   ```
2. **`terraform-plan.yml`** (runs on pull requests):
   - Checkout code
   - **Run unit tests** (all languages) → fail fast if tests fail
   - **Run IaC checks:** `terraform validate`, `tflint`, `checkov`
   - **Run integration tests** (LocalStack via Docker in GitHub Actions)
   - Setup Terraform
   - `terraform init`
   - `terraform plan` → output as PR comment
   - Example unit + integration test step:
     ```yaml
     jobs:
       test:
         runs-on: ubuntu-latest
         services:
           localstack:
             image: localstack/localstack:latest
             ports:
               - 4566:4566
         steps:
           - uses: actions/checkout@v4
           - name: Run Python unit tests
             run: |
               pip install -r tests/requirements-test.txt
               pytest tests/unit/ -v --cov=src --cov-fail-under=80
           - name: Run integration tests
             run: pytest tests/integration/ -v
             env:
               AWS_ENDPOINT_URL: http://localhost:4566
     ```
3. **`terraform-apply.yml`** (runs on merge to main):
   - **Run unit tests** again (safety net)
   - Same Terraform init steps
   - `terraform apply -auto-approve`
   - **Run E2E tests** against the deployed stack (post-deployment):
     ```yaml
     - name: Run E2E tests
       run: pytest tests/e2e/ -v
       env:
         API_URL: ${{ steps.terraform.outputs.api_endpoint }}
     ```
   - **Rollback strategy:** If E2E tests fail, alert the team (and optionally trigger `terraform apply` with the previous known-good state)
   - Post deployment status to Slack/Teams (optional)
4. **Secrets management:**
   - Store AWS credentials in GitHub Secrets
   - Use OIDC (preferred): configure GitHub as an OIDC provider in AWS IAM
5. **Terraform workspace strategy:**
   - Use separate workspaces or separate state files per environment (dev/prod)

### Project 10.2: CDK CI/CD Pipeline (GitHub Actions)

1. **Workflow for CDK Java projects:**
   - **Run CDK assertion tests** (`mvn test` - includes CDK `Template.fromStack` tests)
   - **Run Lambda unit tests** (`mvn test` in the Lambda subproject)
   - Build Java Lambda (Maven)
   - `cdk diff` on PR
   - `cdk deploy` on merge to main
   - **Run E2E tests** post-deployment
2. **Multi-stack deployment:**
   - Separate stacks for stateful (DynamoDB, S3) and stateless (Lambda, API GW) resources
   - Deploy stateful first, then stateless
3. **Full pipeline flow:**
   ```
   PR opened:
     Unit Tests → IaC Tests → Integration Tests → CDK Diff → Comment on PR

   Merge to main:
     Unit Tests → Build → CDK Deploy (stateful) → CDK Deploy (stateless) → E2E Tests
                                                                             ↓ (on failure)
                                                                           Alert team
   ```

**Key Concepts:** GitOps, infrastructure pipeline, plan-on-PR/apply-on-merge, OIDC authentication, security scanning, multi-environment deployment.

---

## Phase 11: Advanced Patterns

**Goal:** Practice advanced serverless patterns including authentication, WebSockets, and multi-service architectures.

### Project 11.1: Authenticated API with Cognito (Terraform + Node.js)

**IaC Tool:** Terraform
**Lambda Runtime:** Node.js 20.x

1. **Architecture:**
   ```
   Client → API Gateway + Cognito Authorizer → Lambda → DynamoDB
   ```
2. **Implementation:**
   - Create Cognito User Pool and App Client
   - Configure API Gateway JWT authorizer with Cognito
   - Protected endpoints require `Authorization: Bearer <token>` header
   - Public endpoints (signup, login) remain unauthenticated
3. **Endpoints:**
   - `POST /auth/signup` → Cognito sign-up
   - `POST /auth/login` → Cognito authentication → returns JWT
   - `GET /profile` (protected) → returns user profile from DynamoDB
   - `PUT /profile` (protected) → updates user profile

**Key Concepts:** Cognito User Pools, JWT authorizer, token validation, protected vs public routes.

### Project 11.2: Real-Time Chat with WebSockets (CDK Java + Node.js)

**IaC Tool:** AWS CDK (Java)
**Lambda Runtime:** Node.js 20.x

1. **Architecture:**
   ```
   Client ←WebSocket→ API Gateway WebSocket API → Lambda → DynamoDB (connections)
   ```
2. **Routes:**
   - `$connect` → store connection ID in DynamoDB
   - `$disconnect` → remove connection ID
   - `sendMessage` → broadcast to all connected clients
3. **CDK constructs:** `WebSocketApi`, `WebSocketStage`

**Key Concepts:** WebSocket API Gateway, connection management, bidirectional communication.

### Project 11.3: Saga Pattern with Step Functions (Terraform + Python)

**IaC Tool:** Terraform
**Lambda Runtime:** Python 3.11

1. **Architecture:** E-commerce checkout with compensating transactions
   ```
   Step Function:
     ├── Reserve Inventory      ← Compensate: Release Inventory
     ├── Process Payment        ← Compensate: Refund Payment
     ├── Create Shipment        ← Compensate: Cancel Shipment
     └── Confirm Order
   ```
2. **On any step failure:** Execute compensating transactions in reverse order
3. **Step Functions features:** `Catch` blocks with compensation chain, `ResultPath` for error data

**Key Concepts:** Saga pattern, compensating transactions, distributed transactions in serverless.

---

## Phase Summary Table

| Phase | Project | IaC Tool | Language | AWS Services | Testing |
|-------|---------|----------|----------|-------------|---------|
| 1 | Hello World Lambdas | Console/CLI | Python, Java, Node.js | Lambda, API Gateway, CloudWatch | Manual console testing |
| 2 | Terraform Basics | Terraform | Python, Java | Lambda, API Gateway, S3 (state) | `terraform validate` |
| 3 | CloudFormation & CDK | CFN + CDK (Java) | Node.js, Java | Lambda, API Gateway | CDK assertion tests |
| 4 | CRUD APIs | Terraform + CDK | Python, Java | Lambda, API Gateway, DynamoDB | Unit tests (moto, Mockito) |
| 5 | S3 Event Processing | Terraform + CFN | Node.js, Python | Lambda, S3, DynamoDB, CloudWatch | Unit tests (mock S3 events) |
| 6 | SQS/SNS Messaging | Terraform + CDK | Python, Node.js | Lambda, SQS, SNS, DynamoDB | Unit tests (mock SQS/SNS) |
| 7 | Step Functions | Terraform + CDK | Python, Java | Step Functions, Lambda, DynamoDB, SNS | Unit tests (step I/O contracts) |
| 8 | Monitoring | Terraform | All | CloudWatch, X-Ray | — |
| 9 | Testing Strategy | Docker (LocalStack) | All | LocalStack emulation | Unit + Integration + E2E + IaC |
| 10 | CI/CD Pipelines | GitHub Actions | N/A | IAM (OIDC), S3, DynamoDB (state) | Automated test pipeline |
| 11 | Advanced Patterns | Terraform + CDK | Node.js, Python | Cognito, WebSocket API, Step Functions | E2E tests |

## Cost Management Tips

- **Always run `terraform destroy` / `cdk destroy`** after practice sessions
- Use **AWS Free Tier** resources wherever possible:
  - Lambda: 1M free requests/month, 400,000 GB-seconds
  - DynamoDB: 25 GB storage, 25 RCU/WCU
  - API Gateway: 1M HTTP API calls/month (12 months)
  - S3: 5 GB storage (12 months)
  - Step Functions: 4,000 state transitions/month
  - CloudWatch: 10 custom metrics, 10 alarms
- Set up **AWS Budgets** alert at $5/month threshold
- Use `us-east-1` region for broadest Free Tier coverage
- Tag all resources with `Project` and `Environment` tags for cost tracking
