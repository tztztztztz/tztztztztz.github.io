---
title: "Real Analysis (Chapter 1)"
date: 2026-12-8
description: ""
tags: [Math, Real Analysis]
---

# 前言

一直对数学比较感兴趣，但是自己属于比较业余的水平，所幸现在AI大人越来越强大，让我们这种非科班出生的也能感受一下数学的魅力。我相信，数学绝不是简单证明一些不说人话的命题和公式，而是深刻反映了我们对大自然最本质的思考与理解。

最近在网上也看到很多自学数学的人，是真的能够感受到他们对于数学那种发自内心的喜爱，自己也深受鼓舞，打算不再犹豫，直接出发！

我选择了Stephen Abbott的这本**Understanding Analysis**(实分析)作为开始。

# Real Number

本书的第一章先直接讲解我们要研究的对象，real number（实数），既然是讲实分析的一本书，当然要先知道这个研究对象本身。

# 1.1 Dicussion: The Irrationlity of $\sqrt 2$

在古希腊那个时代，人们普遍认为，对于任意两条线段$|AB| |CD|$，一定可以用一条更短的|EF|线条来衡量他们, 使得

$$
    |AB| = p|EF|, \qquad |CD| = q|EF| 
$$

这是一个很棒的性质, 可以方便人们日常的交易动作。 因为如果是小数倍的，有些交易过程就不那么有趣了，因为很多实际的物品没有办法划分成多份。

> 作为现代人, 我们当然知道，这个所谓的整数划分并不一定存在, 但是首先于那个时代的工具，精确度肯定无法达到要求，所以得到这样的结论也并不让人意外。这里也可以看出来，我们有时候提出一个数学直觉，可能就是来自于现实情况的。

上面这个公式本质上表达的是, 对于两个线段$|AB| |CD|$, 一定可以找到一个两个整数的比值

$$
    |AB| = \frac{p}{q}|CD| 
$$

也就是说，古希腊人认为对于任意现实存在的几何量，都可以用一个有理数来表示

>rational(有理数): 某个能够整数比例表示的数; ration(比例)

但是后面根据勾股定理, 发现在一个单位正方形中，斜边的长为$\sqrt 2$, 这个数无法表示为两个整数的比值，也就是他根本不是有理数。

<figure id="unit-square-diagram">

![单位正方形的底边 AB 长为 1，对角线 CD 长为 √2，A 与 C 重合](./images/real-analysis-chapter1/unit-square-diagonal.png)

</figure>

这样就存在一个很大的问题: 现实确实存在一个真实存在的几何量（斜边），但是却无法找到一个数来和他对应。 古希腊人最终得到结论，数字是比几何更低一个级别的存在。

在这本书中，我们重新理解这个问题，并不是数字不如几何，而是现有的数字系统还不够完善。我们要尝试着从 rational number 扩充到 rational number + irrational number， 也就是实数。


# 1.2 Some Preliminaries

在正式开始研究前, 需要先了解一下前置知识

## Set(集合)

集合(set)就是一大堆元素(element)放在一起的结果。如果某个元素$x$在集合中, 则 $x \in S$; 如果不在集合中, 则$x \notin A$. 

## Function (函数)

要用集合的视角来看待函数。$f: A \rightarrow B$ 表示函数将集合A中的元素映射到集合B中

## Logic and Proof (逻辑与证明)

相比于以前偏向计算的数学，本书会更偏向证明，所以会有大量命题(statement)需要证明，有时候这些命题的证明并不是那么直观，如果使用更加严谨有序的逻辑证明（比如离散数学中的一些知识）会更加有章法。

掌握反证法(Contradiction)，归纳法(Induction)，逆否命题变得越来越重要。


# 1.3 The Axiom of Completeness

虽然我们一直在提到实数(real number)，然而却没有真的给实数一个准确的定义。我们现在的说法是，实数集合应该是包含了有理数集合，而且每一个数轴上的几何量应该都能找到一个实数和他对应。

当然，这不是一个严谨的定义，更严谨的定义应该是把实数定义在有理数之上。但是就目前来说，先推迟这件事情，做一些简单的假设，进行一些推导。这样做当然是合理的，就好比你从来没有证明过$1+1=2$,加法的分配律`a(b+c)=ab+bc`,你仍然可以在这里之上进行推理。这里也是一样的道理，你可以做自己的假设（合理或者不合理），你都可以继续进行逻辑推导。

## Initial Defintion for R

- 实数是一个包含了有理数集合$Q$的集合$R$
- 实数集合是一个field(我也不知道什么是field), 他满足加法乘法的交换律，结合律和分配律。
- 实数集合是一个ordered field，可以执行类似$(a < b) \land (c > 0) \iff ac < bc$这样的逻辑推理

