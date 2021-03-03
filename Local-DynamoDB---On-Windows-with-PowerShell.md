Local DynamoDB - On Windows with PowerShell

1. Follow these instructions to download DynamoDB Locally: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html

2. Install JRE version 8.x or newer

3. Install AWS CLI

4. Configure AWS Credentials (default values in server/.env file)

5. change directory to where the extracted files are.

6. run `java -D"java.library.path=./DynamoDBLocal_lib" -jar DynamoDBLocal.jar`

7. Open separate PowerShell window

8. run `aws dynamodb list-tables --endpoint-url http://localhost:8000` to list the current tables