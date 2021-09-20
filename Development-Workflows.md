In this section you'll find the various development workflows that serve to establish a healthy and successful project.

- ['Test Case'-Driven Model Development](#test-case-driven-model-development)
- Source Control Behaviors

***

### 'Test Case'-Driven _Model_ Development
You may be familiar with the development process called **[Test-Driven Development](https://en.wikipedia.org/wiki/Test-driven_development)** or **TDD** wherein software and business requirements are expressed within a unit or integration test _before_ writing the necessary code. This process helps to encourage simple design by focusing on only necessary additions to the codebase while also inspiring confidence in the product and allowing bold changes through a strategy that emphasizes tests for all features. By extending this process into the Eggplant ecosystem, we leverage the strengths of the exploratory model while providing targeted coverage to high-value user journeys. The process is as follows ([see diagram](https://github.com/TestPlant/DAI-Practical-Guidelines/files/7193390/TDD.pdf)):

1. **Test Case Refinement**<br>
Before we can begin modeling or automating the targeted components of our test case, we need to first identify a **valid** automation candidate, extract a clearly defined _purpose_ or _spirit_ of the test, and ensure we fully understand all business and testing logic for the included components.