## Axiom of Completenes

公理是大家公认的不需要证明的结论，对于实数集合$R$, 有如下公理，叫做完备性公理

 Every nonempty set of real numbers that is bounded above has a least upper bound

> 每一个有上界的非空实数集合都有一个最小上界

这个定理乍得一看很绕，实际很好理解，举个例子，有这样一个集合:

$$
 S = \{ x \in R : x^2 < 2\}
$$

实数$3$,$4$,$\frac{3}{2}$这些都是这个集合的上界(upper bound)。
根据完备性公理(aoC),这是一个有上界的非空实数集合，那么他肯定有一个最小上界(supremum)，也就是$\sqrt 2$。

$$
 2 = \mathrm{sup} S
$$

## Definition of Least Upper Bound

如果用严谨的数学语言来定义某个集合$A \subseteq R$ 最小上界(某个实数$s$):

1. 实数$s$是集合$A$的一个上界
2. 对于任意一个集合$A$的一个上界b，那么$s \leq b$

这个定义非常重要，因为后面很多证明，包括需要反证法的一些地方，都需要回到定义这里来证明

## Summary
总的来说，这一节给了一个实数集合的定义(or 假设), 给出了完备性公理。

# 1.4 Consequences of Completeness

回想我们小时候学习几何的时候(当然是欧式几何，我还不会非欧几何:D), 会给出一些公理，比如两点可以确定一条直线，然后你可以基于这些公理，推导出一些其他的结论，叫做定理(Theorem).

同样，给定了完备性公理，马上就可以推断出几个非常重要的定理。这里会列出这些定理，并给出对应的直觉感受，但并不会给出证明。

**Theorem 1.4.1 (Nested Interval Property).** For each $n \in \mathbf{N}$, assume we are given a closed interval $I_n = [a_n,b_n] = \{x \in \mathbf{R} : a_n \le x \le b_n\}$. Assume also that each $I_n$ contains $I_{n+1}$. Then, the resulting nested sequence of closed intervals

$$
I_1 \supseteq I_2 \supseteq I_3 \supseteq I_4 \supseteq \cdots
$$

has a nonempty intersection; that is, $\bigcap_{n=1}^{\infty} I_n \ne \emptyset$.

**直觉感受**: 给定一个区间，你不停地缩小这个区间，最后一定会收敛到一个不为空的集合（或者说一个数）。举个例子，初始集合[1.4142, 1.4143], 然后进一步缩小[1.41421, 1.41422], 不停执行下去，执行到最后你可能会得到$\sqrt 2$。但是如果只是有理数集合，你可以无限执行下去，永不停止，最后会是一个空集。

<figure id="nested-interval-diagram">

![四条数轴上的嵌套闭区间，每个区间都包含下一行的区间](./images/real-analysis-chapter1/nested_interval_property_hires.png)

</figure>


**Theorem 1.4.2 (Archimedean Property).**

(i) Given any number $x \in \mathbb{R}$, there exists an $n \in \mathbb{N}$ satisfying $n > x$.

(ii) Given any real number $y > 0$, there exists an $n \in \mathbb{N}$ satisfying $\frac{1}{n} < y$.

**直观感受**: 这个定理表达了在实数集合中有理数的分布情况。自然数并没有上界。同样自然数的倒数可以无限接近0。

**Theorem 1.4.3 (Density of $\mathbb{Q}$ in $\mathbb{R}$).** For every two real numbers $a$ and $b$ with $a < b$, there exists a rational number $r$ satisfying $a < r < b$.

**直观感受**: 任意两个实数中间，一定都可以找到一个有理数。这说明有理数在实数上的分布非常稠密，简单来说就是到处都是。

**Theorem 1.4.5.** There exists a real number $\alpha \in \mathbb{R}$ satisfying $\alpha^2 = 2$.

**直观感受**: 这个定理说明了squre root的存在性. 初看这个定理可以觉得有点奇怪，为什么还需要证明存在$\alpha$使得$\alpha^2 = 2$. 但是事实上，我们对于实数的性质就只有完备性定理，并没有说明$\sqrt 2$是存在实数系统中的。所以这件事情是需要证明的。

**Proof**: 你可以构造这样一个集合

$$
T = \{t \in \mathbb{R} : t^2 < 2\}.
$$

先利用AoC证明存在实数$\alpha = \mathrm{sup} T$, 然后证明
$\alpha^2 > 2$ 和 $\alpha^2 < 2$都不可能, 从而证明$\alpha^2 = 2$. (如果你问为什么不大于2而且不小于2就推导出他等于2，这是因为一开始就假设了实数是一个ordered field)

