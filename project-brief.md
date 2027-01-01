# DS7 Module 3 project brief

This project is optional and is not marked. Your team builds a model that helps someone make a real decision, then explains in 15 minutes whether they should use it. Instructors will give you comments on your work.

A simple model you can explain is better than a complex one you cannot.

## Your task

Form a team of any size and choose a topic that interests you. Find a decision that someone has to make in that area, and build a model that helps with it.

For example: *"A family is selling their flat. What asking price is realistic?"*

Your team hands in three things:

1. **Slides** for a 15-minute presentation on Saturday 13 February, followed by 5 minutes of questions. Everyone speaks.
2. **One notebook** that runs from top to bottom without errors.
3. **A GitHub link** with a README that says what you built and how to run it.

## Choose your data

The topic is your choice. If you are not sure where to start, use one of these three. HDB resale prices is the easiest to begin with, because you will also see it in coaching.

| Dataset | A decision it can support | You predict | Watch out for |
|---|---|---|---|
| [HDB resale prices, 2017 to 2019](https://github.com/su-ntu-ctp/6m-data-C3.2-HDB_price_predictor/blob/main/data/hdb_resale_2017_2019.csv) (good first choice) | What asking price is realistic for this flat? | A number: `resale_price` | Prices change over time, so test on the latest months |
| [Telco customer churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) | Which customers should we call before they leave? | Yes or no: `Churn` | The company is fictional, so any savings you calculate are only an illustration |
| [Bike sharing, 2011 to 2012](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) | How many bikes should be ready tomorrow? | A number: `cnt` | `casual` and `registered` add up to the answer, so remove both |

If you find your own data, check that it meets all four conditions:

- It is public, or you have written permission to use it.
- It contains no personal details.
- It has at least 1,000 rows and one clear column to predict.
- Your coach agrees by Saturday 16 January.

## What to include

These eight core steps are enough for a complete project. Lessons 3.1 to 3.4 cover the modelling they need, so you do not need a neural network.

| Core step | The question to answer |
|---|---|
| 1. Problem | Who has to decide what, and why does it matter? |
| 2. Type of problem | Are you predicting a number or a category? |
| 3. Data | Where is it from, what does one row mean, and what is missing? |
| 4. Exploration | What are the three most useful things you found? |
| 5. Preparation | What did you clean or create? Would you know each input at the moment of the decision? |
| 6. Models | How does a simple baseline compare with two other models? |
| 7. Tuning | Which settings did you try, without looking at the test data? |
| 8. Results | How often is it wrong, by how much, and for whom? |

Finish with one clear recommendation: **use it, do not use it, or test it further**, and say why. "Do not use it" is a good answer if your evidence supports it.

### Stretch goals

Try these only when all eight steps are done:

- Estimate the value of the model in dollars or hours saved.
- Draw how the model would run in real life, including when to retrain it.
- Plan a small trial that compares decisions made with and without the model.

## Plan by week

Each coaching session has one checkpoint, so no team is left with everything at the end. The modelling is finished before Chinese New Year.

| By | Your team has | Core steps |
|---|---|---|
| Mon 4 Jan (lesson 3.1) | Read this brief | |
| Sat 9 Jan (coaching) | Formed a team, picked a topic and dataset, and written the decision in one sentence | 1, 2 |
| Sat 16 Jan (coaching) | Loaded the data and drawn three useful charts | 3, 4 |
| Sat 23 Jan (coaching) | Cleaned the data and measured a baseline model | 5, 6 |
| Sat 30 Jan (coaching) | Compared two more models, tuned the best one and looked at its mistakes | 6, 7, 8 |
| Wed 3 Feb (lesson 3.10) | Agreed the recommendation and drafted the slides | |
| 5 to 10 Feb | A break. No project work is planned | |
| Fri 12 Feb, 23:59 | Submitted the slides, notebook and GitHub link | |
| Sat 13 Feb (coaching) | Presented | |

**If you fall behind:** keep the baseline and one other model, and skip the stretch goals. Tell your coach early. A finished simple project is better than an unfinished ambitious one.

## Comments you will receive

There are no marks or grades. Instructors will comment on four questions, which you can also use to check your own work:

- **Problem:** Is the decision real and clear, and does your recommendation follow from the evidence?
- **Data:** Did you explain what you found, and check that no input gives away the answer?
- **Models:** Did you compare them fairly with a simple baseline, and explain the mistakes in plain English?
- **Presentation:** Could a non-technical listener repeat your main point?
