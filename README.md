# 🎲 Probability and Statistics — Course Materials

<p align="center">
  <img alt="University: ELTE" src="https://img.shields.io/badge/University-ELTE-1F4E79?style=for-the-badge">
  <img alt="Program: BSc Computer Science" src="https://img.shields.io/badge/Program-BSc%20Computer%20Science-1F4E79?style=for-the-badge">
  <img alt="Semester: 5" src="https://img.shields.io/badge/Semester-5-6A1B9A?style=for-the-badge">
  <img alt="Summaries: 6" src="https://img.shields.io/badge/Summaries-6-B26A00?style=for-the-badge">
  <img alt="Status: Completed" src="https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge">
</p>

<p align="center">
  <img alt="R" src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&amp;logo=r&amp;logoColor=white">
</p>

> **Practice summaries and exam practice for the course Probability and Statistics, sorted class by class.** Made for students who take this course now, prepare for the exam, or want to learn the topic on their own.

---

## 📖 Table of Contents

- [📚 About the Course](#-about-the-course)
- [🧠 Topics Covered](#-topics-covered)
- [📅 Class by Class](#-class-by-class)
- [📂 Repository Structure](#-repository-structure)
- [🔗 External Resources](#-external-resources)
- [📜 Disclaimer](#-disclaimer)
- [🌟 Star This Repo](#-star-this-repo)

---

## 📚 About the Course

| Detail | Info |
|---|---|
| **🏫 University** | Eötvös Loránd University (ELTE), Budapest |
| **🎓 Program** | BSc Computer Science |
| **📆 Semester** | 5 |
| **📝 Practices** | 6 summaries (PDF and Markdown) |
| **🧾 Exams** | 8 files in [`exams/`](exams) |
| **🧰 Tools** | R |

Semester 5 course on probability and statistics. It covers combinatorics, conditional probability and Bayes' theorem, expected value, discrete and continuous distributions, limit theorems, maximum likelihood estimation, confidence intervals, hypothesis tests and linear regression, with short examples in R.

🎯 In this course we learned to measure chance, estimate unknown values from data and test if a claim is likely to be true.

---

## 🧠 Topics Covered

- **Combinatorics** — count the cases
- **Conditional probability** — independence and Bayes' theorem
- **Distributions** — expected value and variance, discrete and continuous
- **Limit theorems** — why averages become normal
- **Maximum likelihood** — the parameter that fits best
- **Confidence intervals** — how sure is the estimate?
- **Hypothesis tests** — parametric and nonparametric
- **Linear regression** — a line through the data

---

## 📅 Class by Class

The number of a class is also the number at the start of the file names, so every file with `01-` belongs to class 1. A missing number means that there is no summary for this class.

| Class | Practice |
|:---:|---|
| **01** | [Combinatorics, Conditional Probability and Bayes' Theorem](<practices/01-combinatorics-and-conditional-probability.pdf>) |
| **02** | [Expected Value, Distributions and Limit Theorems](<practices/02-expected-value-distributions-limit-theorems.pdf>) |
| **04** | [Expected Value and Continuous Distributions](<practices/04-expected-value-and-continuous-distributions.pdf>) |
| **06** | [Maximum Likelihood Estimation](<practices/06-maximum-likelihood-estimation.pdf>) |
| **08** | [Confidence Intervals and Parametric Tests](<practices/08-confidence-intervals-and-parametric-tests.pdf>) |
| **10** | [Nonparametric Tests and Linear Regression](<practices/10-nonparametric-tests-and-regression.pdf>) |

---

## 📂 Repository Structure

Click a name to open it. ✅ is in this repository, 🔒 is not included.

<pre>
<b>Probability and Statistics/</b>
│
├── ✅ <a href="README.md">README.md</a>
│
├── <b>practices/</b>  <i>6 summaries (PDF + md)</i>
│   ├── ✅ <a href="practices/01-combinatorics-and-conditional-probability.pdf">01-combinatorics-and-conditional-probability</a>  (<a href="practices/01-combinatorics-and-conditional-probability.md">md</a>)
│   ├── ✅ <a href="practices/02-expected-value-distributions-limit-theorems.pdf">02-expected-value-distributions-limit-theorems</a>  (<a href="practices/02-expected-value-distributions-limit-theorems.md">md</a>)
│   ├── ✅ <a href="practices/04-expected-value-and-continuous-distributions.pdf">04-expected-value-and-continuous-distributions</a>  (<a href="practices/04-expected-value-and-continuous-distributions.md">md</a>)
│   ├── ✅ <a href="practices/06-maximum-likelihood-estimation.pdf">06-maximum-likelihood-estimation</a>  (<a href="practices/06-maximum-likelihood-estimation.md">md</a>)
│   ├── ✅ <a href="practices/08-confidence-intervals-and-parametric-tests.pdf">08-confidence-intervals-and-parametric-tests</a>  (<a href="practices/08-confidence-intervals-and-parametric-tests.md">md</a>)
│   └── ✅ <a href="practices/10-nonparametric-tests-and-regression.pdf">10-nonparametric-tests-and-regression</a>  (<a href="practices/10-nonparametric-tests-and-regression.md">md</a>)
│
├── <b>exams/</b>  <i>exam papers and solutions</i>
│   ├── ✅ <a href="exams/cheat-sheets">cheat-sheets/</a>
│   │   ├── ✅ <a href="exams/cheat-sheets/distributions-cheat-sheet.docx">distributions-cheat-sheet.docx</a>
│   │   ├── ✅ <a href="exams/cheat-sheets/probability-formulas-cheat-sheet.docx">probability-formulas-cheat-sheet.docx</a>
│   │   └── ✅ <a href="exams/cheat-sheets/statistical-tests-and-regression-in-r-cheat-sheet.docx">statistical-tests-and-regression-in-r-cheat-sheet.docx</a>
│   └── ✅ <a href="exams/midterm-practice">midterm-practice/</a>  <i>5 files</i>
│
└── <b>university/</b>  <i>course sheets and class notes</i>
    ├── <b>practices/</b>
    │   ├── ✅ <a href="university/practices/01-combinatorics-and-conditional-probability-my-notes.pdf">01-combinatorics-and-conditional-probability-my-notes.pdf</a>
    │   ├── ✅ <a href="university/practices/01-combinatorics-and-conditional-probability-my-solutions.pdf">01-combinatorics-and-conditional-probability-my-solutions.pdf</a>
    │   ├── ✅ <a href="university/practices/02-expected-value-distributions-limit-theorems-my-solutions.pdf">02-expected-value-distributions-limit-theorems-my-solutions.pdf</a>
    │   ├── ✅ <a href="university/practices/06-maximum-likelihood-estimation-my-notes.pdf">06-maximum-likelihood-estimation-my-notes.pdf</a>
    │   ├── ✅ <a href="university/practices/08-confidence-intervals-and-parametric-tests-my-notes.pdf">08-confidence-intervals-and-parametric-tests-my-notes.pdf</a>
    │   ├── ✅ <a href="university/practices/10-nonparametric-tests-and-regression-my-notes.pdf">10-nonparametric-tests-and-regression-my-notes.pdf</a>
    │   └── 🔒 <i>4 files not included</i>
    └── 🔒 <i>other folders: 4 files not included</i>
</pre>

---

## 🔗 External Resources

| Resource | What it is good for |
|---|---|
| [Seeing Theory](https://seeing-theory.brown.edu/) | Probability as interactive pictures |
| [Khan Academy: Statistics](https://www.khanacademy.org/math/statistics-probability) | Short videos and exercises |
| [GeoGebra Probability Calculator](https://www.geogebra.org/probability) | Instead of the printed tables |

---

## 📜 Disclaimer

This repository is for learning only. It is a student project, not an official page of ELTE, and not connected to it.

- Slides, exercise sheets, official solutions and exam papers belong to the university and their authors.
- There can be mistakes. Check important things with the official course material.
- Use this material to learn, not to submit it as homework.

---

## 🌟 Star This Repo

If these materials help you, please give this repository a ⭐. It costs one click and helps other students to find it.

Found a mistake? Open an issue, every correction is welcome.

---

<p align="center">
  Made with 🎲 by <a href="https://github.com/ELUCKTRON">ELUCKTRON</a> for computer science students
</p>
