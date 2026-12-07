# Final Test Execution Report – SauceDemo

## 1. Project Overview

This project involved manual functional testing of the SauceDemo e-commerce demonstration application.

Testing activities included test planning, test scenario and test case design, execution, defect tracking, and reporting using Jira and Zephyr.

**Application:** https://www.saucedemo.com/  
**Testing Type:** Manual Functional Testing  
**Test Management:** Zephyr  
**Project Tracking:** Jira  
**Test Cycle:** SauceDemo – Manual Regression Cycle 01

## 2. Testing Scope

The following functional areas were covered:

- Login and authentication
- Products and inventory
- Product sorting and details
- Shopping cart
- Checkout
- Order completion

Customer registration and account deletion were excluded because they are not supported workflows in the SauceDemo application.

## 3. Test Execution Summary

| Metric | Result |
|---|---:|
| Total test cases in cycle | [26] |
| Passed | [23] |
| Failed | [3] |
| Blocked | [0] |
| Not Executed | [0] |
| Execution Completion | [100]% |

## 4. Defect Summary

| Metric | Result |
|---|---:|
| Total confirmed defects | [1] |
| Open defects | [1] |
| Resolved defects | [0] |
| Retested defects | [0] |

There's one defect, SCRUM-20 Bug; see its details in Bug-Reports in this repo.
It comes from SauceDemo, as it's a platform for intent-driven test authoring, execution, and analysis, so orders don’t proceed past this stage.


## 5. Test Environment

- Application: SauceDemo
- Browser: Google Chrome
- Operating System: Windows
- Testing Method: Manual functional testing

## 6. Test Management and Traceability

Test cases were organised in Zephyr by functional area.

Jira work items were linked to the corresponding Zephyr test cases to maintain traceability between the testing tasks and test design activities.

A Test Plan and Test Cycle were created to organise and monitor execution.


