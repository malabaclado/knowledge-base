---
type: Course Note
title: Coursera - Google Advanced Data Analytics Notes
tags:
  - course-notes
  - advanced-data-analytics
  - google
  - machine-learning
  - statistics
  - python
---

# Coursera — Google Advanced Data Analytics Certificate Notes

---

## Course 1: Foundations of Data Science

### The PACE Framework
**Data professionals need structured workflows** to help them manage the large number of tasks within data projects. The PACE professional workflow was designed specifically for this program to assist you in developing your professional structures and practices. PACE functions like a completed circuit, with communication flowing between each stage. The design of PACE promotes flexibility, allowing for free movement between stages as needed.

```
       ┌────────────────────────────────────────────────────────┐
       ▼                                                        │
   [ PLAN ] ────────► [ ANALYZE ] ────────► [ CONSTRUCT ] ──► [ EXECUTE ]
       │                   ▲                     │
       └───────────────────┴─────────────────────┘
```

#### 1. Plan
==The **planning stage** is where you conceptualize the scope of the project== and develop the steps that will guide you through the process of completing a project.

Common planning stage tasks:
1. Research business data
2. Define the project scope
3. Develop a workflow
4. Assess project and/or stakeholder needs

#### 2. Analyze
==The **analyzing stage** is where you will collect, prepare, and analyze all of the data for your project.==

Common analyzing stage tasks:
1. Format database
2. Scrub data
3. Convert data into usable formats

#### 3. Construct
==In the **construction stage** you will build models== that will allow you access to hidden relationships locked within data.

Common construction stage tasks:
1. Select modeling approach
2. Build models
3. Build machine learning algorithms

#### 4. Execute
==In the **execution stage** you will present the finding of your analysis==, receive feedback, and make revisions as necessary.

Common execution stage tasks:
1. Share results
2. Present findings to other stakeholders
3. Address feedback

---

### Seven Tips for Effective Communication

#### 1. Speak the Language of Your Audience
In your role as a data professional, you will interact with a variety of stakeholders. Determine what they know, what they need to know, and what might go beyond their level of involvement in a project.

> [!note] Consider the following questions:
> 1. Why has this person contacted you?
> 2. What does your stakeholder want from this interaction?
> 3. What’s important to them, their team, or their organization?

> [!tip] Avoid Jargon
> Avoid jargon, acronyms, and technical “buzzwords” that could lead to confusion.

#### 2. Invite Questions and Welcome Feedback
Everyone can use feedback—whether it is positive reinforcement or areas for improvement. When you are focused on the details of a task, it’s possible to overlook something. Another person’s feedback offers you a great way to gather insights for your personal growth and professional excellence.

> [!important] Key Principles
> 1. Merge your passion for finding solutions with the goals of the project.
> 2. Continue to strive for greater understanding of the results.
> 3. Elicit feedback and questions to improve communication about your projects.
> 4. Consider opportunities to reflect on your communication skills.

> [!tip] Validating Feedback
> Analyze feedback. Is it valid? Does the person have a complete understanding of the goals of the project or data analytical process? If not, set up an additional meeting to help clarify.

#### 3. Be the Connection to the Data
> [!quote] Direct Connection
> *"You are your team’s direct connection to the insights your data offers. Your goal is to help other stakeholders understand the process and how it addresses their needs. When everyone understands the process, communication can be highly effective."*

> [!tip] Proactive Insights
> Continue to proactively identify ways the data and tools you have access to can address the objectives of your team and drive new insights.

#### 4. Let Your Visualizations Help Tell the Story
> [!tip] Simplicity First
> Keep visualizations simple. When deciding what to include in a presentation, less is more.

#### 5. Build Positive Professional Relationships
- Focus on what matters to your audience.
- Invite feedback and discussion.
- Be a trusted subject matter expert who communicates clearly and inclusively.
- Cultivate positive interactions to strengthen working relationships and improve morale.

> [!tip] Responsiveness
> When a stakeholder contacts you, be accessible and engaged in your communication.

#### 6. Identify Assumptions About the Data
- The backgrounds, experiences, beliefs, and worldviews of people can influence the information contained within data. In your role as a data analytics professional, you will want to consider ways that these various factors can introduce bias.
- If they are not recognized, assumptions can have a powerful effect on outcomes. Without information, there is often a tendency to fill in the gaps in understanding with assumptions.
- The most effective methods to reduce the impact of assumptions are practicing active listening and effectively asking questions.

> [!tip] Bias Auditing
> Data professionals need to identify their own assumptions as well as any assumptions their audience might have. Make sure you consider any bias you might have, too!

#### 7. Identify Limitations in the Data
Guide questions to evaluate dataset limitations:
1. Is the data complete? Are there missing values or sections?
2. Are the datasets formatted correctly?
3. Is this a sufficient sample size to conduct analysis of an entire population or group?
4. What are the biases present in the dataset?
5. Does this data contain personally identifiable information (PII)? What steps will I take to protect this information?

> [!tip] Transparency in Reporting
> In addition to identifying and communicating about data limitations before analysis, you will also need to make sure stakeholders are aware of any limitations still affecting the results during your presentation.

---

### How to Make a Project Proposal
==A project proposal's main function is to outline objectives and requirements.== Project proposals present ideas in more detailed and actionable segments often called **milestones**.

Proposals are commonly created with input from team members and other stakeholders. It may also be the case that project proposals are shared with clients or executives to gain approval and inform them of a project’s path to completion.

