## What is Cypress
    
Cypress is an end-to-end testing framework that is entirely written in javascript. Cypress doesn't use selenium   at all. The other underlying framework used in cypress are mocha, chai and sinon which are again a feature-rich JavaScript test frameworks running on and in the browser, making asynchronous testing simple and fun.

Cypress is built on Electron, the same framework being used by visual studio code, postman, atom and slack

## Why we chose Cypress
By default Angular provides Protractor as an E2E framework and following are the cons why we chose Cypress over Protractor

* Protractor build on top of selenium, web-driver that initially formed in 2002. Since then web is evolved so the testing is
*  As the number of tests increase, the execution time of Protractor increases (Since Selenium is very slow as it has to spin up a browser for each test)
* Difficult to debug the protractor E2E
* Learning takes time to master all API and techniques
* Complicated setup: It takes a long time to configure the Selenium driver on any given environment.
* Flaky test results

As we moved towards the YBYO model, as a full stack engineer it's our responsibility to write/maintain efficient and robust tests. Cypress addresses the key pain points developers and QA engineers face when testing modern applications and below are few of the advantages of how Cypress can help us in our testing journey without putting huge efforts

* Cypress is framework agnostic; meaning that it works efficiently on any frontend framework (eg: Angular, React, Vue etc)
* Cypress is all in one. Writing end-to-end tests in protractor involves the usage of other different tools(code coverage, assertion, chai, selenium etc) but Cypress doesn't need any dependencies to install (simply run: npm install cypress)
* Unlike selenium, Cypress doesn't need any separate server to execute tests
* Cypress is much faster when compared to other testing frameworks
* Cypress displays readable errors and makes debugging easy and much faster. Tests written in Cypress are easy to read and understand
* Real Time Tests: Cypress has the capability of showing real time results as one develops tests for the application
* Network Traffic Control: One can stub the network traffic control however intended, without involving server
* Cypress takes screenshots and videos of the end-to-end tests
* Cypress also provide visual regression testing, meaning that the ability to cross-reference snapshots of a product, highlighting pixel differences — returning fast feedback on the current state of the screen

## Where it is being used

In a short time since inception Cypress has 15k stars on the github. Now a days big tech companies like CircleCI, Intuit, Amazon etc are using Cypress.
Internally in Capitalone POC for EASE Bank has been implemented and merged and it's also being used in HCE-Pay


