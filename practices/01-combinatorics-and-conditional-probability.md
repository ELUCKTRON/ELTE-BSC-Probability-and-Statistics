# 01 - Combinatorics, Conditional Probability and Bayes' Theorem

> Summary of practice class 01 of Probability and Statistics. Not official material.

This class sets up the counting toolbox (permutations, combinations, variations, with and without repetition), uses it for classical probabilities, and then moves to conditional probability, independence, the law of total probability and Bayes' theorem.

## Counting formulas
| Situation | Order matters? | Repetition? | Count |
|---|---|---|---|
| arrange $n$ distinct items | yes | no | $n!$ |
| arrange $n$ items, $k_1, \dots, k_r$ alike | yes | (identical items) | $\frac{n!}{k_1! \cdots k_r!}$ |
| choose $k$ of $n$ | no | no | $\binom{n}{k} = \frac{n!}{k!(n-k)!}$ |
| choose $k$ of $n$ | no | yes | $\binom{n+k-1}{k}$ |
| ordered selection of $k$ of $n$ | yes | no | $\frac{n!}{(n-k)!}$ |
| ordered selection of $k$ of $n$ | yes | yes | $n^k$ |

> **Method (which formula).** Ask two questions: does the order of the chosen items matter, and can an item be used again? The answers pick the row. For multi-stage choices, multiply the counts of the stages.

> **Example.** The letters of LEVEL can be arranged in $`\frac{5!}{2!\,2!\,1!} = 30`$ ways. A 4-digit PIN with all digits different: $10 \cdot 9 \cdot 8 \cdot 7 = 5040$; with repetition allowed: $10^4$. Three ice-cream scoops out of 5 flavours, repeats allowed, order irrelevant: $\binom{7}{3} = 35$.

Typical tasks: placing non-attacking rooks (one per row and column, so a permutation of the columns), distinct-digit numbers (the first digit cannot be 0), passwords mixing digits and letters (choose the positions of the digits first with a binomial coefficient).

## Classical probability
> **Definition.** If all outcomes are equally likely, $P(A) = \frac{\text{number of favourable outcomes}}{\text{number of all outcomes}}$.

Count numerator and denominator *in the same model*: both ordered or both unordered, both with or both without replacement.

> **Rule (complement).** For "at least one" questions, $P(\text{at least one}) = 1 - P(\text{none})$ is almost always shorter.

> **Example (with replacement).** Draw 4 cards with replacement from a 32-card deck with 8 cards of each suit. $P(\text{at least one heart}) = 1 - (24/32)^4 \approx 0.684$. $P(\text{exactly one heart}) = 4 \cdot \frac{8 \cdot 24^3}{32^4} \approx 0.422$: the factor 4 chooses which draw is the heart.

> **Example (without replacement).** A box of 12 bulbs has 4 faulty ones; pick 3. $P(\text{exactly one faulty}) = \frac{\binom{4}{1}\binom{8}{2}}{\binom{12}{3}} = \frac{112}{220} \approx 0.51$. The same pattern solves "exactly $k$ refurbished computers" and "exactly $k$ hits in a lottery": $\binom{\text{marked}}{k}\binom{\text{unmarked}}{\text{rest}} / \binom{\text{all}}{\text{drawn}}$.

> **Example (balls into boxes).** Put $n$ distinguishable balls into $n$ boxes at random ($n^n$ outcomes). Every box gets a ball: $n!/n^n$. Exactly one box empty: pick the empty box and the box with two balls ($`n(n-1)`$), pick its two balls ($\binom{n}{2}$), place the rest ($(n-2)!$), giving $\binom{n}{2} n!/n^n$. For $n = 3$: $6/27$ and $18/27$.

> **Pitfall.** Shoe or sock pair questions: decide first whether the two shoes of a pair are distinguishable (left/right). Counting ordered draws $20 \cdot 19 \cdot 18 \cdot 17$ is fine as long as the favourable cases are counted in order too.