#### Elements of a Project Proposal
- **Project title**: Effective titles are brief and purposeful. Depending on the context and circumstances surrounding a project, the title can change over time.
- **Project objective**: The objective statement is a one-to-three sentence explanation of what the project is trying to achieve.
- **Milestones**: Milestones are groupings of tasks within a project, breaking the work needed into smaller, manageable goals. Milestones assist in the delegation and scheduling of work that needs to be completed within projects.
- **Tasks**: Tasks detail the work that needs to be completed within a milestone.
- **Outcomes**: Outcomes are the completed actions or results that allow a project to continue.
- **Deliverables**: Deliverables are items that can be shared amongst team members or with stakeholders. These are the end products of work undertaken for a project.
- **Stakeholders**: The individuals or groups who are directly involved and have a vested interest in the success of a project. Input from stakeholders can serve as a basis for making decisions throughout a project.
- **Estimated time**: At the beginning of a project, the time needed to complete milestones is estimated. As a project develops, these estimates will often need to be updated to account for adjustments to timelines or changes in team members.

---

### How to Make an Executive Summary
Executive summaries are documents that summarize the most important points about a project, giving decision makers a brief overview of the most relevant information.

They can also be used to help new team members quickly become acquainted with a project. The format is designed to respect the responsibilities of decision makers and/or executives who may not have time to read and understand an entire report.

#### Elements of an Executive Summary
- **Project title**: A project's theme is incorporated into the executive summary title to create an immediate connection with the target audience.
- **The problem**: A statement that focuses on the need or concern being targeted or addressed by the project.
  > [!note] Problem Definition
  > Note that the problem can also be referred to as the hypothesis that you’re trying to prove through data analysis.
- **The solution**: This statement summarizes a project’s main goal. In this section, actions are described that address the concerns outlined in the problem statement.
- **Details/Key Insights**: The purpose of this section is to provide any additional background information that may assist the target audience in understanding the project's objectives. Determining what details to include depends on the intended audience.
- **Next steps/Recommendations**: Information that supports the actions the team plans to take. This can also include recommendations for decision makers based on the insights gained over the course of the project. In this section, a data professional may also include general project reflections. When you are adding to this section, include at least one point for recommendations and one for the suggested next steps.

---

## Course 2: Get Started with Python

*(Foundational syntax, functions, object-oriented concepts, and control flow in Python.)*

---

## Course 3: Go Beyond Numbers — Translate Data into Insights

### Exploratory Data Analysis (EDA)
==Exploratory data analysis== or EDA is the process of investigating, organizing, and analyzing datasets. Summarizing their main characteristics often employing data wrangling and visualization methods.

- **Related resources**:
  - [[The Six Practices of Exploratory Data Analysis]]
  - [[Deloitte Case Study]]

---

### Data Science and Storytelling
When you get a new piece of data or when you have a new question, the first thing you have to do is take a deep look through the data that's there and understand what's in front of you. ==You have to **understand who the data is from**. You have to understand **why it was created** and **what is and isn't there** and **what important caveats** are sitting on top of it.==

Storytelling is the way that your insights make it to other people and really make change. It's oftentimes the case that data professionals will make reports that are tens of pages long. But what really changes the way people think is when you can tell a short and clear story about what's going on.

---

### How the PACE Framework Intersects with EDA
> [!quote] EDA Mindset
> *"When you have data in front of you, remind yourself of the objective."*

The [[The Six Practices of Exploratory Data Analysis|EDA practices]] framework is *iterative* and *non-sequential*:
- **Iterative**: It may involve a repetition of step(s) in the process.
- **Non-sequential**: It could be approached in different orders as new patterns emerge.

#### The Importance of EDA in Ethical Machine Learning
According to the [Institute for Ethical AI & Machine Learning](https://ethical.institute/principles.html), there are eight principles for developing machine learning systems in a responsible way.

Reference: [[Key principles of the EDA process]]
- **Human augmentation**: This principle ensures humans are inserted throughout the AI or machine learning algorithm systems for oversight. Thorough EDA, performed by data scientists, is perhaps one of the best ways to limit bias, imbalance, and inaccuracies being fed into an algorithm.
- **Bias evaluation**: Without human interference, bias is too easily injected and reproduced in machine learning models. Performing methodical EDA processes will lead data scientists to be aware of and act on biases and imbalances in the data.

The importance of assuring adherence to ethical standards cannot be overstated in the data career space. Data professionals need to continuously grow their capacities to recognize bias and discrimination by consistently applying an ethical mindset to their EDA work.

---

### Key Terminologies

| Term | Definition |
| :--- | :--- |
| **PACE** | A workflow data professionals can use to remain focused on the end goal of any given dataset; stands for Plan, Analyze, Construct, and Execute. |
| **Exploratory Data Analysis (EDA)** | The process of investigating, organizing, and analyzing datasets and summarizing their main characteristics, often by employing data wrangling and visualization methods; the six main practices of EDA are discovering, structuring, cleaning, joining, validating, and presenting. |
| **Discovering** | The process data professionals use to familiarize themselves with the data so they can start conceptualizing how to use it; one of the six practices of EDA. |
| **Structuring** | The process of taking raw data and organizing or transforming it to be more easily visualized, explained, or modeled; one of the six practices of EDA. |
| **Cleaning** | The process of removing errors that might distort your data or make it less useful; one of the six practices of EDA. |
| **Joining** | The process of augmenting data by adding values from other datasets; one of the six practices of EDA. |
| **Validating** | The process of verifying that the data is consistent and high quality; one of the six practices of EDA. |
| **Presenting** | The process of making a cleaned dataset available to others for analysis or further modeling; one of the six practices of EDA. |
| **Bias** | In data structuring, refers to organizing data results in groupings, categories, or variables that are misrepresentative of the whole dataset. |
| **Data Visualization** | A graph, chart, diagram, or dashboard that is created as a representation of information. |

---

### Possible Interview Questions
- What is your process for cleaning data?
- What tools do you use for creating data visualizations?
- How and why do data visualizations enhance the stories that data tells?
- What considerations are top of mind when sharing data stories with non-technical stakeholders?

### Key Prompts for Reflection / Blog Post
1. How did the tools available for the Python programming language assist you in accomplishing your tasks in this project?
2. In what ways has Python and its tools helped you to gain a deeper understanding of the process of exploratory data analysis?
3. What is an interesting aspect of Python, its available tools, and/or Tableau that you learned about during your time in this course that you were not previously aware of?

---

## Course 4: The Power of Statistics

### Module 1: Intro to Statistics
Statistics is the study of the collection, analysis, and interpretation of data.

#### A/B Testing
A/B testing is a way to compare two versions of something to find out which version performs better.
- For example, businesses often use A/B testing to create two versions of a webpage to find out which one gets more clicks, purchases, or subscriptions. Even small changes to a webpage, like changing the color, size, or location of a button can increase financial gains.

#### Statistical Methods
There are two main types of statistical methods:
- **Descriptive statistics**: Summarizes and describes features of a specific dataset.
- **Inferential statistics**: Draws conclusions, estimates parameters, and tests hypotheses about an entire population based on sample data.

---

### Module 2: Probability
**Probability** deals with what statisticians call random experiments, also known as statistical experiments.
A **random experiment** is a process whose outcome cannot be predicted with certainty.

#### Two Types of Events
- **Mutually exclusive**: Two events are mutually exclusive if they cannot occur at the same time:
  $$P(A \text{ and } B) = 0$$
- **Independent**: Two events are independent if the occurrence of one event does not change the probability of the other event:
  $$P(B|A) = P(B)$$

#### Basic Rules of Probability
- **Complement rule**: The probability that event A does not occur is 1 minus the probability of A:
  $$P(A') = 1 - P(A)$$
- **Addition rule**: If events A and B are mutually exclusive, the probability of A or B occurring is the sum of their probabilities:
  $$P(A \text{ or } B) = P(A) + P(B)$$
  *(General addition rule for non-mutually exclusive events: $P(A \cup B) = P(A) + P(B) - P(A \cap B)$)*
- **Multiplication rule**: If events A and B are independent, the probability of both occurring is:
  $$P(A \text{ and } B) = P(A) \times P(B)$$
- **Conditional probability**: The probability of an event occurring given that another event has already occurred:
  $$P(A \text{ and } B) = P(A) \times P(B|A) \implies P(B|A) = \frac{P(A \text{ and } B)}{P(A)}$$
- **Bayes' Theorem**: In Bayesian statistics, prior probability refers to the probability of an event before new data is collected. Posterior probability is the updated probability of an event based on new data.
  *Bayes’s theorem states that for any two events A and B, the probability of A given B equals the probability of A multiplied by the probability of B given A divided by the probability of B.*

  $$P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B)}$$

  $$\text{Posterior} = \frac{\text{Likelihood} \times \text{Prior}}{\text{Evidence}}$$

  ![[_drafts/__drafts/_attachments/image_1698933645706_0.png|738]]

