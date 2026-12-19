### Ahmed Maher

**Senior QA Automation Engineer | QA Lead** · Cairo, Egypt

Automation QA engineer with 8 years building test frameworks for web applications
and APIs, in Python and TypeScript. Architected a 5,000+ scenario BDD framework that
cut regression cycles from two weeks to one day and runs on every deploy through CI.
Recently built a Python harness for testing an LLM chatbot, checking what must always
hold and scoring answer quality against a rubric. Hands-on in Python (Django),
TypeScript, Go and SQL, contributing production code alongside developers.

**Highlights**

- Architected the 5,000+ scenario BDD framework in Cypress and TypeScript, gating
  releases in CI at module and sub-module level.
- Drove an 80% reduction in deployment-related support tickets through root cause
  analysis and stronger pre-release quality gates.
- Drove suite stability at scale: fixed the root causes of flaky tests (timing
  assumptions, shared test data, environment drift) instead of masking them with retries.
- Owned end-to-end testing for payment gateway and channel manager integrations.
- Lead a cross-functional squad of 4 delivering ERP and legal invoicing systems
  (ETA, ZATCA) to 100+ hotels.

**Projects**

[**Cypress BDD Framework**](https://github.com/ahmed93maher/cypress-bdd-framework):
a Cypress + Cucumber (Gherkin) test framework in TypeScript, against a hotel booking
app running in Docker. Only the framework layer calls Cypress: page objects build on
a base class that implements typed contracts for actions and checks, a singleton
holds the test users, and a decorator waits on the real API call instead of a fixed
delay.

[**LLM Evaluation Harness**](https://github.com/ahmed93maher/llm-eval-harness):
a Python test harness for an LLM chatbot, built to learn how to test a system that
answers differently every run. It has hard checks for what must always hold (no card
numbers, correct language, correct tool called) and scores answer quality against a
written rubric. Each case runs several times and is reported as a pass rate rather
than pass/fail, with the checks running in GitHub Actions on every change.

**Skills**

- **Test automation:** Pytest, Cypress (TypeScript/JavaScript), Playwright, Selenium WebDriver, BDD
- **Languages:** Python (Django), TypeScript, JavaScript, Golang, SQL
- **AI quality engineering:** LLM output evaluation, rubric-based scoring, prompt-injection testing, Claude Code
- **CI/CD:** GitHub Actions, Bitbucket Pipelines, Git, Docker, Kubernetes, Linux
- **Performance:** k6, JMeter

ISTQB Foundation Level · ISTQB Foundation Level Agile Tester · English (Professional), Arabic (Native)

[LinkedIn](https://www.linkedin.com/in/ahmed93maher)
