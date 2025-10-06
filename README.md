# Batch Data Ingestion of Movie Reviews from S3 Bucket to Redshift Table via Glue Job

---
## Steps Involved in the pipeline
- I have movie reviews data in S3 bucket in csv format.
- I have created table definition in a redshift table as per this dataset.
- I have created two crawlers one pointing to s3 location and another pointing to redshift table (A JDBC connection is also being established to redshift table) and ran them.
- This created two catalog table entries one for s3 and another for the destination redshift table.
- Now, in the glue etl flow, I refered the s3 glue catalog entry as a source and added certain transformation task like removing commas from a numeric value column or checking the data quality
- I also used a filter transformation based on movie_rating column
- I have created two seperate folders in source s3 bucket namely validation_checks_output and invalid_records_output which will be storing the records in source which are failing transformation
- Now through contditional router , I am ingesting invalid records into above s3 paths , while ingesting the valid records into Redshift table destination
- Please note that , we are using AWS Glue Catalog component to point to the redshift table
- I have also configured to push failed data quality check results into cloudwatch
- Keeping above step in mind I created an eventbridge rule which upon receiving the above result will push this message to SNS Topic( Here I have also setup publish permission in underlying eventbridge role)
- Since I only want failed results to trigger alerts, I added a filter to only push **Failed** results in eventbridge rule.
- I have my email as a subscription to the above-mentioned SNS topic.
- Now upon triggering the glue job, valid records gets ingested into Redshift table whereas invalid records gets ingested into above mentioned S3 bucket path and an alert comes in email stating the failure

## Tools used:
S3, Redshift, AWS Glue, Eventbridge, SNS
