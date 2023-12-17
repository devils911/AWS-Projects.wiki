I created my first app using AWS resources and a text editor. Simple but Im glad i finally created something that I **deployed** on the cloud.

Here are the steps I took to create a **web app calculator** deployed on AWS.

Steps:
1. Create an index.html from scratch on a text editor
2. Deploying and hosting the web page on AWS amplify
3. Create the Python Lambda Function to implement the math functionality
4. Testing the lambda function
5. How to invoke our Lambda function
6. Creating a REST API for our Lambda function using API Gateway
7. How to persist our math result to a database, and also handle permissions
8. Creating a new DynamoDB table to store our math result
9. Giving Lambda permission to write to the DynamoDB table
10. Updating the Lambda function code to write to the DynamoDB table
11. Invoking the API Gateway endpoint from the index.html page in Amplify
12. Updating the index.html page to call API Gateway
13. Re-deploying our index.html page using Amplify
14. Admiring our completed web application!

**Architechting an app on a webpage from scratch?**
* Create a /host a webpage
* A way to the math invoke functionality
* A way to do some math
* Somewhere to store/return the math result

**What do you need?**
* A text editor
* An AWS account and access to the console
* Basic Knowledge of AWS

1. Create an index.html from scratch on a text editor
```html 
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>To the Power of Math!</title>
</head>

<body>
    To the Power of Math!
</body>
</html>
```
**2. Zip this file and upload it to **AWS amplify** (make sure its saved .html) Web page is now live that users can go to**
**3. Create the Python Lambda Function to implement the math functionality**
* Click on create function
* Function name: PowerofMath
* Runtime = latest python version
* Click create function

**4. Create the Python Lambda Function to implement the math functionality**
* Name the lambda function PowerOfMath
* After creating the function. Click on the newly created function and scroll down until you see edit code source. Here you will use this python code. 
```python
# import the JSON utility package
import json
# import the Python math library
import math

# define the handler function that the Lambda service will use an entry point
def lambda_handler(event, context):

# extract the two numbers from the Lambda service's event object
    mathResult = math.pow(int(event['base']), int(event['exponent']))

    # return a properly formatted JSON object
    return {
    'statusCode': 200,
    'body': json.dumps('Your result is ' + str(mathResult))
    }
```
**4. Testing the lambda function**
* In the configure test insert this code.
```python
{
“base”: 2,
“exponent”: 3
}
```
This should be the result.
<img width="503" alt="Screen Shot 2023-12-14 at 6 31 22 PM" src="https://github.com/devils911/AWS-Projects/assets/87582730/6a3fcdfa-e60b-4108-a256-58275a581c36">

This is the application architecture, next we will create an API gateway.

<img width="1015" alt="Screen Shot 2023-12-14 at 6 35 31 PM" src="https://github.com/devils911/AWS-Projects/assets/87582730/94521bfe-6ab0-4688-8384-a9e50a26b9c0">

**6. Creating a REST API for our Lambda function using API Gateway**
* Click on create rest api
* We will be using a POST resource to integrate with the lambda function that we have already created called **PowerOfMath**
* Enable CORS
* Deploy the API (deployment stage: New Stage, Stage Name: Dev)
* Post method Test (result should be 16 with no error)
* Copy the API gateway ARN as well. 
```python
{
“base”: 2,
“exponent”: 4
}
```
7. How to persist our math result to a database, and also handle permissions. 

<img width="906" alt="Screen Shot 2023-12-14 at 6 47 29 PM" src="https://github.com/devils911/AWS-Projects/assets/87582730/2f41ac3e-0b42-4bd6-8a96-0f9293c03974">

8. Creating a new DynamoDB table to store our math result
* Go to dynambo DB page and click on create database. Name the database PowerofMathDatabase
* Click create database
* Copy the ARN of the database and paste it to your clipboard.

9. Giving Lambda permission to write to the DynamoDB table
* Go back to the lambda function and click configuration, permissions 
* Click on the iam Role URL shown below


<img width="1095" alt="Screen Shot 2023-12-14 at 1 58 00 AM" src="https://github.com/devils911/AWS-Projects/assets/87582730/ac70571f-44e8-4a90-919c-d2719c2d0ee3">

* It will take you to the IAM Role page and we need to configure permissions for dynamoDB
* Click Add permissions then create an inline policy
* This is the code we will use to allow lambda function to do actions on the dynamboDB talbe.
* **Dont forget to change the table ARN**, to the dynamboDB table that I told you to copy and paste a bit ago.
```python
{
"Version": "2012-10-17",
"Statement": [
    {
        "Sid": "VisualEditor0",
        "Effect": "Allow",
        "Action": [
            "dynamodb:PutItem",
            "dynamodb:DeleteItem",
            "dynamodb:GetItem",
            "dynamodb:Scan",
            "dynamodb:Query",
            "dynamodb:UpdateItem"
        ],
        "Resource": "YOUR-TABLE-ARN"
    }
    ]
}
```
* Name the Policy PowerOfMathDynamoPolicy

