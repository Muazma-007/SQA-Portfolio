# SauceDemo — Login Test Cases

## Test Execution Results

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC001 | Valid Login | Enter valid username and password, click Login | Products page opens | Products page opened | Pass |
| TC002 | Invalid Username | Enter wrong_user and secret_sauce | Error message appears | Username and password do not match | Pass |
| TC003 | Invalid Password | Enter standard_user and wrong_password | Error message appears | Same error as TC002 | Pass |
| TC004 | Both Fields Empty | Leave both fields empty and click Login | Username required error | Username is required | Pass |
| TC005 | Empty Password | Enter standard_user, leave password empty | Password required error | Password is required | Pass |
| TC006 | Empty Username | Leave username empty, enter secret_sauce | Username required error | Username is required | Pass |

## Execution Summary

- Total test cases: 6
- Passed: 6
- Failed: 0
- Pass rate: 100%
