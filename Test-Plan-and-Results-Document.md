# 1. INTRODUCTION
## 1.1 Version Control
| Version No | Description of Changes | Date          |
|------------|------------------------|---------------|
| 1.0        | First Version          | March 3, 2025 |

##  1.2 Overview
The use case of e-TurFinSAS: Entity Based Turkish Financial Sentiment Analysis System’ system
users namely participant and admin which had been determined in the SRS document will be
tested.
##  1.3 Scope
This document encapsulates the test plan of the use cases, test design specifications and the
test cases correspond to the test plan.
## 1.4 Terminology
|Acronym | Definition |
|--------|------------|
| GUI | Graphical User Interface |
| API | Application Programming Interface |
| DB | Database |
| UX | User Experience |
| AI | Artificial Intelligence |
| BIST | Borsa İstanbul | 
| SRS | Software Requirements Specification |
| TC | Test Case | 
| UI | User Interface |
| ID | Identifier |

# 2. FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested. For each
major feature there will be a Test Design Specification added at the end of this document.
## 2.1 Graphical User Interface (GUI)
In the project, graphical user interface components are used. The GUI part is divided into three
parts which are Start Menu, Main Menu. Both parts of the GUI also include smaller parts. The
GUI part includes testing of the functions of GUI components which are used in the project such
as button, panel, text, etc.
## 2.2 User Authentication and Authorization
User registration, login, and access control mechanisms (e.g., admin vs. participant) will be
tested. Test cases will include valid and invalid credentials, empty fields, and system responses.
## 2.3 Admin Panel Functionalities
Functionality related to the admin login and administrative actions (e.g., adding users) will be
tested to ensure correct access and proper role-based behavior.
## 2.4 Company Comparison Feature
The feature allowing users to compare two companies in terms of financial data, stock trends,
and sentiment analysis will be tested for accuracy and responsiveness.
## 2.5 Real-Time Stock Data Display
The "Stocks" module, which displays real-time data for BIST100 companies (e.g., stock prices,
market cap, volume), will be tested for data correctness and timely updates.
## 2.6 Sentiment Analysis and Prediction Module
AI-based sentiment analysis and financial forecasting results shown for selected companies will
be tested for consistency and availability.
## 2.7 Favorites Management
Features enabling users to mark BIST100 companies as favorites and view a filtered list will be
tested, including navigation, filtering, and data correctness.
## 2.8 Settings and Preferences
System settings such as display options and language preferences will be tested to ensure that
users can customize their experience as expected.
## 2.9 Navigation and State Management
System navigation, including the functionality of the back button and page transitions, will be
tested to ensure consistency and proper application flow.

# 3. FEATURES NOT TO BE TESTED
The following features will not be tested as part of this Test Plan due to scope limitations, resource
constraints, or because they are outside the intended functionality of the system at this stage:

**● Third-Party Data Accuracy**

The system retrieves real-time stock data and financial sentiment insights from external
sources. The accuracy or correctness of this third-party data will not be verified during
testing, as it is beyond the control of the system.

**● Mobile Responsiveness**

While the GUI components are expected to work on various screen sizes,
comprehensive testing on mobile devices (e.g., iOS, Android) is not included in this
phase due to limited availability of test devices and time constraints.

**● Backend Performance (Load & Stress Testing)**

Load, stress, or performance testing of the backend infrastructure is not planned for this
testing cycle. The focus is on functional validation rather than performance optimization.

**● Security and Penetration Testing**

Detailed security testing such as SQL injection, authentication bypass, or penetration
testing is not included in this scope. Only basic validation (e.g., admin login with valid
credentials) will be tested.

**● Localization and Internationalization**

Although the system allows language preferences in the settings, in-depth testing of
language-specific UI rendering and content translation is deferred to future versions.

**● User Profile Management Beyond Login/Register**

Features such as editing user profiles, changing passwords, or account recovery
mechanisms are not part of the current system and will not be tested.

# 4. ITEM PASS/FAIL CRITERIA
A test case will be considered **PASSED** if:

● All steps in the procedure are executed without any unexpected behavior.

● All expected outcomes (Verification steps marked as [V01], [V02], etc.) match the actual
behavior of the system.

● The application responds correctly and within acceptable performance boundaries.

● The feature functions as specified in the Software Requirements Specification (SRS) and
Software Design Description (SDD).

A test case will be considered **FAILED** if:

● Any step in the procedure leads to unexpected behavior, error messages, or system
crashes.

● The actual output deviates from the expected outcome in any way.

● The system does not meet the requirement(s) outlined in the corresponding test case.