---

### Probability Distributions

A probability function is a mathematical function that provides probabilities for the possible outcomes of a random variable:
- **Probability Mass Functions (PMFs)**: Represent discrete random variables.
- **Probability Density Functions (PDFs)**: Represent continuous random variables.

#### Discrete Probability Distributions
1. **Uniform distribution**: Describes events whose outcomes are all equally likely, or have equal probability.
2. **Binomial distribution**: Models the probability of events with only two possible outcomes: success or failure (mutually exclusive).
   - *Binomial experiment attributes*:
     1. The experiment consists of repeated trials.
     2. Each trial has only two possible outcomes.
     3. The probability of success is constant for each trial.
     4. Each trial is independent.
3. **Bernoulli distribution**: Similar to the binomial distribution as it also models events with two possible outcomes (success or failure). The key distinction is that Bernoulli refers to a **single trial**, whereas binomial refers to repeated trials (e.g., a single coin flip).
4. **Poisson distribution**: Models the probability that a certain number of events will occur during a specific time period.
   - *Poisson experiment attributes*:
     1. The number of events in the experiment can be counted.
     2. The mean number of events occurring during a specific period ($\lambda$) is known.
     3. Each event occurs independently.

#### Continuous Probability Distributions
##### Normal (Gaussian) Distribution
A continuous probability distribution that is symmetric about the mean and bell-shaped. Named after German mathematician Carl Gauss.

> [!important] The Empirical Rule (68–95–99.7)
> For a given dataset with a normal distribution:
> - **68%** of values fall within 1 standard deviation of the mean ($\mu \pm 1\sigma$).
> - **95%** of values fall within 2 standard deviations of the mean ($\mu \pm 2\sigma$).
> - **99.7%** of values fall within 3 standard deviations of the mean ($\mu \pm 3\sigma$).
> - Data professionals consider values that lie more than 3 standard deviations above or below the mean to be **outliers**.

---

### Module 3: Sampling

#### Sample vs. Population
- **Population**: Includes every possible element that you are interested in measuring, or the entire dataset that you want to draw conclusions about.
- **Sample**: A subset of a population.

![[_drafts/_attachments/image_1699165404540_0.png]]

Sampling is the process of selecting a subset of data from a population.

#### Why Use Sampling?
- It is sometimes impractical or impossible to collect data on an entire population.
- It’s easier, faster, and more efficient to collect data from a sample.
- Saves money and organizational resources.
- Storing, organizing, and analyzing smaller datasets is usually easier, faster, and more reliable than dealing with extremely large datasets.
- To make valid inferences or accurate predictions about a population, your sample should be representative of the population as a whole. A representative sample accurately reflects the characteristics of the population.

#### Sampling Process (Steps in Sampling)
1. **Identify the target population**: The general group you are interested in.
2. **Select the sampling frame**: The list of all individuals or items in your target population that are accessible. (The population is general; the frame is specific).
3. **Choose the sampling method**: Select probability or non-probability methods.
4. **Determine the sample size**: Balance precision, power, and logistical constraints.
5. **Collect the sample data**: Carry out data collection protocols.

> [!warning] Sampling Bias
> *Sampling bias* occurs when some members of the population are more likely to be selected than other members.

#### Sampling Methods

