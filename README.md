# Serverless-URL-Shortener-AWSSBGSDSU
Serverless Url Shortener workshop for my AWS Student Builder group

Create Database: Open DynamoDB → Create table → Table name: ShortLinks → Partition key: short_code (String) → Keep default settings (Always Free Tier: 25GB storage) → Create.

Create Lambda: Create a Python 3.12 Lambda named url-shortener, paste lambda_function.py, and click Deploy.
Attach Permissions: Attach lambda-dynamodb-policy.json to the Lambda execution role.

Create HTTP API: Open API Gateway → Create API → HTTP API → Add integration: Lambda (url-shortener) → Route: ANY /{proxy+} → Deploy.

Test Live:

Bash
# Create short link
curl -X POST https://YOUR-API-ID.execute-api.us-east-1.amazonaws.com/create -d '{"url":"https://www.sdsu.edu"}'
# Open https://YOUR-API-ID.execute-api.us-east-1.amazonaws.com/<short_code> in your browser!
