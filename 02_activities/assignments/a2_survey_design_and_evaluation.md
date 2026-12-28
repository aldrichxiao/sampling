# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The survey measures how satisfied entry- and lower-level employees are with their jobs, how likely they are to look for work elsewhere, and which aspects of the job—such as pay, workload, manager support, career growth. HR will use the results to compare departments and tenure groups and to prioritize the changes most likely to improve satisfaction and reduce turnover. Because the survey focuses on current employees, it captures intent to leave, complementing exit interviews with former staff.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: all regular (permanent) employees of the company, full-time or part-time,
who hold an entry- or lower-level position on the reference date (the day the frame is pulled).
"Entry- or lower-level" means non-managerial job levels 1 to 3 in the company's job structure.
Interns, co-op students, and contractors are excluded because their contracts end on a fixed
date, so their departures are not the turnover the company is worried about.

Sampling frame: the list of active employees in the HR information system (for example,
Workday) on the reference date, filtered to regular employees in job levels 1 to 3. Each record
is one employee and holds the employee ID, work email, department, job level, and hire date.
Coverage is close to complete because payroll runs from the same system. The small gaps are new
hires not yet entered (undercoverage) and people who have left but are still listed as active
(overcoverage). People who leave after the reference date are still in the target population,
so if they cannot be reached they count as nonresponse.

Sampling units: individual employees. The frame lists people one by one, so there is no need to
sample groups first.

Observational units: individual employees, the same as the sampling units. Each sampled
employee answers about their own job.

Sampling strategy: stratified random sampling, which is a probability sample.
- Strata: department (Engineering, Product, Sales, Customer Support, and so on) crossed with
  tenure (less than 1 year, 1 to less than 3 years, 3 years or more). Every employee is in
  exactly one stratum.
- Selection: a simple random sample without replacement in each stratum, drawn from the frame
  with a random number generator and a recorded seed so the draw can be reproduced.
- Allocation: the same number of invitations for each department (about 150), split across its
  tenure strata in proportion to their size. If about 65% respond, this gives about 100
  responses per department, enough to estimate a percentage to within about 10 points at 95%
  confidence even in the worst case (a percentage near 50%). A department with fewer than 150
  eligible employees is surveyed in full.
- Weights: selection probabilities differ by department, so each sampled employee gets the
  sampling weight N_h / n_h (employees in the stratum divided by employees sampled from it).
  To adjust for nonresponse, each respondent's weight is raised to N_h / r_h, where r_h is the
  number of respondents in the stratum. All estimates use these weights.

Why this strategy fits the purpose:
- The company needs results for every department, because turnover is high "across many of its
  departments." Stratifying by department guarantees a sample from each one, and equal
  allocation gives every department's estimate similar precision. A simple random sample of the
  same size could leave a small department with only a handful of respondents.
- Satisfaction and reasons for leaving probably differ between departments and between new and
  longer-serving employees, and are more alike within those groups. Stratifying by tenure
  inside each department lowers the variance of that department's estimate. Equal allocation
  across departments makes the weights unequal, so company-wide estimates are less precise than
  under proportional allocation. That trade-off is accepted because comparing departments is
  the main purpose.
- The frame already has department and hire date for everyone, so stratifying costs nothing
  extra. The same variables are known for nonrespondents, so the strata also serve as weighting
  classes to adjust for nonresponse. That adjustment assumes nonrespondents would answer like
  respondents in the same stratum, so it reduces nonresponse bias but cannot remove it.
- Cluster sampling (sampling whole teams) is not needed. It helps when there is no list of
  individuals or when travel is costly, but here there is a full list and the survey is sent by
  email. Teammates share a manager and a workload, so their answers are alike and a cluster
  sample would be less precise. Surveying whole teams also makes it easier to guess who said
  what.
- A census is possible because email is cheap, but about 150 invitations per department already
  give enough precision, so inviting everyone would add respondent burden for little gain. A
  link posted for anyone to fill in (a convenience sample) is ruled out because the people who
  volunteer are likely the most or least happy, which is selection bias.

Survey mode and nonresponse: a web questionnaire of about 5 minutes, sent to each sampled
employee's work email and open for two weeks, with two reminders to nonrespondents. Every
employee has a work email, so the mode covers the whole target population. An outside survey
firm runs it, so answers are confidential but not anonymous: the firm knows who gave which
answers, but HR and managers never see individual answers. Results are reported only for groups
of at least 10 respondents, and written answers are reported as coded themes, not word for
word. This matters because intention to leave is a sensitive topic: employees who fear being
identified may skip the survey (nonresponse) or give safe answers (measurement error).

Limitation: employees who already left are not in the target population, so the survey may
understate the problems that drove actual departures.

```

Your 5-10 question survey:
```
[Company] is asking a sample of employees what working here is like
and what it should change. This survey is voluntary and takes about 5 minutes. It is run by
[survey firm], an independent company. [Survey firm] adds your department, job level, and
length of service from company records, so the survey does not ask for them. Your manager and
HR will never see your individual answers, and results are reported only for groups of 10 or
more people. You may skip any question.

