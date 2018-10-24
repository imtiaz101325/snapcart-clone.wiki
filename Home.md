# Overview

In this project we want to make a clone of Snapcart. It is going to be an app where people will post pictures of their receipts in exchange of rewards. The data from the receipt as well as the user data (age, location, expenditure habit, etc) will be analyzed to try and predict market conditions.

We want to start with a simple app that takes picture of the receipt and converts the image into readable text and stores it for analysis. This will be the first stage. We should stick to processing receipts in English but maybe in the future can handle Bengali receipts. Apart from images we could also support screenshots.

The project is going to have two parts:

**A collector**
* React Native app with that just collects the image

**A data-consumer** 
* A python service that's going to do OCR and data wrangling

The collector part will have an app and a backend. Entirely Node.js
The data-consumer will probably be a flask microservice