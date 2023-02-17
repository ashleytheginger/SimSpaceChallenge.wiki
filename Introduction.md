# DOGS! Test Plan
## INTRODUCTION	
Within this test plan, we will describe the type of testing, what will be tested for both manual and exploratory testing, what tools and environments needed to complete the testing and Test Case rough drafts.
### SCOPE
#### IN SCOPE
Will validate the page loads, search works as intended, breeds of dog’s displays correct breeds when name clicked.
#### QUALITY OBJECTIVE
Ensure that the Application conforms to UI and functional requirements determined by the Product Owner and Business. Will locate and report any defects prior to the go live.  
#### ROLES AND RESPONSIBILITIES 
Quality Assurance Engineer – Responsible for writing test cases, documenting/reporting defects, exploratory testing. Documenting any noteworthy information for Tech Writers. Will also review Unit Test coverage at a high level.
Developer – Reasonable for developing of project, noting any scope creep/changes to the acceptance criteria. Testing both Unit and Integration. 
## TEST METHODOLOGY
### OVERVIEW
We will use Agile Testing due to its flexability of making changes to a project with low impact on the project. It also helps minimize risks as things may change. Also we can deliever the feature changes to the customer sooner and obtain feedback sooner. 
### TEST COMPLETENESS
Testing will be completed when the following criteria is met:
* All Manual & Automated Test (Unit and Integration) cases executed
* All open bugs are fixed or will be fixed in next release
## TEST DELIVERABLES
Here will be the items delievered at the end of project:
* Test Plan – Delivered Prior to Testing
* Test Cases – Delivered prior to testing, but flushed out during the test phase of story.
* Defect Report – Delivered at the end of testing.
* PO/PM/BO – Sign Off after demo/reviewing project completion.
## RESOURCE & ENVIRONMENT NEEDS
### TEST ENVIRONMENT
Test on PC/Mac OS systems with the following browser types.
* Windows
   * Browser Types: Chrome, Edge and Firefox
* Mac
   * Brower Types: Safari, Edge, Chrome and FireFox
## TESTING
Here we will display highlight the test cases as well as write out the test cases based off the acceptance criteria provided by the PM/PO or BA.
### TESTING OUTLINE
Below are the high level test cases to be created and executed before testing can be completed. Prior to completing the test cases. We will validate which browser type and OS is supported. If multiple are supported, each test case will have the different parameters linked to it to know which browser each Manual Test Case is executed in.
Postman Testing: This will be tested, if API calls were made prior to other test. No test cases would be written, but would validate in POSTMAN that the APIs return the call to pass the back-end story.
* Test API – All breeds load
* Test API – Breed Images load
* Test API – Breeds load based on search value
Manual Testing added to Regression and Automation:
* TC1 – Page Loads with proper UI elements
* TC2 – Breed Button displays correct breed images 
* TC3 – Search filters the breed buttons that are displayed
Exploratory Testing: Some exploratory testing may or may not be included in test cases.
* Test right-click of button if opens in new tab
* Test search filters extensively
   * Test min/ max characters in search field
   * Test Special characters, Alpha and Numeric 
   * Multiple search terms
   * Upper, Lower and Camel Case
   * Adding Emoji (using right-click in browser and copy/paste)
   * Use negative value before breed name
   * Use Null or –null
* Test injecting code in search and clicking search: 
   * This typically only is done when a field allows Alpha, Numeric and Special Characters.
      * <script>alert(document.cookie);</script>
      * SELECT title, description, body FROM items WHERE ID =1 AND 1=2
### CREATED TEST CASES
**Test Case 1: Page Loads with proper UI elements**
@ = Chrome, Edge, Firefox or Safari
1. Navigate to URL in @browser
   1. Validate page loads with proper URL.
   1. Validate title displays with DOGS! in top left.
   1. Validate Search input in top right with placeholder text “Search”.
   1. Validate while page loads, loading icon shows.
   1. Validate after page loads, loading icon disappears.
   1. Validate buttons for each breed are displayed by 3 rows and 4 columns.

**Test Case 2:  Breed Button displays correct breed images**
1. Share Step 1: Navigate to DOGS! Page.
1. Click on any breed button.
   1. Validate button becomes active.
   1. Validate load icon appears.
   1. Validate when loading is completed, load icon disappears.
   1. Validate images of the breed selected appear in columns of 4.
   1. Validate there is a scroll bar.
1. Move scroll bar up and down.
   1. Validate Scroll bar is functional. (If there were pages and no scroll, I would test the page buttons forward/backward/to start/to end.
1. Click a different breed button.
   1. Validate first breed button becomes deactivated.
   1. Validate second breed button becomes active.
   1. Validate new images load for the new breed and old images are removed.

**Test Case 3: Search filters the breed buttons that are displayed.**
1. Share Step 1: Navigate to DOGS! Page.
1. Type alpha in Search field.
   1. Validate able to type a value.
1. Type numeric in Search field.
   1. Validate not able to type in numeric value.
1. Type in special characters in Search field.
   1. Validate not able to type in special characters. 
1. Type in camel case in Search field.
   1. Validate able to type in camel case.
1. Type in a value that won’t display breeds, such as CAT, hit enter.
   1. Validate message appears “No breed matches found.”
1. Type in a value that will display less than 12 breeds, hit enter.
   1. Validate all matching breeds are displayed in alphabetical order.
   1. Validate less than 12 breed buttons are displayed going left to right, then down.
1. Type in a value that will display more than 12 breeds, hit enter.
   1. Validate all matching breeds are displayed in alphabetical order.
   1. Validate if more than 12, only 12 buttons are displayed going from left to right, then down.
