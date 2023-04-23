# Table of content
* [Overview](#Overview)
* [Features](#Features)
### [Authentication](#AUTHENTICATION)
* [Login](#Login)
 * [Sign Up](#SIGN-UP)
 * [Update Password](#UPDATE-PASSWORD)
 * [Forgot Password](#FORGOT-PASSWORD)
 * [Reset Password](#RESET-PASSWORD)
### [WALLET](#WALLET)
* [Initialize Wallet](#INITIALIZE-WALLET)



# Overview
This API covers authentication, user and profile management, transactions, dashboard management, and referral system management

# AUTHENTICATION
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
`name ,email, password`
`}`
##### ` async function register(data) {`
 ##### `const response = await axios.post(`https://maeve.onrender.com/api/v1/users/register`, data);`
 ##### `return response.data;`
##### `}`

# FORGOT PASSWORD
| Request Method | POST
--- | --- |
| email | REQUIRED
| URL | https://maeve.onrender.com/api/v1/users/forgot-password

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`email,`
`}`
##### ` async function forgotPassword(data) {`
 ##### `const response = await axios.post(`https://maeve.onrender.com/api/v1/users/forgot-password`, data);`
 ##### `return response.data;`
##### `}`

# RESET PASSWORD
| Request Method | PATCH
--- | --- |
| password | REQUIRED
|passwordConfirm | REQUIRED
| URL | https://maeve.onrender.com/api/v1/users/reset-password

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`password, passwordConfirm,`
`}`
##### ` async function resetPassword(data) {`
 ##### `const response = await axios.patch(`https://maeve.onrender.com/api/v1/users/reset-password`, data);`
 ##### `return response.data;`
##### `}`

# UPDATE PASSWORD
| Request Method | PATCH
--- | --- |
| currentPassword | REQUIRED
| password | REQUIRED
| passwordConfirm | REQUIRED
| URL | https://maeve.onrender.com/api/v1/users/updatePassword

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`currentPassword, password, passwordConfirm,`
`}`
##### ` async function updatePassword(data) {`
 ##### `const response = await axios.patch(`https://maeve.onrender.com/api/v1/users/updatePassword`, data);`
 ##### `return response.data;`
##### `}`

# WALLET
| Request Type | WALLET | Method | AUTHORIZATION
--- | --- | --- | ---
| Initialize Wallet | /wallets/userId | POST | BEARER TOKEN
| Get Wallet | /wallets/userId | GET | BEARER TOKEN
| Update Wallet | /wallets/userId | PATCH | BEARER TOKEN

# INITIALIZE WALLET
| Request Method | POST
--- | --- |
| bitcoin | REQUIRED
| ethereum | REQUIRED
| litecoin | REQUIRED
| usdt | REQUIRED
| AUTHORIZATION | BEARER TOKEN
| URL | https://maeve.onrender.com/api/v1/wallets/userId

# EXAMPLE
##### `npm install axios`
##### `import axios from axios`
`const data = {`
`bitcoin, ethereum, litecoin, usdt`
`}`
##### ` async function initializeWallet(data) {`
 ##### `const response = await axios.post(`https://maeve.onrender.com/api/v1/wallets/userId`, data, {
   #####  headers: {`
     ##### ` Authorization: `Bearer ${token}`,
    },
  });`
 ##### `return response.data;`
##### `}`