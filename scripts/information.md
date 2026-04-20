Bronze Bucket Name - youtube-project-data-pipeline-bronze-ap-south-1-dev
Silver Bucket Name - youtube-project-data-pipeline-silver-ap-south-1-dev
Gold Bucket Name - youtube-project-data-pipeline-gold-ap-south-1-dev

Script Bucket Name - youtube-project-data-pipeline-silver-ap-south-1-dev

Access key ID - AKIAVQVNWW2KRU5DHBTC 
Secret access key - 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

SNS ARN -
arn:aws:sns:ap-south-1:379395159701:yt-data-pipeline-alerts-dev:4f163621-2943-4cfd-a3bc-948bbb2fbe2d

Glue Bronze - yt_pipeline_bronze_dev
Glue Silver - yt_pipeline_silver_dev
Glue Gold - yt_pipeline_gold_dev

--bronze_database yt_pipeline_bronze_dev
--bronze_table raw_statistics
--silver_bucket youtube-project-data-pipeline-silver-ap-south-1-dev
--silver_database yt_pipeline_silver_dev
--silver_table clean_raw_statistics

--silver_database yt_pipeline_silver_dev
--gold_bucket youtube-project-data-pipeline-gold-ap-south-1-dev
--gold_database yt_pipeline_gold_dev
