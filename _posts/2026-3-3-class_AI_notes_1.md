---
layout: post
title: "Artificial Intelligence Notes, pt. 1"
tags: [artificial-intelligence, computer-science]
published: false
---

This semester, I'm taking [CS 440/ECE 448 *Artificial Intelligence*](https://courses.grainger.illinois.edu/ece448/sp2026/) at UIUC, since as someone interested in probability theory, it would be highly questionable to not have taken a few AI/ML courses.

The purpose of this document is to make high-level summaries of my own personal notes from Prof. Hasegawa-Johnson's lectures this semester. It is easiest to do this in the form of giving a lecture to myself, but the math building is fully closed for construction this semester, and the chalkboard my roommate has hung up in our living room is rather small. 

I figured typing these notes would be helpful for my own future use and/or to provide content for this blog. Due to the nonmathematical nature of this course, there will be no proofs (nor many claims) made throughout these notes.


## Decision Theory & Applications of Bayes' Theorem 

In this course, we are concerned with choosing and computing a a **model** $f: \mathcal{X} \to \mathcal{Y}$ to approximate a function $y: \mathcal{X} \to \mathcal{Y}$, where, in the best case, we only have partial and/or noisy information about $y(x)$ for $x \in S \subset \mathcal{X}$. The basic framework for posing such problems CS 440 uses is based on decision theory.

Decision theory is the subfield of economics that studies problems of making *optimal* choices under *uncertain* conditions. In our case, 'optimal' will mean minimizing some measurement of "how incorrect" a model is, and 'uncertain' reflects our incomplete access to $y$.

The first portion of the class is entirely focused on 'supervised learning.' This means we have some 'data set,' $$\mathcal{D} = \{(x_i, y_i) : x_i \in \mathcal{X}, y_i \in \mathcal{Y}\}$$ where we think of $y_i \approx y(x_i)$, $$y$$ being the target function, or function we want to approximate. 

The reason I say '$y_i \approx y(x_i)$' is because: 
<ol>
    <li> We may collect data with noise, so that $y_i = y(x_i) + \epsilon_i$ </li>
    <li> $y$ cannot always be thought of as a <i>deterministic</i> function from our input space </li>
</ol>

 We often think of $y(x)$ as 'labels' on $x$ ('label' is usually reserved for when $y$ is discrete), so that the aim of 'supervised learning' is to have a function $f$ that can look at data $x' \in \mathcal{X}$ and tell us what the true label of $x'$ *would be* if we had an oracle computing $y(x)$.

Of course, if we had $\mathcal{D} = \{(x, y(x)) : x \in \mathcal{X}\},$ we would already have our oracle! The uncertainty in supervised learning is that we instead get access to the (multi-set) $\mathcal{D} = \{(x_i, y(x_i)) : x_i \sim \mu_i\},$ which is to say we have some probability distributions $\mu_i$ according to which the data points are chosen. We will typically take $\mu_i$ to be independent and identically distributed.

An important note is that the choice of $\mathcal{X}$ and $\mathcal{Y}$ do matter. We will mention this later.

Definition: A <u>loss function</u>, $\ell(f, y)(x)$, is the 'cost' of our model predicting $f(x)$ for the true output $y(x)$.

<ul> 
    <li>Each approximation task has potentially different commonly used loss functions. Loss functions are selected by heuristics plus trial and error, and the ones that stick usually stick because they did produced good results a lot of times in practice.</li>
</ul>


Definition: The <u>risk of the model</u> $f$ is $\mathcal{R}(f) := \mathbb{E}_{X \sim \mu}[\ell(f(X), y(X)],$ where $\mu$ is a suitably chosen distribution on $\mathcal{X}$.

<ul>
    <li>The distribution $\mu$ of $X$ is (at least in this class), always the same as the i.i.d. $x_i$ of the data set. Bayesian statistics has the name 'evidence' for this choice of $\mu$.</li>
</ul>

