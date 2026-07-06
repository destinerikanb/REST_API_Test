# REST API Test - Katalon Studio

## Overview
This project demonstrates REST API automation testing using Katalon Studio.

The project includes:

- GET API test
- POST API test
- Response status validation
- JSON response validation

## API Used

https://jsonplaceholder.typicode.com

## Test Cases

### TC_GET_Post

- Send GET request to:
  https://jsonplaceholder.typicode.com/posts/1

Validations:
- Status Code = 200
- Response contains id
- Response contains title

---

### TC_CREATE_Post

- Send POST request to:
  https://jsonplaceholder.typicode.com/posts

Request Body

json
{
  "title": "Automation Test",
  "body": "Katalon REST API Test",
  "userId": 1
}


Validations:

- Status Code = 201
- Response contains generated id
- Response title equals "Automation Test"

## Tools

- Katalon Studio 11
- JSONPlaceholder API

## Repository Structure

- Object Repository
- Test Cases
- Reports
