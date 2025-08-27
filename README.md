# RobotFramework POM Example

This repository demonstrates a Page Object Model (POM) structure in Robot Framework and contains example test suites for:

- Web UI tests (SeleniumLibrary) using POM
- API tests (RequestsLibrary) with positive/negative cases
- Database tests (DatabaseLibrary) for verification

Prerequisites:
- Python 3.8+
- pip
- Browser driver (ChromeDriver) if running web tests
- A reachable API and Database (or mock/stub endpoints) configured in `resources/variables.robot`

Install dependencies:
```
pip install -r requirements.txt
```

Run tests:
```
robot tests/web_tests.robot
robot tests/api_tests.robot
robot tests/db_tests.robot
```

Update variables:
- Edit `resources/variables.robot` to set BASE_URL, API_BASE, DB credentials and test user credentials.

Project layout:
- resources/
  - PageObjects/ (page object resource files)
  - Keywords/ (high-level keyword libraries)
  - variables.robot
- tests/
  - web_tests.robot
  - api_tests.robot
  - db_tests.robot
- requirements.txt
- .github/workflows/robot-ci.yml (example CI)

Extend:
- Add more page object resource files for each page.
- Add more API endpoints in `resources/Keywords/ApiKeywords.resource`.
- Add more DB helper keywords in `resources/Keywords/DbKeywords.resource`.