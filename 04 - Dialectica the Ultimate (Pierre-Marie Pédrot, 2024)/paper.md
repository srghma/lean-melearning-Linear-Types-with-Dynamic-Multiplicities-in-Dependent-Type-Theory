<!-- page 1 of 121 -->

## Dialectica the Ultimate

## Pierre-Marie Pédrot

INRIA

TLLA’24

08/07/24

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

1 / 41

<!-- page 2 of 121 -->

## In Media Res

## Today’s Menu

The most tricky question that I have been tormented with for a while

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

2 / 41

<!-- page 3 of 121 -->

## In Media Res

## Today’s Menu

The most tricky question that I have been tormented with for a while

« What the (He)LL am I am going to talk about at TLLA? »

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

2 / 41

<!-- page 4 of 121 -->

## In Media Res

## Today’s Menu

The most tricky question that I have been tormented with for a while

« What the (He)LL am I am going to talk about at TLLA? »

Just in case you entered this room by sheer mistake:

TLLA :≡ Trends in **Linear Logic** and Applications

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

2 / 41

<!-- page 5 of 121 -->

## In Media Res

## Today’s Menu

The most tricky question that I have been tormented with for a while

« What the (He)LL am I am going to talk about at TLLA? »

Just in case you entered this room by sheer mistake:

## TLLA :≡ Trends in Linear Logic and Applications

(It is still time to escape.)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

2 / 41

<!-- page 6 of 121 -->

## How do you do, fellow linear logicians?

Linear Logic?

LL was fashionable as an undergraduate

We had a group discussing the latest GoI trends and stuff

I betrayed linear logic right during my PhD (defended in 2015)

I think I have been mostly doing dependent type theory since then

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

3 / 41

<!-- page 7 of 121 -->

## How do you do, fellow linear logicians?

Linear Logic?

LL was fashionable as an undergraduate

We had a group discussing the latest GoI trends and stuff

I betrayed linear logic right during my PhD (defended in 2015)

I think I have been mostly doing dependent type theory since then

![Image block](doc:728a356/tier:standard/page:7/block:7)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

3 / 41

<!-- page 8 of 121 -->

## How do you do, fellow linear logicians?

Linear Logic?

LL was fashionable as an undergraduate

We had a group discussing the latest GoI trends and stuff

I betrayed linear logic right during my PhD (defended in 2015)

I think I have been mostly doing dependent type theory since then

![Image block](doc:728a356/tier:standard/page:8/block:7)

« Seriously, what I am going to talk about at TLLA? »

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

3 / 41

<!-- page 9 of 121 -->

## How I Learned to Stop Worrying and Love the Bang

## The universal solution to the TLLA problem

(Hint: it’s actually in the title.)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

4 / 41

<!-- page 10 of 121 -->

## How I Learned to Stop Worrying and Love the Bang

The universal solution to the TLLA problem

(Hint: it’s actually in the title.)

**Dialectica.**

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

4 / 41

<!-- page 11 of 121 -->

## How I Learned to Stop Worrying and Love the Bang

The universal solution to the TLLA problem

(Hint: it’s actually in the title.)

## Dialectica.

Shameless recycling: this was the topic of my PhD

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

4 / 41

<!-- page 12 of 121 -->

## How I Learned to Stop Worrying and Love the Bang

## The universal solution to the TLLA problem

(Hint: it’s actually in the title.)

## Dialectica.

Shameless recycling: this was the topic of my PhD

Advertisement-worthy: it is not taught around enough to my taste

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

4 / 41

<!-- page 13 of 121 -->

## How I Learned to Stop Worrying and Love the Bang

## The universal solution to the TLLA problem

(Hint: it’s actually in the title.)

## Dialectica.

Shameless recycling: this was the topic of my PhD

Advertisement-worthy: it is not taught around enough to my taste

Latent schizophrenia: it keeps appearing everywhere (and nobody sees it)

![Image block](doc:728a356/tier:standard/page:13/block:8)

Is this Dialectica in the

room with us right now?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

4 / 41

<!-- page 14 of 121 -->

## A Short, Mostly Wrong History of Dialectica

## Dialectica in a nutshell

The great ancestor of realizability

The name comes from the journal it was published in

Basically a fancy realizability model of HA<sup>ω</sup>into System T

Designed by Gödel in the 30’s but published in 1958

Extremely kludgy and antiquated

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

5 / 41

<!-- page 15 of 121 -->

## A Short, Mostly Wrong History of Dialectica

## Dialectica in a nutshell

The great ancestor of realizability

The name comes from the journal it was published in

Basically a fancy realizability model of HA<sup>ω</sup>into System T

Designed by Gödel in the 30’s but published in 1958

Extremely kludgy and antiquated

## The More You Know

In Über eine bisher noch nicht benützte Erweiterung des finiten Standpunktes, Gödel passes more time discussing α-conversion than the actual Dialectica interpretation.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

5 / 41

<!-- page 16 of 121 -->

## A Short, Mostly Wrong History of Dialectica

## Dialectica in a nutshell

The great ancestor of realizability

The name comes from the journal it was published in

Basically a fancy realizability model of HA<sup>ω</sup>into System T

Designed by Gödel in the 30’s but published in 1958

Extremely kludgy and antiquated

## The More You Know

In Über eine bisher noch nicht benützte Erweiterung des finiten Standpunktes, Gödel passes more time discussing α-conversion than the actual Dialectica interpretation.

(You have been warned.)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

5 / 41

<!-- page 17 of 121 -->

## Anatomy of a Dusty Realizability

If $\mathsf{HA}^{\omega}\vdash A$ then

∃.∀x. $A_{D}[\vec{u},\vec{x}]$

![Image block](doc:728a356/tier:standard/page:17/block:4)

![Image block](doc:728a356/tier:standard/page:17/block:5)

W(A)

Sequence of types Witness

C(A)

Sequence of types Counter

![Image block](doc:728a356/tier:standard/page:17/block:10)

W(A) → C(A) → Prop Orthogonality

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

6 / 41

<!-- page 18 of 121 -->

We Have Come to Realize

Legitimate question

What has this to do with LL?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

7 / 41

<!-- page 19 of 121 -->

We Have Come to Realize

Legitimate question

## What has this to do with LL?

On most connectives, Dialectica follows the BHK interpretation.

$$
\mathbb {W} (A \land B) = \mathbb {W} (A) \times \mathbb {W} (B)
$$

$$
\mathbb {W} (A \lor B) = \mathbb {W} (A) + \mathbb {W} (B)
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

7 / 41

<!-- page 20 of 121 -->

We Have Come to Realize

Legitimate question

## What has this to do with LL?

