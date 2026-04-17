# Project Name
Swag Labs

# Description
Automated Test Case for Swag Labs Page helps QAs in easier Regression testing. Integration with CI/CD can help in running existing TCs to validate if update in automation doesn't affect existing ones. 

# Scope
* Automation of different pages of Swag Labs
* Integation with CI/CD
* Run selected test cases in CI/CD
* Use POM for better readability of the framework

# Objective
* Automating TCs of Swag Labs
* Integrating to CI/CD

# Test Environment
Link: https://www.saucedemo.com/
Test Framework: Robot Framework
Repository: Github
Version Control: GIT
IDE: Visual Studio Code
CI/CD: Jenkins

***
Sample: [Sample Test Plan](https://bugbug-homepage.s3.eu-central-1.amazonaws.com/Bug_Bug_TEST_PLAN_example_20b66d9113.pdf)
***

# Test Case
## Login Functionality
* Should be able to login using valid credential
* Should not be able to login using invalid credential
* Should not be able to login using locked user
* Error Message should display if Username field is blank
* Error Message should display if Password field is blank
* Error Message should display if both username and password are blank
* Entered password should be hidden by default
## Sort Functionality
* Products should be sorted by Name in Ascending Order by default
* Products should be able to be sorted by Name in Ascending Order
* Products should be able to be sorted by Name in Descending Order
* Products should be able to be sorted by Price in Ascending Order
* Products should be able to be sorted by Price in Descending Order
## Add To Cart Functionality
* Should be able to add item in cart
* Should be able to add multiple items in cart
* Should not be able to add item already in cart
## Remove from Cart Functionality
* Should be able to remove item in cart