● The feature is unresponsive, non-functional, or produces inconsistent results

## 4.1 Exit Criteria
Testing will be considered complete when the following conditions are met:

● 100% of the test cases have been executed.

● At least 95% of the test cases have passed.

● All High and Medium priority test cases have passed.

● No critical or major defects remain unresolved.

● The system meets the functional requirements defined in the SRS.

# 5. REFERENCES
[1] CENG407_Group20_SRS, December 06, 2024

[2] CENG407_Group20_SDD, December 28, 2024 

# 6. TEST DESIGN SPECIFICATIONS
## 6.1 Start Menu UI
### **6.1.1 Register Button(SM.RG.BTN)**
The Register Button allows new users to access the Registration Page from the login screen. Clicking it redirects users to the sign-up form,
where they can enter their credentials. The button must be visible, responsive, and functional across all devices.
### **6.1.2 Login Button(SM.LOG.BTN)**
The Login Button allows users to access their accounts from the Login Page. Clicking it submits the entered credentials for authentication. The
button must be clearly visible, responsive, and functional across all devices.
### **6.1.3 Admin Login(SM.ADMN.BTN)**
The Admin Login grants administrators access to the Admin Panel. Clicking the login button with a pre-declared Id and password allows access
to the admin account.
### **6.1.4 Exit Button(SM.EXT.BTN)**
The Exit Button allows users to close the application or log out from the current session. It must be easily accessible, responsive, and provide
confirmation if needed to prevent accidental exits.

## 6.2 Main Menu UI
### 6.2.1 Compare Companies(MM.COMP.BTN)
The Compare Companies Button allows users to compare the financial data, price movements, and sentiment analysis of two selected
companies. When clicked, the system retrieves and displays a side-by-side comparison of stock prices, market trends, and sentiment insights.
This button must be visible, responsive, and functional, ensuring seamless comparison functionality.
### 6.2.2 Stocks(MM.STCK.BTN)
The Stocks Button provides users with access to detailed information about all BIST100-listed companies. When clicked, the system displays a
comprehensive list of companies along with key metrics such as current stock prices, market capitalization, trading volume, and other relevant
financial indicators. This button must be easily accessible, responsive, and capable of loading real-time or up-to-date stock data to ensure users
can monitor market dynamics effectively.
### 6.2.3 Analysis(MM.ANLY.BTN)
The Analysis Button allows users to view AI-driven predictions and analyses for a selected BIST100 company. When clicked, the system fetches
and displays forecasted trends, sentiment analysis, and key financial insights based on historical data and AI models. The button must be clearly
visible, responsive, and provide real-time updates.
### 6.2.4 Favorites(MM.FAV.BTN)
The Favorites Button enables users to quickly access a personalized list of BIST100 companies they have marked as favorites. Upon selection,
the system presents a streamlined view of only the favorited stocks, along with their latest sentiment analysis and financial data. This feature
helps users stay updated on specific companies of interest. The button must be responsive and function correctly to support easy navigation
and content filtering.
### 6.2.5 Settings(MM.SET.BTN)
The Settings Button allows users to configure their application preferences, including displaying options and language preferences. When
clicked, the system navigates to the Settings page where users can customize their experience according to their preferences. This button must
be clearly accessible, responsive, and fully functional to ensure that users can seamlessly manage their application preferences at any time.
### 6.2.6 Search(MM.SRCH.BTN)
The Search Button allows users to efficiently locate the specific BIST100 company or keywords within the system. Upon entering a query, the
system dynamically filters and displays relevant results, such as company profiles, sentiment data, or historical performance. This feature
enhances usability by supporting quick navigation and targeted analysis. The button must be visible, responsive, and accurate in its query
handling to ensure a smooth user experience.
### 6.2.7 Back(MM.BACK.BTN)
The Back Button enables users to return to the previous screen or main menu from any subpage within the application. It plays a role in
maintaining seamless navigation throughout the app by allowing users to undo actions or revisit previous views without reloading data. This
button must function reliably across all pages, maintain user context, and provide consistent navigation behavior.

# 7. TEST CASES
| **TC ID**       | **Priority** | **Scenario Description**                                                                 |
|-----------------|:------------:|------------------------------------------------------------------------------------------|
| SM.RG.BTN.01    | M            | Clicking the Register Button redirects users to the sign-up form.                        |
| SM.RG.BTN.02    | M            | Users can enter their credentials on the sign-up form.                                   |
| SM.RG.BTN.03    | H            | Register Button must be visible, responsive, and functional across all devices.          |

