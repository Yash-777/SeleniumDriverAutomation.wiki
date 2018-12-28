
---

Dear,
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;We are pleased to inform that your high priority test case is failed.

_**Functional Test Execution Report in Tabular Form**_:

_Project Details_:

| Project Name | Module Name | Test Suite Name | Status<br />_(`Pass`/`Fail`/`Not Executed`)_ | Description |
| :-- | :-- | :-- | :-- | :-- |
| Open Cart | E-comers |  Add items to Cart | **Fail** |  Login to the Application,<br /> Add Monitors to the cart for check out |

_Selected Configuration Details by Tester_:

| Application URL | Platform | Browser | Tester Name | Date of Execution |
| :-- | :-- | :-- | :-- | :-- |
| `https://demo.opencart.com/` | Windows 7 | Chrome - 50 | Yashwanth | 28-DEC-2018 |

Initial Step:

| Step ID | Step Name | Status<br />_(`Pass`/`Fail`/`Not Executed`)_ | Description<br/>`Expected Result` | Result Message (_`Pass`/`Fail`_)<br />`Actual Result` |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Navigate to Application URL | Pass | Launch the Application | Successfully loaded the URL |

> Status:
>   * **Pass** **→** On successfully loading the application.
>   * **Fail** **→** When we unable to load the application due to `Internet Problem`/`Application is Down`/`Host Entry Problem`/`Firewall Blocks`.  
>   * **Not Executed** **→** It may be driver issue. Driver communication problem with browser.

**_Test Case_** | **_Test Scenario_**

| Case ID | Test Case Name | Priority [_`Low`/`High`_] | Description | Status (_`Pass`/`Fail`_) |
| :-- | :-- | :-- | :-- | :--: |
| TC_01 | Login Page | High | Testing the login page with credentials | **Fail** |

Test Steps:

| Step ID | Step Name | Step Action | User Input Data <br />(`Test Data`) | Status (_`Pass`/`Fail`_) | Description | Result Message (_`Pass`/`Fail`_) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| TS_01	| _**`User Name`**_ | Text Box | `Yashwanth@gmail.com` | Pass | Enter user name | Successfully entered _**`User Name`**_ |
| TS_02 | _**`Password`**_ | Text Box | `Yash@123` | Pass | Enter password |  Successfully entered _**`Password`**_ |
| TS_03 | _**`Login`**_ | Button | | Pass | click on login button | Clicked on _**`Login`**_ button |	
| TS_04 | _**`Dashboard`**_ | Link |  | **Fail** | Check for login success | Object link of _**`Dashboard`**_ is not found |

**_Test Case_:**

| Case ID | Test Case Name | Priority [_`Low`/`High`_] | Description | Status (_`Pass`/`Fail`_) |
| :-- | :-- | :-- | :-- | :--: |
| TC_02 | Dash board search for item | High | Search for `Monitors` and add one for the cart | **Fail** |

Test Steps:

| Step ID | Step Name | Step Action | User Input Data | Status (_`Pass`/`Fail`_) | Description | Result Message (_`Pass`/`Fail`_) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| TS_01 | _**`Dashboard`**_ | Link |  | **Fail** | Check for login success | Object link of _**`Dashboard`**_ is not found |

Notes:

| Testers Log | Billing Log |
| :-- | :-- |
| | |

---

 * Best Practice for writing good Test Case:

_Ultimate goal of any software project is to create test cases that meets customer requirements and is easy to use and operate. A tester must create test cases keeping in mind the end user perspective_

---

Test Case templates:

 * [geteasyqa.com](https://geteasyqa.com/qa/best-test-case-templates-examples/)
 * [guru99.com](https://www.guru99.com/test-case.html)