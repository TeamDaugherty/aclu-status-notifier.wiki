Local DynamoDB - On Windows with PowerShell

1. Follow these instructions to download DynamoDB Locally: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html

1. Install JRE version 8.x or newer

1. Install AWS CLI

1. Configure AWS Credentials (default values in server/.env file) `aws config`

1. Open a PowerShell window

1. Change directory to where the extracted files are.

1. Start local DynamoDB. Run `java -D"java.library.path=./DynamoDBLocal_lib" -jar DynamoDBLocal.jar`\
(`java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb` for Mac)

1. Open separate PowerShell window

1. List current tables. Run `aws dynamodb list-tables --endpoint-url http://localhost:8000`