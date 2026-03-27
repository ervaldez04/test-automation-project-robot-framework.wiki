# Project Name
QA Playground Bank

# Description
Automated Test Case for QA Playground Bank Page helps QAs in easier Regression testing. Integration with CI/CD can help in running existing TCs to validate if update in automation doesn't affect existing ones. 

# Scope
* Automation of different pages of QA Playground Bank
* Integation with CI/CD
* Run selected test cases in CI/CD
* Use POM for better readability of the framework

# Objective
* Automating TCs of QA Playground Bank
* Integrating to CI/CD

# Test Environment
Link: https://www.qaplayground.com/bank 
Test Framework: Robot Framework
Repository: Github
Version Control: GIT
IDE: Visual Studio Code
CI/CD: Jenkins

***
Sample: [Sample Test Plan](https://bugbug-homepage.s3.eu-central-1.amazonaws.com/Bug_Bug_TEST_PLAN_example_20b66d9113.pdf)
***

# Test Case:
## Login Functionality
* Should be able to login using valid credential
* Should not be able to login using invalid credential
* Error Message should display if Username field is blank
* Error Message should display if Password field is blank
* Error Message should display if both username and password are blank
* Entered password should be hidden by default
* Entered username should be removed if Clear button is clicked
* Entered password should be removed if Clear button is clicked
* Entered username and password should be removed if Clear button is clicked
* Entered password should be revealed if Eye Icon button is clicked
## Add Account
* Should be able to add Active Savings Account 
* Should be able to add Active Checking Account 
* Should be able to add Active Account for Credit Card
* Should be able to add Active Savings Account with Overdraft Protection
* Should be able to add Active Checking Account with Overdraft Protection
* Should be able to add Active Account for Credit Card with Overdraft Protection
* Should be able to add Inactive Savings Account 
* Should be able to add Inactive Checking Account 
* Should be able to add Inactive Account for Credit Card
* Should not be able to add new account when Account Name is blank
* Should not be able to add new account when Account Type is blank
* Should not be able to add new account when Initial Balance is blank
* Should not be able to add new account when Cancel button is clicked
* Should not be able to add new account when X button is clicked
* Active Status should be selected by default
* Enable Overdraft Protection should ot be selected by default
## Delete Account
* Should be able to delete account
* Should not be able to delete account when Cancel button is clicked
* Each account should have Delete button
