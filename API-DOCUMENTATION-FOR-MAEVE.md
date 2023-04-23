# Table of content
* [Overview](#Overview)
* [Features](#Features)
* [Login](#Login)
 * [Sign Up](#SIGN-UP)

# Overview
This API covers authentication, user and profile management, transactions, dashboard management, and referral system management

| Request Type | Authentication | Method | AUTHORIZATION
--- | --- | --- | ---
| Login | /login | POST | NONE
| Sign-up | /register | POST | NONE
| Forgot Password | /forgot-password | POST | NONE
| Verify Email | /verify-email | POST | NONE
| Reset Password | /reset-password | PATCH | NONE
| update Password | /updatePassword | PATCH | BEARER TOKEN

# LOGIN
| Request Method | POST
--- | --- |
| PARAMETERS
| email | REQUIRED
| password | REQUIRED
| URL | https://maeve.onrender.com/api/v1/users/login

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`email, password`
`}`
##### ` async function login(data) {`
 ##### `const response = await axios.post(`https://maeve.onrender.com/api/v1/users/login`, data);`
 ##### `return response.data;`
##### `}`

# SIGN UP

| REQUEST METHOD | POST
--- | --- |
|PARAMETERS |
| Name | Optional 
| Email | Required
| Password | required
| URL | https://maeve.onrender.com/api/v1/users/register

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`name,email, password`
`}`
##### ` async function register(data) {`
 ##### `const response = await axios.post(`https://maeve.onrender.com/api/v1/users/register`, data);`
 ##### `return response.data;`
##### `}`
