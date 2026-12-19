# Machine Learning Canvas

## Background

 - `users`: machine learning developers and researchers
 - `goal`: stay up-to-date on ML content for work, knowledge, etc
 - `pains`: too much unlabeled content scattered around the internet  

## Value proposition

We will build a platform that helps machine learning developers and researchers stay up-to-date on ML content. We'll do this by discovering and categorizing content from popular sources (Reddit, Twitter, etc.) and displaying it on our platform. For simplicity, assume that we already have a pipeline that delivers ML content from popular sources to our platform. We will just focus on developing the ML service that can correctly categorize the content.
 - `product`: a service that discovers and cetegorizes ML content from popular sources
 - `alleviates`: display categorized content for users to discover
 - `advantages`: when users visit our platform to stay up-to-date on ML content, they don't waste time searching for that content themselves in the noisy internet

## Objectives

 - Discover ML content from trusted sources to bring into our platform
 - Classify incoming content for our users to easily discover. **[OUR FOCUSd]**
 - Display categorized content on our platform (recent, popular, recommended, etc)

## Solution

Develop a model that can classify the content so that it can be organized by category (tag) on our platform.

`Core features`:
 - predict the correct tag for a given content **[OUR FOCUS]**
 - user feedback process for incorrectly classified content
 - workflows to categorize ML content that our model is incorrect / unsure about

`Integrations`:
 - ML content from reliable sources will be sent to our service for classification

`Alternatives`:
 - allow users to add content manually and classify them (noisy, cold stat, etc)

`Constraints`:
 - maintain low latency (< 100ms) when classifying incoming content **[LATENCY]**
 - only recommend tags from our list of apporved tags **[LATENCY]**
 - avoid duplicate content from being added to the platform **[UI/UX]**

`Out-of-scope`:
 - identify relevant tags beyond our approved list of tags (`natural-language-processing`, `computer-vision`, `mlops` and other).
 - using full-text HTML from content links to aid in classification.

## Feasibility

We have a [dataset](https://raw.githubusercontent.com/GokuMohandas/Made-With-ML/main/datasets/dataset.csv) with ML content that has been labeled. We'll need to assess if it has the necessary signals to meet our objectives.

## Data

 ```json
  {
      "id": 443,
      "created_on": "2020-04-10 17:51:39",
      "title": "AllenNLP Interpret",
      "description": "A Framework for Explaining Predictions of NLP Models",
      "tag": "natural-language-processing"
  }
  ```