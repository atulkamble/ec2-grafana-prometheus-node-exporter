# AWS Lambda Monitoring with Prometheus and Grafana

You can integrate AWS Lambda with Prometheus and Grafana to monitor Lambda invocations, errors, execution duration, throttling, and concurrency.

Unlike EC2 or Kubernetes, AWS Lambda is serverless, so you generally cannot install Prometheus Node Exporter inside Lambda or scrape Lambda directly as a continuously running server.

The recommended approach for basic monitoring is:

AWS Lambda → Amazon CloudWatch → CloudWatch Exporter → Prometheus → Grafana

## 1. Architecture

## 2. Metrics you can monitor

| Metric               | Purpose                                     |
| -------------------- | ------------------------------------------- |
| Invocations          | Number of Lambda executions                 |
| Errors               | Failed executions                           |
| Duration             | Execution time in milliseconds              |
| Throttles            | Requests rejected due to concurrency limits |
| ConcurrentExecutions | Concurrent Lambda executions                |
| DeadLetterErrors     | Failed delivery to dead-letter queues       |
| IteratorAge          | Stream processing delay                     |

These metrics are available through CloudWatch, subject to the metric's applicability and reporting behavior.

## 3. Practical lab: Lambda + Prometheus + Grafana using Docker

We will use:

- AWS Lambda in `us-east-1`
- Prometheus on your local machine
- Grafana on your local machine
- CloudWatch Exporter as a Docker container

### Step 1: Create an AWS Lambda function

Create a Lambda function named `lambda-monitoring-demo` with Python 3.x runtime.

Use this code:

```
import jsonimport timeimport randomdef lambda_handler(event, context):    time.sleep(random.uniform(0.1, 1.5))    if event.get("fail"):        raise Exception("Simulated Lambda failure")    return {        "statusCode": 200,        "body": json.dumps("Lambda monitoring demo")    }
```

Test it using the AWS CLI:

```
aws lambda invoke \
  --function-name lambda-monitoring-demo \
  --payload '{"fail":false}' \
  --cli-binary-format raw-in-base64-out \
  --region us-east-1 \
  response.json
```

Generate an error:

```
aws lambda invoke \
  --function-name lambda-monitoring-demo \
  --payload '{"fail":true}' \
  --cli-binary-format raw-in-base64-out \
  --region us-east-1 \
  error-response.json
```

The second invocation generates a Lambda function error metric.

### Step 2: Configure AWS credentials

On your Mac or Linux machine:

```
aws configure
```

Verify credentials:

```
aws sts get-caller-identity
```

For this local lab, use an AWS profile with CloudWatch read permissions. Avoid embedding access keys in Docker Compose files.

### Step 3: Create project structure

```
mkdir lambda-monitoring
cd lambda-monitoring

touch docker-compose.yml
touch prometheus.yml
touch cloudwatch.yml
```

### Step 4: Configure CloudWatch Exporter

Create `cloudwatch.yml`:

```
region: us-east-1

metrics:
  - aws_namespace: AWS/Lambda
    aws_metric_name: Invocations
    aws_dimensions: [FunctionName]
    aws_dimension_select:
      FunctionName: [lambda-monitoring-demo]
    aws_statistics: [Sum]

  - aws_namespace: AWS/Lambda
    aws_metric_name: Errors
    aws_dimensions: [FunctionName]
    aws_dimension_select:
      FunctionName: [lambda-monitoring-demo]
    aws_statistics: [Sum]

  - aws_namespace: AWS/Lambda
    aws_metric_name: Duration
    aws_dimensions: [FunctionName]
    aws_dimension_select:
      FunctionName: [lambda-monitoring-demo]
    aws_statistics: [Average]

  - aws_namespace: AWS/Lambda
    aws_metric_name: Throttles
    aws_dimensions: [FunctionName]
    aws_dimension_select:
      FunctionName: [lambda-monitoring-demo]
    aws_statistics: [Sum]
```

The exporter reads AWS metrics using CloudWatch APIs and exposes them to Prometheus.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### Step 5: Configure Prometheus

Create `prometheus.yml`:

```
global:
  scrape_interval: 60s

scrape_configs:
  - job_name: 'aws-lambda'
    metrics_path: /metrics
    static_configs:
      - targets:
          - cloudwatch-exporter:9106
```