On most connectives, Dialectica follows the BHK interpretation.

$$
\mathbb {W} (A \land B) = \mathbb {W} (A) \times \mathbb {W} (B)
$$

$$
\mathbb {W} (A \lor B) = \mathbb {W} (A) + \mathbb {W} (B)
$$

That is, it is morally the same as Kreisel realizability

i.e. boring intuitionistic semantics

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

7 / 41

<!-- page 21 of 121 -->

We Have Come to Realize

Legitimate question

## What has this to do with LL?

On most connectives, Dialectica follows the BHK interpretation.

$$
\mathbb {W} (A \land B) = \mathbb {W} (A) \times \mathbb {W} (B)
$$

$$
\mathbb {W} (A \lor B) = \mathbb {W} (A) + \mathbb {W} (B)
$$

That is, it is morally the same as Kreisel realizability

i.e. boring intuitionistic semantics

... except the one important connective

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

7 / 41

<!-- page 22 of 121 -->

We Have Come to Realize

Legitimate question

## What has this to do with LL?

On most connectives, Dialectica follows the BHK interpretation.

$$
\mathbb {W} (A \land B) = \mathbb {W} (A) \times \mathbb {W} (B)
$$

$$
\mathbb {W} (A \lor B) = \mathbb {W} (A) + \mathbb {W} (B)
$$

That is, it is morally the same as Kreisel realizability

i.e. boring intuitionistic semantics

... except the one important connective

$$
A \to B
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

7 / 41

<!-- page 23 of 121 -->

## Implying this Makes Sense

There is more to arrows than just functions!

