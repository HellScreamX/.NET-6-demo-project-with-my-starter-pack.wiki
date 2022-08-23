### Introduction

This project is a demo made with .NET 6 with my starter package up to date, which can be reused for any other project just by removing the business layer

### Features
* **Oauth 2.0 Token based** authentication with email , password and **refresh Token**
* **Role and Policy** management in authorization layer
* **Sendgrid API** for authentication emails or any other email sending that would be needed in your features
* **Architecture layers**: Models => Services => Controllers
* **Entity framework** ORM for data management and **code first** approach (all my migrations are included)
* **Swagger** library on the starting page, to test my APIs
* **A Custom error handler**, which allows error interception and formatting with your own business codes for exemple
* **A business case** of my own"skill matcher", to illustrate the package starter. it allows contractors to subscribe, set their skills and their availability schedule, and get assigned in new missions by administrators if they match.
* the unavoidable **Automapper** which is a must have to quickly map your custom models with the data layer models.
### How it works?
* Create an empty database and put the connection string in **appsettings.json=>ConnectionStrings** (or just use EntityFramework InMemory)
* Create a Sendgrid demo account and a template, and put the **Key**, **Email** and **Templates** in **appsettings.json=>SendGrid**
* Add a **Key** and **Issuer** in **appsettings.json=>Jwt** so it can be used by the token based authentication
* Fullfill **appsettings.json=>FrontPage** with the frontend links you may need to send by email (confirmation email for exemple) for redirections

### Conclusion
This project aims to help anyone to start fast with some basic features that are usually needed in a .NET 6 web project
