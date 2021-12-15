1. [Effective Submodel Usage](#effective-submodel-usage)

***

### Effective Submodel Usage

There are a handful of advantages realized when utilizing submodels, rather than building a single monolithic model.

#### 1. Simultaneous Contributions

First and foremost, splitting functionality into discrete models allows for multiple engineers to contribute to the modeling process at once. As of the latest release when writing this article (DAI 6.0, Dec 2021), only one person can make changes to a model at any time. This is due to the server auto-saving any changes made to a model. If another engineer also has the designer interface open and attempts to make changes to the same model, they will receive an error explaining that your model is outdated, [as shown here](https://user-images.githubusercontent.com/4438390/146052396-1da64fad-9912-4307-9788-bb43579dd79a.png).