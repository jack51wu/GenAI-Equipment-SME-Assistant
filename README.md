# GenAI-Equipment-SME-Assistant

Generative AI has revolutionized various industries, offering innovative solutions that were previously unimaginable. Recently, I undertook an exciting project to create a serverless Generative AI product using AWS. This project leverages AWS Bedrock, API Gateway, S3, and Lambda to generate blog content from user queries.

![Flow Diagram](images/flow_diagram.png)


The project aims to develop a serverless Generative AI that generates blog content based on user queries. The architecture consists of:
- API Gateway: Manages API requests.
- Lambda: Handles backend logic.
- AWS Bedrock: Provides foundational models for content generation.


This is a step by step guide on how you can use AWS Bedrock to create AI applications on cloud.
## Setup Instructions

### AWS Bedrock Configuration

AWS Bedrock provides access to foundational AI models

1. **Configure Bedrock**:
   - Explore available models in AWS Bedrock.
   - Ensure correct permissions and model access for the Lambda function.
   - In the project, I have used amazon.nova-pro


![Flow Diagram](images/lamdba_invoke_model.png)

### API Creation

### Lambda Function

1. **Create Lambda Function**:
   - Navigate to the [AWS Lambda console](https://console.aws.amazon.com/lambda).
   - Create a new Lambda function.
   - Set up environment variables and permissions for accessing Bedrock.

2. **Lambda Function Code**:
   - Create a virtual environment and install necessary libraries:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     pip install boto3
     ```
   
   - Write Python code to handle the API request, generate content using Bedrock. Refer to lambda_function.py file in the repoistory. 

     ```python
         #1 Import boto3 and create client connection with bedrock
        import boto3
        import json
        client_sme = boto3.client('bedrock-runtime')

        def lambda_handler(event, context):
            #2 a. Store the input in a variable, b. print the event
            user_input = event['prompt']
            print(user_input)

            #3 Get request syntax details from documentation - (Inference, user & system prompt, schema version) & body should be json object - use json.dumps for body & print response
            message_prompt = [{"role": "user", "content": [{"text": user_input}]}]

            system_prompt = [{"text": "Act as a wind turbine manufacturing assistant. Summarize the logs in 5 lines"}]

            inference_params = {"maxTokens": 2500, "topP": 0.9, "topK": 20, "temperature": 0.7}

            request_body = {
                "schemaVersion": "messages-v1",
                "messages": message_prompt,
                "system": system_prompt,
                "inferenceConfig": inference_params,
            }

            response = client_sme.invoke_model(
                body=json.dumps(request_body),
                contentType='application/json',
                accept='application/json',
                modelId='amazon.nova-pro-v1:0',
                trace='ENABLED',
                performanceConfigLatency='standard',
            )

            #4 Read the Streaming Body to Bytes (.read method) and then Bytes to Dictionary using json.loads
            response_dict = json.loads(response['body'].read())
            print(response_dict)

            #5 Extract the text from the dictionary
            final_response = response_dict['output']['message']['content'][0]['text']

            #6. Update the return statement to return the final response
            return {
                'statusCode': 200,
                'body': json.dumps(final_response)
            }

      ```
     - Change the S3 bucket name, region and foundational model using for application


1. **Create API Gateway**:
   - Go to the [Amazon API Gateway console](https://console.aws.amazon.com/apigateway).
   - Create a new API.
   - Define endpoints and methods (e.g., POST for content generation).
   - Create a dev stage


2. **Postman Setup**:
   - Use Postman to send HTTP requests to the API and test its functionality.


## Testing and Debugging

1. **API Testing**:
   - Use Postman to send requests
   - Ensure there are no extra space in the API and the API triggers the Lambda function correctly 
  
  
   
2. **Monitoring**:
   - Use AWS CloudWatch to monitor logs and debug any issues with the Lambda function.
   - In the Cloudwatch you can see the steps being follwed from API to output text file.

   

## Key Features

- **Serverless Architecture**: Utilizes AWS serverless services for scalability and cost efficiency.
- **Generative AI**: Employs advanced AI models in AWS Bedrock for high-quality content generation.
- **Seamless Integration**: Demonstrates the integration of multiple AWS services for automated content generation.
- **Extensibility**: The solution can be extended to various applications like document generation, Q&A systems, etc.

## Conclusion

This project showcases a comprehensive guide to building a serverless Generative AI solution on AWS. By following the step-by-step instructions, you can replicate this process for similar use cases, leveraging AWS’s robust infrastructure to develop scalable and efficient AI-driven applications.


## Video Result


https://github.com/user-attachments/assets/58dc0ec7-566f-491f-8ecc-eb8358e1b031

