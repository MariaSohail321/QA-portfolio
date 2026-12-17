

# 7 Principles of Software Testing

## 1. Testing Shows the Presence of Defects
Testing helps identify defects but cannot prove that software is completely defect-free.

**Example:** Tested SauceDemo login with valid and invalid credentials to identify login issues.

## 2. Exhaustive Testing Is Impossible
Testing every possible input and scenario is not practical.

**Example:** Tested selected product, cart, and checkout scenarios instead of every possible combination.

## 3. Early Testing Saves Time and Cost
Testing should start as early as possible in the development process.

**Example:** Reviewed requirements and user stories before executing test cases.

## 4. Defect Clustering
A small number of modules usually contain most of the defects.

**Example:** Focused more testing on SauceDemo's cart and checkout modules.

## 5. Pesticide Paradox
Repeating the same tests again and again may not find new defects.

**Example:** Added negative and exploratory scenarios instead of repeating only successful login tests.

## 6. Testing Is Context Dependent
Testing approaches depend on the type of application and its purpose.

**Example:** Used functional and usability testing for SauceDemo's shopping workflow.

## 7. Absence of Errors Is a Fallacy
An application may have no known defects but can still fail to meet user requirements.

**Example:** Checked whether the checkout process meets expected user behavior, not just whether the page opens.
