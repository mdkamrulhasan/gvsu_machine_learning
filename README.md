# CIS 678: Machine Learning

**Winter 2027**
**College of Computing**
**Grand Valley State University**

This repository is the home page for CIS 678. It collects the lecture slides, Jupyter notebooks, and datasets used in
the course, organized so that materials are easy to find. Materials from earlier semesters are kept in the
[Past Semesters Archive](#past-semesters-archive).

> **Note:** CIS 678 is next offered in **Winter 2027** (classes begin the week of Jan. 11, 2027). The schedule below is
> tentative: it is based on the Winter 2026 offering, with content posted in two-week modules and a new semester
> project, and will be updated when the Winter 2027 syllabus is released.
> Blackboard remains the official channel for announcements, due dates, submissions, and grades.

---

## Introduction

Machine learning is the study of computer programs that improve their performance with experience. Instead of
following hand-written rules, a learning program builds a model from data and uses it to make predictions or
decisions about data it has not seen before. The same ideas now power spam filters, medical image analysis, product
recommendations, speech recognition, and the large language models behind generative AI.

This course gives a broad, hands-on introduction to the field. It starts from the mathematical foundations (linear
algebra, probability, and the link between least squares and maximum likelihood), then covers supervised learning
(regression and classification), unsupervised learning (clustering and dimensionality reduction), and deep learning
(feed-forward, convolutional, and recurrent neural networks), and closes with sequence modeling, generative AI, and
reinforcement learning. Throughout, students implement, evaluate, and compare models in Python on real data, with an
emphasis on choosing the right model and judging it honestly.

```mermaid
flowchart LR
    A[("Data")] --> B["Features<br/>scaling, encoding"]
    B --> C["Model<br/>regression, trees,<br/>neural networks"]
    C --> D["Training<br/>minimize loss,<br/>maximize likelihood"]
    D --> E["Evaluation<br/>cross-validation, metrics"]
    E --> F(["Predictions on<br/>unseen data"])
    E -. "tune hyperparameters,<br/>choose another model" .-> C
```

---

## Quick Links

- [Tentative Course Schedule (Winter 2027)](#tentative-course-schedule-winter-2027) · [Biweekly Updates](#biweekly-updates-winter-2027)
- [Assessment](#assessment) · [Semester Project](#semester-project) · [Recommended References](#recommended-references)
- [Past Semesters Archive](#past-semesters-archive)

---

## Instructor

**Dr. Kamrul Hasan**
College of Computing
Grand Valley State University
Email: hasanka@gvsu.edu

**Office Hours:** Online / MAK D-2-216, by appointment
**Meeting Times (Winter 2027):** To be announced

---

## Course Description

Broad introduction to machine learning computer programs that improve their performance with experience. Topics
include decision trees, neural networks, statistical methods, genetic algorithms, Bayesian learning methods,
explanation-based goal regression, reinforcement learning, and learning frameworks. Includes an applied machine
learning component that provides exposure to established algorithms and machine learning programs.

**Prerequisite:** Admission to a College of Computing graduate program.

---

## Course Learning Outcomes

By the end of this course, students should be able to:

- Explain the general idea of machine learning and connect it to practical applications.
- Apply standard supervised and unsupervised machine learning techniques.
- Identify and build models using appropriate techniques, including deep learning, generative AI, and reinforcement
  learning.
- Evaluate models for their effectiveness and appropriateness.
- Use current machine learning development tools and techniques in their projects.
- Communicate findings using effective visualization and documentation.

---

## Tentative Course Schedule (Winter 2027)

The course runs in seven two-week **modules**, followed by exam week. Each module's materials are posted together at
its start (see [Biweekly Updates](#biweekly-updates-winter-2027)), and each module ends with an assessment or a
semester-project milestone.

> **Note:** This schedule carries the Winter 2026 topics forward to Winter 2027 dates. Spring break is shown in the
> same position as in Winter 2026 and will be confirmed against the GVSU academic calendar. The schedule is subject to
> change.

| Module | Week | Week of | Topic | Assessments and project |
|---|---|---|---|---|
| 1. Foundations | 1 | Jan. 11 | Course introduction; math and probability basics | |
| | 2 | Jan. 18 | General idea of ML: polynomial curve fitting; least squares and maximum likelihood | Assignment 1 released |
| 2. Supervised learning | 3 | Jan. 25 | Regression models | Project guidelines released |
| | 4 | Feb. 1 | Classification models; model selection and hyperparameter optimization | Assignment 1 due |
| 3. Unsupervised learning | 5 | Feb. 8 | Clustering | Quiz 1; Assignment 2 released; project teams formed |
| | 6 | Feb. 15 | Curse of dimensionality; linear dimensionality reduction (PCA) | Project check-in 1 (proposal) |
| 4. Neural networks | 7 | Feb. 22 | Feed-forward neural networks | Assignment 2 due |
| | 8 | Mar. 1 | Feed-forward neural networks (cont.) | Midterm exam; Assignment 3 released |
| — | — | Mar. 8 | *Spring break (to be confirmed)* | |
| 5. Deep architectures | 9 | Mar. 15 | Convolutional neural networks | Project check-in 2 (classical baselines) |
| | 10 | Mar. 22 | Nonlinear dimensionality reduction (autoencoders, RBMs) | Assignment 3 due; Quiz 2 |
| 6. Sequences and generative AI | 11 | Mar. 29 | Time-series and sequence modeling: ARIMA, recurrent neural networks | |
| | 12 | Apr. 5 | Special topics: transformers, generative AI | Project check-in 3 (deep models) |
| 7. Reinforcement learning and wrap-up | 13 | Apr. 12 | Reinforcement learning; course review | |
| | 14 | Apr. 19 | Project presentations | Final presentations |
| Exam week | 15 | Apr. 26 | Final exam | Final exam; project report and code due |

---

## Assessment

| Component | Weight |
|---|---|
| Assignments (three) and quizzes (two) | 40% |
| Midterm exam | 15% |
| Semester project (proposal, check-ins, presentation, report) | 20% |
| Final exam | 25% |

> **Note:** Weights are planned for Winter 2027 and will be confirmed in the syllabus.

---

## Semester Project

Students work in teams of at most two (formed within each section) on a real-world problem chosen from a list of
public benchmarks and past Kaggle competitions (medical and satellite images, audio, text, DNA sequences, retail
time series). The project grows with the course and is assessed in stages, one milestone per module.

Each project is expected to:

- Climb a model ladder on one fixed evaluation protocol: trivial baseline, simple models, tuned classical models,
  a feed-forward neural network, a first deep model, and then a performance push (transfer learning,
  augmentation, regularization, ensembling), one logged change at a time.
- Validate correctly (cross-validation; sequential cross-validation for time-ordered data).
- Track every run in an experiment log, and report a leaderboard, a progress chart, and an ablation table.
- Analyze errors and explain what the models get wrong and why.
- Deliver reproducible code (a notebook or repository) and document any use of generative AI.

| Milestone | Due |
|---|---|
| Guidelines released | Week 3 |
| Teams formed | Week 5 |
| Check-in 1: proposal | Week 6 |
| Check-in 2: classical baselines (Rungs 0–3, through the MLP) | Week 9 |
| Check-in 3: deep models and first improvements | Week 12 |
| Final presentations | Week 14 |
| Report and code | Exam week |

Project guidelines, team lists, and document and presentation templates will be linked here when they are released.

---

## Repository Organization

```text
├── presentation/
│   ├── winter-2026/
│   │   ├── cis-678-01/      # Winter 2026 slides, Section 01
│   │   └── cis-678-02/      # Winter 2026 slides, Section 02
│   ├── fall-2025/           # Slides from earlier semesters
│   ├── winter-2025/         #   (see Past Semesters Archive)
│   └── fall-2024/
├── notebooks/               # Jupyter notebooks for lectures, demos, and assignment starter code
├── data/                    # Datasets used in notebooks and assignments
└── README.md                # Course home page (this file)
```

Slide files are numbered `<week>.<part>_<topic>`, so `5.2.2_Logistic_Regression` is Week 5, part 2.2. A Winter 2027
folder will be added when the semester begins.

---

## Biweekly Updates (Winter 2027)

Course content is posted one module (two weeks) at a time, at the start of each module; the newest module is listed
first. Materials will appear here from the week of Jan. 11, 2027. Until then, the
[Winter 2026 slides](#past-semesters-archive) show what the course covered most recently.

---

## Past Semesters Archive

Lecture slides from earlier offerings of CIS 678 are kept by semester. Topics and ordering changed over time, so these
are useful for review and alternative explanations. Click a semester to expand it.

<details>
<summary><strong>Winter 2026 – Section 01</strong> — <a href="presentation/winter-2026/cis-678-01/"><code>presentation/winter-2026/cis-678-01/</code></a></summary>

| Week | Slides |
|---|---|
| 1 | [1.1.1 Course introduction](presentation/winter-2026/cis-678-01/1.1.1_Course_introduction.pptx.pdf)<br>[1.1.2 Course introduction: Machine Learning](presentation/winter-2026/cis-678-01/1.1.2_Course_introduction_ML.pptx.pdf)<br>[1.2.1 Math: Linear Algebra – Distance metrics](presentation/winter-2026/cis-678-01/1.2.1_Math_Linear_Algebra-Distance-metrics.pptx.pdf)<br>[1.2.2 Math: Linear Algebra – Vector space](presentation/winter-2026/cis-678-01/1.2.2_Math_Linear_Algebra-Vector-space.pptx.pdf) |
| 2 | [2.1.1 Feature encoding](presentation/winter-2026/cis-678-01/2.1.1_Features_encoding-publish.pptx.pdf)<br>[2.1.1 Math: Probability Theory part 1](presentation/winter-2026/cis-678-01/2.1.1_Math_Probability_Theory_part_1.pptx.pdf)<br>[2.1.2 Feature scaling](presentation/winter-2026/cis-678-01/2.1.2_Feature_scaling.pptx.pdf)<br>[2.1.2 Math: Probability Theory part 2](presentation/winter-2026/cis-678-01/2.1.2_Math_Probability_Theory_part_2_pub.pptx.pdf)<br>[2.1.3 Math: Probability Theory part 3](presentation/winter-2026/cis-678-01/2.1.3_Math_Probability_Theory_part_3.pptx.pdf)<br>[2.2.2 Linear Regression part 1](presentation/winter-2026/cis-678-01/2.2.2_ML_Linear-Regression-part-1.pptx.pdf)<br>[2.2.2 Linear Regression part 2](presentation/winter-2026/cis-678-01/2.2.2_ML_Linear-Regression-part-2.pptx.pdf)<br>[2.2.2 Linear Regression part 3](presentation/winter-2026/cis-678-01/2.2.2_ML_Linear-Regression-part-3.pptx.pdf) |
| 3 | [3.1.1 Model Selection & Cross-Validation](presentation/winter-2026/cis-678-01/3.1.1_Model_Selection_CV.pptx.pdf)<br>[3.1.2 Feature scaling](presentation/winter-2026/cis-678-01/3.1.2_Feature_scaling.pptx.pdf) |
| 4 | [4.1 Feature encoding](presentation/winter-2026/cis-678-01/4.1_Features_encoding-publish.pptx.pdf)<br>[4.1.1 Polynomial Regression Model regularization part 1](presentation/winter-2026/cis-678-01/4.1.1_Polynomial_Regression_Model_Regularization-part-1.pdf)<br>[4.1.2 Polynomial Regression Model regularization part 2](presentation/winter-2026/cis-678-01/4.1.2_Polynomial_Regression_Model_Regularization-part-2.pdf)<br>[4.2 Model Selection & Cross-Validation](presentation/winter-2026/cis-678-01/4.2_Model_Selection_CV.pptx.pdf)<br>[4.2 Polynomial Regression Model regularization](presentation/winter-2026/cis-678-01/4.2_Polynomial_Regression_Model_Regularization-publish.pptx.pdf) |
| 5 | [5.1 Polynomial Regression & MLE](presentation/winter-2026/cis-678-01/5.1_Polynomial_Regression_MLE.pptx.pdf)<br>[5.2.1 Regression vs. Classification](presentation/winter-2026/cis-678-01/5.2.1_Regression_vs_classification.pptx.pdf)<br>[5.2.2 Logistic Regression](presentation/winter-2026/cis-678-01/5.2.2_Logistic_Regression.pptx.pdf)<br>[5.3 Decision Tree](presentation/winter-2026/cis-678-01/5.3_Decision_Tree.pptx.pdf)<br>[5.4 Ensemble learning](presentation/winter-2026/cis-678-01/5.4_Ensemble_learning.pptx.pdf)<br>[5.5 Documents & DNA classification](presentation/winter-2026/cis-678-01/5.5_Doc-DNA_classification.pptx.pdf) |
| 6 | [6.1 Ensemble learning](presentation/winter-2026/cis-678-01/6.1_Ensemble_learning.pptx.pdf)<br>[6.2 Classification Metrics & imbalanced data](presentation/winter-2026/cis-678-01/6.2_Classification_metrics_plus_imbalanced_data.pptx.pdf)<br>[6.3 Model Selection & Cross-Validation](presentation/winter-2026/cis-678-01/6.3_Model_Selection_CV.pptx.pdf) |
| 7 | [7.1 Introduction to Unsupervised Learning](presentation/winter-2026/cis-678-01/7.1_Introduction_to_Unsupervised_Learning.pptx.pdf)<br>[7.2.1 Clustering Algorithms](presentation/winter-2026/cis-678-01/7.2.1_Clustering_Algorithms.pptx.pdf)<br>[7.2.2 Selecting Number of clusters](presentation/winter-2026/cis-678-01/7.2.2_Selecting_Number_of_clusters.pptx.pdf)<br>[7.3.1 Linear Dimensionality Reduction (PCA)](presentation/winter-2026/cis-678-01/7.3.1_Linear_Diamesionality_Reduction-PCA.pptx.pdf) |
| 8 | [8.1 Neural Network introduction](presentation/winter-2026/cis-678-01/8.1_NN_introduction.pptx.pdf) |
| 9 | [9.1 Neural Networks: Error Back-Propagation](presentation/winter-2026/cis-678-01/9.1_NN_Error_Back-Propagation.pptx.pdf) |
| 11 | [11.1 Convolutional Neural Networks](presentation/winter-2026/cis-678-01/11.1_Convolutional_NNs-publish.pptx.pdf) |
| 12 | [12.1 Time series modeling](presentation/winter-2026/cis-678-01/12.1_Time_series_modeling-publish.pptx.pdf)<br>[12.2 Sequential cross-validation](presentation/winter-2026/cis-678-01/12.2_Sequential_cross_validation.pptx.pdf)<br>[12.3 Collaborative filtering](presentation/winter-2026/cis-678-01/12.3_Collaborative-filtering.pptx.pdf) |
| 13 | [13.1 Course Review](presentation/winter-2026/cis-678-01/13.1_Course_Review_v1.pptx.pdf)<br>[13.1 Special topics: RNN](presentation/winter-2026/cis-678-01/13.1_Special-topics-RNN.pptx.pdf)<br>[13.2 Sequential cross-validation](presentation/winter-2026/cis-678-01/13.2_Sequential_cross_validation.pptx.pdf) |
| 14 | [14.1 Nonlinear dimensionality reduction](presentation/winter-2026/cis-678-01/14.1_Non-linear-dimensionality-reduction.pptx.pdf)<br>[14.2 Maximum Likelihood Learning (MLE)](presentation/winter-2026/cis-678-01/14.2_Maximum_Likelihood_Learning%28MLE%29.pptx.pdf)<br>[14.3 Special topics](presentation/winter-2026/cis-678-01/14.3_Special-topics.pptx.pdf)<br>[14.4 Reinforcement Learning](presentation/winter-2026/cis-678-01/14.4_Reinforcement_Learning.pptx.pdf) |
| 15 | [15.1 Course Review part 1](presentation/winter-2026/cis-678-01/15.1_Course_Review_part-1.pptx.pdf)<br>[15.2 Course Review part 2](presentation/winter-2026/cis-678-01/15.2_Course_Review_part-2.pptx.pdf) |

</details>

<details>
<summary><strong>Winter 2026 – Section 02</strong> — <a href="presentation/winter-2026/cis-678-02/"><code>presentation/winter-2026/cis-678-02/</code></a></summary>

| Week | Slides |
|---|---|
| 1 | [1.1.1 Course introduction](presentation/winter-2026/cis-678-02/1.1.1_Course_introduction.pptx.pdf)<br>[1.1.2 Course introduction: Machine Learning](presentation/winter-2026/cis-678-02/1.1.2_Course_introduction_ML.pptx.pdf)<br>[1.2.1 Math: Linear Algebra – Distance metrics](presentation/winter-2026/cis-678-02/1.2.1_Math_Linear_Algebra-Distance-metrics.pptx.pdf)<br>[1.2.2 Math: Linear Algebra – Vector space](presentation/winter-2026/cis-678-02/1.2.2_Math_Linear_Algebra-Vector-space.pptx.pdf) |
| 2 | [2.1.1 Feature encoding](presentation/winter-2026/cis-678-02/2.1.1_Features_encoding-publish.pptx.pdf)<br>[2.1.1 Math: Probability Theory part 1](presentation/winter-2026/cis-678-02/2.1.1_Math_Probability_Theory_part_1.pptx.pdf)<br>[2.1.2 Feature scaling](presentation/winter-2026/cis-678-02/2.1.2_Feature_scaling.pptx.pdf)<br>[2.1.2 Math: Probability Theory part 2](presentation/winter-2026/cis-678-02/2.1.2_Math_Probability_Theory_part_2_pub.pptx.pdf)<br>[2.1.3 Math: Probability Theory part 3](presentation/winter-2026/cis-678-02/2.1.3_Math_Probability_Theory_part_3.pptx.pdf)<br>[2.2.2 Linear Regression part 1](presentation/winter-2026/cis-678-02/2.2.2_ML_Linear-Regression-part-1.pptx.pdf)<br>[2.2.2 Linear Regression part 2](presentation/winter-2026/cis-678-02/2.2.2_ML_Linear-Regression-part-2.pptx.pdf)<br>[2.2.2 Linear Regression part 3](presentation/winter-2026/cis-678-02/2.2.2_ML_Linear-Regression-part-3.pptx.pdf) |
| 3 | [3.1.1 Model Selection & Cross-Validation](presentation/winter-2026/cis-678-02/3.1.1_Model_Selection_CV.pptx.pdf)<br>[3.1.2 Feature scaling](presentation/winter-2026/cis-678-02/3.1.2_Feature_scaling.pptx.pdf) |
| 4 | [4.1 Feature encoding](presentation/winter-2026/cis-678-02/4.1_Features_encoding-publish.pptx.pdf)<br>[4.2 Polynomial Regression Model regularization](presentation/winter-2026/cis-678-02/4.2_Polynomial_Regression_Model_Regularization-publish.pptx.pdf) |
| 5 | [5.1 Polynomial Regression & MLE](presentation/winter-2026/cis-678-02/5.1_Polynomial_Regression_MLE.pptx.pdf)<br>[5.2.1 Regression vs. Classification](presentation/winter-2026/cis-678-02/5.2.1_Regression_vs_classification.pptx.pdf)<br>[5.2.2 Logistic Regression](presentation/winter-2026/cis-678-02/5.2.2_Logistic_Regression.pptx.pdf)<br>[5.3 Decision Tree](presentation/winter-2026/cis-678-02/5.3_Decision_Tree.pptx.pdf)<br>[5.4 Ensemble learning](presentation/winter-2026/cis-678-02/5.4_Ensemble_learning.pptx.pdf)<br>[5.5 Documents & DNA classification](presentation/winter-2026/cis-678-02/5.5_Doc-DNA_classification.pptx.pdf) |
| 6 | [6.1 Ensemble learning](presentation/winter-2026/cis-678-02/6.1_Ensemble_learning.pptx.pdf)<br>[6.2 Classification Metrics & imbalanced data](presentation/winter-2026/cis-678-02/6.2_Classification_metrics_plus_imbalanced_data.pptx.pdf)<br>[6.3 Model Selection & Cross-Validation](presentation/winter-2026/cis-678-02/6.3_Model_Selection_CV.pptx.pdf) |
| 7 | [7.1 Introduction to Unsupervised Learning](presentation/winter-2026/cis-678-02/7.1_Introduction_to_Unsupervised_Learning.pptx.pdf)<br>[7.2.1 Clustering Algorithms](presentation/winter-2026/cis-678-02/7.2.1_Clustering_Algorithms.pptx.pdf)<br>[7.2.2 Selecting Number of clusters](presentation/winter-2026/cis-678-02/7.2.2_Selecting_Number_of_clusters.pptx.pdf)<br>[7.3.1 Linear Dimensionality Reduction (PCA)](presentation/winter-2026/cis-678-02/7.3.1_Linear_Diamesionality_Reduction-PCA.pptx.pdf) |
| 8 | [8.1 Neural Network introduction](presentation/winter-2026/cis-678-02/8.1_NN_introduction.pptx.pdf) |
| 9 | [9.1 Neural Networks: Error Back-Propagation](presentation/winter-2026/cis-678-02/9.1_NN_Error_Back-Propagation.pptx.pdf) |
| 11 | [11.1 Convolutional Neural Networks](presentation/winter-2026/cis-678-02/11.1_Convolutional_NNs-publish.pptx.pdf) |
| 12 | [12.1 Time series modeling](presentation/winter-2026/cis-678-02/12.1_Time_series_modeling-publish.pptx.pdf)<br>[12.2 Sequential cross-validation](presentation/winter-2026/cis-678-02/12.2_Sequential_cross_validation.pptx.pdf)<br>[12.3 Collaborative filtering](presentation/winter-2026/cis-678-02/12.3_Collaborative-filtering.pptx.pdf) |
| 13 | [13.1 Course Review](presentation/winter-2026/cis-678-02/13.1_Course_Review_v1.pptx.pdf) |
| 14 | [14.1 Nonlinear dimensionality reduction](presentation/winter-2026/cis-678-02/14.1_Non-linear_Dimensionaly_Reduction.pptx.pdf)<br>[14.2 Maximum Likelihood Learning (MLE)](presentation/winter-2026/cis-678-02/14.2_Maximum_Likelihood_Learning%28MLE%29.pptx.pdf)<br>[14.3 Special topics part 1](presentation/winter-2026/cis-678-02/14.3_Special-topics-678-02-part_1.pptx.pdf) |
| 15 | [15.1 Course Review part 1](presentation/winter-2026/cis-678-02/15.1_Course_Review_part-1.pptx.pdf)<br>[15.1 Special topics part 2](presentation/winter-2026/cis-678-02/15.1_Special-topics-678-02-part_2.pptx.pdf)<br>[15.2 Course Review part 2](presentation/winter-2026/cis-678-02/15.2_Course_Review_part-2.pptx.pdf)<br>[15.2 Special topics part 3](presentation/winter-2026/cis-678-02/15.2_Special-topics-678-02-part_3.pptx.pdf) |

</details>

<details>
<summary><strong>Fall 2025</strong> — <a href="presentation/fall-2025/"><code>presentation/fall-2025/</code></a></summary>

| Week | Slides |
|---|---|
| 1 | [1.1.1 Course introduction](presentation/fall-2025/1.1.1_Course_introduction.pptx.pdf)<br>[1.1.2 Course introduction: Machine Learning](presentation/fall-2025/1.1.2_Course_introduction_ML.pptx.pdf)<br>[1.2.1 Math: Linear Algebra – Distance metrics](presentation/fall-2025/1.2.1_Math_Linear_Algebra-Distance-metrics.pptx.pdf)<br>[1.2.2 Math: Linear Algebra – Vector space](presentation/fall-2025/1.2.2_Math_Linear_Algebra-Vector-space.pptx.pdf) |
| 2 | [2.1.1 Math: Probability Theory part 1](presentation/fall-2025/2.1.1_Math_Probability_Theory_part_1.pptx.pdf)<br>[2.1.2 Math: Probability Theory part 2](presentation/fall-2025/2.1.2_Math_Probability_Theory_part_2_pub.pptx.pdf)<br>[2.1.3 Math: Probability Theory part 3](presentation/fall-2025/2.1.3_Math_Probability_Theory_part_3.pptx.pdf)<br>[2.2.2 Linear Regression part 1](presentation/fall-2025/2.2.2_ML_Linear-Regression-part-1.pptx.pdf)<br>[2.2.2 Linear Regression part 2](presentation/fall-2025/2.2.2_ML_Linear-Regression-part-2.pptx.pdf)<br>[2.2.2 Linear Regression part 3](presentation/fall-2025/2.2.2_ML_Linear-Regression-part-3.pptx.pdf) |
| 3 | [3.1.1 Model Selection & Cross-Validation](presentation/fall-2025/3.1.1_Model_Selection_CV.pptx.pdf)<br>[3.1.2 Feature scaling](presentation/fall-2025/3.1.2_Feature_scaling.pptx.pdf) |
| 4 | [4.1 Feature encoding](presentation/fall-2025/4.1_Features_encoding-publish.pptx.pdf)<br>[4.2 Polynomial Regression Model regularization](presentation/fall-2025/4.2_Polynomial_Regression_Model_Regularization-publish.pptx.pdf) |
| 5 | [5.1 Polynomial Regression & MLE](presentation/fall-2025/5.1_Polynomial_Regression_MLE.pptx.pdf)<br>[5.2.1 Regression vs. Classification](presentation/fall-2025/5.2.1_Regression_vs_classification.pptx.pdf)<br>[5.2.2 Logistic Regression](presentation/fall-2025/5.2.2_Logistic_Regression.pptx.pdf)<br>[5.3 Decision Tree](presentation/fall-2025/5.3_Decision_Tree.pptx.pdf)<br>[5.4 Ensemble learning](presentation/fall-2025/5.4_Ensemble_learning.pptx.pdf)<br>[5.5 Documents & DNA classification](presentation/fall-2025/5.5_Doc-DNA_classification.pptx.pdf) |
| 6 | [6.1 Ensemble learning](presentation/fall-2025/6.1_Ensemble_learning.pptx.pdf)<br>[6.2 Classification Metrics & imbalanced data](presentation/fall-2025/6.2_Classification_metrics_plus_imbalanced_data.pptx.pdf)<br>[6.3 Model Selection & Cross-Validation](presentation/fall-2025/6.3_Model_Selection_CV.pptx.pdf) |
| 7 | [7.1 Introduction to Unsupervised Learning](presentation/fall-2025/7.1_Introduction_to_Unsupervised_Learning.pptx.pdf)<br>[7.2.1 Clustering Algorithms](presentation/fall-2025/7.2.1_Clustering_Algorithms.pptx.pdf)<br>[7.2.2 Selecting Number of clusters](presentation/fall-2025/7.2.2_Selecting_Number_of_clusters.pptx.pdf)<br>[7.3.1 Linear Dimensionality Reduction (PCA)](presentation/fall-2025/7.3.1_Linear_Diamesionality_Reduction-PCA.pptx.pdf) |
| 8 | [8.1 Neural Network introduction](presentation/fall-2025/8.1_NN_introduction.pptx.pdf) |
| 9 | [9.1 Neural Networks: Error Back-Propagation](presentation/fall-2025/9.1_NN_Error_Back-Propagation.pptx.pdf) |
| 11 | [11.1 Convolutional Neural Networks](presentation/fall-2025/11.1_Convolutional_NNs-publish.pptx.pdf) |
| 12 | [12.1 Time series modeling](presentation/fall-2025/12.1_Time_series_modeling-publish.pptx.pdf)<br>[12.2 Sequential cross-validation](presentation/fall-2025/12.2_Sequential_cross_validation.pptx.pdf)<br>[12.3 Collaborative filtering](presentation/fall-2025/12.3_Collaborative-filtering.pptx.pdf) |
| 13 | [13.1 Course Review](presentation/fall-2025/13.1_Course_Review_v1.pptx.pdf) |

</details>

<details>
<summary><strong>Winter 2025</strong> — <a href="presentation/winter-2025/"><code>presentation/winter-2025/</code></a></summary>

| Week | Slides |
|---|---|
| 1 | [1.1 Course introduction](presentation/winter-2025/1.1_Course_introduction.pptx.pdf)<br>[1.2 Development environment](presentation/winter-2025/1.2_Development_environment.pptx.pdf)<br>[1.3.1 Math: Linear Algebra](presentation/winter-2025/1.3.1_Math_Linear_Algebra.pptx.pdf)<br>[1.3.2 Math: Probability Theory part 1](presentation/winter-2025/1.3.2_Math_Probability_Theory_part_1.pdf)<br>[1.3.3 Math: Probability Theory part 2](presentation/winter-2025/1.3.3_Math_Probability_Theory_part_2.pdf)<br>[1.4 Machine Learning introduction](presentation/winter-2025/1.4_ML_Introduction.pdf) |
| 3–4 | [3–4.1 Polynomial Regression Model regularization](presentation/winter-2025/3-4.1_Polynomial_Regression_Model_Regularization.pdf)<br>[3–4.2 Model Selection & Cross-Validation](presentation/winter-2025/3-4.2_Model_Selection_CV.pptx.pdf) |
| 5 | [5.1 Regression vs. Classification](presentation/winter-2025/5.1_Regression_vs_classification.pptx.pdf)<br>[5.2 Decision Tree](presentation/winter-2025/5.2_Decision_Tree.pptx.pdf)<br>[5.3 Ensemble learning](presentation/winter-2025/5.3_Ensemble_learning.pptx.pdf) |
| 6 | [6.1 Classification Metrics & imbalanced data](presentation/winter-2025/6.1_Classification_metrics_plus_imbalanced_data.pptx.pdf)<br>[6.2 Introduction to Unsupervised Learning](presentation/winter-2025/6.2_Introduction_to_Unsupervised_Learning.pptx.pdf)<br>[6.3 Clustering Algorithms](presentation/winter-2025/6.3_Clustering_Algorithms.pptx.pdf)<br>[6.4 Selecting Number of clusters](presentation/winter-2025/6.4_Selecting_Number_of_clusters.pptx.pdf) |
| 7 | [7.1 Linear Dimensionality Reduction (PCA)](presentation/winter-2025/7.1_Linear_Diamesionality_Reduction-PCA.pptx.pdf) |
| 8 | [8.1 Neural Network introduction](presentation/winter-2025/8.1_NN_introduction.pptx.pdf) |
| 9 | [9.1 Neural Networks: Error Back-Propagation](presentation/winter-2025/9.1_NN_Error_Back-Propagation.pptx.pdf)<br>[9.2 Convolutional Neural Networks](presentation/winter-2025/9.2_Convolutional_NN.pptx.pdf) |
| 10 | [10.1 Recurrent Neural Networks: Introduction](presentation/winter-2025/10.1_RNN_Introduction.pdf)<br>[10.2 Sequence data modeling: Documents & DNA](presentation/winter-2025/10.2_Sequence_data_modeling_Doc-DNA.pptx.pdf) |
| 11 | [11.1 Time series modeling](presentation/winter-2025/11.1_Time_series_modeling.pptx.pdf)<br>[11.2 Sequential cross-validation](presentation/winter-2025/11.2_Sequential_cross_validation.pptx.pdf)<br>[11.3 Neural Networks (cont.)](presentation/winter-2025/11.3_NN_continuation.pptx.pdf) |
| 12 | [12.1 Deep Learning (cont.)](presentation/winter-2025/12.1_Deep_Learning_continuation.pptx.pdf) |
| 13 | [13.1 Reinforcement Learning](presentation/winter-2025/13.1_Reinforcement_Learning.pptx.pdf)<br>[13.2 Course Review Week](presentation/winter-2025/13.2_Course_Review_Week.pptx.pdf) |

</details>

<details>
<summary><strong>Fall 2024</strong> — <a href="presentation/fall-2024/"><code>presentation/fall-2024/</code></a></summary>

| Week | Slides |
|---|---|
| 1 | [1.1 Course introduction](presentation/fall-2024/1.1_Course_introduction.pdf)<br>[1.2 Development environment](presentation/fall-2024/1.2_Development_environment.pdf)<br>[1.3 Math: Linear Algebra](presentation/fall-2024/1.3_Math_Linear_Algebra.pptx.pdf) |
| 2 | [2.1 Machine Learning introduction](presentation/fall-2024/2.1_ML_Introduction.pdf)<br>[2.2 Math: Probability Theory part 1](presentation/fall-2024/2.2_Math_Probability_Theory_part_1.pdf) |
| 3 | [3.1 Polynomial regression, probability & MLE part 1](presentation/fall-2024/3.1_Polynomial_regression_probability_MLE_part_1.pdf)<br>[3.2 Math: Probability Theory part 2](presentation/fall-2024/3.2_Math_Probability_Theory_part_2.pdf) |
| 4 | [4.1 Model regularization](presentation/fall-2024/4.1_Model_Regularization.pdf) |
| 5 | [5.1 Project policies](presentation/fall-2024/5.1_Project_policies.pdf)<br>[5.2 Decision Tree & ensemble learning](presentation/fall-2024/5.2_Decision_Tree_plus_ensemble_learning.pdf) |
| 6 | [6.1 SVMs – Maximum-Margin models](presentation/fall-2024/6.1_SVMs-maximum_margin_models.pdf)<br>[6.2 Model Selection & Cross-Validation](presentation/fall-2024/6.2_Model_Selection_CV.pdf) |
| 7 | [7.1 Classification Metrics & imbalanced data](presentation/fall-2024/7.1_Classification_metric_plus_imbalanced_data.pdf)<br>[7.2 Unsupervised Learning](presentation/fall-2024/7.2_Unsupervised_Learning.pdf)<br>[7.3 Clustering Algorithms](presentation/fall-2024/7.3_Clustering_Algorithms.pdf) |
| 8 | [8.1 Midterm Review](presentation/fall-2024/8.1_Midterm_reivew.pdf)<br>[8.2.1 Data preprocessing assignment](presentation/fall-2024/8.2.1_Data_preprocessing_assignment.pdf)<br>[8.2.2 Table joins](presentation/fall-2024/8.2.2_Table_joins.pdf)<br>[8.3 Linear Dimensionality Reduction (PCA)](presentation/fall-2024/8.3_Linear_Diamesionality_Reduction-PCA.pdf) |
| 9 | [9.1 Neural Network introduction](presentation/fall-2024/9.1_NN_introduction.pdf) |
| 10 | [10.1 Neural Networks (cont.)](presentation/fall-2024/10.1_NN_cont.pdf) |
| 11 | [11.1 Neural Networks (cont.)](presentation/fall-2024/11.1_NN_continuation.pdf)<br>[11.2 Sequence data modeling: Documents & DNA](presentation/fall-2024/11.2_Sequence_data_modeling_Doc-DNA.pptx.pdf)<br>[11.3 Sequence data modeling: Documents & DNA](presentation/fall-2024/11.3_Sequence_data_modeling_Doc-DNA.pptx%20%281%29.pdf)<br>[11.3 Time series modeling](presentation/fall-2024/11.3_Time_series_modeling.pptx.pdf) |
| 12 | [12.1 Sequential cross-validation](presentation/fall-2024/12.1_Sequential_CV.pptx.pdf)<br>[12.2 Genetic Algorithms](presentation/fall-2024/12.2_Genetic_Algorithms.pdf) |
| 13 | [13.1 Reinforcement Learning](presentation/fall-2024/13.1_Reinforcement_Learning.pdf)<br>[13.2 Course Review Week](presentation/fall-2024/13.2_Course_Review_Week.pdf) |
| Other | [Practice questions: clustering](presentation/fall-2024/Question-clustering.pdf)<br>[Practice questions: neural network](presentation/fall-2024/Question-neural-network.pdf) |

</details>

---

## Tools and Technologies

- **Python 3** with Jupyter notebooks (Google Colab or a local Jupyter installation)
- **Data handling and visualization:** NumPy, pandas, matplotlib
- **Machine learning:** scikit-learn
- **Deep learning:** TensorFlow / Keras or PyTorch

---

## Recommended References

There is no required textbook. Good additional references include:

1. Christopher M. Bishop, *Pattern Recognition and Machine Learning*.
2. Kevin P. Murphy, *Machine Learning: A Probabilistic Perspective*.
3. Marc Peter Deisenroth, A. Aldo Faisal, and Cheng Soon Ong, *Mathematics for Machine Learning*.
4. Shai Shalev-Shwartz and Shai Ben-David, *Understanding Machine Learning: From Theory to Algorithms*.
5. Ian Goodfellow, Yoshua Bengio, and Aaron Courville, *Deep Learning*.
6. Chris Albon, *Machine Learning with Python Cookbook: Practical Solutions from Preprocessing to Deep Learning*.
7. Jeremy Howard and Sylvain Gugger, *Deep Learning for Coders with fastai and PyTorch* (Practical Deep Learning for
   Coders).

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/mdkamrulhasan/gvsu_machine_learning.git
cd gvsu_machine_learning
```

Then open any notebook in `notebooks/` with Jupyter, or open it in Google Colab
(`https://colab.research.google.com/github/mdkamrulhasan/gvsu_machine_learning/blob/main/notebooks/<name>.ipynb`).

---

## Course Communication

Announcements, due-date changes, submissions, and grades are handled through
[Blackboard](https://lms.gvsu.edu/). Make sure your notification settings let you receive announcements. For questions,
email the instructor or schedule an office-hours appointment.

---

## Academic Honesty and Responsible Use

All students are expected to follow the academic honesty standards of Grand Valley State University and the
[School of Computing academic honesty guidelines](https://www.gvsu.edu/computing/academic-honesty-30.htm). Collaboration
and learning from peers are encouraged, but presenting another person's work as your own is prohibited. For individual
assignments:

- Document collaboration.
- Do not electronically transfer code between students.
- Cite code found on the internet with an active link to the source. External code must not solve the entirety of an
  assigned problem or project.
- You may participate in online forums, but do not post solutions or solicit others to complete your work.
- You are ultimately responsible for all aspects of your submissions and should be able to explain and defend your work.

### Use of Generative AI

Generative AI tools (e.g., ChatGPT) may be used to support learning, such as clarifying concepts, generating test
cases, or helping debug code. They must not be used to complete or generate any part of the final work submitted for
credit. All AI use must be clearly documented, and students are responsible for verifying the accuracy of
AI-generated content. Detailed guidelines are shared through Blackboard.

---

## Copyright and Attribution

Course materials in this repository were prepared for CIS 678 at Grand Valley State University. Datasets are included
for educational use and remain subject to the terms of their original sources. Please do not redistribute course
materials outside the course without permission.

---

## Feedback

Suggestions and corrections are welcome. Contact the instructor, or open an issue in this repository.
