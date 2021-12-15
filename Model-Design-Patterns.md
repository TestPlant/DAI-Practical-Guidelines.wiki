1. [Effective Submodel Usage](#effective-submodel-usage)

***

### Effective Submodel Usage

There are a handful of advantages realized when utilizing submodels, rather than building a single monolithic model.

#### 1. Simultaneous Contributions

First and foremost, splitting functionality into discrete models allows for multiple engineers to contribute to the modeling process at once. As of December 2021, the latest release (v6.0) allows only one person to make changes to a model at any time. This is due to the server actively auto-saving after any change to a model. If another engineer also has the design interface open and attempts to modify the same model, they will receive an error explaining that the model is outdated, [as shown here](https://user-images.githubusercontent.com/4438390/146052396-1da64fad-9912-4307-9788-bb43579dd79a.png).