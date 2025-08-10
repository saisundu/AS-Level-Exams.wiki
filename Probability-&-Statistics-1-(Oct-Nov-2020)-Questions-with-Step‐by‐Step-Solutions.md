# Cambridge International AS & A Level Mathematics 9709/52
Probability & Statistics 1 (Oct/Nov 2020)
Questions with Step-by-Step Solutions

This document includes each question followed by a clear, step-by-step solution. Non-exact numerical answers are given to 3 significant figures unless stated otherwise.

## Q1. A fair six-sided die (faces 1–6) is thrown repeatedly.

Q1. A fair six-sided die (faces 1–6) is thrown repeatedly.
(a) Find the probability that a 4 is obtained in fewer than 6 throws.
(b) The die is thrown 10 times. Find the probability that a 4 is obtained at least 3 times.

**Solution**

Let success be ‘getting a 4’. Then p = 1/6.

(a) P(success within first 5 throws) = 1 - (1 - p)^5 = 1 - (5/6)^5 = 4651/7776 ≈ 0.598.

(b) X ~ Bin(n = 10, p = 1/6). P(X ≥ 3) = 1 - [P(0)+P(1)+P(2)] = 1 - [C(10,0)(5/6)^10 + C(10,1)(1/6)(5/6)^9 + C(10,2)(1/6)^2(5/6)^8] ≈ 0.225.

## Q2. A bag contains 5 red and 3 blue balls. Three balls are drawn at random without replacement. X = number of red balls drawn.

Q2. A bag contains 5 red and 3 blue balls. Three balls are drawn at random without replacement. X = number of red balls drawn.
(a) Show that P(X=1) = 15/56.
(b) Draw up the probability distribution table for X.
(c) Given E(X)=15/8, find Var(X).

**Solution**

(a) P(X=1) = [C(5,1) C(3,2)] / C(8,3) = (5·3)/56 = 15/56.

(b) P(0)= C(5,0)C(3,3)/C(8,3) = 1/56;  P(1)=15/56;  P(2)= C(5,2)C(3,1)/C(8,3) = 30/56 = 15/28;  P(3)= C(5,3)C(3,0)/C(8,3) = 10/56 = 5/28.

(c) E(X^2) = 0^2·(1/56) + 1^2·(15/56) + 2^2·(30/56) + 3^2·(10/56) = 225/56. Var(X) = E(X^2) - [E(X)]^2 = 225/56 - (15/8)^2 = 225/448 ≈ 0.502.

## Q3. Pia’s 2 km run times (minutes) are normally distributed with mean 10.1 and standard deviation 1.3.

Q3. Pia’s 2 km run times (minutes) are normally distributed with mean 10.1 and standard deviation 1.3.
(a) Find P(time > 11.3).
(b) On 75% of days, time > t minutes. Find t.
(c) In 90 days, how many days would you expect her time to be between 8.9 and 11.3 minutes?

**Solution**

(a) z = (11.3 - 10.1)/1.3 = 0.9231. P(X>11.3) = 1 - Φ(0.9231) ≈ 0.178.

(b) P(X>t)=0.75 ⇒ P(Z<z)=0.25 ⇒ z≈ -0.674. t = 10.1 + (-0.674)(1.3) ≈ 9.22 min.

(c) P(8.9 < X < 11.3) = Φ(0.9231) - Φ(-0.9231) ≈ 0.644. Expected count = 90×0.644 ≈ 58 days.

## Q4. Weather model: each day is Fine (F) or Rainy (R). P(F→F)=0.75, P(R→F)=0.4. P(F on 1 April)=0.8.

Q4. Weather model: each day is Fine (F) or Rainy (R). P(F→F)=0.75, P(R→F)=0.4. P(F on 1 April)=0.8.
(a) Complete the tree diagram for 1–2 April with probabilities.
(b) Find P(2 April is Fine).
(c) Let X be event ‘1 April Fine’ and Y be event ‘3 April Rainy’. Find P(X ∩ Y).
(d) Find P(X | Y).

**Solution**

(a) From F: to F 0.75, to R 0.25. From R: to F 0.4, to R 0.6.

(b) 0.8·0.75 + 0.2·0.4 = 0.68.

(c) P(Y|X) = P(F→F→R) + P(F→R→R) = 0.75·0.25 + 0.25·0.6 = 0.3375. So P(X∩Y)=0.8·0.3375=0.27.

(d) P(Y) = 0.8·0.3375 + 0.2·(0.4·0.25 + 0.6·0.6) = 0.362. Hence P(X|Y)=0.27/0.362 ≈ 0.746.

## Q5. Weekly snowfall (cm) for 11 weeks in 2018 at Dados and Linva:

Q5. Weekly snowfall (cm) for 11 weeks in 2018 at Dados and Linva:
Dados: 6, 8, 12, 15, 10, 36, 42, 28, 10, 22, 16
Linva: 2, 11, 15, 16, 0, 32, 36, 40, 10, 12, 9
(a) Draw a back-to-back stem-and-leaf diagram.
(b) Find the median and interquartile range for Dados.
(c) Given Linva’s median=12, Q1=9, Q3=32, compare central tendency and spread.

**Solution**

(a) One acceptable back-to-back diagram (cm):

    Linva | Stem | Dados

      9 2 0 |  0  | 6 8

    6 5 2 1 0 |  1  | 0 0 2 5 6

              |  2  | 2 8

          6 2 |  3  | 6

            0 |  4  | 2

    Key: '6 | 3 | 2' means 36 cm in Dados & 32 cm in Linva.

(b) Dados (sorted): 6, 8, 10, 10, 12, 15, 16, 22, 28, 36, 42. Median=15. Q1=10, Q3=28 ⇒ IQR=18.

(c) Dados has higher typical snowfall (median 15 vs 12). Spread is larger for Linva (IQR 23 vs 18).

## Q6. Mr & Mrs Ahmed with two children (4 people) and Mr & Mrs Baker with three children (5 people) visit an activity centre.

Q6. Mr & Mrs Ahmed with two children (4 people) and Mr & Mrs Baker with three children (5 people) visit an activity centre.
(a) In how many ways can the 9 people be divided into a group of 6 and a group of 3?
(b) If 5 of the 9 are selected at random, find the probability that all 3 Baker children are chosen.
(c) All 9 stand in a line. Find the number of arrangements in which Mr Ahmed is not next to Mr Baker.
(d) Find the number of arrangements with exactly one person between Mr Ahmed and Mr Baker.

**Solution**

(a) Unlabelled groups: choose the 6-group ⇒ C(9,6) = 84.

(b) Favourable: fix 3 Baker children, choose 2 of remaining 6 ⇒ C(6,2)=15. Total C(9,5)=126. P=15/126=5/42≈0.119.

(c) Total 9!; adjacent treat the two men as a block ⇒ 8!·2. Nonadjacent = 9! - 2·8! = 282,240.

(d) Position pairs with one gap: 7 ways; order the two men 2 ways; arrange others 7! ways ⇒ 7!·2·7 = 70,560.


