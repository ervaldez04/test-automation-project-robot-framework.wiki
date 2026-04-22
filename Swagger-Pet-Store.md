# Project Name
Swagger Pet Store

# Description
Automated Test Case for Swagger Pet Store helps QAs in easier Regression testing. Integration with CI/CD can help in running existing TCs to validate if update in automation doesn't affect existing ones. 

# Scope
* Automation of different API Endpoints of Swagger Pet Store
* Integation with CI/CD
* Run selected test cases in CI/CD
* Use POM for better readability of the framework

# Objective
* Automating TCs of Swag Labs
* Integrating to CI/CD

# Test Environment
Link: https://petstore.swagger.io/
Test Framework: Robot Framework
Repository: Github 
Version Control: GIT 
IDE: Visual Studio Code 
CI/CD: Jenkins

***
Sample: [Sample Test Plan](https://bugbug-homepage.s3.eu-central-1.amazonaws.com/Bug_Bug_TEST_PLAN_example_20b66d9113.pdf)
***
***
https://formatjsononline.com/api-tester
***
# Test Case
## Pet Section
* POST: Add New Pet - Valid Body
* POST: Add New Pet - Missing Parameter
* POST: uploadImage
* POST: Update Pet Data - Existing ID
* POST: Update Pet Data - Non-Existing ID
* GET: findByStatus - Available
* GET: findByStatus - Pending
* GET: findByStatus - Sold
* GET: findByStatus - Multiple Status
* GET: findByStatus - Non-Existing
* GET: petId - Existing
* GET: petId - Non-Existing
* DELETE: Existing ID
* DELETE: Non-Existing ID