##### Probability Sampling
Ensures samples are representative by collecting random samples from groups within a population, reducing sampling bias and increasing validity:
- **Simple random sampling**: Every member of a population is selected randomly and has an equal chance of being chosen.
- **Stratified random sampling**: You divide a population into groups (strata), and randomly select some members from each group to be in the sample.
- **Cluster random sampling**: You divide a population into clusters, randomly select certain clusters, and include all members from the chosen clusters.
- **Systematic random sampling**: You put every member into an ordered sequence, choose a random starting point, and select members at regular intervals.

##### Non-Probability Sampling
- **Convenience sampling**: You choose members of a population that are easy to contact or reach.
- **Voluntary response sampling**: Consists of members of a population who volunteer to participate in a study.
- **Snowball sampling**: Researchers recruit initial participants, and then ask them to recruit others.
- **Purposive sampling**: Researchers select participants based on the specific purpose of the study.

#### Central Limit Theorem (CLT)
The **Central Limit Theorem** states that the sampling distribution of the mean approaches a normal distribution as the sample size increases. As sample size increases, the sampling distribution assumes the shape of a bell curve, and the sample mean gets closer to the population mean.

**Conditions for Central Limit Theorem**:
1. **Randomization**: Sample data must be the result of random selection.
2. **Independence**: Sample values must be independent of each other.
3. **Sample size**: The sample size needs to be sufficiently large ($n \ge 30$).

---

### Module 4: Confidence Intervals
A confidence interval estimates the plausible range of a population parameter at a specified confidence level:
$$\text{CI} = \bar{x} \pm z^* \left( \frac{\sigma}{\sqrt{n}} \right) \quad \text{or} \quad \bar{x} \pm t^* \left( \frac{s}{\sqrt{n}} \right)$$

---

### Module 5: Intro to Hypothesis Testing
Hypothesis testing uses sample data to evaluate an assumption about a population parameter.
- **Significance level ($\alpha$)**: The probability of rejecting the null hypothesis when it is true. This is also the probability of making a Type I error (typically set at $\alpha = 0.05$).
- **P-value**: The probability of observing results as or more extreme than those observed when the null hypothesis is true.

#### Steps for Performing a Hypothesis Test
1. State the null and alternative hypotheses.
2. Choose a significance level ($\alpha$).
3. Calculate the test statistic and p-value / critical region.
4. Reject or fail to reject the null hypothesis:
   - If $\text{p-value} < \alpha \implies$ **Reject the null hypothesis**.
   - If $\text{p-value} \ge \alpha \implies$ **Fail to reject the null hypothesis**.

#### Types of Errors in Hypothesis Testing
- **Type I error (False Positive)**: Occurs when you reject a null hypothesis that is actually true (concluding a result is statistically significant when it occurred by chance). In general, making a Type I error often leads to implementing unnecessary, ineffective changes that waste valuable time and resources.
- **Type II error (False Negative)**: Occurs when you fail to reject a null hypothesis that is actually false (concluding a result occurred by chance when it is statistically significant).
  - The probability of making a Type II error is called beta ($\beta$).
  - **Power**: Power refers to the likelihood that a test can correctly detect a real effect when there is one ($\text{Power} = 1 - \beta$).
  - Making a Type II error can result in missed opportunities for positive change and innovation.
  - *Example*: When detecting illnesses, you want to minimize Type II errors (declaring a sick patient healthy), because a false negative can be far more harmful than a Type I false positive.

#### Null vs. Alternative Hypothesis
- **Null hypothesis ($H_0$)**: Always includes an equality symbol ($=$, $\le$, or $\ge$). Often includes phrases such as “no effect,” “no difference,” “no relationship,” or “no change.”
- **Alternative hypothesis ($H_a$ or $H_1$)**: Always includes an inequality symbol ($\ne$, $<$, or $>$). Often includes phrases such as “an effect,” “a difference,” “a relationship,” or “a change.”

#### One-Sample vs. Two-Sample Test
- **One-sample test**: Determines whether a population parameter (e.g., mean or proportion) equals a specific benchmark value.
- **Two-sample test**: Determines whether two population parameters are equal to each other (frequently used in A/B testing).
- **Z-Test vs. T-Test**:
  - A **z-test** is typically used when the population standard deviation ($\sigma$) is known.
  - A **t-test** is used when the population standard deviation is unknown and estimated from the data ($s$).
  - The graph of the **t-distribution** has a bell shape similar to the standard normal distribution, but with bigger/fatter tails. Bigger tails indicate a higher frequency of outliers associated with smaller sample sizes. As sample size increases, the t-distribution approaches the standard normal distribution.

#### One-Tailed vs. Two-Tailed Test
- **One-tailed test**: Results when the alternative hypothesis states that the actual value is strictly less than ($<$) or greater than ($>$) the value in the null hypothesis (left-tailed or right-tailed).
- **Two-tailed test**: Results when the alternative hypothesis states that the actual value does not equal ($\ne$) the value in the null hypothesis.

---

### Python Code Snippets for Statistical Analysis
```python
import numpy as np
import pandas as pd
from scipy import stats
import seaborn as sns
import matplotlib.pyplot as plt

# Descriptive statistics
df.describe()

# Quantiles and percentiles
df['column'].quantile([0.25, 0.50, 0.75])

# Range calculation
col_range = df['column'].max() - df['column'].min()

# Probability distribution: Histograms
sns.histplot(df['column'], kde=True)
plt.title("Distribution Histogram")
plt.show()

# Z-score outlier detection
z_scores = np.abs(stats.zscore(df['column']))
outliers = df[z_scores > 3]
```

---