### Step 6: Create Docker Compose

Create `docker-compose.yml`:

```
services:

  cloudwatch-exporter:
    image: prom/cloudwatch-exporter:latest
    container_name: cloudwatch-exporter
    ports:
      - "9106:9106"
    volumes:
      - ./cloudwatch.yml:/config/config.yml:ro
      - ~/.aws:/aws:ro
    environment:
      AWS_SHARED_CREDENTIALS_FILE: /aws/credentials
      AWS_CONFIG_FILE: /aws/config
      AWS_PROFILE: default
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
    restart: unless-stopped

volumes:
  grafana_data:
```

For this local lab, the exporter receives credentials through a read-only AWS configuration mount. In production, prefer IAM roles and short-lived credentials.

### Step 7: Start monitoring containers

```
docker compose up -d
```

Check status:

```
docker compose ps
```

Check logs:

```
docker logs cloudwatch-exporter
docker logs prometheus
```

Open the services:

CloudWatch Exporter

localhost:9106/metrics

Open&#x20;

Prometheus

localhost:9090

Open&#x20;

Grafana

localhost:3000

Open&#x20;

## 4. Verify Lambda metrics in Prometheus

Go to Prometheus → Status → Target health and confirm the `aws-lambda` target is UP.

Try these PromQL queries:

Lambda invocations

```
aws_lambda_invocations_sum{
  dimension_FunctionName="lambda-monitoring-demo"
}
```

Lambda errors

```
aws_lambda_errors_sum{
  dimension_FunctionName="lambda-monitoring-demo"
}
```

Average Lambda duration

```
aws_lambda_duration_average{
  dimension_FunctionName="lambda-monitoring-demo"
}
```

Lambda throttles

```
aws_lambda_throttles_sum{
  dimension_FunctionName="lambda-monitoring-demo"
}
```

These represent CloudWatch period statistics, not cumulative Prometheus counters. Don't apply `rate()` as if they were monotonically increasing counters.

CloudWatch metrics can also arrive with a delay, so you may need to wait a few minutes after invoking the function.

## 5. Connect Grafana to Prometheus

1. Open `http://localhost:3000`.
2. Sign in with `admin / admin` (change this password after first login).
3. Navigate to Connections → Data sources.
4. Add Prometheus.
5. Enter `http://prometheus:9090` as the URL.
6. Select Save & test.
7. Create a dashboard and add panels using the PromQL queries above.

Example Grafana dashboard layout

Invocations

### Sum per period

Lambda function metric

Errors

### Sum per period

Lambda function metric

Duration

### Average (ms)

Lambda function metric

Throttles

### Sum per period

Lambda function metric

Illustrative panel layout; actual values will appear after metric collection.

## 6. Important IAM permissions

Attach a least-privilege policy to the AWS identity used by CloudWatch Exporter:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:ListMetrics",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:GetMetricData"
      ],
      "Resource": "*"
    }
  ]
}
```

The exporter documents these CloudWatch permissions for metric retrieval.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## 7. Alternative: Direct Lambda monitoring in Grafana

If you don't specifically need to store Lambda metrics in Prometheus, Grafana has a native CloudWatch data source.

AWS Lambda

Amazon CloudWatch

Grafana CloudWatch Data Source

Grafana Dashboard

Grafana includes a built-in CloudWatch integration and a preconfigured AWS Lambda dashboard, making this a simpler choice for basic Lambda monitoring.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://grafana.com\&sz=32)

Grafana documentation



## Which approach should you choose?

| Requirement                      | Recommended solution                       |
| -------------------------------- | ------------------------------------------ |
| Basic Lambda monitoring          | CloudWatch → Grafana                       |
| Lambda metrics in Prometheus     | CloudWatch Exporter → Prometheus → Grafana |
| Many Lambda functions            | YACE exporter → Prometheus → Grafana       |
| AWS-managed Prometheus           | Amazon Managed Service for Prometheus      |
| Application-level custom metrics | OpenTelemetry / custom instrumentation     |

For hands-on Prometheus and Grafana practice, use the Docker Compose lab above. It demonstrates how to collect AWS serverless metrics alongside your existing Kubernetes, EC2, and other Prometheus monitoring targets.

For production, pin container versions, secure Grafana credentials, and account for CloudWatch API request costs.