## Conditional probability and independence
> **Definition.** $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ for $P(B) > 0$: the probability of $A$ once we know $B$ happened. $A$ and $B$ are *independent* if $`P(A \cap B) = P(A)\,P(B)`$.

> **Example.** Two dice; we know at least one shows 1. $B$ has $11$ of the $36$ outcomes. $A \cap B$ = "sum is 4 and a 1 appears" = $`\{(1,3), (3,1)\}`$. So $P(A \mid B) = 2/11$.

> **Example (independent parts).** A device has two independent parts failing with probabilities $0.1$ and $0.25$. It reports an error if at least one fails: $P(E) = 0.1 + 0.25 - 0.025 = 0.325$. Given an error, both failed with probability $0.025 / 0.325 = 1/13 \approx 0.077$.

> **Pitfall.** Independent is not the same as mutually exclusive. Exclusive events ($A \cap B = \emptyset$) with positive probabilities are never independent; for them $P(A \cup B) = P(A) + P(B)$.

For a very rare event with probability $q$ in each of $N$ independent tries, $P(\text{at least once}) = 1 - (1-q)^N \approx 1 - e^{-Nq}$, using $(1 + c/n)^n \to e^c$. This is how "millions of lottery tickets, at least one jackpot" is estimated.

## Total probability and Bayes
> **Definition (complete system of events).** $B_1, B_2, \dots$ are pairwise disjoint and their union is the whole sample space: exactly one of them happens.

> **Theorem (total probability).** $`P(A) = \sum_j P(A \mid B_j)\,P(B_j)`$.

> **Theorem (Bayes).** $`P(B_k \mid A) = \frac{P(A \mid B_k)\,P(B_k)}{\sum_j P(A \mid B_j)\,P(B_j)}`$. The $P(B_j)$ are the *prior* probabilities, $P(B_k \mid A)$ the *posterior* after observing $A$.

*Method:*
1. Name the possible "causes" $B_1, \dots, B_n$ (which factory, which coin, knew or guessed) and check that they form a complete system.
2. Write down the priors $P(B_j)$ and the likelihoods $P(A \mid B_j)$ of the observed event.
3. The denominator is $P(A)$ by total probability; the numerator is the term of the cause asked about.

> **Example (factories).** Chips come 50%, 30%, 20% from plants 1, 2, 3 with defect rates 2%, 3%, 5%. $P(D) = 0.010 + 0.009 + 0.010 = 0.029$, and a defective chip is from plant 3 with probability $0.010 / 0.029 \approx 0.34$.

> **Example (trick coin).** One of 50 coins has heads on both sides. A random coin shows 5 heads in 5 flips. $P(\text{trick} \mid 5H) = \frac{1 \cdot \frac{1}{50}}{\frac{1}{50} + \frac{1}{2^5} \cdot \frac{49}{50}} = \frac{32}{81} \approx 0.40$.

> **Example (knew or guessed).** A student knows the answer with probability $0.6$, otherwise guesses among 4 options. Given a correct answer, $P(\text{knew}) = \frac{0.6}{0.6 + 0.25 \cdot 0.4} = \frac{6}{7}$.

## Common mistakes
- Mixing ordered and unordered counting between numerator and denominator.
- Forgetting the leading-zero restriction when counting $k$-digit numbers.
- Computing $P(A \cap B)$ as $P(A)P(B)$ without checking independence.
- Confusing $P(A \mid B)$ with $P(B \mid A)$: Bayes is exactly the tool to turn one into the other.
- In Bayes problems, using the condition "both faulty" instead of the observed event "error reported" as $A$.

## In one minute
- Order matters? Repetition allowed? These two questions choose the counting formula.
- Classical probability = favourable / all, counted in the same model; "at least one" via the complement.
- Without replacement, "exactly $k$ marked": $\binom{M}{k}\binom{N-M}{n-k}/\binom{N}{n}$.
- $P(A \mid B) = P(A \cap B)/P(B)$; independence means $P(A \cap B) = P(A)P(B)$, which is not the same as disjointness.
- Total probability: split by a complete system of causes.
- Bayes: posterior = (likelihood $\times$ prior) / total probability of the observation.