| **TC ID**       | **Priority** | **Scenario Description**                                                                 |
|-----------------|:------------:|------------------------------------------------------------------------------------------|
| SM.LOG.BTN.01   | H            | Clicking the Login Button submits entered credentials for authentication.                |
| SM.LOG.BTN.02   | H            | Login Button allows users to access their accounts.                                      |
| SM.LOG.BTN.03   | H            | Login Button must be clearly visible, responsive, andfunctional across all devices.      |

| **TC ID**        | **Priority** | **Scenario Description**                                                                 |
|------------------|:------------:|------------------------------------------------------------------------------------------|
| SM.ADMN.BTN.01   | H            | Clicking Admin Login Button with pre-declared ID and password grants access to Admin Panel. |

| **TC ID**        | **Priority** | **Scenario Description**                                                                 |
|------------------|:------------:|------------------------------------------------------------------------------------------|
| SM.EXT.BTN.01    | M            | Clicking Exit Button closes the application or logs out the current session.             |
| SM.EXT.BTN.02    | M            | Exit Button must be easily accessible and responsive.                                    |
| SM.EXT.BTN.03    | M            | Exit Button must provide confirmation if needed to prevent accidental exits.             |

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.COMP.BTN.01    | H            | Clicking Compare Companies Button retrieves financial data of two selected companies.    |
| MM.COMP.BTN.02    | H            | Clicking Compare Companies Button displays a side-by-side comparison of stock prices.   |
| MM.COMP.BTN.03    | H            | Clicking Compare Companies Button shows market trends and sentiment insights.           |
| MM.COMP.BTN.04    | H            | Compare Companies Button must be visible, responsive, and functional across all devices.|

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.STCK.BTN.01    | H            | Clicking Stocks Button displays detailed information of all BIST100-listed companies.    |
| MM.STCK.BTN.02    | M            | Stocks Button provides current stock prices, market capitalization, and trading volume. |
| MM.STCK.BTN.03    | H            | Stocks Button must be easily accessible, responsive, and capable of loading real-time stock data. |

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.ANLY.BTN.01    | H            | Clicking Analysis Button displays AI-driven predictions for a selected BIST100 company.  |
| MM.ANLY.BTN.02    | H            | Analysis Button shows sentiment analysis and key financial insights.                     |
| MM.ANLY.BTN.03    | H            | Analysis Button must be clearly visible, responsive, and provide real-time updates.      |

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.FAV.BTN.01     | M            | Clicking Favorites Button presents user-selected BIST100 companies.                      |
| MM.FAV.BTN.02     | M            | Favorites Button displays latest sentiment analysis and financial data of selected companies. |
| MM.FAV.BTN.03     | M            | Favorites Button must be responsive and support easy navigation and content filtering.   |

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.SET.BTN.01     | L            | Clicking Settings Button navigates to the Settings page.                                 |
| MM.SET.BTN.02     | L            | Users can configure notification settings, display options, and language preferences on the Settings page. |
| MM.SET.BTN.03     | L            | Settings Button must be clearly accessible, responsive, and functional on all supported devices. |

| **TC ID**         | **Priority** | **Scenario Description**                                                                 |
|-------------------|:------------:|------------------------------------------------------------------------------------------|
| MM.SRCH.BTN.01    | H            | Clicking the Search Button allows users to enter a query and dynamically displays relevant BIST100 company profiles, sentiment data, or historical performance based on the input. |

