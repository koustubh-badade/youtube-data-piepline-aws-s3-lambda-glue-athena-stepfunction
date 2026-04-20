YouTube Data Pipeline — AWS End-to-End

📌 Overview
An automated, production-grade data pipeline that ingests YouTube trending video statistics across multiple regions, processes and cleanses the data through a multi-layer architecture (Bronze → Silver → Gold), performs data quality validation, and orchestrates the entire workflow using AWS Step Function.

⚙️ Architecture

YouTube Data API
      ↓
AWS Lambda (Ingest)
      ↓
S3 Bronze Layer (Raw Data)
      ↓
AWS Glue Job (Bronze → Silver)
      ↓
S3 Silver Layer (Cleansed Data)
      ↓
AWS Lambda (Data Quality Checks)
      ↓
AWS Glue Job (Silver → Gold)
      ↓
S3 Gold Layer (Aggregated/Analytics Ready)
      ↓
Amazon Athena (Querying)
      ↓
SNS Notifications (Success/Failure Alerts)

📂 Project Structure

youtube-data-pipeline-aws-s3-lambda-glue-athena-stepfunction/
│
├── raw_data/              # Raw YouTube data files
├── lambda_functions/      # Python scripts for AWS Lambda
├── glue_jobs/             # Glue ETL scripts
├── athena_queries/        # SQL queries for Athena
├── step_functions/        # State machine definitions
└── README.md              # Project documentation

🚀 Workflow

Data Ingestion → Raw YouTube data is uploaded to the Bronze S3 bucket.

Data Cleaning → AWS Glue jobs transform raw data into Silver datasets.

Data Transformation → Additional Glue jobs prepare Gold datasets for analytics.

Querying → Athena queries provide insights directly from S3.

Orchestration → Step Functions automate the pipeline end-to-end.

🛠️ Setup Instructions

Clone the repository:

git clone https://github.com/koustubh-badade/youtube-data-piepline-aws-s3-lambda-glue-athena-stepfunction

Configure AWS CLI with your credentials:

aws configure

Deploy Lambda functions and Glue jobs.

Run Step Functions to orchestrate the pipeline.

📊 Example Athena Query

SELECT video_id, view_count, like_count
FROM youtube_gold_dataset
WHERE published_date >= DATE '2025-01-01';

🎯 Key Learnings

How to build a multi-layered data pipeline (Bronze → Silver → Gold).

Using serverless AWS services for scalable data engineering.

Automating workflows with Step Functions.

📌 Future Improvements

Add Amazon QuickSight dashboards for visualization.

Integrate Amazon Kinesis for real-time streaming data.

Implement CI/CD for Lambda and Glue scripts.

👨‍💻 Author

Koustubh BadadeB.Tech Mechanical Engineering (2023) → Transitioning into Data EngineeringPassionate about building scalable pipelines and cloud solutions.




