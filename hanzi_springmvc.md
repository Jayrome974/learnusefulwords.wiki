## Deploy Docker Image To AWS ECR
`$ ./mvnw spring-boot:build-image`

`$ ./aws ecr get-login-password --region XX | docker login --username AWS --password-stdin XX.ecr.XX.amazonaws.com/hanzi_springmvc`

`$ ./docker tag hanzi_springmvc:1.2.0.M1 XX.ecr.XX.amazonaws.com/hanzi_springmvc:1.2.0.M1`

`$ ./docker push XX.ecr.XX.amazonaws.com/hanzi_springmvc:1.2.0.M1`

## Run Locally
`$ ./docker-compose up`

## Dynamo DB
aws dynamodb list-tables --endpoint-url http://localhost:8000

aws dynamodb scan --table-name word --endpoint-url http://localhost:8000

aws dynamodb delete-table --table-name word --endpoint-url http://localhost:8000
