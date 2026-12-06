

**Your contact information:**

Name: Paramhans mishra

Contact Number: 9084529388

Branch: chemical engineering 

Email ID:paramhans_m@ch.iitr.ac.in

Enrollment number: 25113094

---

**Title:** Reproducing and Testing TraMark: Finding Out Who Leaked a Shared AI Model

**Selected Research Paper:**

Title: Traceable Black-box Watermarks for Federated Learning

Conference: ICLR 2026

Link to Paper: https://openreview.net/forum?id=xHRuyXnJXd

(Official code: https://github.com/JiiahaoXU/TraMark)

---

**Objective:**

Imagine a few hospitals training one AI model together. Each hospital keeps its patient data private, but at the end, every hospital gets a copy of the final model. What if one hospital secretly leaks or sells its copy? How would we know which one did it?

This paper, TraMark, gives one answer. The server hides a different secret mark inside each hospital's copy. If a copy ever leaks, the mark tells us whose copy it was.

My goal is to re-run the paper's experiments and check if its results are really true. After that, I will try a few new tests of my own to see where the idea works well and where it breaks.

I chose this paper because:
- it is from ICLR 2026, a top conference,
- the authors shared their code,
- the models are small enough to run on laptop 
- the authors themselves point out some weak spots that I can test.

---

**Understanding of the Paper:**

*Main idea in simple words*

- **Federated learning:** many people train one AI model together without sharing their private data. They only share what the model learned.
- **The problem:** at the end, everyone has a copy of the model. Any one of them can leak it.
- **Watermark:** a secret behaviour hidden inside the model. For example, the model gives a fixed answer for a few special pictures that only the owner knows. We can check this just by asking the model questions. We do not need to open it up.
- **Tracing the leaker:** to know *who* leaked, every person must get a different secret mark.
- **The catch:** the server averages everyone's models together in every round. This can mix the marks and make them look the same, so we cannot tell them apart.

*How TraMark solves this*

1. First, train normally for half the rounds, so we know which parts of the model matter.
2. Pick the 1% least important parts of the model as a hiding place for the marks.
3. When averaging, leave the hiding place alone. Each person keeps their own values there, so the marks never mix.
4. Teach each person's copy its own secret answers, using special pictures. In the paper, each person gets pictures of a different digit from MNIST.
5. Repeat this every round, so the mark stays strong.

*How a leaked model is checked*

Show the leaked model the special pictures. See which digit it recognizes best, and match it to the person who was given that digit.

*Two scores used in the paper*
- **Accuracy:** how well the model does its normal job.
- **Tracing rate:** how often we correctly name the leaker.

*What the paper claims*
- About 99% of leaked copies are traced correctly.
- Normal accuracy drops by only about 0.5 percentage points.
- The mark survives pruning (cutting parts of the model), more training, and shrinking the model's numbers.
- It breaks if the hiding place is too small (0.5% instead of 1% drops tracing to about 84%) or if there are too few special pictures (50 instead of 100 drops it to about 54%).

*Weak spots the authors admit*
- Two people could compare their copies, find the hiding place, and erase it.
- The server does more work as the number of people grows.
- There is no mathematical proof that tracing always works.

---

**Data and Code Availability:**

- **Data:** all public. Fashion-MNIST, CIFAR-10, CIFAR-100 and Tiny-ImageNet for the main tasks. MNIST for the secret pictures.
- **Code:** the authors' official GitHub page (link above).
- [After opening the GitHub page, write here: what the code includes, which experiments it covers, whether the comparison methods are included, and what you need to install.]
- **Problems I may face:** some settings may not be written down, some comparison methods may be missing, and the ICLR version may differ a little from the first version of the paper.

---

**Ablation Study:**

*From the paper (I will repeat these):*
- Size of the hiding place (0.5%, 1%, 5%).
- Number of secret pictures (50, 100, 200).
- How long to train normally before adding marks.

*New tests of my own:*
- **A. Choosing the hiding place:** the paper uses the least important parts. I will compare it with a random choice and with the most important parts. I expect the paper's choice to keep accuracy highest.
- **B. More uneven data:** I will give people very different data and check whether tracing still works.
- **C. Two people team up:** they compare their copies, find the spots that differ, and erase them. I expect tracing to fail while accuracy stays almost the same.
- **D. More people than digits:** MNIST has only 10 digits. A later paper says TraMark needs at least as many label types as people. I will test 20 to 30 people with generated patterns.
- **E. If time allows:** try to overwrite the mark with a new one, and measure how much extra server time TraMark needs.

*Why this matters:* it shows whether the paper's claims still hold when we change the setup, which is the whole point of reproducing a paper.

---

**Methodology:**

1. Install everything and run the authors' code for a few rounds on the small dataset, as a test.
2. Run the normal method, one existing marking method (WAFFLE), and TraMark on Fashion-MNIST and CIFAR-10, with even and uneven data. Use 3 different random seeds, and report the average and the spread.
3. Recreate the paper's plot that shows how clearly each model answers its own secret pictures compared to others' pictures.
4. Repeat the paper's tests: pruning, more training and shrinking the model.
5. Run my own tests A to D, and E if time allows.
6. Compare my numbers with the paper's. I will call it a success if my accuracy is within about 1 to 2 points and tracing is above 95%. If not, I will explain honestly what might be different.
7. Put everything on GitHub with clear instructions, tables and plots.

---

**Challenges:**

- **Time and GPU:** many rounds, many people and many seeds add up. I will time one round in the first week and plan the rest from that. Bigger datasets (CIFAR-100, Tiny-ImageNet) come last.
- **Missing details:** if some settings are not written, I will read the code carefully and, if needed, email the authors.
- **Comparison methods:** one of them (FedTracker) may be hard to recreate. I will treat it as optional.
- **Different results each time:** I will use 3 seeds and show the spread.
- **Learning curve:** I am new to federated learning, so I will spend the first days learning the basics.

---

**Timeline:**

*Before the mid-evaluation (10 to 23 Dec)*
- 10 to 12 Dec: read the paper and code, learn the basics of federated learning, set up the environment and run a small test.
- 13 to 16 Dec: reproduce the normal method and TraMark on Fashion-MNIST.
- 17 to 20 Dec: reproduce CIFAR-10 results with 3 seeds, and the plot.
- 21 to 22 Dec: run WAFFLE, make the results table and a short progress report.
- 23 Dec (mid-evaluation): show the results table and plot for Fashion-MNIST and CIFAR-10.

*After the mid-evaluation (24 Dec to 6 Jan)*
- 24 to 27 Dec: the paper's own ablations (hiding place size, secret picture count, normal training time).
- 28 to 31 Dec: tests A and B.
- 1 to 3 Jan: tests C and D, and the pruning and more-training checks.
- 4 to 5 Jan: final plots, clean the code, write the README.
- 6 Jan: final submission.



**Expected Outcomes:**

- A clean GitHub repo with code, instructions, tables and plots.
- A table comparing my results with the paper's.
- Clear answers to: does TraMark still work if clients team up, if there are more clients than digits, or if the hiding place is chosen differently? Good or bad, I will report what I find.
- A small working demo, if time allows.

---