10. Update the Lambda function code to write to the DynamoDB table
* Go to the lambda menu and scroll down to code
* Past this code in below.

```python
# import the JSON utility package
import json
# import the Python math library
import math

# import the AWS SDK (for Python the package name is boto3)
import boto3
# import two packages to help us with dates and date formatting
from time import gmtime, strftime

# create a DynamoDB object using the AWS SDK
dynamodb = boto3.resource('dynamodb')
# use the DynamoDB object to select our table
table = dynamodb.Table('PowerOfMathDatabase')
# store the current time in a human readable format in a variable
now = strftime("%a, %d %b %Y %H:%M:%S +0000", gmtime())

# define the handler function that the Lambda service will use an entry point
def lambda_handler(event, context):

# extract the two numbers from the Lambda service's event object
    mathResult = math.pow(int(event['base']), int(event['exponent']))

# write result and time to the DynamoDB table using the object we instantiated and save response in a variable
    response = table.put_item(
        Item={
            'ID': str(mathResult),
            'LatestGreetingTime':now
            })

# return a properly formatted JSON object
    return {
    'statusCode': 200,
    'body': json.dumps('Your result is ' + str(mathResult))
    }
```

* Deploy code and test. Result should still be 8 and now if you into Dynambo DB items you will notice that the value is stored in the DynamoDB database.
* This is our current architecture.
* Only thing we are missing is AWS amplify is not connected to API Gateway

<img width="906" alt="Screen Shot 2023-12-16 at 5 31 39 PM" src="https://github.com/devils911/AWS-Projects/assets/87582730/a36e1b1f-bf38-48b6-b1aa-f56da4721d73">

11.Update the index.html page to call API Gateway
* On line 60 update the API gateway ARN. Remember I told you to paste it in your notes.
12. Invoke the API Gateway endpoint from the index.html page in Amplify

```python
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>To the Power of Math!</title>
    <!-- Styling for the client UI -->
    <style>
    h1 {
        color: #FFFFFF;
        font-family: system-ui;
		margin-left: 20px;
        }
	body {
        background-color: #222629;
        }
    label {
        color: #86C232;
        font-family: system-ui;
        font-size: 20px;
        margin-left: 20px;
		margin-top: 20px;
        }
     button {
        background-color: #86C232;
		border-color: #86C232;
		color: #FFFFFF;
        font-family: system-ui;
        font-size: 20px;
		font-weight: bold;
        margin-left: 30px;
		margin-top: 20px;
		width: 140px;
        }
	 input {
        color: #222629;
        font-family: system-ui;
        font-size: 20px;
        margin-left: 10px;
		margin-top: 20px;
		width: 100px;
        }
    </style>
    <script>
        // callAPI function that takes the base and exponent numbers as parameters
        var callAPI = (base,exponent)=>{
            // instantiate a headers object
            var myHeaders = new Headers();
            // add content type header to object
            myHeaders.append("Content-Type", "application/json");
            // using built in JSON utility package turn object to string and store in a variable
            var raw = JSON.stringify({"base":base,"exponent":exponent});
            // create a JSON object with parameters for API call and store in a variable
            var requestOptions = {
                method: 'POST',
                headers: myHeaders,
                body: raw,
                redirect: 'follow'
            };
            // make API call with parameters and use promises to get response
            fetch("YOUR API GATEWAY ENDPOINT", requestOptions)
            .then(response => response.text())
            .then(result => alert(JSON.parse(result).body))
            .catch(error => console.log('error', error));
        }
    </script>
</head>
<body>
    <h1>TO THE POWER OF MATH!</h1>
	<form>
        <label>Base number:</label>
        <input type="text" id="base">
        <label>...to the power of:</label>
        <input type="text" id="exponent">
        <!-- set button onClick method to call function we defined passing input values as parameters -->
        <button type="button" onclick="callAPI(document.getElementById('base').value,document.getElementById('exponent').value)">CALCULATE</button>
    </form>
</body>
</html>
```

13. Re-deploy your index.html page using Amplify
* Open your AWS Amplify and drag this new Index.html file to Amplify upload page.
* This connects AWS amplify to ** API gateway**
* Boom youre done!
* Now you can calculate calculations on your page. 
* Make sure to delete you AWS resources.

<img width="412" alt="Screen Shot 2023-12-14 at 5 34 33 PM" src="https://github.com/devils911/AWS-Projects/assets/87582730/bf7f9f02-963e-49b6-b015-abe295ded9f2">