### Further Readings & References
- [Bayes' Theorem Explained | Pennsylvania State University](https://online.stat.psu.edu/stat500/lesson/2/2.7)
- [Explanation of the Prosecutor's Fallacy | American Journal of Epidemiology](https://academic.oup.com/aje/article/179/9/1125/103523)
- [Null and Alternative Hypothesis | Statistics How To](https://www.statisticshowto.com/probability-and-statistics/null-hypothesis/)
- [Type I and Type II Errors | Simply Psychology](https://www.simplypsychology.org/type_i_and_type_ii_errors.html)

---

## Course 5: Regression Analysis — Simplifying Complex Data Relationships

### Module 1: Introduction

---

### Module 2: Simple Linear Regression

#### Key Terms
- **Independent Variable ($X$)**: The predictor or explanatory variable.
- **Dependent Variable ($Y$)**: The response or outcome variable.
- **Simple Linear Regression**: A method for estimating the linear relationship between a continuous dependent variable and one independent variable.

#### Linear Regression Equation
$$y = \beta_0 + \beta_1 X + \epsilon$$

Where:
- $\beta_0$: Intercept (value of $y$ when $X = 0$).
- $\beta_1$: Slope coefficient (change in $y$ for each unit change in $X$).
- $\epsilon$: Random error term.

#### Ordinary Least Squares (OLS)
Ordinary Least Squares calculates the coefficients of a linear regression model by minimizing the **sum of squared residuals (SSR)**:
$$\text{SSR} = \sum_{i=1}^N (y_i - \hat{y}_i)^2$$

> [!note] Reference
> [Parameter Estimation - Ordinary Least Squares Method](https://www.geo.fu-berlin.de/en/v/soga-py/Basics-of-statistics/Linear-Regression/Simple-Linear-Regression/Parameter-Estimation/index.html): *Rudolph, A., Krois, J., Hartmann, K. (2023): Statistics and Geodata Analysis using Python (SOGA-Py). Department of Earth Sciences, Freie Universitaet Berlin.*

---

### Assumptions of Linear Regression (L.I.N.E.)

| Assumption | Description | Diagnostic Method |
| :--- | :--- | :--- |
| **Linearity** | Each independent variable ($x_i$) is linearly related to the dependent variable ($y$). | Scatter plot of $X$ vs. $Y$. |
| **Normality** | Model residuals are normally distributed. | **Q-Q Plot** of residuals. |
| **Independent Observations** | Each observation in the dataset is independent. | Audit data collection procedures. |
| **Homoscedasticity** | The variance of errors is constant across the model. | Scatterplot of **Fitted Values vs. Residuals**. |

> [!note] Residuals vs. Errors
> - **Residuals**: The difference between predicted and observed values ($e_i = y_i - \hat{y}_i$). Calculated after constructing a regression model.
> - **Errors**: The natural, unobservable noise assumed to exist in the true population model.

#### How to Check the Assumptions

##### 1. Linearity
Create a scatter plot of predictor $X$ against outcome $Y$.

##### 2. Normality (Quantile-Quantile Plot)
> [!important] Quantile-Quantile (Q-Q) Plot
> The quantile-quantile plot (Q-Q plot) is a graphical tool used to compare two probability distributions by plotting their quantiles against each other. Data professionals often prefer Q-Q plots to histograms to gauge the normality of a distribution because it’s easier to discern whether a plot adheres to a straight line than it is to determine how closely a histogram follows a normal curve.
> 
> **How Q-Q plots work**:
> 1. **Rank-order the residuals**: Sort your $n$ residuals from least to greatest. For each one, calculate what percentage of data falls at or below this rank (empirical quantiles).
> 2. **Compare to a normal distribution**: Divide a standard normal distribution into $n+1$ equal areas. If residuals are normally distributed, empirical quantiles will align closely with theoretical normal z-scores.
> 3. **Construct the plot**: Plot standard normal quantiles along the x-axis and rank-ordered residuals along the y-axis. If standardized, points align along a $45^\circ$ line. Non-linear plots indicate violation of normality.

##### 3. Independence
Validating this assumption is based on understanding data collection (e.g., ensuring lack of time-series autocorrelation or cluster dependencies).

##### 4. Homoscedasticity
Concerns model residuals and can only be evaluated after constructing the model. Plot fitted values vs. residuals:

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig = sns.scatterplot(x=fitted_values, y=residuals)
fig.axhline(0, color='red', linestyle='--')
fig.set_xlabel("Fitted Values")
fig.set_ylabel("Residuals")
plt.title("Homoscedasticity Check: Residuals vs Fitted Values")
plt.show()
```

---

### Interpreting Measures of Uncertainty in Simple Linear Regression
1. **Confidence intervals around beta coefficients**: Plausible range for the true population slope.
2. **P-values for beta coefficients**: Testing the hypotheses:
   - $H_0: \beta_1 = 0$ (No correlation)
   - $H_1: \beta_1 \ne 0$ (Statistically significant relationship)
   - If $p < 0.05$, reject $H_0$.
3. **Confidence band around the regression line**:
   Represents the confidence interval surrounding each point estimate of $y$ across the regression line. The band is always narrowest near the mean of the sample ($\bar{X}$) and widest at the extremities.

![Penguins Regression Confidence Band](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/2_WTLQITTnul8iVyp7qLoQ_e3a434d43a184e51b6ad811332c228f1_penguins_confidence_band.png?expiry=1703808000000&hmac=WrVy9x3NdF02lU0_VzaHddOzRVjUS9VFjt0pXmx_3S8)

---

### Evaluation Metrics for Simple Linear Regression
- **$R^2$ (R-Squared)**: Measures the proportion of variation in the dependent variable ($Y$) explained by the independent variable(s) ($X$).
- **MSE (Mean Squared Error)**: The average of squared differences between predicted and actual values. Penalizes large errors heavily.
- **MAE (Mean Absolute Error)**: The average of absolute differences between predicted and actual values.
- **Other evaluation metrics**:
  - **AIC (Akaike Information Criterion)**
  - **BIC (Bayesian Information Criterion)**
  - **Adjusted $R^2$**: Penalizes model score for each additional predictor variable that does not improve model fit.

---

### Module 3: Multiple Linear Regression

#### Sample Scenarios for Multiple Linear Regression
1. **Selling Graphic Design Services** (Customer satisfaction & retention)
   > [!note] Variables
   > **Potential dependent variables (Y)**: Customer satisfaction, Number of returning customers, Net Promoter Score, Satisfaction with customer service.
   > **Potential independent variables (X)**: Cost of services, Customer service response time, Adding new graphic design packages, Changing page layout.

2. **Running a Restaurant** (Cost control, revenue, customer experience)
   > [!note] Variables
   > **Potential dependent variables (Y)**: Total revenue, Number of reviews online, Number of 5-star reviews online, Number of reservations per week.
   > **Potential independent variables (X)**: Spending on advertising/marketing, Operational costs, Size of menu, Foot traffic, Cancellation of reservations, Business partnerships (delivery apps, farmers' markets).

3. **Agricultural Production** (Yield, revenue, crop sales)
   > [!note] Variables
   > **Potential dependent variables (Y)**: Crop yield, Revenue, Crops sold.
   > **Potential independent variables (X)**: Weather (rainfall, temperature), Nutrients in soil, Historic crop yield, Cost of fertilizer, Cost of fuel/water/energy, Cost of labor, Partnerships with local grocery stores or restaurants.

#### Representing Categorical Variables
When using categorical features to predict a continuous variable:
- **One-Hot Encoding**: Creates binary columns ($0$ or $1$) for each unique category level.
- **Label Encoding**: Converts categories into integer values (best when ordinal order exists).

#### Assumptions of Multiple Linear Regression
1. **Linearity**: Each predictor is linearly correlated to the outcome variable. (Check: Seaborn `pairplot` or `scatterplot`).
2. **Independence**: Each observation is independent. (Check: Examine data collection process).
3. **Normality**: The errors/residuals are normally distributed. (Check: Q-Q plot).
   > [!note] Clarification on Normality
   > It is a common misunderstanding that independent and/or dependent variables must be normally distributed. This is not the case; only the model residuals are assumed to be normal.
4. **Homoscedasticity**: The variation of errors is constant across the model. (Check: Residuals vs. Fitted values plot).
5. **Non-multicollinearity**: No two independent variables are highly correlated with each other.
   - Diagnostic methods:
     - Scatterplot matrix
     - **Variance Inflation Factors (VIF)**
       - [Detecting Multicollinearity Using VIF | STAT 462](https://online.stat.psu.edu/stat462/node/180/)
       - [Multiple Collinearity | Practical Econometrics and Data Science](https://web.vu.lt/mif/a.buteikis/wp-content/uploads/PE_Book/4-5-Multiple-collinearity.html)
   - Remediation: Remove or consolidate collinear independent variables.
   > [!note] Inference vs. Prediction
   > The assumption of no multicollinearity is most important when using your regression model to make **inferences**, because collinearity inflates standard errors of beta estimates. If the primary purpose is purely **prediction**, collinear variables may be tolerated if they improve predictive accuracy.

#### Variance Inflation Factors (VIF)
- Quantifies how correlated each independent variable is with all of the other independent variables.
- Minimum value is $1$; can be infinitely large. The larger the VIF, the higher the collinearity (values exceeding $5$ to $10$ indicate severe collinearity).

#### Variable Selection Methods
- **Forward selection**: Starts with an empty model and iteratively adds variables with the strongest statistical contribution.
- **Backward elimination**: Starts with all variables and iteratively removes the least statistically significant predictor.

#### Bias-Variance Tradeoff
Balancing model complexity to minimize total error: avoiding underfitting (high bias) while preventing overfitting (high variance).

#### Regularized Regression Techniques
1. **Lasso regression ($L_1$)**: Adds an absolute penalty; drives coefficients of non-essential variables to zero, effectively performing feature selection.
2. **Ridge regression ($L_2$)**: Adds a squared penalty; shrinks the impact of least related variables close to zero, but none are completely removed.
3. **Elastic-net regression**: Combines both Lasso ($L_1$) and Ridge ($L_2$) penalties as a hybrid technique.

---

### Module 4: Advanced Hypothesis Testing

#### Analysis of Variance (ANOVA)
**Analysis of variance (ANOVA)** is a group of statistical techniques that test the difference of means between three or more groups (an extension of t-tests):
- **One-way ANOVA**: Compares the means of one continuous dependent variable across three or more groups of a single categorical variable.
- **Two-way ANOVA**: Compares the means of one continuous dependent variable across three or more groups of two categorical variables (evaluates main effects and interaction effects).

#### Post Hoc Tests
- **Tukey's HSD (Honestly Significant Difference) Test**: Conducted after a statistically significant ANOVA test to establish which specific pairs of group means are significantly different while controlling the overall error rate.

---

### Module 5: Logistic Regression
Logistic regression uses the logistic/sigmoid function to model the probability of categorical/binary outcomes.

---

## Course 6: Nuts and Bolts of Machine Learning

### Module 1: The Different Types of Machine Learning
What you'll learn:
- Different types of machine learning
- How PACE applies to machine learning
- How exploratory data analysis (EDA) impacts machine learning
- Feature engineering
- Selecting proper models and metrics
- Python libraries and packages

#### Logistic vs. Linear Regression
- **Logistic regression** (sigmoid function) is suited for datasets with distinct categories (classification).
- **Linear regression** is effective for datasets where relationships can be represented with a straight continuous line.

#### Regression in Machine Learning
- Regression principles form the foundation for many machine learning models.
- Models assist in automated decision-making through systematic data analysis.

#### Types of Machine Learning
- **Supervised Learning**: Involves training algorithms with labeled datasets to classify or predict outcomes (used most frequently in industry).
- **Unsupervised Learning**: Involves analyzing and clustering unlabeled datasets without pre-determined answers, allowing the model to reveal latent patterns.
- **Reinforcement Learning**: Used in robotics and control systems; involves rewarding or penalizing an agent's actions based on outcome feedback.
- **Deep Learning**: Consists of layers of interconnected artificial nodes that process and transmit signals.

#### Key Machine Learning Concepts
- **Artificial Intelligence (AI)**: Encompasses all types of machine learning.
- **Data Quality is Crucial**: A small amount of diverse, representative data is often more valuable than large amounts of biased data.
- Knowing whether your features are **continuous or fixed/categorical** is essential to choosing the correct model architecture and evaluation metric:

![[_drafts/_attachments/image_1720276092623_0.png]]

#### Recommendation Systems
Recommendation systems are typically unsupervised ML algorithms:
- **Content-based filtering**: Recommends items by comparing attributes of content against other related content.
- **Collaborative filtering**: Predicts a user's preferences based on the historical preferences and behaviors of similar users.
- Reference: [[Case study: The Woobles - The power of recommendation systems to drive sales]]

#### Ethical Machine Learning & Bias
Recommendation algorithms face challenges like **popularity bias**, where popular items are overly recommended at the expense of less-known alternatives. As machine learning becomes ubiquitous, ensuring fairness and minimizing unintended harm is vital:
- Bias is often unintentional and stems from historical human prejudice.
- Facial recognition models trained on non-diverse datasets perform poorly on underrepresented demographics.
- Recognize and mitigate bias to avoid adverse downstream impact.

![[_drafts/_attachments/image_1720277950338_0.png|800]]

#### Programming & Professional Resources
- **Technical problem solving**:
  1. StackOverflow
  2. Official documentation
  3. Kaggle
- **Workplace collaboration**:
  > [!note] Interview Perspective
  > In interview settings, inquire about team structures: What other teams will I work with? What resources exist when challenges arise? Data work is highly collaborative.
- **Community connection**:
  - Twitter / X
  - Reddit forums
  - Engineering blogs
  - LinkedIn
  - Open Data Science Conference (ODSC)

---

### Module 2: Workflow for Building Complex Models

#### The PACE Workflow in Machine Learning
![[_drafts/_attachments/image_1722150466224_0.png|419]]

##### 1. Plan
The Plan stage is where you first **start thinking about what the problem actually is, and what needs to be done to find a solution.**
1. **Identify the business need**: Informs what the model needs to produce. The desired result indicates what model type is required and what training data is needed.
2. **Choose the most appropriate machine learning model**: Use business context and constraints to determine candidate algorithms.
3. **Figure out necessary tooling**: Select frameworks and hardware infrastructure.

##### 2. Analyze
The main focus is to **develop a deeper understanding of the data**, keeping in mind what the model needs to predict.
1. Get a deeper understanding of the data.
2. Analyze predictor and response variables.
3. Transform predictor variables into the format needed (See [[#Feature Engineering]]).

##### 3. Construct
Build baseline models, engineer features, tune hyperparameters, and validate models against benchmark datasets.

##### 4. Execute
Synthesize model findings, interpret feature importance, test on holdout data, and present deliverables to stakeholders.

---

### Feature Engineering
**Feature engineering** is the process of using practical, statistical, and data science knowledge to select, transform, or extract characteristics, properties, and attributes from raw data.

The **three general categories of feature engineering**:
1. **Feature selection**: The goal is to **==select the features in the data that contribute the most to predicting your response variable==** (dropping features that do not aid prediction).
   - What to remove:
     - Redundant features
     - Irrelevant features
     - Features highly correlated with each other
   - Methods: Ranking feature importances (e.g., top $a\%$ of features or those accounting for $\ge b\%$ of predictive signal).
2. **Feature transformation**: Modifying existing features in a way that improves accuracy when training the model:
   - **Log normalization**: Converts skewed data following a log-normal distribution into a normal distribution.
   - **Scaling**: Adjusts feature value ranges so large magnitude numbers do not overpower smaller variables:
     - **Normalization (MinMaxScaler)**: Reassigns values to fall within $[0, 1]$.
     - **Standardization**: Centers features to $\mu = 0, \sigma = 1$.
   - **Encoding**: Converts categorical data into numerical representations.
3. **Feature extraction**: Taking multiple features to create a new derived feature that enhances model signal.

> [!important] Performance Impact
> ==Feature engineering techniques are designed to improve your model's performance.== While algorithmic tuning helps, the most sizable performance increases typically come from engineering variables into formats best suited for the model.

---

### Handling Class Imbalance
A **class imbalance** occurs when a dataset's target variable contains significantly more instances of one outcome (majority class) than another (minority class).

#### Techniques for Dealing with Imbalanced Datasets
1. **Upsampling**: Increasing the number of observations in the minority class (best for smaller datasets).
2. **Downsampling**: Removing observations from the majority class (best for large datasets). Random removal works very well in most cases.

#### When NOT to Rebalance
- A moderate imbalance ($< 20\%$) rarely requires rebalancing. Extreme imbalances ($< 1\%$) are standard candidates.
- If the model trains well without rebalancing, rebalancing may be unnecessary.
- If you need calibrated output class probabilities for downstream financial or business logic, avoid rebalancing as it alters baseline probabilities in the source data.

#### References on Class Imbalance
- [Over-sampling methods | imbalanced-learn](https://imbalanced-learn.org/stable/references/over_sampling.html)
- [Under-sampling methods | imbalanced-learn](https://imbalanced-learn.org/stable/references/under_sampling.html)

#### Customer Churn
**Customer churn** is a business metric describing the rate at which customers stop using a product or service, or stop doing business with a company altogether.

---

### Module 3: Unsupervised Learning Techniques

#### K-Means & K-Means++
- **K-Means**: Clusters data into $k$ groups by minimizing within-cluster variance.
- **K-Means++**: Improves centroid initialization by selecting initial centroids pseudo-randomly based on distance probabilities. The probability of choosing a point as a centroid increases the farther it is from existing centroids, preventing centroids from clustering tightly together and avoiding local minima.

#### DBSCAN
**DBSCAN** stands for Density-Based Spatial Clustering of Applications with Noise. Instead of minimizing variance, DBSCAN searches data space for continuous regions of high density.
- **Hyperparameters**:
  - `epsilon` ($\epsilon$): The search radius around each point.
  - `min_samples`: The number of samples within the $\epsilon$-neighborhood required for a point to be classified as a core point.

#### Other Clustering Algorithms
![[assets/image_1724067988320_0.png]]

#### Metrics for Unsupervised Models

##### 1. Inertia
Measures the sum of squared distances between points and their closest centroid:

![[_drafts/_attachments/image_1724068090290_0.png]]

- Lower inertia indicates tighter clusters.
- Use the **Elbow Method** to select optimal $k$ by finding the point of sharpest decline.

##### 2. Silhouette Score
Measures how close points are to their own cluster relative to points in neighboring clusters:

![[_drafts/_attachments/image_1724068259876_0.png]]

- Coefficients range between $-1$ and $+1$:
  - $+1$: Point is compact within its cluster and well separated from others.
  - $0$: Point lies on the boundary between clusters.
  - $-1$: Point is probably assigned to the wrong cluster.
- The **silhouette score** is the mean silhouette coefficient across all observations. Higher scores indicate superior cluster separation.

---

### Module 4: Tree-Based Supervised Learning

#### Decision Trees
A flowchart-like structure using branching decision rules to predict outcomes or calculate probabilities:
- **Nodes**: Groups of samples.
  - **Root node**: The very first node where data splits based on a chosen feature.
  - **Decision nodes**: Intermediate splits chosen to minimize class **impurity**.
  - **Leaf nodes**: Terminal prediction endpoints.
- **Impurity**: The degree of mixture with respect to class. A pure node contains only samples from a single class.
- **Splitting metrics**: Gini impurity, Entropy, Information Gain, Log Loss.

#### Hyperparameters for Decision Trees
1. `max_depth`: The maximum distance (in levels) from root node to furthest leaf node.
2. `min_samples_split`: The minimum number of samples a node must contain before splitting.
3. `min_samples_leaf`: The minimum number of samples each child node must contain after a split.

#### Gini Impurity
![[_drafts/_attachments/image_1724123766347_0.png]]

#### Advantages and Disadvantages of Decision Trees
- **Advantages**:
  - Require minimal data preprocessing.
  - Work natively with continuous, categorical, and discrete variables.
  - Do not require normalization or feature scaling.
  - Decision paths are fully transparent and explainable.
  - Robust against extreme univariate outliers.
- **Disadvantages**:
  - Computationally expensive relative to simpler algorithms.
  - High variance: minor changes in data can lead to radically different tree structures.

#### Model Overfitting vs. Underfitting
- **Overfitting**: Occurs when a model learns training data idiosyncrasies and noise so closely that it fails to generalize to unseen test data.
- **Underfitting**: Occurs when a model fails to capture underlying patterns in training data, performing poorly on both training and test data.
- The optimal model captures intrinsic data relationships while ignoring random noise.

#### Ensemble Learning & Bagging
- **Ensemble learning**: Building multiple models and aggregating their predictions.
- **Bagging (Bootstrap Aggregating)**:
  - **Bootstrapping**: Sampling observations with replacement. When sampling $N$ observations from a dataset of size $N$, on average $\approx 63.2\%$ of original observations appear in each sample.
  - **Aggregating**: Combining predictions across all bootstrap estimators.
- **Why use bagging**:
  1. **Reduces variance**: Aggregating base model predictions dampens individual model variance.
  2. **Fast**: Model training can proceed in parallel across CPU cores and distributed nodes.
  3. **Good for big data**: Base learners can be trained on fractions of the data without loading entire datasets into memory simultaneously.

#### Boosting
An ensemble technique where base learners are trained sequentially, each successive estimator focusing on correcting the errors of preceding models.

---

### Module 5: End-of-Course Project

---

## Quick Reference Index

### Core Frameworks & Workflows
- [[#The PACE Framework]]
- [[#The PACE Workflow in Machine Learning]]
- [[#How the PACE Framework Intersects with EDA]]
- [[#Sampling Process Steps in Sampling]]
- [[#Steps for Performing a Hypothesis Test]]
- [[#Assumptions of Linear Regression L I N E]]
- [[#Assumptions of Multiple Linear Regression]]

### Statistics & Probability
- [[#Module 1 Intro to Statistics]]
- [[#A B Testing]]
- [[#Basic Rules of Probability]]
- [[#Discrete Probability Distributions]]
- [[#Continuous Probability Distributions]]
- [[#Normal Gaussian Distribution]]
- [[#Module 3 Sampling]]
- [[#Central Limit Theorem CLT]]
- [[#Module 5 Intro to Hypothesis Testing]]
- [[#Types of Errors in Hypothesis Testing]]
- [[#One Sample vs Two Sample Test]]

### Regression & Modeling
- [[#Simple Linear Regression]]
- [[#Ordinary Least Squares OLS]]
- [[#Interpreting Measures of Uncertainty in Simple Linear Regression]]
- [[#Evaluation Metrics for Simple Linear Regression]]
- [[#Multiple Linear Regression]]
- [[#Variance Inflation Factors VIF]]
- [[#Regularized Regression Techniques]]
- [[#Analysis of Variance ANOVA]]

### Machine Learning
- [[#Types of Machine Learning]]
- [[#Recommendation Systems]]
- [[#Ethical Machine Learning Bias]]
- [[#Feature Engineering]]
- [[#Handling Class Imbalance]]
- [[#K-Means K-Means]]
- [[#DBSCAN]]
- [[#Metrics for Unsupervised Models]]
- [[#Decision Trees]]
- [[#Ensemble Learning Bagging]]

### Professional Skills & Communication
- [[#Seven Tips for Effective Communication]]
- [[#How to Make a Project Proposal]]
- [[#How to Make an Executive Summary]]
- [[#Data Science and Storytelling]]
- [[#Possible Interview Questions]]
