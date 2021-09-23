In this section you'll find the various development workflows that serve to establish a healthy and successful project.

- ['Test Case'-Driven Model Development](#test-case-driven-model-development)
- Source Control Behaviors

***

### 'Test Case'-Driven _Model_ Development
You may be familiar with the development process called **[Test-Driven Development](https://en.wikipedia.org/wiki/Test-driven_development)** or **TDD** wherein software requirements are expressed within a unit or integration test _before_ writing the necessary code. This process helps to encourage simple design by focusing on only necessary additions to the codebase while also inspiring confidence in the product and allowing bold changes through a strategy that emphasizes tests for all features. By extending this process into the Eggplant ecosystem, we leverage the strengths of the exploratory model while providing targeted coverage to high-value user journeys. The is referred to as **'Test Case'-Driven Model Development** (**TCDMD**) and is completed as follows ([see diagram](https://github.com/TestPlant/DAI-Practical-Guidelines/files/7193390/TDD.pdf)):

1. **Test Case Refinement**<br>
Before you can begin modeling or automating your test case, you need to first identify a **valid** automation candidate. This process is described in detail [here](https://github.com/TestPlant/DAI-Practical-Guidelines/wiki/Identifying-Automation-Candidates) and helps to ensure proper consideration is taken to accurately convey all relevant business and testing logic within the model. Additionally, you are able to extract the primary goal or purpose of the target test case, providing contextual constraint to the scope of your work.

1. **Create/Enhance AI Model**<br>
Now, after having identified the target of your automation, you can begin to model the corresponding feature(s) and user journey(s). This step of TCDMD is the TDD-equivalent of writing a failing unit test; our model is the test harness, but it's not executing anything yet. If you do not yet have a model for this feature, your new model _may_ look very linear -- this is expected. Just remember that the strength of the model is going to be exploratory executions; it's meant to be a graphical representation of what the user **_could_** do, not necessarily what they **_should_** do. Over time, your models will begin to express an increasing number of user journeys through the various decision and action gates within your SUT.

1. **Snippet Creation**<br>
With your model constructed and representing the user journey as outlined in the test case, you now must write and attach the necessary snippets. The model helps to provide a soft constraint on what additions or changes to your codebase are required. Once the snippets have been connected through the Designer interface, the process is nearly complete.

1. **Build Test Case**<br>
At this point, you have an exploratory model (and associated automation snippets) that **_could_** execute in a specific pattern which would align with your target test case. However, when it's time for regression-testing, you still need to ensure that certain high-priority test cases have been executed successfully. For this reason, you'll want to build some way to run this specific user journey on demand. You can do this by **(A)** defining a test case within the model using the **Test Case Builder**, or **(B)** writing a script that simply calls the snippets you've written within a specific order. The current recommendation is to write a script, and ignore the Test Case Builder within the designer interface due to a number of reasons documented [**here**](#).

The process is complete and you now have both a model capable of executing exploratory testing _and_ a test script which chains together the associated snippets in a specific sequence that matches your test case. Now it's time to rinse and repeat!