1. Overall, how satisfied or dissatisfied are you with your job at [Company]?
   ( ) Very dissatisfied
   ( ) Somewhat dissatisfied
   ( ) Neither satisfied nor dissatisfied
   ( ) Somewhat satisfied
   ( ) Very satisfied

2. How satisfied or dissatisfied are you with each of the following? (One answer per row, on
   the same five-point scale as question 1. Rows appear in random order.)
   a. Your total pay (salary or wages, plus any commission, bonus, or stock)
   b. Your benefits (for example, health coverage and paid time off)
   c. The amount of work you are expected to do
   d. The flexibility of your work schedule
   e. The amount of remote work your job allows
   f. The support you get from your direct manager
   g. Your opportunities for promotion
   h. Your opportunities to learn new skills

3. How does working at [Company] compare with what you expected when you were hired?
   ( ) Much worse than I expected
   ( ) Somewhat worse than I expected
   ( ) About what I expected
   ( ) Somewhat better than I expected
   ( ) Much better than I expected

4. Over the past 4 weeks, about how many hours did you work beyond your regular hours in a
   typical week? Count all extra time, paid or unpaid.
   ( ) None
   ( ) 1 to 4
   ( ) 5 to 9
   ( ) 10 to 19
   ( ) 20 or more

5. How clear or unclear are the requirements for promotion to the next job level?
   ( ) Very unclear
   ( ) Somewhat unclear
   ( ) Neither clear nor unclear
   ( ) Somewhat clear
   ( ) Very clear

6. In the past 6 months, how many times has your direct manager (current or previous) had a
   one-on-one conversation with you about your career goals? (If you joined less than 6 months
   ago, count from your start date.)
   ( ) Never
   ( ) Once
   ( ) 2 or 3 times
   ( ) 4 or more times

7. How likely or unlikely is it that you will actively look for a job at another company in
   the next 6 months?
   ( ) Very unlikely
   ( ) Somewhat unlikely
   ( ) Neither likely nor unlikely
   ( ) Somewhat likely
   ( ) Very likely
   ( ) Prefer not to say

8. If you were to leave [Company] in the next 6 months, which ONE of the following would be
   the main reason? (Options appear in random order, except the last two.)
   ( ) Pay
   ( ) Benefits
   ( ) Workload
   ( ) Lack of career growth
   ( ) My direct manager
   ( ) Team or company culture
   ( ) Lack of flexibility in schedule or location
   ( ) A reason not related to my job (for example, moving, school, or family)
   ( ) Other (please specify): ______

9. Which ONE of the following changes would do the most to improve your satisfaction with
   working at [Company]? (Options appear in random order, except the last two.)
   ( ) Higher pay
   ( ) Better benefits
   ( ) A lighter workload
   ( ) More opportunities for promotion
   ( ) More training and learning opportunities
   ( ) More flexibility in schedule or location
   ( ) More support from my direct manager
   ( ) Other (please specify): ______
   ( ) No change is needed

10. What else, if anything, could [Company] do that would make you more likely to stay?
    (Open text.)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type
   A probability sample with a cross-sectional design: each cycle draws a new sample and nobody
   is followed over time. The design is stratified and has two stages.
   - Strata: the ten provinces are divided into 27 geographic strata. Many census metropolitan
     areas (CMAs), such as Toronto, Montreal, and Vancouver, are each their own stratum. The
     remaining CMAs in Quebec, Ontario, and British Columbia form three more, and the non-CMA
     areas of the ten provinces form ten more.
   - Stage 1: the sampling units are groups of telephone numbers that belong to one address,
     which in practice means households.
   - Stage 2: one eligible person aged 15 or older is randomly selected in each household.
   - Allocation: each stratum got a minimum sample size, set province by province, so that
     certain stratum-level estimates would be precise enough. The rest of the sample was
     allocated across the strata to balance national and stratum-level precision.
   - Rejective sampling: volunteers may be hard to reach, so every respondent who was a
     volunteer did the long interview, while non-volunteers were randomly split into a
     long-interview group and a short-interview group.

2. Sample size
   - Field sample: about 50,000 units (groups of telephone numbers).
   - Invitations: about 40,000 letters inviting households to the electronic questionnaire.
   - Expected: 24,000 completed questionnaires.

3. Target population
   All persons aged 15 and older living in the ten provinces of Canada, excluding full-time
   residents of institutions (people living in one for more than six months). Residents of
   Yukon, the Northwest Territories, and Nunavut are not part of the target population.

4. Sampling frame
   A frame that combines landline and cellular telephone numbers, taken from the Census and
   various administrative sources, with Statistics Canada's dwelling frame. Each record is a
   group of one or more telephone numbers linked to the same address, or a single telephone
   number when no address could be matched.