# 8. DETAILED TEST CASES
## 8.1 SM.RG.BTN.01
![image](https://github.com/user-attachments/assets/2cf032a2-c439-4bf4-89be-60c5284a105e)

## 8.2 SM.RG.BTN.02
![image](https://github.com/user-attachments/assets/0b2a12bb-88b8-4f55-8f61-612e0d3aa56f)

## 8.3 SM.RG.BTN.03
![image](https://github.com/user-attachments/assets/b13107f2-2cc7-4f56-a450-c8e670760bfc)


## 8.4 SM.LOG.BTN.01
![image](https://github.com/user-attachments/assets/071e4002-cf02-4658-9474-adca415270e0)


## 8.5 SM.LOG.BTN.02
![image](https://github.com/user-attachments/assets/914ffcca-0578-4500-927d-9fc4afc9de49)

## 8.6 SM.LOG.BTN.03
![image](https://github.com/user-attachments/assets/222acacf-c73a-4934-9e86-45c793c82edf)

## 8.7 SM.ADMN.BTN.01 
![image](https://github.com/user-attachments/assets/38dd6a1d-8381-4daf-a9d8-bc404099ad3c)

## 8.8 SM.EXT.BTN.01 
![image](https://github.com/user-attachments/assets/03e046a0-ed46-4ab2-9642-cf46309966b0)

## 8.9 SM.EXT.BTN.02
![image](https://github.com/user-attachments/assets/f1884213-6be7-4ed9-9f9a-47021c28cb8c)
 
## 8.10 SM.EXT.BTN.03 
![image](https://github.com/user-attachments/assets/f2e00a1a-7b28-4f73-bbf1-4c521bbb529e)

## 8.11 MM.COMP.BTN.01 
![image](https://github.com/user-attachments/assets/5c87093d-5aab-45cd-8f36-337bff9c7390)

## 8.12 MM.COMP.BTN.02
![image](https://github.com/user-attachments/assets/8a38931c-e7bb-4439-b3c9-002dfbdee089)

## 8.13 MM.COMP.BTN.03
![image](https://github.com/user-attachments/assets/7aaf18d5-9820-4f44-a7a2-ba7bbcbc3824)

## 8.14 MM.COMP.BTN.04
![image](https://github.com/user-attachments/assets/42402425-1a78-40eb-963c-2838d1989310)

## 8.15 MM.STCK.BTN.01 
![image](https://github.com/user-attachments/assets/d7f4ba29-6cd7-483e-bf92-c8180897a87f)

## 8.16 MM.STCK.BTN.02
![image](https://github.com/user-attachments/assets/5470adc7-71c5-4aef-bda4-c10d3d96b532)

## 8.17 MM.STCK.BTN.03
![image](https://github.com/user-attachments/assets/f5f1cf40-e793-4c77-9084-c76b16d67928)
 
## 8.18 MM.ANLY.BTN.01
![image](https://github.com/user-attachments/assets/8864a67a-7088-4e52-a7fa-853d599a6f50)

## 8.19 MM.ANLY.BTN.02
![image](https://github.com/user-attachments/assets/f7e61a06-36c0-4e4f-9287-e3a2fe02f5a8)
 
## 8.20 MM.ANLY.BTN.03
![image](https://github.com/user-attachments/assets/faa714d7-6fcc-4d1e-94fa-def13a133721)

## 8.21 MM.FAV.BTN.01
![image](https://github.com/user-attachments/assets/21c0e525-2ece-401e-bacd-422c6288046b)
 
## 8.22 MM.FAV.BTN.02
![image](https://github.com/user-attachments/assets/a9b9a667-7e21-4a07-b91b-35d8a7de784b)
 
## 8.23 MM.FAV.BTN.03 
![image](https://github.com/user-attachments/assets/53276271-07c5-4eab-b601-fa9c4109ab72)

## 8.24 MM.SET.BTN.01
![image](https://github.com/user-attachments/assets/4efe7c47-45f1-4852-8395-7e909794940e)

## 8.25 MM.SET.BTN.02
![image](https://github.com/user-attachments/assets/4b4e1250-d8ac-478d-a0ab-99d8f8ff18ec)

## 8.26 MM.SET.BTN.03
![image](https://github.com/user-attachments/assets/d73086bd-153a-4bec-bd6a-f3c7dcad59cf)

## 8.27 MM.SRCH.BTN.01
![image](https://github.com/user-attachments/assets/84998b39-0cf3-46df-9890-6cb65ab83b1a)

# 9. TEST RESULTS
## 9.1. Individual Test Results
![image](https://github.com/user-attachments/assets/3753db9b-21bd-406d-a8b8-6843dd587185)
![image](https://github.com/user-attachments/assets/0c67dafe-3822-4f21-9c98-92af6ccf3e3d)
![image](https://github.com/user-attachments/assets/0bd58fb5-bf52-42f2-ab1f-bbd4c6e79bba)
![image](https://github.com/user-attachments/assets/6ee6aa11-d1c0-4fd2-b768-eb73dbb3ada9)

## 9.2. Summary of Test Results
![image](https://github.com/user-attachments/assets/85074ec0-8d39-4adf-82f1-5c10e7e921ac)

## 9.3. Exit Criteria
![image](https://github.com/user-attachments/assets/0dff37a4-9a0b-42bd-a258-e8fcc1d596db)

## 9.4. Known Problems
MM.ANLY.BTN.01 (Ensure clicking Analysis Button displays AI-driven predictions for a selected BIST100 company.) need to be passed.

## 9.5. Conclusion
As a result, all tests except one (MM.ANLY.BTN.01) were successful. The aim is to make the failed test successful with the upcoming updates and improvements.