$$
\mathbb {W} (A \to B) = \left\{ \begin{array}{l} \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \end{array} \right.
$$

$$
\mathbb {C} (A \to B) = \mathbb {W} (A) \times \mathbb {C} (B)
$$

Functions have both a **forward** and a **backward** component.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

8 / 41

<!-- page 24 of 121 -->

## Implying this Makes Sense

There is more to arrows than just functions!

$$
\mathbb {W} (A \to B) = \left\{ \begin{array}{l} \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \end{array} \right.
$$

$$
\mathbb {C} (A \to B) \quad = \quad \mathbb {W} (A) \times \mathbb {C} (B)
$$

Functions have both a **forward** and a **backward** component.

A clear reminiscence of LL!

$$
! A \multimap B \cong B ^ {\perp} \multimap ? A ^ {\perp}
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

8 / 41

<!-- page 25 of 121 -->

## Beating a Dead Horse

Since De Paiva, it is well-known that Dialectica factorizes through LL

$$
\mathbb {W} (A \multimap B) = \left\{ \begin{array}{l} \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \end{array} \right.
$$

$$
\mathbb {C} (A \multimap B) \quad = \quad \mathbb {W} (A) \times \mathbb {C} (B)
$$

$$
\mathbb {W} (! A) \quad = \quad \mathbb {W} (A)
$$

$$
\mathbb {C} (! A) \quad = \quad \mathbb {W} (A) \Rightarrow \mathbb {C} (A)
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

9 / 41

<!-- page 26 of 121 -->

## Beating a Dead Horse

Since De Paiva, it is well-known that Dialectica factorizes through LL

$$
\mathbb {W} (A \multimap B) = \left\{ \begin{array}{l} \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \end{array} \right.
$$

$$
\mathbb {C} (A \multimap B) \quad = \quad \mathbb {W} (A) \times \mathbb {C} (B)
$$

W(!A)

C(!A)

$$
\mathbb {W} (A \to B) \cong \mathbb {W} (! A \multimap B)
$$

Reminder:

$$
\begin{array}{r l r} {\mathbb {W} (A \to B)} & = & {\left\{ \begin{array}{l} {\mathbb {W} (A) \Rightarrow \mathbb {W} (B)} \\ {\mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A)} \end{array} \right.} \end{array}
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

9 / 41

<!-- page 27 of 121 -->

## Can Dialectica Break Bricks?

## Actually, most∗ models of LL are Dialectica-like

Chu spaces

Dialectica categories

Double-glueing

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

10 / 41

<!-- page 28 of 121 -->

## Can Dialectica Break Bricks?

## Actually, most∗ models of LL are Dialectica-like

Chu spaces

Dialectica categories

Double-glueing

Nothing new here, nonetheless, it does not hurt to stress it.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

10 / 41

<!-- page 29 of 121 -->

## Can Dialectica Break Bricks?

## Actually, most∗ models of LL are Dialectica-like

Chu spaces

Dialectica categories

Double-glueing

Nothing new here, nonetheless, it does not hurt to stress it.

Empirical Observation

Dialectica is the most natural way to linearize an intuitionistic calculus

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

10 / 41

<!-- page 30 of 121 -->

Can Dialectica Break Bricks?

## Actually, most∗ models of LL are Dialectica-like

Chu spaces

Dialectica categories

Double-glueing

Nothing new here, nonetheless, it does not hurt to stress it.

## Empirical Observation

Dialectica is the most natural way to linearize an intuitionistic calculus

(∗) except maybe games, and even there if we squint enough there are weird similarities.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

10 / 41

<!-- page 31 of 121 -->

## The Horse that Did Not Stop Beating Itself to Death

Dialectica keeps popping everywhere

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

11 / 41

<!-- page 32 of 121 -->

## The Horse that Did Not Stop Beating Itself to Death

## Dialectica keeps popping everywhere

Some of these Dialectica-like constructs are well-known

Some are more obscure, e.g. sequential algorithms (cf. some workshop in Marseille)

Surprisingly, **obvious** but **deep** connections were only made recently

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

11 / 41

<!-- page 33 of 121 -->

## The Horse that Did Not Stop Beating Itself to Death

## Dialectica keeps popping everywhere

Some of these Dialectica-like constructs are well-known

Some are more obscure, e.g. sequential algorithms (cf. some workshop in Marseille)

Surprisingly, **obvious** but **deep** connections were only made recently

## Infomercial

This afternoon at LICS: Dialectica actually computes differentials

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

11 / 41

<!-- page 34 of 121 -->

## The Horse that Did Not Stop Beating Itself to Death

## Dialectica keeps popping everywhere

Some of these Dialectica-like constructs are well-known

Some are more obscure, e.g. sequential algorithms (cf. some workshop in Marseille)

Surprisingly, **obvious** but **deep** connections were only made recently

## Infomercial

This afternoon at LICS: Dialectica actually computes differentials

My now systematic reaction when faced with something related to LL

![Image block](doc:728a356/tier:standard/page:34/block:9)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

11 / 41

<!-- page 35 of 121 -->

## In This Talk

A 100% free idea for a research project!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

12 / 41

<!-- page 36 of 121 -->

## In This Talk

## A 100% free idea for a research project!

I am too lazy to write a paper on that

It is more efficient to point at the moon

Invited talks are great for dissemination of such knowledge

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

12 / 41

<!-- page 37 of 121 -->

## In This Talk

## A 100% free idea for a research project!

I am too lazy to write a paper on that

It is more efficient to point at the moon

Invited talks are great for dissemination of such knowledge

## Graded / quantitative types are a poor man’s Dialectica

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

12 / 41

<!-- page 38 of 121 -->

In This Talk

## A 100% free idea for a research project!

I am too lazy to write a paper on that

It is more efficient to point at the moon

Invited talks are great for dissemination of such knowledge

## Graded / quantitative types are a poor man’s Dialectica

More positively, Dialectica is a finer kind of graded types

Compatible with rich types (i.e. MLTT)

Dialectica as proof-relevant, higher-order complexity annotations

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

12 / 41

<!-- page 39 of 121 -->

## Part I Dialectica Done Right

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

13 / 41

<!-- page 40 of 121 -->

## Curry-Howard to the Rescue

## Let us present Dialectica as a program translation!

Without cheating too much

A rich language in the source: MLTT

The target will also be a variant of MLTT (some cheating involved here)

A variant of Moss-von Glehn model (a.k.a the Google Drive note by A. Bauer and myself)

![Image block](doc:728a356/tier:standard/page:40/block:7)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

14 / 41

<!-- page 41 of 121 -->

## Curry-Howard to the Rescue

## Let us present Dialectica as a program translation!

Without cheating too much

A rich language in the source: MLTT

The target will also be a variant of MLTT (some cheating involved here)

A variant of Moss-von Glehn model (a.k.a the Google Drive note by A. Bauer and myself)

![Image block](doc:728a356/tier:standard/page:41/block:7)

... but why?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

14 / 41

<!-- page 42 of 121 -->

## Curry-Howard to the Rescue

## Let us present Dialectica as a program translation!

Without cheating too much

A rich language in the source: MLTT

The target will also be a variant of MLTT (some cheating involved here)

A variant of Moss-von Glehn model (a.k.a the Google Drive note by A. Bauer and myself)

![Image block](doc:728a356/tier:standard/page:42/block:7)

... but why?

To get rid of most of Gödel’s hacks

To care about the equational theory

Because dependent types are cool, expressive and effective

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

14 / 41

<!-- page 43 of 121 -->

## MLTT for Dummies

## Do not panic

I am not expecting you to be experts in dependent types

⇝ MLTT is just a fancily-typed λ-calculus. (Any Agda or Coq user around?)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

15 / 41

<!-- page 44 of 121 -->

MLTT for Dummies

## Do not panic

I am not expecting you to be experts in dependent types

⇝ MLTT is just a fancily-typed λ-calculus. (Any Agda or Coq user around?)

## Otherwise

The major differences with your run-of-the-mill λ-calculus.

Types can depend on terms (duh!)

$$
\Pi (x: A). B
$$

The equational theory on terms lifts to the type layer

$$
\text {refl}: \Pi (A: \text {Type}) (x: A). x = x
$$

$$
(\text {refl} \mathbb {N} 2): 1 + 1 = 2
$$

Large elimination: build types by pattern-matching on positives

$\lambda (b:\mathbb{B}).$ if $b$ then $\mathbb{N}$ else $(\mathbb{N}\to \mathbb{N})$ : $\mathbb{B}\rightarrow$ Type

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

15 / 41

<!-- page 45 of 121 -->

Simpler? It Depends

Remember that in standard Dialectica, a type $A$ is converted to

a type W(A) a type C(A) a relation $\bot_{A}\subseteq \mathbb{W}(A)\times \mathbb{C}(A)$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

16 / 41

<!-- page 46 of 121 -->

## Simpler? It Depends

Remember that in standard Dialectica, a type A is converted to

a type W(A) a type C(A) a relation $\bot_{A}\subseteq \mathbb{W}(A)\times \mathbb{C}(A)$

Thanks to the added expressivity, we can conflate C(A) and ⊥A

An MLTT type A will be converted to

a type W(A)

a dependent type C(A) : W(A) → Type

No need for orthogonality, it is built into C!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

16 / 41

<!-- page 47 of 121 -->

## Simpler? It Depends

Remember that in standard Dialectica, a type A is converted to

a type W(A) a type C(A) a relation $\bot_{A}\subseteq \mathbb{W}(A)\times \mathbb{C}(A)$

Thanks to the added expressivity, we can conflate C(A) and ⊥A

An MLTT type A will be converted to

a type W(A)

a dependent type C(A) : W(A) → Type

No need for orthogonality, it is built into C!

Remark: for readability I will write C(A)⟨M⟩ for C(A) M.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

16 / 41

<!-- page 48 of 121 -->

Exponentially More Complex

We must validate the equational theory of MLTT

in particular the β-rule (i.e. we want a CCC)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

17 / 41

<!-- page 49 of 121 -->

## Exponentially More Complex

## We must validate the equational theory of MLTT

in particular the β-rule (i.e. we want a CCC)

... but the natural model arising from Dialectica is only a SMCC

the original Dialectica is not a program translation

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

17 / 41

<!-- page 50 of 121 -->

## Exponentially More Complex

## We must validate the equational theory of MLTT

in particular the β-rule (i.e. we want a CCC)

... but the natural model arising from Dialectica is only a SMCC

the original Dialectica is not a program translation

## We must introduce an additional structure M called abstract multisets

A generalization of finite multisets

Clearly there to handle exponentials

Bear with me...

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

17 / 41

<!-- page 51 of 121 -->

## Categorical Nonsense

## An abstract multiset structure is just a semiringoid!

A monad M with return and bind:

$$
\{\cdot \}: A \to \mathfrak {M} A \quad \gg : \mathfrak {M} A \to (A \to \mathfrak {M} B) \to \mathfrak {M} B
$$

that further has a commutative monoid structure:

$$
\varnothing : \mathfrak {M} A \quad \oplus : \mathfrak {M} A \to \mathfrak {M} A \to \mathfrak {M} A
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

18 / 41

<!-- page 52 of 121 -->

## Categorical Nonsense

## An abstract multiset structure is just a semiringoid!

A monad M with return and bind:

$$
\{\cdot \}: A \to \mathfrak {M} A \quad \gg : \mathfrak {M} A \to (A \to \mathfrak {M} B) \to \mathfrak {M} B
$$

that further has a commutative monoid structure:

$$
\varnothing : \mathfrak {M} A \quad \oplus : \mathfrak {M} A \rightarrow \mathfrak {M} A \rightarrow \mathfrak {M} A
$$

If you forget the parameter, equations are those of a semiring

$$
\{M \} \gg F \equiv F M \quad M \gg (\lambda x. \{x \}) \equiv M
$$

$$
(M \gg F) \gg G \equiv M \gg (\lambda x. F x \gg G)
$$

$$
\varnothing \oplus M \equiv M \qquad M \oplus \varnothing \equiv M \qquad (M \oplus N) \oplus P \equiv M \oplus (N \oplus P)
$$

$$
\varnothing \gg F \equiv \varnothing \quad M \gg (\lambda x. \varnothing) \equiv \varnothing
$$

$$
(M \oplus N) \gg F \equiv (M \gg F) \oplus (N \gg F) \quad M \gg (\lambda x. F \oplus G) \equiv (M \gg F) \oplus (M \gg G)
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

18 / 41

<!-- page 53 of 121 -->

## Categorical Nonsense

## An abstract multiset structure is just a semiringoid!

A monad M with return and bind:

$$
\{\cdot \}: A \to \mathfrak {M} A \quad \gg : \mathfrak {M} A \to (A \to \mathfrak {M} B) \to \mathfrak {M} B
$$

that further has a commutative monoid structure:

$$
\varnothing : \mathfrak {M} A \quad \oplus : \mathfrak {M} A \rightarrow \mathfrak {M} A \rightarrow \mathfrak {M} A
$$

If you forget the parameter, equations are those of a semiring

$$
\{M \} \gg F \equiv F M \quad M \gg (\lambda x. \{x \}) \equiv M
$$

$$
(M \gg F) \gg G \equiv M \gg (\lambda x. F x \gg G)
$$

$$
\varnothing \oplus M \equiv M \qquad M \oplus \varnothing \equiv M \qquad (M \oplus N) \oplus P \equiv M \oplus (N \oplus P)
$$

$$
\varnothing \gg F \equiv \varnothing \quad M \gg (\lambda x. \varnothing) \equiv \varnothing
$$

$$
(M \oplus N) \gg F \equiv (M \gg F) \oplus (N \gg F) \quad M \gg (\lambda x. F \oplus G) \equiv (M \gg F) \oplus (M \gg G)
$$

## Prototypical example: finite multisets

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

18 / 41

<!-- page 54 of 121 -->

The Translation, At Last

Assume Γ ⊢ M : A in MLTT.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

19 / 41

<!-- page 55 of 121 -->

## The Translation, At Last

Assume Γ ⊢ M : A in MLTT.

The Dialectica translation will produce **two** kinds of objects.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

19 / 41

<!-- page 56 of 121 -->

The Translation, At Last

Assume Γ ⊢ M : A in MLTT.

The Dialectica translation will produce **two** kinds of objects.

The **forward** translation:

$$
\mathbb {W} (\Gamma) \vdash [ M ]: \mathbb {W} (A)
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

19 / 41

<!-- page 57 of 121 -->

The Translation, At Last

Assume Γ ⊢ M : A in MLTT.

The Dialectica translation will produce **two** kinds of objects.

The **forward** translation:

$$
\mathbb {W} (\Gamma) \vdash [ M ]: \mathbb {W} (A)
$$

For **each** $x:X\in\Gamma$ , a **reverse** translation:

$$
\mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \to \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

Reminder:

$$
\mathfrak {M}: \text {Type} \to \text {Type} \quad \mathbb {W} (A): \text {Type} \quad \mathbb {C} (A): \mathbb {W} (A) \to \text {Type}
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

19 / 41

<!-- page 58 of 121 -->

The Translation, At Last

Assume Γ ⊢ M : A in MLTT.

The Dialectica translation will produce **two** kinds of objects.

The **forward** translation:

$$
\mathbb {W} (\Gamma) \vdash [ M ]: \mathbb {W} (A)
$$

For **each** $x:X\in \Gamma$ , a **reverse** translation:

$$
\mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \to \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

Reminder:

$$
\mathfrak {M}: \text {Type} \to \text {Type} \quad \mathbb {W} (A): \text {Type} \quad \mathbb {C} (A): \mathbb {W} (A) \to \text {Type}
$$

If $\| \Gamma \| = n,$ this means I have $n + 1$ objects!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

19 / 41

<!-- page 59 of 121 -->

## Motto

$\left[M\right]_x$ is a measure of the “number” of uses of x in M

$$
\mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \to \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

20 / 41

<!-- page 60 of 121 -->

Motto

$\left[M\right]_x$ is a measure of the “number” of uses of x in M

$$
\mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \to \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

In particular,

$$
\bullet \quad [ x ] _ {x} := \lambda \pi . \{\pi \} \quad \text {(dereliction)}
$$

$$
\bullet \quad [ y ] _ {x} := \lambda \pi . \varnothing \quad \text {if} x \neq y \quad (\text {weakening})
$$

noting that

$$
[ x ] := x
$$

(Reminder: $\mathbb{W}(\Gamma)\vdash [M]:\mathbb{W}(A))$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

20 / 41

<!-- page 61 of 121 -->

Motto

$\left[M\right]_x$ is a measure of the “number” of uses of x in M

$$
\mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \to \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

In particular,

$$
\bullet \quad [ x ] _ {x} := \lambda \pi . \{\pi \} \quad \text {(dereliction)}
$$

$$
\bullet \quad [ y ] _ {x} := \lambda \pi . \varnothing \quad \text {if} x \neq y \quad (\text {weakening})
$$

noting that

$$
[ x ] := x
$$

(Reminder: $\mathbb{W}(\Gamma)\vdash [M]:\mathbb{W}(A))$

Substitution lemma (contraction + promotion)

$$
[ M \{x := N \} ] _ {y} \pi \equiv ([ M ] _ {y} \{x := [ N ] \} \pi) \oplus ([ M ] _ {x} \{x := [ N ] \} \pi \gg [ N ] _ {y})
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

20 / 41

<!-- page 62 of 121 -->

## A Functional Functional Interpretation

There is no structure in our theory yet, let’s look at functions!

$$
\mathbb {W} (\Pi (x: A). B) \qquad := \left\{ \begin{array}{l} f: \Pi (x: \mathbb {W} (A)). \mathbb {W} (B) \\ \varphi : \Pi (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle \to \mathfrak {M} \mathbb {C} (A) \langle x \rangle \end{array} \right\}
$$

$$
\mathbb {C} (\Pi (x: A). B) \langle f, \varphi \rangle := \Sigma (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

21 / 41

<!-- page 63 of 121 -->

## A Functional Functional Interpretation

There is no structure in our theory yet, let’s look at functions!

$$
\mathbb {W} (\Pi (x: A). B) \qquad := \left\{ \begin{array}{l} f: \Pi (x: \mathbb {W} (A)). \mathbb {W} (B) \\ \varphi : \Pi (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle \to \mathfrak {M} \mathbb {C} (A) \langle x \rangle \end{array} \right\}
$$

$$
\mathbb {C} (\Pi (x: A). B) \langle f, \varphi \rangle := \Sigma (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle
$$

Up to dependent noise, this is the same as the simply typed variant!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

21 / 41

<!-- page 64 of 121 -->

## A Functional Functional Interpretation

There is no structure in our theory yet, let’s look at functions!

$$
\mathbb {W} (\Pi (x: A). B) \qquad := \left\{ \begin{array}{l} f: \Pi (x: \mathbb {W} (A)). \mathbb {W} (B) \\ \varphi : \Pi (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle \to \mathfrak {M} \mathbb {C} (A) \langle x \rangle \end{array} \right\}
$$

$$
\mathbb {C} (\Pi (x: A). B) \langle f, \varphi \rangle := \Sigma (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle
$$

Up to dependent noise, this is the same as the simply typed variant!

Forward translations are easy.

$$
\begin{array}{l l l} \left[ \lambda x. M \right] & := & (\lambda x. [ M ]), (\lambda x. [ M ] _ {x}) \\ \left[ M N \right] & := & [ M ]. 1 [ N ] \end{array}
$$

Recall: if Γ ⊢ M : A then $\mathbb{W}(\Gamma)\vdash [M]_x:\mathbb{C}(A)\langle [M]\rangle \to \mathfrak{M}\mathbb{C}(X)\langle x\rangle$ provided $x:X\in\Gamma$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

21 / 41

<!-- page 65 of 121 -->

Full Reverse

Reverse translations are quite a mouthful.

$$
[ \lambda x. M ] _ {x} := \lambda (x, \pi). [ M ] _ {x} \pi
$$

$$
[ M N ] _ {x} := \lambda \pi . ([ M ]. 2 [ N ] \pi) \oplus ([ M ] _ {x} ([ N ], \pi) \gg [ N ] _ {y})
$$

## Cheat Sheet

1. If Γ ⊢ M : A then $\mathbb{W}(\Gamma)\vdash [M]_x:\mathbb{C}(A)\langle [M]\rangle \to \mathfrak{M}\mathbb{C}(X)\langle x\rangle$ provided $x:X\in\Gamma$

$$
2. \mathbb {W} (\Pi (x: A). B) \quad := \left\{ \begin{array}{l} f: \Pi (x: \mathbb {W} (A)). \mathbb {W} (B) \\ \varphi : \Pi (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle \to \mathfrak {M} \mathbb {C} (A) \langle x \rangle \end{array} \right\}
$$

3. $\mathbb{C}(\Pi (x:A).B)\langle f,\varphi \rangle := \Sigma (x:\mathbb{W}(A)).\mathbb{C}(B)\langle f x\rangle$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

22 / 41

<!-- page 66 of 121 -->

Full Reverse

Reverse translations are quite a mouthful.

$$
[ \lambda x. M ] _ {x} := \lambda (x, \pi). [ M ] _ {x} \pi
$$

$$
[ M N ] _ {x} := \lambda \pi . ([ M ]. 2 [ N ] \pi) \oplus ([ M ] _ {x} ([ N ], \pi) \gg [ N ] _ {y})
$$

## Cheat Sheet

1. If $\Gamma \vdash M$ : A then $\mathbb{W}(\Gamma)\vdash [M]_x:\mathbb{C}(A)\langle [M]\rangle \to \mathfrak{M}\mathbb{C}(X)\langle x\rangle$ provided $x:X\in\Gamma$

2.

$$
\mathbb {W} (\Pi (x: A). B) \quad := \left\{ \begin{array}{l} f: \Pi (x: \mathbb {W} (A)). \mathbb {W} (B) \\ \varphi : \Pi (x: \mathbb {W} (A)). \mathbb {C} (B) \langle f x \rangle \to \mathfrak {M} \mathbb {C} (A) \langle x \rangle \end{array} \right\}
$$

3. $\mathbb{C}(\Pi (x:A).B)\langle f,\varphi \rangle := \Sigma (x:\mathbb{W}(A)).\mathbb{C}(B)\langle fx\rangle$

Application basically follows the substitution lemma.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

22 / 41

<!-- page 67 of 121 -->

## Positive Attitude

I have been bluffing you: a dependent C is only needed for positive types.

⇝ most of the dependent noise so far has been useless.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

23 / 41

<!-- page 68 of 121 -->

## Positive Attitude

I have been bluffing you: a dependent C is only needed for positive types.

⇝ most of the dependent noise so far has been useless.

I don’t want to enter details, here is a quick sketch of sum types:

$$
\mathbb {W} (A + B)
$$

$$
:= \quad \mathbb {W} (A) + \mathbb {W} (B)
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

23 / 41

<!-- page 69 of 121 -->

## Positive Attitude

I have been bluffing you: a dependent C is only needed for positive types.

⇝ most of the dependent noise so far has been useless.

I don’t want to enter details, here is a quick sketch of sum types:

$$
\mathbb {W} (A + B) \quad := \quad \mathbb {W} (A) + \mathbb {W} (B)
$$

$$
\mathbb {C} (A + B) \langle \text {inl} M \rangle := \mathbb {C} (A) \langle M \rangle
$$

$$
\mathbb {C} (A + B) \langle \text {inr} N \rangle := \mathbb {C} (B) \langle N \rangle
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

23 / 41

<!-- page 70 of 121 -->

## Positive Attitude

I have been bluffing you: a dependent C is only needed for positive types.

⇝ most of the dependent noise so far has been useless.

I don’t want to enter details, here is a quick sketch of sum types:

$$
\mathbb {W} (A + B) \quad := \quad \mathbb {W} (A) + \mathbb {W} (B)
$$

$$
\mathbb {C} (A + B) \langle \text {inl} M \rangle := \mathbb {C} (A) \langle M \rangle
$$

$$
\mathbb {C} (A + B) \langle \text {inr} N \rangle := \mathbb {C} (B) \langle N \rangle
$$

⇝ term translation follows the leading motto

Variable use in inl M and inr M is obvious

Variable use in

case M with inl $x\to N_{1}$ | inr $y\to N_{2}$

comes from either M or $N_{i}$ depending on M

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

23 / 41

<!-- page 71 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 72 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\mathbb{W}(\text{Type}) \quad := \quad \{\mathbf{W} : \text{Type}; \mathbf{C} : \mathbf{W} \to \text{Type}\}$
$\mathbb{C}(\text{Type})\langle \mathbf{W}, \mathbf{C}\rangle \quad := \quad \text{whatever}$
</div>

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 73 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\begin{array}{ll}\mathbb{W}(\text{Type}) &amp; := \{\mathbf{W}:\text{Type};\mathbf{C}:\mathbf{W}\to \text{Type}\} \\ \mathbb{C}(\text{Type})\langle \mathbf{W},\mathbf{C}\rangle &amp; := \text{whatever} \end{array}$

$\mathbb{W}(A):=[A].\mathbf{W}\quad\mathbb{C}(A):=[A].\mathbf{C}$
</div>

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 74 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\begin{array}{lll}\mathbb{W}(\text{Type}) &amp; := &amp; \{\mathbf{W}:\text{Type};\mathbf{C}:\mathbf{W}\to \text{Type}\} \\ \mathbb{C}(\text{Type})\langle \mathbf{W},\mathbf{C}\rangle &amp; := &amp; \text{whatever} \end{array}$
</div>

$$
\mathbb {W} (A) := [ A ]. \mathbf {W} \quad \mathbb {C} (A) := [ A ]. \mathbf {C}
$$

$\sim\rightarrow$ for the forward translation of a type A we have little choice

$$
[ A ] := (\mathbb {W} (A), \mathbb {C} (A))
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 75 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

$$
\begin{array}{l l l} \mathbb {W} (\text {Type}) & := & \{\text {\bf W}: \text {Type}; \text {\bf C}: \text {\bf W} \to \text {Type} \} \\ \mathbb {C} (\text {Type}) \langle \text {\bf W}, \text {\bf C} \rangle & := & \text {whatever} \end{array}
$$

$$
\mathbb {W} (A) := [ A ]. \mathbf {W} \quad \mathbb {C} (A) := [ A ]. \mathbf {C}
$$

$\sim\rightarrow$ for the forward translation of a type A we have little choice

$$
[ A ] := (\mathbb {W} (A), \mathbb {C} (A))
$$

$\sim\rightarrow$ for the reverse translation, no constraints

(“types do not use resources”)

$$
[ A ] _ {x} := \lambda \pi . \emptyset
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 76 of 121 -->

## The Universal Property of Universes

As usual in effectful models of MLTT, types-as-terms are underspecified

$$
\begin{array}{l l l} \mathbb {W} (\text {Type}) & := & \{\text {\bf W}: \text {Type}; \text {\bf C}: \text {\bf W} \to \text {Type} \} \\ \mathbb {C} (\text {Type}) \langle \text {\bf W}, \text {\bf C} \rangle & := & \text {whatever} \end{array}
$$

$$
\mathbb {W} (A) := [ A ]. \mathbf {W} \quad \mathbb {C} (A) := [ A ]. \mathbf {C}
$$

$\sim\rightarrow$ for the forward translation of a type A we have little choice

$$
[ A ] := (\mathbb {W} (A), \mathbb {C} (A))
$$

$\sim\rightarrow$ for the reverse translation, no constraints

(“types do not use resources”)

$$
[ A ] _ {x} := \lambda \pi . \emptyset
$$

A lot of somewhat arbitrary choices

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

24 / 41

<!-- page 77 of 121 -->

Trust me

## We have defined a model of MLTT.

If $\Gamma \vdash M: A,$

$\mathbb{W}(\Gamma)\vdash [M]:\mathbb{W}(A)$

O $\mathbb{W}(\Gamma)\vdash [M]_x:\mathbb{C}(A)\langle [M]\rangle \to \mathfrak{M}\mathbb{C}(X)\langle x\rangle$ for all $x:X\in \Gamma$

and similarly for conversion.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

25 / 41

<!-- page 78 of 121 -->

## Part II

## ALWAYS HAS BEEN

![Image block](doc:728a356/tier:standard/page:78/block:3)

WAIT, IT'S ALL DIALECTICA?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

26 / 41

<!-- page 79 of 121 -->

## A Resourceful Take

## People in type theory want to track resources

for efficiency

for security / privacy

for the love of LL

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

27 / 41

<!-- page 80 of 121 -->

## A Resourceful Take

## People in type theory want to track resources

for efficiency

for security / privacy

for the love of LL

## Various names for somewhat similar systems

Graded type theories (à la Orchard)

Quantitative type theories (à la McBride-Atkey)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

27 / 41

<!-- page 81 of 121 -->

## A Resourceful Take

## People in type theory want to track resources

for efficiency

for security / privacy

for the love of LL

## Various names for somewhat similar systems

Graded type theories (à la Orchard)

Quantitative type theories (à la McBride-Atkey)

As a first-order approximation I will lump them together here

I will gloss over the differences

and deliberately ignore some technicalities

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

27 / 41

<!-- page 82 of 121 -->

## Get in the Ring

## Typically, fix a resource semi-ring (M, +, ×).

⇝ used to assign a measure to variable use

0 means not used

1 is exactly once

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

28 / 41

<!-- page 83 of 121 -->

## Get in the Ring

## Typically, fix a resource semi-ring (M, +, ×).

⇝ used to assign a measure to variable use

0 means not used

1 is exactly once

⇝ you tend to expect a little bit more structure

an order ≤ compatible with the semi-ring operations

often a maximal absorbing element ω

sometimes a max operation ⊔

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

28 / 41

<!-- page 84 of 121 -->

## Get in the Ring

## Typically, fix a resource semi-ring (M, +, ×).

⇝ used to assign a measure to variable use

0 means not used

1 is exactly once

⇝ you tend to expect a little bit more structure

an order ≤ compatible with the semi-ring operations

often a maximal absorbing element ω

sometimes a max operation ⊔

Simplest example is $0 \leq 1 \leq \omega$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

28 / 41

<!-- page 85 of 121 -->

Varying Variables

## Variables are annotated by the semi-ring

$$
x _ {1}: _ {\alpha_ {1}} X _ {1}, \dots x: _ {\alpha_ {n}} X _ {n} \vdash M: A
$$

where $\alpha_{i}:\mathbb{M}$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

29 / 41

<!-- page 86 of 121 -->

Varying Variables

## Variables are annotated by the semi-ring

$$
x _ {1}: _ {\alpha_ {1}} X _ {1}, \ldots x: _ {\alpha_ {n}} X _ {n} \vdash M: A
$$

where $\alpha_{i}:\mathbb{M}$

$\rightsquigarrow$ the semi-ring structure lifts to contexts naturally.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

29 / 41

<!-- page 87 of 121 -->

Varying Variables

## Variables are annotated by the semi-ring

$$
x _ {1}: _ {\alpha_ {1}} X _ {1}, \dots x: _ {\alpha_ {n}} X _ {n} \vdash M: A
$$

where $\alpha_{i}:\mathbb{M}$

$\sim\rightarrow$ the semi-ring structure lifts to contexts naturally.

Once again, more subtleties in practice

GrTT has a separate annotation for term / type usage

QTT also annotates the sequent itself

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

29 / 41

<!-- page 88 of 121 -->

Varying Variables

## Variables are annotated by the semi-ring

$$
x _ {1}: _ {\alpha_ {1}} X _ {1}, \dots x: _ {\alpha_ {n}} X _ {n} \vdash M: A
$$

where $\alpha_{i}:\mathbb{M}$

$\sim\rightarrow$ the semi-ring structure lifts to contexts naturally.

Once again, more subtleties in practice

GrTT has a separate annotation for term / type usage

QTT also annotates the sequent itself

We should concentrate on the big picture!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

29 / 41

<!-- page 89 of 121 -->

Grading Types

## Types and terms are annotated accordingly

$$
A, B: := \dots \mid \Pi (x: _ {\alpha} A). B \mid \dots
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

30 / 41

<!-- page 90 of 121 -->

## Grading Types

## Types and terms are annotated accordingly

$$
A, B: := \dots \mid \Pi (x: _ {\alpha} A). B \mid \dots
$$

Some typing rules are expected

$$
0 \Gamma , x: _ 1 A \vdash x: A
$$

$$
\Gamma , x: _ {\alpha} A \vdash M: B
$$

$$
\Gamma \vdash \lambda x. M: \Pi (x: _ {\alpha} A). B
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

30 / 41

<!-- page 91 of 121 -->

Grading Types

## Types and terms are annotated accordingly

$$
A, B: := \dots \mid \Pi (x: _ {\alpha} A). B \mid \dots
$$

Some typing rules are expected

$$
0 \Gamma , x: _ 1 A \vdash x: A
$$

$$
\frac {\Gamma , x : _ {\alpha} A \vdash M : B}{\Gamma \vdash \lambda x . M : \Pi (x : _ {\alpha} A) . B}
$$

Sprinkle with subtyping induced by ≤

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

30 / 41

<!-- page 92 of 121 -->

Apply Copiously

## More interesting is the case of application!

$$
\Gamma \sim \Delta
$$

$$
\Gamma \vdash M: \Pi (x: _ {\alpha} A). B
$$

$$
\Delta \vdash N \colon A
$$

$$
\Gamma + (\alpha \times \Delta) \vdash M N: B \{x := N \}
$$

where $\Gamma \sim \Delta$ means Γ and Δ are the same context up to annotations.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

31 / 41

<!-- page 93 of 121 -->

Apply Copiously

## More interesting is the case of application!

$$
\Gamma \sim \Delta
$$

$$
\Gamma \vdash M: \Pi (x: _ {\alpha} A). B
$$

$$
\Delta \vdash N \colon A
$$

$$
\Gamma + (\alpha \times \Delta) \vdash M N: B \{x := N \}
$$

where $\Gamma \sim \Delta$ means Γ and Δ are the same context up to annotations.

This is really where the semi-ring structure shines!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

31 / 41

<!-- page 94 of 121 -->

The Sad Truth

Why are graded types too limited?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

32 / 41

<!-- page 95 of 121 -->

The Sad Truth

Why are graded types too limited?

## The semi-ring gives very little expressivity!

Poor language of annotations

Despairingly simple-typed

Often needs to overapproximate

Not very modular

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

32 / 41

<!-- page 96 of 121 -->

The Sad Truth

Why are graded types too limited?

## The semi-ring gives very little expressivity!

Poor language of annotations

Despairingly simple-typed

Often needs to overapproximate

Not very modular

Let me give some examples of increasing annoyance

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

32 / 41

<!-- page 97 of 121 -->

There is no Alternative

How to type:

if M then $N_{1}$ else $N_{2}$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

33 / 41

<!-- page 98 of 121 -->

## There is no Alternative

How to type:

if M then $N_{1}$ else $N_{2}$

Solution 1:

ask that $N_{i}$ use variables the same number of times

... and hope that subtyping will save you

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

33 / 41

<!-- page 99 of 121 -->

## There is no Alternative

How to type:

## if M then $N_{1}$ else $N_{2}$

Solution 1:

ask that $N_{i}$ use variables the same number of times

... and hope that subtyping will save you

## Solution 2:

assume finite semi-lattice structure

claim that the variable uses in branches are the max from $N_{i}$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

33 / 41

<!-- page 100 of 121 -->

## There is no Alternative

How to type:

if M then $N_{1}$ else $N_{2}$

Solution 1:

ask that $N_{i}$ use variables the same number of times

... and hope that subtyping will save you

Solution 2:

assume finite semi-lattice structure

claim that the variable uses in branches are the max from $N_{i}$

Both are overapproximations: it actually depends on M

if M then (if M then $N_{1}$ else $N_{2}$ else $N_{3}$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

33 / 41

<!-- page 101 of 121 -->

## There is no Countable Alternative

This was the easy one! There are only two branches for B.

**And if we want to quantitatively type a recursion on** N?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

34 / 41

<!-- page 102 of 121 -->

## There is no Countable Alternative

This was the easy one! There are only two branches for B.

## And if we want to quantitatively type a recursion on N?

Solution 1 works but it’s a wild overapproximation

Solution 2 requires the semiring to be a countably complete lattice

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

34 / 41

<!-- page 103 of 121 -->

## There is no Countable Alternative

## This was the easy one! There are only two branches for B.

## And if we want to quantitatively type a recursion on N?

Solution 1 works but it’s a wild overapproximation

Solution 2 requires the semiring to be a countably complete lattice

Both solutions are quite bad.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

34 / 41

<!-- page 104 of 121 -->

## I Want My Functions Back

It is actually worse: HO functions are basically broken

$$
(A \to_ {\alpha} B) \to_ {\beta} C
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

35 / 41

<!-- page 105 of 121 -->

## I Want My Functions Back

It is actually worse: HO functions are basically broken

$$
(A \to_ {\alpha} B) \to_ {\beta} C
$$

**The number of uses** α **is fixed once and for all**

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

35 / 41

<!-- page 106 of 121 -->

## I Want My Functions Back

It is actually worse: HO functions are basically broken

$$
(A \to_ {\alpha} B) \to_ {\beta} C
$$

**The number of uses** α **is fixed once and for all**

This completely prevents a fine analysis of its resources

What happens when the number of calls is not static?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

35 / 41

<!-- page 107 of 121 -->

## I Want My Functions Back

It is actually worse: HO functions are basically broken

$$
(A \to_ {\alpha} B) \to_ {\beta} C
$$

**The number of uses** α **is fixed once and for all**

This completely prevents a fine analysis of its resources

What happens when the number of calls is not static?

What happens in practice: (a.k.a. fancy subtyping doesn’t work)

0 ⇝ runtime irrelevant terms (e.g. types)

1 ⇝ extremely rare cases (e.g. linear state-passing)

ω ⇝ all other cases

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

35 / 41

<!-- page 108 of 121 -->

## I Want My Functions Back

It is actually worse: HO functions are basically broken

$$
(A \to_ {\alpha} B) \to_ {\beta} C
$$

**The number of uses** α **is fixed once and for all**

This completely prevents a fine analysis of its resources

What happens when the number of calls is not static?

What happens in practice: (a.k.a. fancy subtyping doesn’t work)

0 ⇝ runtime irrelevant terms (e.g. types)

1 ⇝ extremely rare cases (e.g. linear state-passing)

ω ↻ all other cases

You have just reinvented a single runtime irrelevant modality

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

35 / 41

<!-- page 109 of 121 -->

## Obvious Progaganda is Obvious

To be fair, there have been proposals to extend the expressivity

... but in my opinion these are very contrived.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

36 / 41

<!-- page 110 of 121 -->

## Obvious Progaganda is Obvious

To be fair, there have been proposals to extend the expressivity

... but in my opinion these are very contrived.

What if I told you

![Image block](doc:728a356/tier:standard/page:110/block:5)

we already have a solution?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

36 / 41

<!-- page 111 of 121 -->

## Obvious Progaganda is Obvious

To be fair, there have been proposals to extend the expressivity

... but in my opinion these are very contrived.

What if I told you

![Image block](doc:728a356/tier:standard/page:111/block:5)

we already have a solution?

## DIALECTICA

(what a surprise!)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

36 / 41

<!-- page 112 of 121 -->

## The Main Idea

The semi-ring annotations should depend on terms

This is literally the only reason why we had to overapproximate.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

37 / 41

<!-- page 113 of 121 -->

## The Main Idea

The semi-ring annotations should depend on terms

This is literally the only reason why we had to overapproximate.

A function should tell you **dynamically** its argument measure

Pattern-matching measure should depend on the scrutinee

This clearly requires dependent types

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

37 / 41

<!-- page 114 of 121 -->

## The Main Idea

The semi-ring annotations should depend on terms

This is literally the only reason why we had to overapproximate.

A function should tell you **dynamically** its argument measure

Pattern-matching measure should depend on the scrutinee

This clearly requires dependent types

For this, we need to turn $x:\alpha$ X into something that looks like

$$
\Gamma \vdash M: A \quad \text {and} \quad x: X \in \Gamma \quad \rightsquigarrow \quad \alpha_ {x} (M): \mathcal {O} _ {A} ^ {\Gamma} (X) \to \mathbb {M}
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

37 / 41

<!-- page 115 of 121 -->

## The Main Idea

The semi-ring annotations should depend on terms

This is literally the only reason why we had to overapproximate.

A function should tell you **dynamically** its argument measure

Pattern-matching measure should depend on the scrutinee

This clearly requires dependent types

For this, we need to turn $x:\alpha$ X into something that looks like

$$
\Gamma \vdash M: A \quad \text {and} \quad x: X \in \Gamma \quad \rightsquigarrow \quad \alpha_ {x} (M): \mathcal {O} _ {A} ^ {\Gamma} (X) \to \mathbb {M}
$$

## Wait, this is a Déjà Vu

$$
\Gamma \vdash M: A \text {and} x: X \in \Gamma \rightsquigarrow \mathbb {W} (\Gamma) \vdash [ M ] _ {x}: \mathbb {C} (A) \langle [ M ] \rangle \rightarrow \mathfrak {M} \mathbb {C} (X) \langle x \rangle
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

37 / 41

<!-- page 116 of 121 -->

A Bug In the Semi-Ring Matrix

## What has been seen cannot be unseen

$$
[ x ] _ {y} \pi := \varnothing \quad [ x ] _ {x} \pi := \{\pi \}
$$

$$
[ \lambda y. M ] _ {x} (y, \pi) := [ M ] _ {x} \pi
$$

$$
\begin{array}{c c} & [ M ] _ {x} ([ N ], \pi) \\ [ M N ] _ {x} \pi := & \oplus \\ & ([ M ]. 2 [ N ] \pi \gg = [ N ] _ {x}) \end{array}
$$

$$
0 \Gamma , x: _ {1} A \vdash x: A
$$

$$
\frac {\Gamma , x : _ {\alpha} A \vdash M : B}{\Gamma \vdash \lambda x . M : \Pi (x : _ {\alpha} A) . B}
$$

$$
\frac {\Gamma \vdash M : \Pi (x : _ {\alpha} A) . B \qquad \Delta \vdash N : A}{\Gamma + (\alpha \times \Delta) \vdash M N : B \{x : = N \}}
$$

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

38 / 41

<!-- page 117 of 121 -->

## Dialectica, Dialectica Everywhere

## Dialectica is the HO dependent graded type of a term

The semiring is replaced by its oidification (a monad + comm. add. monoid)

Semiring values are now higher-order objects

In particular they depend on the arguments

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

39 / 41

<!-- page 118 of 121 -->

## Dialectica, Dialectica Everywhere

## Dialectica is the HO dependent graded type of a term

The semiring is replaced by its oidification (a monad + comm. add. monoid)

Semiring values are now higher-order objects

In particular they depend on the arguments

## This solves the graded expressivity issue

⇝ When pattern-matching over M : B, α ⊔ β becomes basically

if M then α else β

⇝ The argument of a function f has a now a highly dynamic annotation

$$
\varphi : \Pi (x: \mathbb {W} (A)) (\pi : \mathbb {C} (B) \langle f x \rangle). \mathfrak {M} \mathbb {C} (A) \langle x \rangle
$$

(before: a fixed M)

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

39 / 41

<!-- page 119 of 121 -->

So What?

## I don’t know what to do of this

Is it known? Is it useful? It is practical?

Can we get a decidable type system?

Towards a full-blown synthetic complexity theory?

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

40 / 41

<!-- page 120 of 121 -->

So What?

## I don’t know what to do of this

Is it known? Is it useful? It is practical?

Can we get a decidable type system?

Towards a full-blown synthetic complexity theory?

What do you think about all this?

## ⇝ this is a call for help!

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

40 / 41

<!-- page 121 of 121 -->

Scribitur ad narrandum, non ad probandum

## Thanks for your attention.

P.-M. Pédrot (INRIA)

Dialectica the Ultimate

08/07/24

41 / 41