5. Survey mode(s)
   Two modes: a self-completed electronic questionnaire (online) and computer-assisted
   telephone interviewing (CATI). Selected households got a letter inviting them to the
   electronic questionnaire. Respondents chose English or French, proxy answers
   were not allowed, and participation was voluntary. The questionnaire took about 44 minutes
   on average.

6. Timeline
   - Data collection: September 4 to December 28, 2018.
   - Reference period: the 12 months before the interview date.
   - Frequency: every five years, collected from September to December.
   
7. Response rate
   The overall response rate was 41.9%. The record does not say how the rate was calculated
   and gives no breakdown by stage or mode. Nonresponse happened at two stages: the household
   and the selected person.

8. Weights
   The microdata file has one person weight, WGHT_PER. A respondent's weight is the number of
   people in the target population that the respondent represents, and it is used for every
   person-level estimate. To build it, Statistics Canada:
   - adjusted the weights for nonresponse, and for 2018 added an adjustment that models
     nonresponse with characteristics of the nonresponding households taken from administrative
     sources, such as income and household composition;
   - multiplied the weight of non-volunteers who were not "rejected" by a factor, to make up
     for the non-volunteers who were (as I read it, those sent to the short interview);
   - adjusted the weights so the weighted income distribution matched the 2017 CIS distribution
     by province (CIS is the record's abbreviation; I read it as the Canadian Income Survey);
   - adjusted the weights to independent population estimates for age-sex groups by province.
   Bootstrap weights were also created, for design-based variance estimation.

9. Data processing
   - Capture: the CATI program accepted only a valid range of codes for each question and
     followed the flow of the questionnaire automatically. Interviewers resolved errors with
     the respondent or forwarded the case to head office.
   - Head office repeated the CATI checks and ran more detailed edits, using the SSPE, a set
     of generalized processing steps and utilities.
   - Record linkage: the survey did not ask about personal income, because income questions
     get high nonresponse and rough answers. Respondents were told about the linkage before
     and during the survey and could object. For those who did not object, answers were
     linked to their personal tax records (T1, T1FF, or T4) and to the tax records of all
     household members.
   - Validation: before release, statisticians checked changes over time, cross-tabulations,
     and agreement with similar data sources.
   - Disclosure control: by law, Statistics Canada cannot release anything that could identify
     a person unless the respondent consents or the Statistics Act permits it.

10. Cleaning, imputation, etc
   - Editing: automatic and manual edits at several stages, at both the macro and micro level.
     They included family edits (family relationships), consistency edits (for example, age
     against birth date), and flow edits (whether the respondent followed the correct path,
     with off-path answers fixed).
   - Imputation method: imputation filled item and partial nonresponse (unit nonresponse was
     handled by the weights, item 8). Except in a few cases, imputed values came from donor
     records. A score function compares each record that has missing values (the recipient)
     with the donor records. A donor's score rises with each characteristic it shares with
     the recipient, and the donor with the highest score (the "nearest" donor) supplies the
     missing values. Ties are broken at random, and the imputed value must still pass the
     edits. Where donor imputation could not be used, mean imputation among a pool of donors
     was used.
   - Imputation ran in nine steps: (1) personal and family income, (2 to 4) formal volunteering
     variables, (5 and 6) informal volunteering variables, and (7 to 9) donation variables and
     solicitation methods.

11. Sources of error
   The first bullet is sampling error; the other four are non-sampling errors.
   - Sampling error: the estimates come from a sample, so they vary from sample to sample.
     Statistics Canada measures this with the bootstrap method, flags estimates with high
     sampling variability, and highlights only subgroup differences significant at the 95%
     level.
   - Coverage error: households without a telephone, or with telephone service the frame does
     not cover, are in the target population but could not be sampled. The weights were
     adjusted so the estimates still represent them, and Statistics Canada expects the bias to
     be small because the excluded group is small. Coverage is better than under random digit
     dialing, but over- and under-coverage may remain.
   - Nonresponse error: The weight adjustments reduce nonresponse bias but cannot remove it 
     if nonrespondents differ from respondents in ways the adjustments miss.
   - Measurement (response) error: the record lists response errors without measuring them,
     and says the questionnaire went through qualitative testing.
   - Processing error: the record lists processing errors without detail. Examples would be
     mistakes in data capture, editing, record linkage, or imputation.
   To limit response and processing errors, Statistics Canada cites a well-tested
   questionnaire, a proven methodology, specialized interviewers, and strict quality control.

12. Limitations, known biases, etc
   - Not comparable with earlier cycles. It might not be appropriate to
     compare 2018 results with previous cycles because of changes to the survey. It reports
     that 2018 offered an Internet option for the first time.
   - Low response rate (41.9%), which leaves room for nonresponse bias. The record
     does not give the size or direction of the bias. My own reasoning: people who give or
     volunteer may be more willing to answer a survey on the topic, which would push the
     estimated rates up.
   - Excluded groups: the three territories and full-time residents of institutions are
     outside the target population, so the results do not describe them.

13. Links: 
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
https://www150.statcan.gc.ca/n1/pub/75-006-x/2021001/article/00002-eng.htm
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 13 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
