<!-- page 1 of 166 -->

## An Introduction to Dialectica Realizability

![Image block](doc:ae9a264/tier:standard/page:1/block:2)

Pierre-Marie Pédrot

INRIA

22th July 2016

![Image block](doc:ae9a264/tier:standard/page:1/block:6)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

1 / 101

<!-- page 2 of 166 -->

Once upon a time...

Cataclysm: Gödel’s incompleteness theorem (1931)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

2 / 101

<!-- page 3 of 166 -->

Once upon a time...

Cataclysm: Gödel’s incompleteness theorem (1931)

We do not fight alienation with an alienated logic.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

2 / 101

<!-- page 4 of 166 -->

## Once upon a time...

Cataclysm: Gödel’s incompleteness theorem (1931)

We do not fight alienation with an alienated logic.

Justifying arithmetic differently

... Intuitionistic logic!

Double-negation translation (1933)

Dialectica (30’s, published in 1958)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

2 / 101

<!-- page 5 of 166 -->

## Once upon a time...

The name comes from the journal it was published in

Also known as Gödel’s functional interpretation

Strange beast typical of German-style logic

![Image block](doc:ae9a264/tier:standard/page:5/block:5)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

3 / 101

<!-- page 6 of 166 -->

1 Overview

2 Gödel’s Dialectica Translation

3 Realizing more by Working more

4 Curry-Howard at the rescue

5 Enters Linear Logic

6 Intepretation of the λ-calculus

7 Towards CC<sup>ω</sup>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

4 / 101

<!-- page 7 of 166 -->

## Part I Undusting Dialectica

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

5 / 101

<!-- page 8 of 166 -->

Overview 2 Gödel’s Dialectica Translation 3 Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus 7 Towards CC<sup>ω</sup>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

6 / 101

<!-- page 9 of 166 -->

Overview

What is Dialectica?

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

7 / 101

<!-- page 10 of 166 -->

Overview

## What is Dialectica?

A realizability interpretation of HA

That preserves intuitionistic content (∨, ∃)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

7 / 101

<!-- page 11 of 166 -->

Overview

## What is Dialectica?

A realizability interpretation of HA

That preserves intuitionistic content (∨, ∃)

But interprets two semi-classical principles:

Markov’s principle

Independence of premises

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

7 / 101

<!-- page 12 of 166 -->

Overview

## What is Dialectica?

A realizability interpretation of HA

That preserves intuitionistic content (∨, ∃)

But interprets two semi-classical principles:

Markov’s principle

Independence of premises

Let us discuss each point in more detail.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

7 / 101

<!-- page 13 of 166 -->

## Realizability?

Consider some target programming language

Define a meta notion of a program p realizing a formula A

$$
p \Vdash A
$$

Extract proofs to programs

$$
\pi \vdash A \quad \rightsquigarrow \quad \pi^ {\bullet} \Vdash A
$$

Preserve soundness

there is no p s.t. p ⊩ ⊥

Hope it realizes more

there are $p,A$ s.t. $p\Vdash A$ but no $\pi \vdash A$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

8 / 101

<!-- page 14 of 166 -->

## Realizability!

## Some interesting remarks:

Dialectica somehow predates the notion of realizability

Kleene ∼ 1945

Kreisel ∼ 1959

Actually Kreisel realizability is a byproduct of Dialectica

Kreisel: “Dialectica too complicated, let us do simpler!”

You’ve been warned...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

9 / 101

<!-- page 15 of 166 -->

Preserves intuitionistic content?

This means that:

A realizer of $A\lor B$ provides you with

a realizer of A or a realizer of B

A realizer of $\exists x:\mathbb{N}.A$ provides you with

an integer n and realizer of $A[x:=n]$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

10 / 101

<!-- page 16 of 166 -->

Markov’s principle?

$$
\mathsf {M P} \frac {\neg (\forall n \in \mathbb {N} . \neg P n)}{\exists n \in \mathbb {N} . P n}
$$

Naive computational justification: unbounded loop

Requires P decidable

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

11 / 101

<!-- page 17 of 166 -->

Independence of Premises?

$$
\frac {P \to \exists m \in \mathbb {N} . Q m}{\exists m \in \mathbb {N} . P \to Q m} \mathsf {I P}
$$

Requires P computationally irrelevant (e.g. $P:=\neg P^{\prime}$

Naive computational justification: dummy argument

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

12 / 101

<!-- page 18 of 166 -->

## Warning

I’ll present the historical version of Gödel

Features a lot of horrible kludges, hacks and tricks

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

13 / 101

<!-- page 19 of 166 -->

## Warning

I’ll present the historical version of Gödel

Features a lot of horrible kludges, hacks and tricks

... yet in a modernized fashion

⇝ in particular, stick to classical realizability Zeitgeist ⇝ terms, types, stacks, orthogonality...

So that it is readable by a computer scientist!

Cleaned-up version afterwards

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

13 / 101

<!-- page 20 of 166 -->

## Warning

I’ll present the historical version of Gödel

Features a lot of horrible kludges, hacks and tricks

... yet in a modernized fashion ⇝ in particular, stick to classical realizability Zeitgeist ⇝ terms, types, stacks, orthogonality...

So that it is readable by a computer scientist!

Cleaned-up version afterwards

![Image block](doc:ae9a264/tier:standard/page:20/block:7)

Wunderbar...

![Image block](doc:ae9a264/tier:standard/page:20/block:9)

Ça valide ça?

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

13 / 101

<!-- page 21 of 166 -->

1 Overview 2 Gödel’s Dialectica Translation 3 Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus 7 Towards CC<sup>ω</sup>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

14 / 101

<!-- page 22 of 166 -->

## Source theory

We will look at the translation of Heyting arithmetic.

Intuitionistic

First-order, one-sorted over integers

Usual natural deduction on sequents $\Gamma \vdash A$

Usual axioms for integers

$$
t, u: := x \mid \mathbf {0} \mid \mathbf {S} t \mid t + u \mid t \times u
$$

$$
A, B: := \bot \mid \top \mid A \lor B \mid A \land B \mid A \to B \mid \forall x. A \mid \exists x. A \mid t = u
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

15 / 101

<!-- page 23 of 166 -->

## Source theory

We will look at the translation of Heyting arithmetic.

Intuitionistic

First-order, one-sorted over integers

Usual natural deduction on sequents $\Gamma \vdash A$

Usual axioms for integers

$$
t, u: := x \mid \mathbf {0} \mid \mathbf {S} t \mid t + u \mid t \times u
$$

$$
A, B: := \bot \mid \top \mid A \lor B \mid A \land B \mid A \to B \mid \forall x. A \mid \exists x. A \mid t = u
$$

I’ll not present the rules for it is annoying...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

15 / 101

<!-- page 24 of 166 -->

Target language

We’ll use Gödel’s famous System T.

Pedantic name for simply-typed λ-calculus + integers

Very limited, this will require a lot of hacks

$$
\sigma , \tau : := \mathbb {N} \mid \sigma \Rightarrow \tau
$$

$$
M, N: := x \mid \lambda x. M \mid M N \mid 0 \mid \texttt {S} M \mid \texttt {r e c} M N P
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

16 / 101

<!-- page 25 of 166 -->

## Target language (typing)

## We’ll use usual simple types, together with

<table><tr><td> $\overline{\Gamma\vdash0:\mathbb{N}}$ </td><td colspan="2"> $\frac{\Gamma\vdash M:\mathbb{N}}{\Gamma\vdash\mathsf{S}M:\mathbb{N}}$ </td></tr><tr><td> $\Gamma\vdash N_0:\sigma$ </td><td> $\Gamma\vdash N_S:\mathbb{N}\Rightarrow\sigma\Rightarrow\sigma$ </td><td> $\Gamma\vdash M:\mathbb{N}$ </td></tr><tr><td colspan="3"> $\overline{\Gamma\vdash\mathsf{rec}N_0N_SM:\sigma}$ </td></tr></table>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

17 / 101

<!-- page 26 of 166 -->

Target language (reduction)

Again, this is the usual λ-calculus plus integer recursion.

$$
\begin{array}{l l l} (\lambda x. M) N & \rightarrow_ {\beta} & M [ x := N ] \\ \mathbf {r e c} N _ {0} N _ {S} 0 & \rightarrow_ {\beta} & N _ {0} \\ \mathbf {r e c} N _ {0} N _ {S} (\mathsf {S} M) & \rightarrow_ {\beta} & N _ {S} M (\mathbf {r e c} N _ {0} N _ {S} M) \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

18 / 101

<!-- page 27 of 166 -->

Meta-theory

I don’t want to dwell too much on this, but

We’ll reason intuitionistically all of the time

Mostly about term equivalence generated by →β

No fancy stuff

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

19 / 101

<!-- page 28 of 166 -->

## Hacking in System T

There are many things we’re lacking in System T!

booleans

pairs

algebraic datatypes

...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

20 / 101

<!-- page 29 of 166 -->

## Hacking in System T

There are many things we’re lacking in System T!

booleans

pairs

algebraic datatypes

...

We actually need them for the Dialectica interpretation...

Let us do a bit of assembly to emulate them.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

20 / 101

<!-- page 30 of 166 -->

Booleans

```txt
That one is easy!
  B := N
  tt := 0
  ff := S 0
  if M then N else P := rec N (λ__ .P) M
```

Everything works as expected.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

21 / 101

<!-- page 31 of 166 -->

Sequences

That one is hairy... I’ll consider sequences of

System T types: $\vec{\sigma}$

System T terms: $\vec{M}$

Variables: $\vec{x}$

and I’ll write

empty sequence ∅

concatenation $\vec{M};\vec{N}$

implicit lifting from an object to a singleton

and forget about the ⃗· when I’m fed up with it.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

22 / 101

<!-- page 32 of 166 -->

Sequences (moar)

Due to associativity, there are natural notations for sequences:

$$
\vec {\sigma} \Rightarrow \tau := \sigma_ {1} \Rightarrow \dots \Rightarrow \sigma_ {n} \Rightarrow \tau
$$

$$
\sigma \Rightarrow \vec {\tau} := (\sigma \Rightarrow \tau_ {1}); \dots ; (\sigma \Rightarrow \tau_ {n})
$$

(a type)

(a sequence of types)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

23 / 101

<!-- page 33 of 166 -->

Sequences (moar)

Due to associativity, there are natural notations for sequences:

$$
\begin{array}{r c l} \vec {\sigma} \Rightarrow \tau & := & \sigma_ {1} \Rightarrow \dots \Rightarrow \sigma_ {n} \Rightarrow \tau \\ \sigma \Rightarrow \vec {\tau} & := & (\sigma \Rightarrow \tau_ {1}); \dots ; (\sigma \Rightarrow \tau_ {n}) \end{array}
$$

(a type) (a sequence of types)

This induces a similar structure on abstraction and application:

$$
\begin{array}{l l l l} \lambda \vec {x}. M & := & \lambda x _ {1} \dots x _ {n}. M & \text {(a term)} \\ \lambda x. \vec {M} & := & (\lambda x. M _ {1}); \dots ; (\lambda x. M _ {n}) & \text {(a sequence of terms)} \\ M \vec {N} & := & M N _ {1} \dots N _ {n} & \text {(a term)} \\ \vec {M} N & := & (M _ {1} N); \dots ; (M _ {n} N) & \text {(a sequence of terms)} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

23 / 101

<!-- page 34 of 166 -->

Sequences (moar)

Due to associativity, there are natural notations for sequences:

$$
\begin{array}{r c l l} \vec {\sigma} \Rightarrow \tau & := & \sigma_ {1} \Rightarrow \ldots \Rightarrow \sigma_ {n} \Rightarrow \tau & \text {(a type)} \\ \sigma \Rightarrow \vec {\tau} & := & (\sigma \Rightarrow \tau_ {1}); \ldots ; (\sigma \Rightarrow \tau_ {n}) & \text {(a sequence of types)} \end{array}
$$

This induces a similar structure on abstraction and application:

$$
\begin{array}{l l l l} \lambda \vec {x}. M & := & \lambda x _ {1} \dots x _ {n}. M & \text {(a term)} \\ \lambda x. \vec {M} & := & (\lambda x. M _ {1}); \dots ; (\lambda x. M _ {n}) & \text {(a sequence of terms)} \\ M \vec {N} & := & M N _ {1} \dots N _ {n} & \text {(a term)} \\ \vec {M} N & := & (M _ {1} N); \dots ; (M _ {n} N) & \text {(a sequence of terms)} \end{array}
$$

Typing and reduction are pointwise compatible with this sequencification.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

23 / 101

<!-- page 35 of 166 -->

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\begin{array}{llll}\lambda \emptyset .M &amp; := &amp; M &amp; \text{(a term)}\\ \lambda x.\emptyset &amp; := &amp; \emptyset &amp; \text{(a sequence of terms)}\\ M\emptyset &amp; := &amp; M &amp; \text{(a term)}\\ \emptyset N &amp; := &amp; \emptyset &amp; \text{(a sequence of terms)} \end{array}$
</div>

Sequences (moar)

In particular,

$$
\begin{array}{r c l} \emptyset \Rightarrow \tau & := & \tau \quad \text {(a type)} \\ \sigma \Rightarrow \emptyset & := & \emptyset \quad \text {(a sequence of types)} \end{array}
$$

and

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

24 / 101

<!-- page 36 of 166 -->

## Gödel’s anatomy

To any **HA** formula $A,$ associate a meta formula

∃.∀x. $A_{D}[\vec{u},\vec{x}]$

![Image block](doc:ae9a264/tier:standard/page:36/block:4)

W(A)

C(A)

Sequence of types Witness

Sequence of types Counter

W(A) → C(A) → Prop Orthogonality

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

25 / 101

<!-- page 37 of 166 -->

## Gödel’s anatomy

To any **HA** formula $A,$ associate a meta formula

∃.∀x. $A_{D}[\vec{u},\vec{x}]$

![Image block](doc:ae9a264/tier:standard/page:37/block:4)

W(A)

C(A)

Sequence of types Witness

Sequence of types Counter

W(A) → C(A) → Prop Orthogonality

To any **HA** proof $\pi \vdash A$ , associate a meta proof of

$$
\forall \vec {x}: \mathbb {C} (A). A _ {D} [ \pi^ {\bullet}, \vec {x} ]
$$

where $\pi^{\bullet}:\mathbb{W}(A)$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

25 / 101

<!-- page 38 of 166 -->

## Building bridges

Intuitively, seen through Krivine’s realizability,

$\mathbb{W}(A)\equiv |A|$ , typed truth values

$\mathbb{C}(A)\equiv ||A||$ , typed falsity values

0 $M \Vdash A \equiv \forall \vec{x} : \mathbb{C}(A). M \perp_A \vec{x}$ (assumes implicitly $M:\mathbb{W}(A)$

Yet, actually in Krivine realizability

0 $|A|\subseteq \Lambda$ and $\| A\| \subseteq \Pi$ are untyped

Orthogonality untyped as well: $M\perp \pi \equiv \langle M\mid \pi \rangle \subseteq \bot$

O $M \Vdash A \equiv \forall \pi \in ||A||. M \perp \pi$

(Another alternative explanation as logical games.)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

26 / 101

<!-- page 39 of 166 -->

Roadmap

We’re going to do the following in the next slides:

Define $\mathbb{W}(\cdot),\mathbb{C}(\cdot)$ and ⊥(·) by induction on the type

State the soundness theorem abstractly

Look at a few key cases from the proof and get an idea of the realizers

Then we’ll have a look at what we got new.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

27 / 101

<!-- page 40 of 166 -->

## Dialectica translation (easy cases)

$$
\begin{array}{c} \mathbb {W} (A \wedge B) := \mathbb {W} (A); \mathbb {W} (B) \qquad \mathbb {C} (A \wedge B) := \mathbb {C} (A); \mathbb {C} (B) \\ \frac {M _ {A} \perp_ {A} \Pi_ {A} \qquad M _ {B} \perp_ {B} \Pi_ {B}}{M _ {A} ; M _ {B} \perp_ {A \wedge B} \Pi_ {A} ; \Pi_ {B}} \end{array}
$$

$$
\begin{array}{c c} \mathbb {W} (A \lor B) := \mathbb {B}; \mathbb {W} (A); \mathbb {W} (B) & \mathbb {C} (A \lor B) := \mathbb {C} (A); \mathbb {C} (B) \\ \frac {M _ {A} \perp_ {A} \Pi_ {A}}{\mathsf {t t} ; M _ {A} ; M _ {B} \perp_ {A \lor B} \Pi_ {A} ; \Pi_ {B}} & \frac {M _ {B} \perp_ {B} \Pi_ {B}}{\mathsf {f f} ; M _ {A} ; M _ {B} \perp_ {A \lor B} \Pi_ {A} ; \Pi_ {B}} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

28 / 101

<!-- page 41 of 166 -->

## Dialectica translation (easy cases)

$$
\mathbb {W} (\top) := \emptyset
$$

$$
\mathbb {C} (\top) := \emptyset
$$

$$
\overline {{\emptyset \perp_ {\top} \emptyset}}
$$

$$
\mathbb {W} (\bot) := \emptyset
$$

$$
\mathbb {C} (\bot) := \emptyset
$$

(no orthogonality)

$$
\mathbb {W} (t = u) := \emptyset
$$

$$
\mathbb {C} (t = u) := \emptyset
$$

$$
\frac {t = u}{\emptyset \perp_ {t = u} \emptyset}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

29 / 101

<!-- page 42 of 166 -->

Dialectica translation (first-order)

$$
\begin{array}{c} \mathbb {W} (\forall x. A) := \mathbb {N} \Rightarrow \mathbb {W} (A) \qquad \mathbb {C} (\forall x. A) := \mathbb {N}; \mathbb {C} (A) \\ \frac {M N \perp_ {A [ x : = N ]} \Pi}{M \perp_ {\forall x . A} N ; \Pi} \end{array}
$$

$$
\begin{array}{c} \mathbb {W} (\exists x. A) := \mathbb {N}; \mathbb {W} (A) \qquad \mathbb {C} (\exists x. A) := \mathbb {N} \Rightarrow \mathbb {C} (A) \\ \frac {M \perp_ {A [ x : = N ]} \Pi N}{N ; M \perp_ {\exists x . A} \Pi} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

30 / 101

<!-- page 43 of 166 -->

Dialectica translation (first-order)

$$
\begin{array}{c} \mathbb {W} (\forall x. A) := \mathbb {N} \Rightarrow \mathbb {W} (A) \qquad \mathbb {C} (\forall x. A) := \mathbb {N}; \mathbb {C} (A) \\ \frac {M N \perp_ {A [ x : = N ]} \Pi}{M \perp_ {\forall x . A} N ; \Pi} \end{array}
$$

$$
\begin{array}{c} \mathbb {W} (\exists x. A) := \mathbb {N}; \mathbb {W} (A) \qquad \mathbb {C} (\exists x. A) := \mathbb {N} \Rightarrow \mathbb {C} (A) \\ \frac {M \perp_ {A [ x : = N ]} \Pi N}{N ; M \perp_ {\exists x . A} \Pi} \end{array}
$$

(I’m a bit cheating here for pedagogical purposes.)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

30 / 101

<!-- page 44 of 166 -->

## Dialectica translation: the wondrous intuitionistic arrow

The mysterious part of the Dialectica translation comes from the arrow...

$$
\begin{array}{r c l} \mathbb {W} (A \to B) & := & (\mathbb {W} (A) \Rightarrow \mathbb {W} (B)); (\mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A)) \\ \mathbb {C} (A \to B) & := & \mathbb {W} (A); \mathbb {C} (B) \end{array}
$$

$$
\frac {\text {if} \quad N \perp_ {A} \Phi N \Pi \quad \text {then} \quad M N \perp_ {B} \Pi}{M ; \Phi \perp_ {A \to B} N ; \Pi}
$$

The witness of an arrow has a second, fancy component!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

31 / 101

<!-- page 45 of 166 -->

Remarks

The $\mathbb{W}(\cdot)$ translation corresponds essentially to Kreisel extraction.

... except for the arrow.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

32 / 101

<!-- page 46 of 166 -->

Remarks

The $\mathbb{W}(\cdot)$ translation corresponds essentially to Kreisel extraction.

... except for the arrow.

Most of the logical content is pushed into the meta

... thanks to the orthogonality.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

32 / 101

<!-- page 47 of 166 -->

Remarks

The $\mathbb{W}(\cdot)$ translation corresponds essentially to Kreisel extraction.

... except for the arrow.

Most of the logical content is pushed into the meta

... thanks to the orthogonality.

Hacks are quite clear, e.g.

$$
A + B \sim \mathbb {B} \times A \times B
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

32 / 101

<!-- page 48 of 166 -->

## Easy result

Our realizability interpretation is trivially consistent.

Theorem (Consistency)

There is no System T sequence of terms M ⊩ ⊥.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

33 / 101

<!-- page 49 of 166 -->

Easy result

Our realizability interpretation is trivially consistent.

## Theorem (Consistency)

There is no System T sequence of terms M ⊩ ⊥.

## Proof.

Assume such sequence M then there should not be $\vec{x}:\mathbb{C}(\bot)$ by definition of ⊥⊥ But $\mathbb{C}(\bot)\equiv\emptyset$ and the empty sequence is trivially inhabited, which contradicts the above statement.

□

Note that we do have paraproofs of falsity...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

33 / 101

<!-- page 50 of 166 -->

## Soundness (overview)

We will now sketch the proof of the following statement.

Theorem (Soundness)

If $\vdash_{\mathbf{HA}} A$ then there is a sequence of System T terms M ⊩ A.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

34 / 101

<!-- page 51 of 166 -->

## Soundness (overview)

We will now sketch the proof of the following statement.

## Theorem (Soundness)

If $\vdash_{\mathbf{HA}} A$ then there is a sequence of System T terms $M\Vdash A$

We will prove a generalized statement by induction on the proof.

## Theorem (Generalized soundness)

If $\pi : \Gamma_1, \dots, \Gamma_n \vdash_{\mathbf{H}\mathbf{A}} A$ then there is:

a sequence of terms $\pi^{\bullet}:\mathbb{W}(\Gamma)\Rightarrow \mathbb{W}(A)$

n sequences of terms $\pi_{i}^{\circ}:\mathbb{W}(\Gamma)\Rightarrow \mathbb{C}(A)\Rightarrow \mathbb{C}(\Gamma_{i})$

s.t. for all $M:\mathbb{W}(\Gamma)$ and $\Pi:\mathbb{C}(A)$ ,

if for all $i\leq n,$ $M_{i}\perp_{\Gamma_{i}}\pi_{i}^{\circ}$ M Π then $\pi^{\bullet}M\perp_{A}\Pi$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

34 / 101

<!-- page 52 of 166 -->

## Enters technique

The theorem relies on two essential facts of the translation.

All System T types are inhabited.

The ⊥A relation is decidable in System T for all A, i.e. there is a term of type $\mathbb{W}(A)\Rightarrow \mathbb{C}(A)\Rightarrow \mathbb{B}$ which internalizes $\perp_{A}$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

35 / 101

<!-- page 53 of 166 -->

## Enters technique

The theorem relies on two essential facts of the translation.

All System T types are inhabited.

The $\perp_{A}$ relation is decidable in System T for all A, i.e. there is a term of type $\mathbb{W}(A)\Rightarrow \mathbb{C}(A)\Rightarrow \mathbb{B}$ which internalizes $\perp_{A}$

## Proof.

By induction on the considered type.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

35 / 101

<!-- page 54 of 166 -->

## Hack, hack, hack your bloat

This allows to define two families of System T terms:

The dummy terms $\mathbf{X}_A:\mathbb{C}(A)$

The merge terms $\oplus_{A}:\mathbb{C}(A)\Rightarrow \mathbb{C}(A)\Rightarrow \mathbb{W}(A)\Rightarrow \mathbb{C}(A)$ s.t. for all Π, $\Xi :\mathbb{C}(A)$ and $M:\mathbb{W}(A)$

$$
M \perp_ {A} \left(\Pi \oplus_ {A} ^ {M} \Xi\right) \quad \text {iff} \quad M \perp_ {A} \Pi \quad \text {and} \quad M \perp_ {A} \Xi.
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

36 / 101

<!-- page 55 of 166 -->

## Hack, hack, hack your bloat

This allows to define two families of System T terms:

The dummy terms $\mathbf{X}_A:\mathbb{C}(A)$

The merge terms $\oplus_{A}:\mathbb{C}(A)\Rightarrow \mathbb{C}(A)\Rightarrow \mathbb{W}(A)\Rightarrow \mathbb{C}(A)$ s.t. for all Π, $\Xi : \mathbb{C}(A)$ and $M:\mathbb{W}(A)$

$$
M \perp_ {A} \left(\Pi \oplus_ {A} ^ {M} \Xi\right) \quad \text {iff} \quad M \perp_ {A} \Pi \quad \text {and} \quad M \perp_ {A} \Xi .
$$

Proof.

Take an arbitrary inhabitant of $\mathbb{C}(A)$ for $A$

Define

$$
\Pi \oplus_ {A} ^ {M} \Xi := \text {if} M \perp_ {A} \Pi \text {then} \Xi \text {else} \Pi
$$

□

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

36 / 101

<!-- page 56 of 166 -->

## Soundness (Axiom)

Let us give the interpretation of the rule $\frac{\Gamma_{1},\ldots,\Gamma_{n}\vdash\Gamma_{k}}{(\mathrm{axm}):}$

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\begin{array}{lll}\mathrm{axm}^{\bullet} &amp; : &amp; \mathbb{W}(\Gamma)\Rightarrow \mathbb{W}(\Gamma_{k})\\ \mathrm{axm}^{\bullet} &amp; := &amp; \lambda x_{1}\dots x_{n}.x_{k}\\ \mathrm{axm}_{k}^{\circ} &amp; : &amp; \mathbb{W}(\Gamma)\Rightarrow \mathbb{C}(\Gamma_{k})\Rightarrow \mathbb{C}(\Gamma_{k})\\ \mathrm{axm}_{k}^{\circ} &amp; := &amp; \lambda x_{1}\dots x_{n}.\lambda \pi .\pi \\ \mathrm{axm}_{i}^{\circ} &amp; : &amp; \mathbb{W}(\Gamma)\Rightarrow \mathbb{C}(\Gamma_{k})\Rightarrow \mathbb{C}(\Gamma_{i})\quad (i\neq k)\\ \mathrm{axm}_{i}^{\circ} &amp; := &amp; \lambda x_{1}\dots x_{n}.\lambda \pi .\text{\blacklozenge}_{\Gamma_{i}} \end{array}$
</div>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

37 / 101

<!-- page 57 of 166 -->

## Soundness (Axiom)

Let us give the interpretation of the rule $\frac{\Gamma_{1},\ldots,\Gamma_{n}\vdash\Gamma_{k}}{(\mathrm{axm}):}$

$$
\begin{array}{l c l} \mathrm{axm} ^ {\bullet} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (\Gamma_ {k}) \\ \mathrm{axm} ^ {\bullet} & := & \lambda x _ {1} \dots x _ {n}. x _ {k} \\ \mathrm{axm} _ {k} ^ {\circ} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {C} (\Gamma_ {k}) \Rightarrow \mathbb {C} (\Gamma_ {k}) \\ \mathrm{axm} _ {k} ^ {\circ} & := & \lambda x _ {1} \dots x _ {n}. \lambda \pi . \pi \\ \mathrm{axm} _ {i} ^ {\circ} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {C} (\Gamma_ {k}) \Rightarrow \mathbb {C} (\Gamma_ {i}) \quad (i \neq k) \\ \mathrm{axm} _ {i} ^ {\circ} & := & \lambda x _ {1} \dots x _ {n}. \lambda \pi . \textbf \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup \textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\mathrm{I}}}}}}}}}}}}}}}}}} \\ \mathrm{axm} _ {i} ^ {\circ} & := & \lambda x _ {1} \dots x _ {n}. \lambda \pi . \textbf \textup \textup \textup \textup\textup\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\textup{\mathrm{I}}}}}}}}}}}}}}}}} \\ \mathrm{axm} _ {i} ^ {\circ} & := & \lambda x _ {1} \dots x _ {n}. \lambda \pi . \boldsymbol {\times} _ {\Gamma_ {i}} \end{array}
$$

We easily show for all $\gamma:\mathbb{W}(\Gamma)$ and $\pi : \mathbb{C}(\Gamma_k)$

$$
\bigwedge_ {i} \gamma_ {i} \perp_ {\Gamma_ {i}} \mathrm{axm} _ {i} ^ {\circ} \gamma \pi \longrightarrow \mathrm{axm} ^ {\bullet} \gamma \perp_ {\Gamma_ {k}} \pi
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

37 / 101

<!-- page 58 of 166 -->

Soundness (Axiom)

Everything has been done implicitly with sequences in the previous slide! The actual demacroified sequence of terms is less palatable...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

38 / 101

<!-- page 59 of 166 -->

Soundness (λ-abstraction)

Rule $\frac{q:\Gamma,A\vdash B}{p:\Gamma\vdash A\to B}$

$$
p ^ {\bullet} \left\{ \begin{array}{l l l} p _ {+} ^ {\bullet} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ p _ {+} ^ {\bullet} & := & \lambda \gamma . \lambda x. q ^ {\bullet} \gamma x \\ p _ {-} ^ {\bullet} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \\ p _ {-} ^ {\bullet} & := & \lambda \gamma . \lambda x. \lambda \pi . q _ {A} ^ {\circ} \gamma x \pi \\ p _ {i} ^ {\circ} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (\Gamma_ {i}) \\ p _ {i} ^ {\circ} & := & \lambda \gamma . \lambda x. \lambda \pi . q _ {\Gamma_ {i}} ^ {\circ} \gamma x \pi \end{array} \right.
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

39 / 101

<!-- page 60 of 166 -->

Soundness (λ-abstraction)

Rule $\frac{q:\Gamma,A\vdash B}{p:\Gamma\vdash A\to B}$

$$
p ^ {\bullet} \left\{ \begin{array}{l l l} p _ {+} ^ {\bullet} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {W} (B) \\ p _ {+} ^ {\bullet} & := & \lambda \gamma . \lambda x. q ^ {\bullet} \gamma x \\ p _ {-} ^ {\bullet} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A) \\ p _ {-} ^ {\bullet} & := & \lambda \gamma . \lambda x. \lambda \pi . q _ {A} ^ {\circ} \gamma x \pi \\ p _ {i} ^ {\circ} & : & \mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (\Gamma_ {i}) \\ p _ {i} ^ {\circ} & := & \lambda \gamma . \lambda x. \lambda \pi . q _ {\Gamma_ {i}} ^ {\circ} \gamma x \pi \end{array} \right.
$$

Need to show for all $\gamma:\mathbb{W}(\Gamma)$ $x:\mathbb{W}(A)$ and $\pi : \mathbb{C}(B)$

$$
\bigwedge_ {i} \gamma_ {i} \perp_ {\Gamma_ {i}} p _ {i} ^ {\circ} \gamma x \pi \longrightarrow x \perp_ {A} p _ {-} ^ {\bullet} \gamma x \pi \longrightarrow p _ {+} ^ {\bullet} \gamma x \perp_ {B} \pi
$$

which comes directly from hypothesis on q.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

39 / 101

<!-- page 61 of 166 -->

## Soundness (application)

$$
\text {Rule} \quad \frac {q : \Gamma \vdash A \to B \qquad r : \Gamma \vdash A}{p : \Gamma \vdash B}:
$$

$$
\begin{array}{r l r} {p ^ {\bullet}} & {:} & {\mathbb {W} (\Gamma) \Rightarrow \mathbb {W} (B)} \\ {p ^ {\bullet}} & {:=} & {\lambda \gamma . q _ {+} ^ {\bullet} \gamma (r ^ {\bullet} \gamma)} \\ {p _ {i} ^ {\circ}} & {:} & {\mathbb {W} (\Gamma) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (\Gamma_ {i})} \\ {p _ {i} ^ {\circ}} & {:=} & {\lambda \gamma . \lambda \pi . (q _ {i} ^ {\circ} \gamma (r ^ {\bullet} \gamma) \pi) \oplus_ {\Gamma_ {i}} ^ {\gamma_ {i}} (r _ {i} ^ {\circ} \gamma (q _ {-} ^ {\bullet} \gamma (r ^ {\bullet} \gamma) \pi))} \end{array}
$$

Need to show for all $\gamma:\mathbb{W}(\Gamma)$ and $\pi : \mathbb{C}(B)$

$$
\bigwedge_ {i} \gamma_ {i} \perp_ {\Gamma_ {i}} p _ {i} ^ {\circ} \gamma \pi \quad \longrightarrow \quad p ^ {\bullet} \gamma \perp_ {B} \pi
$$

which implies a bit of work...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

40 / 101

<!-- page 62 of 166 -->

## Soundness (other cases)

Essentially,

Nullary connectives are trivial

The one atomic formula $t = u$ is pushed back in the meta

The $(-)^{\bullet}$ translation is more or less identity on the underlying proof-term

The $(-)\overset {\circ}{i}$ translation merges all available counters

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

41 / 101

<!-- page 63 of 166 -->

## Stepping back

We now see where the technical apparatus is needed.

The $\times_{A}$ terms are used to implement weakening

The $\oplus A$ terms are used to implement contraction

Linear logicians should be jumping on their seats by now

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

42 / 101

<!-- page 64 of 166 -->

## Stepping back

We now see where the technical apparatus is needed.

The $\times_{A}$ terms are used to implement weakening

The $\oplus A$ terms are used to implement contraction

Linear logicians should be jumping on their seats by now

Note that this is not the standard presentation of Dialectica.

Usually, realizers are not explicitly written

Here, we can already get a rough idea of what is going on

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

42 / 101

<!-- page 65 of 166 -->

## Stepping back

We now see where the technical apparatus is needed.

The $\times_{A}$ terms are used to implement weakening

The $\oplus A$ terms are used to implement contraction

Linear logicians should be jumping on their seats by now

Note that this is not the standard presentation of Dialectica.

Usually, realizers are not explicitly written

Here, we can already get a rough idea of what is going on

## Later!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

42 / 101

<!-- page 66 of 166 -->

1 Overview 2 Gödel’s Dialectica Translation Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus 7 Towards CC<sup>ω</sup>...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

43 / 101

<!-- page 67 of 166 -->

You are Here

We’ve proved the soudness theorem, therefore

Dialectica is a realizability interpretation of HA.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

44 / 101

<!-- page 68 of 166 -->

## You are Here

We’ve proved the soudness theorem, therefore

Dialectica is a realizability interpretation of HA.

We preserve good properties...

Dialectica preserves positives.

Yet, as for Kreisel and Krivine realizability, we get more!

Dialectica interprets **MP** and **IP**.

i.e. there are term sequences MP ⊩ **MP** and IP ⊩ **IP**.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

44 / 101

<!-- page 69 of 166 -->

## Constructivity

It is obvious to check that proofs of positive connectives are preserved!

If $b;M_{1};M_{2}\Vdash A\lor B$ then b tells you which realizer is the good one.

If $n;M\Vdash\exists x.A$ then n is a correct witness and M realizes that.

(Remember:)

$$
\mathbb {W} (A \lor B) := \mathbb {B}; \mathbb {W} (A); \mathbb {W} (B)
$$

$$
\mathbb {W} (\exists x. A) := \mathbb {N}; \mathbb {W} (A)
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

45 / 101

<!-- page 70 of 166 -->

Premises, what are they needed for?

$$
\frac {P \to \exists m . Q m}{\exists m . P \to Q m} \mathbf {I P}
$$

This is only true for irrelevant P!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

46 / 101

<!-- page 71 of 166 -->

Premises, what are they needed for?

$$
\frac {P \to \exists m . Q m}{\exists m . P \to Q m} \mathbf {I P}
$$

This is only true for irrelevant P!

Luckily, we can define this through the Dialectica.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Definition (Irrelevance) A formula $A$ is irrelevant whenever both $\mathbb{W}(A) = \emptyset$ and $\mathbb{C}(A) = \emptyset$.
</div>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

46 / 101

<!-- page 72 of 166 -->

Premises, what are they needed for?

$$
\frac {P \to \exists m . Q m}{\exists m . P \to Q m} \mathbf {I P}
$$

This is only true for irrelevant P!

Luckily, we can define this through the Dialectica.

Definition (Irrelevance)

A formula A is irrelevant whenever both $\mathbb{W}(A)=\emptyset$ and $\mathbb{C}(A)=\emptyset$

## Theorem (Irrelevance)

The negative propositional fragment $A^{-}$ is irrelevant.

$$
A ^ {-}, B ^ {-}: := \perp \mid \top \mid t = u \mid A ^ {-} \land B ^ {-} \mid A ^ {-} \to B ^ {-}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

46 / 101

<!-- page 73 of 166 -->

Address IP

Assume P irrelevant, we have

$$
\begin{array}{r l} & {\mathbb {W} ((P \to \exists m. Q m) \to \exists m. (P \to Q m))} \\ {=} & {\left\{ \begin{array}{l} \mathbb {W} (P \to \exists m. Q m) \Rightarrow \mathbb {N} \\ \mathbb {W} (P \to \exists m. Q m) \Rightarrow \mathbb {W} (P \to Q m) \\ \mathbb {W} (P \to \exists m. Q m) \Rightarrow \mathbb {C} (\exists m. P \to Q m) \Rightarrow \mathbb {W} (P) \\ \mathbb {W} (P \to \exists m. Q m) \Rightarrow \mathbb {C} (\exists m. P \to Q m) \Rightarrow \mathbb {C} (\exists m. Q m) \end{array} \right.} \\ {=} & {\left\{ \begin{array}{l} \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow \mathbb {N} \\ \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow \mathbb {W} (Q m) \\ \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow (\mathbb {N} \Rightarrow \mathbb {C} (Q m)) \Rightarrow \mathbb {N} \Rightarrow \mathbb {C} (Q m) \end{array} \right.} \end{array}
$$

as $\mathbb{W}(P\to A) = \mathbb{W}(A)$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

47 / 101

<!-- page 74 of 166 -->

IP, at last

Therefore, just take

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\begin{array}{lll}\mathsf{IP}_{\mathbb{N}}^{\bullet} &amp; : &amp; \mathbb{N}\Rightarrow \mathbb{W}(Qm)\Rightarrow \mathbb{N}\\ \mathsf{IP}_{\mathbb{N}}^{\bullet} &amp; := &amp; \lambda n\_ .n\\ \mathsf{IP}_{Q m}^{\bullet} &amp; : &amp; \mathbb{N}\Rightarrow \mathbb{W}(Qm)\Rightarrow \mathbb{W}(Qm)\\ \mathsf{IP}_{Q m}^{\bullet} &amp; := &amp; \lambda \_ p.p\\ \mathsf{IP}_{-}^{\bullet} &amp; : &amp; \mathbb{N}\Rightarrow \mathbb{W}(Qm)\Rightarrow (\mathbb{N}\Rightarrow \mathbb{C}(Qm))\Rightarrow \mathbb{N}\Rightarrow \mathbb{C}(Qm)\\ \mathsf{IP}_{-}^{\bullet} &amp; := &amp; \lambda \_ \_ k.k \end{array}$
</div>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

48 / 101

<!-- page 75 of 166 -->

IP, at last

Therefore, just take

$$
\begin{array}{l c l} \mathsf {I P} _ {\mathbb {N}} ^ {\bullet} & : & \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow \mathbb {N} \\ \mathsf {I P} _ {\mathbb {N}} ^ {\bullet} & := & \lambda n \_ {.} n \\ \mathsf {I P} _ {Q m} ^ {\bullet} & : & \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow \mathbb {W} (Q m) \\ \mathsf {I P} _ {Q m} ^ {\bullet} & := & \lambda \_ p. p \\ \mathsf {I P} _ {-} ^ {\bullet} & : & \mathbb {N} \Rightarrow \mathbb {W} (Q m) \Rightarrow (\mathbb {N} \Rightarrow \mathbb {C} (Q m)) \Rightarrow \mathbb {N} \Rightarrow \mathbb {C} (Q m) \\ \mathsf {I P} _ {-} ^ {\bullet} & := & \lambda \_ \_ k. k \end{array}
$$

Proving that this is a proper realizer is trivial, this is mostly a projection.

$$
\mathsf {I P} ^ {\bullet} \Vdash (P \to \exists m. Q m) \to \exists m. (P \to Q m)
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

48 / 101

<!-- page 76 of 166 -->

Reflexions on IP

Actually, **IP** is mostly an accident

It works for about the same reasons as in usual realizability

Namely, irrelevant stuff is erased by the translation

The realizer does not take advantage of the added structure

“**IP** is merely a consequence of realizability.”

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

49 / 101

<!-- page 77 of 166 -->

Towards MP

$$
\mathbf {M P} \frac {\neg (\forall n . \neg P n)}{\exists n . P n}
$$

Let us try to realize this assuming P is decidable!

A quick introductory remark: our target language is strongly normalizing... We can’t write the naive loop algorithm from intuitionistic realizability!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

50 / 101

<!-- page 78 of 166 -->

Towards MP

$$
\mathbf {M P} \frac {\neg (\forall n . \neg P n)}{\exists n . P n}
$$

Let us try to realize this assuming P is decidable!

A quick introductory remark: our target language is strongly normalizing... We can’t write the naive loop algorithm from intuitionistic realizability!

We’ll do much better.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

50 / 101

<!-- page 79 of 166 -->

Nein

First, let’s scrutinize the interpretation of negation.

$$
\neg A := A \to \bot
$$

We have:

$$
\begin{array}{r c l} \mathbb {W} (\neg A) & = & \mathbb {W} (A) \Rightarrow \mathbb {C} (A) \\ \mathbb {C} (\neg A) & = & \mathbb {W} (A) \end{array}
$$

and

$$
\frac {M \not \perp_ {A} \Phi M}{\Phi \perp_ {\neg A} M}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

51 / 101

<!-- page 80 of 166 -->

Nein

First, let’s scrutinize the interpretation of negation.

$$
\neg A := A \to \bot
$$

We have:

$$
\begin{array}{r c l} \mathbb {W} (\neg A) & = & \mathbb {W} (A) \Rightarrow \mathbb {C} (A) \\ \mathbb {C} (\neg A) & = & \mathbb {W} (A) \end{array}
$$

and

$$
\frac {M \not \perp_ {A} \Phi M}{\Phi \perp_ {\neg A} M}
$$

Negation highly asymmetrical, not degenerate!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

51 / 101

<!-- page 81 of 166 -->

Unfolding...

We have then:

$$
\begin{array}{r l} & {\mathbb {W} (\neg \forall n. \neg P n \to \exists n. P n)} \\ {=} & {\left\{ \begin{array}{l} \mathbb {W} (\neg \Psi) \Rightarrow \mathbb {N} \\ \mathbb {W} (\neg \Psi) \Rightarrow \mathbb {W} (P n) \\ \mathbb {W} (\neg \Psi) \Rightarrow \mathbb {C} (\exists n. P n) \Rightarrow \mathbb {C} (\neg \Psi) \end{array} \right.} \\ {=} & {\left\{ \begin{array}{l} (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {N} \\ (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {W} (P n) \\ (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {C} (\exists n. P n) \Rightarrow \mathbb {W} (\Psi) \end{array} \right.} \end{array}
$$

where $\Psi := \forall n.\neg P n$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

52 / 101

<!-- page 82 of 166 -->

## Simplifying things drastically

But P is decidable, so wlog we can assume it is irrelevant, thus:

$$
\begin{array}{r l r} \mathbb {W} (P n) & = & \emptyset \\ \mathbb {W} (\neg \forall n. \neg P n) & = & \emptyset \end{array}
$$

and then

$$
\begin{array}{r l} & {\mathbb {W} (\neg \forall n. \neg P n \to \exists n. P n)} \\ {=} & {\left\{ \begin{array}{l} (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {N} \\ (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {W} (P n) \\ (\mathbb {W} (\Psi) \Rightarrow \mathbb {N}) \Rightarrow (\mathbb {W} (\Psi) \Rightarrow \mathbb {W} (P n)) \Rightarrow \mathbb {C} (\exists n. P n) \Rightarrow \mathbb {W} (\Psi) \end{array} \right.} \\ {=} & {\left\{ \begin{array}{l} \mathbb {N} \Rightarrow \mathbb {N} \\ \emptyset \\ \emptyset \end{array} \right.} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

53 / 101

<!-- page 83 of 166 -->

Markov’s principle

It’s pretty clear how to provide a term of the expected type:

$$
\begin{array}{l c l} \mathbf {M P ^ {\bullet}} & : & \mathbb {W} (\neg \forall n. \neg P n \to \exists n. P n) \\ \mathbf {M P ^ {\bullet}} & := & \lambda n. n \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

54 / 101

<!-- page 84 of 166 -->

Markov’s principle

It’s pretty clear how to provide a term of the expected type:

$$
\begin{array}{l c l} \mathbf {M P ^ {\bullet}} & : & \mathbb {W} (\neg \forall n. \neg P n \to \exists n. P n) \\ \mathbf {M P ^ {\bullet}} & := & \lambda n. n \end{array}
$$

The realizibility condition amounts to prove for all $n:\mathbb{N}$

$$
\emptyset \not \perp_ {\forall n. \neg P n} n \longrightarrow n \perp_ {\exists n. P n} \emptyset
$$

$$
\neg \neg \emptyset \perp_ {P n} \emptyset \quad \longrightarrow \quad \emptyset \perp_ {P n} \emptyset
$$

This is true intuitionistically thanks to decidability...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

54 / 101

<!-- page 85 of 166 -->

## Markov’s principle?

Something fishy going on here.

The realizer is suspiciously simple...

The realizability condition makes appear classical-looking stuff

The integer is provided by the reverse part of the negation

“**MP** is using the Dialectica translation in-depth.”

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

55 / 101

<!-- page 86 of 166 -->

## End of Part I

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

56 / 101

<!-- page 87 of 166 -->

Part II

## A Functional Functional Interpretation

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

57 / 101

<!-- page 88 of 166 -->

## Can I haz Curry-Howard?

Let us forget the 50’s, and rather jump directly to the 90’s.

Take seriously the computational content

Dialectica as a typed object

Works of De Paiva, Hyland, etc.

## Get rid of Gödel’s hacks:

Proper datatypes

No more sequences!

Stop ugly encodings

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

58 / 101

<!-- page 89 of 166 -->

## A systematic approach

## “Realizability interpretations tend to hide a programming translation.”

| Logic | Programming |
| --- | --- |
| Kreisel modified realizability | Identity translation |
| Krivine classical realizability | Lafont-Reus-Streicher CPS |
| Gödel Dialectica realizability | ? |

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

59 / 101

<!-- page 90 of 166 -->

## A systematic approach

“Realizability interpretations tend to hide a programming translation.”

| Logic | Programming |
| --- | --- |
| Kreisel modified realizability | Identity translation |
| Krivine classical realizability | Lafont-Reus-Streicher CPS |
| Gödel Dialectica realizability | A fancy one! |

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

59 / 101

<!-- page 91 of 166 -->

## A systematic approach

“Realizability interpretations tend to hide a programming translation.”

| Logic | Programming |
| --- | --- |
| Kreisel modified realizability | Identity translation |
| Krivine classical realizability | Lafont-Reus-Streicher CPS |
| Gödel Dialectica realizability | A fancy one! |

Gives first-class status to stacks

Features a computationally relevant substitution

Mix of LRS with delimited continuations

Requires computational (finite) multisets M

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

59 / 101

<!-- page 92 of 166 -->

Target programming language

Instead of System T, we take a simply-typed λ-calculus with datatypes.

$$
\sigma , \tau : := \dots \mid \sigma \times \tau \mid \sigma + \tau \mid 0 \mid 1
$$

and add the proper pattern-matchings and constructors.

We interpret everything directly into System T (no sequences!).

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

60 / 101

<!-- page 93 of 166 -->

## The same, with types

If we wish to put more types in there:

|  | W | C |
| --- | --- | --- |
| T | 1 | 1 |
| ⊥ | 1 | 1 |
| A ∧ B | $\mathbb{W}(A) \times \mathbb{W}(B)$ | $\mathbb{C}(A) \times \mathbb{C}(B)$ |
| A ∨ B | $\mathbb{W}(A) + \mathbb{W}(B)$ | $\mathbb{C}(A) \times \mathbb{C}(B)$ |
| A → B | $\left( \begin{array}{c}\mathbb{W}(A) \Rightarrow \mathbb{W}(B) \\ \times \\ \mathbb{W}(A) \Rightarrow \mathbb{C}(B) \Rightarrow \mathbb{C}(A) \end{array} \right)$ | $\mathbb{W}(A) \times \mathbb{C}(B)$ |

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

61 / 101

<!-- page 94 of 166 -->

22/07/2016

## The same, with types

If we wish to put more types in there:

|  | W | C |
| --- | --- | --- |
| T | 1 | 1 |
| ⊥ | 1 | 1 |
| A ∧ B | W(A) × W(B) | C(A) × C(B) |
| A ∨ B | W(A) + W(B) | C(A) × C(B) |
| A → B | (W(A) ⇒ W(B))×(W(A) ⇒ C(B) ⇒ C(A)) | W(A) × C(B) |

Orthogonality is adapted in a direct way (sequences  pairs)

Observe how $\mathbb{W}(A)$ and $\mathbb{C}(A)$ are always inhabited

Pierre-Marie Pédrot (INRIA)

Dialectica

61 / 101

<!-- page 95 of 166 -->

## Not too hastily

We could give a computational content right now

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

62 / 101

<!-- page 96 of 166 -->

## Not too hastily

We could give a computational content right now

But it would be a special case, taking advantage of some encodings

Let us use our our favorite tool: Linear Logic.

It factorizes Dialectica!

A genuine exponential!

With real chunks of sum types!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

62 / 101

<!-- page 97 of 166 -->

## Not too hastily

We could give a computational content right now

But it would be a special case, taking advantage of some encodings

Let us use our our favorite tool: Linear Logic.

It factorizes Dialectica!

A genuine exponential!

With real chunks of sum types!

(Do not worry too much if you know nothing about **LL**, this is mainly for general culture purposes.)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

62 / 101

<!-- page 98 of 166 -->

1 Overview 2 Gödel’s Dialectica Translation 3 Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus 7 Towards CC<sup>ω</sup>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

63 / 101

<!-- page 99 of 166 -->

Linearized Dialectica

As forecasted on the previous slide, we essentially apply the following modifications:

Introduction of duality with sum types

Call-by-name decomposition of the arrow:

$$
A \rightarrow B \quad \equiv \quad ! A \multimap B
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

64 / 101

<!-- page 100 of 166 -->

Linearized Dialectica

As forecasted on the previous slide, we essentially apply the following modifications:

Introduction of duality with sum types

Call-by-name decomposition of the arrow:

$$
A \rightarrow B \quad \equiv \quad ! A \multimap B
$$

Now we will be translating **LL** into **LJ**.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

64 / 101

<!-- page 101 of 166 -->

Requirements

We will be interpreting the formulæ of linear logic:

$$
A, B: := A \otimes B \mid A \mathfrak {X} B \mid A \oplus B \mid A \& B \mid ! A \mid ? A
$$

It is therefore sufficient to define $\mathbb{W}(A),\mathbb{C}(A)$ and $\perp_{A}$ for each A.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

65 / 101

<!-- page 102 of 166 -->

Requirements

We will be interpreting the formulæ of linear logic:

$$
A, B: := A \otimes B \mid A \mathfrak {X} B \mid A \oplus B \mid A \& B \mid ! A \mid ? A
$$

It is therefore sufficient to define $\mathbb{W}(A),\mathbb{C}(A)$ and ⊥A for each A.

Taking inspiration from the double-orthogonality models, we require:

o $\mathbb{W}(A^{\perp})\equiv \mathbb{C}(A)$ and conversely;

thus $\bot_{A}\subseteq \mathbb{W}(A)\times \mathbb{C}(A)\equiv \mathbb{W}(A)\times \mathbb{W}(A^{\perp})$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

65 / 101

<!-- page 103 of 166 -->

## Forget the dual

⇝ It is sufficient to define our structures on positive types

⇝ We will get them for dual connectives... by duality.

We define therefore:

$$
\frac {u \not \perp_ {A} x}{x \perp_ {A ^ {\perp}} u}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

66 / 101

<!-- page 104 of 166 -->

## Sum types

<table><tbody><tr><td colspan="2">W</td><td>C</td></tr><tr><td>A &amp; B</td><td>W(A) × W(B)</td><td>C(A) + C(B)</td></tr><tr><td>A ⊕ B</td><td>W(A) + W(B)</td><td>C(A) × C(B)</td></tr></tbody></table>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

67 / 101

<!-- page 105 of 166 -->

<table><tr><td></td><td>W</td><td>C</td></tr><tr><td>A &amp; B</td><td> $\mathbb{W}(A) \times \mathbb{W}(B)$ </td><td> $\mathbb{C}(A) + \mathbb{C}(B)$ </td></tr><tr><td>A ⊕ B</td><td> $\mathbb{W}(A) + \mathbb{W}(B)$ </td><td> $\mathbb{C}(A) \times \mathbb{C}(B)$ </td></tr><tr><td colspan="3"></td></tr><tr><td> $\frac{v \perp_{A} z_{2}}{\text{inr } v \perp_{A \oplus B} (z_{1}, z_{2})}$ </td><td colspan="2"> $\frac{u \perp_{A} z_{1}}{\text{inl } u \perp_{A \oplus B} (z_{1}, z_{2})}$ </td></tr></table>

Sum types

<!-- page 106 of 166 -->

Linear decomposition

|  | W | C |
| --- | --- | --- |
| A → B | { W(A) ⇒ W(B)W(A) ⇒ C(B) ⇒ C(A) | W(A) × C(B) |
| A → B | { W(A) ⇒ W(B)C(B) ⇒ C(A) | W(A) × C(B) |
| !A | W(A) | W(A) ⇒ C(A) |

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

68 / 101

<!-- page 107 of 166 -->

Linear decomposition

<table><tr><td colspan="2">W</td><td>C</td></tr><tr><td>A→B</td><td>{ W(A) ⇒ W(B)W(A) ⇒ C(B) ⇒ C(A)</td><td>W(A) × C(B)</td></tr><tr><td>A-○B</td><td>{ W(A) ⇒ W(B)C(B) ⇒ C(A)</td><td>W(A) × C(B)</td></tr><tr><td>!A</td><td>W(A)</td><td>W(A) ⇒ C(A)</td></tr><tr><td colspan="2"> $\frac{u \perp_{A} \psi y \rightarrow \varphi u \perp_{B} y}{(\varphi, \psi) \perp_{A-○B} (u, y)}$ </td><td> $\frac{u \perp_{A} z u}{u \perp_{!A} z}$ </td></tr></table>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

68 / 101

<!-- page 108 of 166 -->

Handwaving justification

The interpretation of arrow forces its reversibility:

$$
A \multimap B \cong B ^ {\perp} \multimap A ^ {\perp}
$$

$\sim\rightarrow$ Like the two-way proofnet wires

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

69 / 101

<!-- page 109 of 166 -->

Handwaving justification

The interpretation of arrow forces its reversibility:

$$
A \multimap B \cong B ^ {\perp} \multimap A ^ {\perp}
$$

⇝ Like the two-way proofnet wires

The bang connective is a shift :

⇝ Opponent may wait for the player to play and inspect its answer

Duality is rôle swapping

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

69 / 101

<!-- page 110 of 166 -->

About linearity

We’re not linear by chance.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>1</sup>Assuming we’ve defined 1.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>2</sup>May contain nuts.</span></small>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

70 / 101

<!-- page 111 of 166 -->

About linearity

We’re not linear by chance.

Indeed, in Dialectica, we do not realize the following morphisms:

$$
\vdash A \multimap 1 ^ {1}
$$

$$
\vdash A \multimap A \otimes A
$$

Hence we have true linear constraints!<sup>2</sup>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>1</sup>Assuming we’ve defined 1.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>2</sup>May contain nuts.</span></small>

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

70 / 101

<!-- page 112 of 166 -->

1 Overview 2 Gödel’s Dialectica Translation 3 Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus 7 Towards CC<sup>ω</sup>...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

71 / 101

<!-- page 113 of 166 -->

## Intepretation of the call-by-name λ-calculus

Let us now try to translate the good old λ-calculus through Dialectica.

![Image block](doc:ae9a264/tier:standard/page:113/block:3)

First through the call-by-name linear decomposition into **LL**;

Then into **LJ** with the linear Dialectica.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

72 / 101

<!-- page 114 of 166 -->

## Intepretation of the call-by-name λ-calculus

Let us now try to translate the good old λ-calculus through Dialectica.

![Image block](doc:ae9a264/tier:standard/page:114/block:3)

First through the call-by-name linear decomposition into **LL**;

Then into **LJ** with the linear Dialectica.

We already did that when translating **HA**. I’m just expliciting the proof terms we were translating!

Pierre-Marie Pédrot (INRIA)

. . . . . . . . . . . . . . . . . . . .

Dialectica

22/07/2016

72 / 101

<!-- page 115 of 166 -->

Brief reminder

We recall here the call-by-name translation of the λ-calculus into **LL**:

$$
[ A \Rightarrow B ] \equiv ! [ A ] \multimap [ B ]
$$

$$
[ \Gamma \vdash A ] \equiv \bigotimes ! [ \Gamma ] \vdash [ A ]
$$

Indeed, we recover the same translation as before:

$$
\begin{array}{r c l} \mathbb {W} (A \Rightarrow B) & \cong & (\mathbb {W} (A) \Rightarrow \mathbb {W} (B)) \times (\mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathbb {C} (A)) \\ \mathbb {C} (A \Rightarrow B) & \cong & \mathbb {W} (A) \times \mathbb {C} (A) \end{array}
$$

with the same orthogonality.

$$
\frac {\text {if} \quad u \perp_ {A} \varphi u \pi \quad \text {then} \quad f u \perp_ {B} \pi}{(f , \varphi) \perp_ {A \Rightarrow B} (u , \pi)}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

73 / 101

<!-- page 116 of 166 -->

## Say it again?

In order to interpret the λ-calculus, we need the same structure as in the intepretation of **HA**.

Dummy term

For all type A, there exists ⊢ $\mathbf{\Phi}_{A}:\mathbb{W}(A)$ .

Merge term

The $\perp_{A}$ relation is decidable. In particular, there exists some λ-term

$$
\oplus_ {A}: \mathbb {C} (A) \Rightarrow \mathbb {C} (A) \Rightarrow \mathbb {W} (A) \Rightarrow \mathbb {C} (A)
$$

with the following behaviour:

$\pi_1 \oplus_A^x \pi_2 \cong \textbf{if} x \perp_A \pi_1$ then $\pi_{2}$ else $\pi_{1}$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

74 / 101

<!-- page 117 of 166 -->

Did you solve the organization issue?

If we were to use the translation as is, we would bump up into an unbearable bureaucracy. Instead, we are going to use the following isomorphism.

$$
\llbracket x _ {1}: \Gamma_ {1}, \dots x _ {n}: \Gamma_ {n} \vdash t: A \rrbracket \cong \mathbb {W} (\Gamma) \Rightarrow \left\{ \begin{array}{l} \mathbb {W} (A) \\ \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

75 / 101

<!-- page 118 of 166 -->

Did you solve the organization issue?

If we were to use the translation as is, we would bump up into an unbearable bureaucracy. Instead, we are going to use the following isomorphism.

$$
\llbracket x _ {1}: \Gamma_ {1}, \dots x _ {n}: \Gamma_ {n} \vdash t: A \rrbracket \cong \mathbb {W} (\Gamma) \Rightarrow \left\{ \begin{array}{l} \mathbb {W} (A) \\ \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

Which results in the following translations:

$$
\llbracket \vec {x}: \Gamma \vdash t: A \rrbracket \equiv \left\{ \begin{array}{l} \vec {x}: \mathbb {W} (\Gamma) \vdash t ^ {\bullet}: \mathbb {W} (A) \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {1}} ^ {\circ}: \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {n}} ^ {\circ}: \mathbb {C} (A) \Rightarrow \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

75 / 101

<!-- page 119 of 166 -->

Translation

For (−)•:

$$
\begin{array}{l c l} x ^ {\bullet} & \equiv & x \\ (\lambda x. t) ^ {\bullet} & \equiv & \left( \begin{array}{c} \lambda x. t ^ {\bullet}, \\ \lambda x \pi . t _ {x} ^ {\circ} \pi \end{array} \right) \\ (t u) ^ {\bullet} & \equiv & (\texttt {f s t} t ^ {\bullet}) u ^ {\bullet} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

76 / 101

<!-- page 120 of 166 -->

## Translation II

For $t_{x}^{\circ}$

$$
\begin{array}{r c l} x _ {x} ^ {\circ} & \equiv & \lambda \pi . \pi \\ & : & \mathbb {C} (A) \to \mathbb {C} (A) \\ y _ {x} ^ {\circ} & \equiv & \lambda \pi . \texttt {X} _ {\Gamma_ {i}} \\ & : & \mathbb {C} (A) \to \mathbb {C} (\Gamma_ {i}) \\ (\lambda y. t) _ {x} ^ {\circ} \equiv & & \lambda (y, \pi). t _ {x} ^ {\circ} \pi \\ & : & \mathbb {W} (A) \times \mathbb {C} (B) \to \mathbb {C} (\Gamma_ {i}) \\ (t u) _ {x} ^ {\circ} \equiv & & \lambda \pi . u _ {x} ^ {\circ} ((\mathtt {s n d} t ^ {\bullet}) \pi u ^ {\bullet}) \oplus_ {\Gamma_ {i}} ^ {x} t _ {x} ^ {\circ} (u ^ {\bullet}, \pi) \\ & : & \mathbb {C} (B) \to \mathbb {C} (\Gamma_ {i}) \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

77 / 101

<!-- page 121 of 166 -->

It just works... Does it?

## Soundness

If $\vdash t:A$ , then $\vdash t^{\bullet}:\mathbb{W}(A)$ and in addition, for all $\pi : \mathbb{C}(A), t^{\bullet} \perp_{A} \pi$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

78 / 101

<!-- page 122 of 166 -->

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Soundness If $\vdash t:A$, then $\vdash t^{\bullet}:\mathbb{W}(A)$, and in addition, for all $\pi :\mathbb{C}(A)$, $t^{\bullet}\perp_{A}\pi$.
</div>

It just works... Does it?

Sadness

The translation is not stable by β-reduction.

The Dialectica translation is not a program translation.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

78 / 101

<!-- page 123 of 166 -->

Almost there

Using ✠ and ⊕ is another hack by Gödel.

They rely on typing

They are non-canonical

They have no algebraic properties

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

79 / 101

<!-- page 124 of 166 -->

Almost there

Using ✠ and ⊕ is another hack by Gödel.

They rely on typing

They are non-canonical

They have no algebraic properties

We need finite multisets M!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

79 / 101

<!-- page 125 of 166 -->

Minor revision

We just change $\mathbb{C}(!A)\equiv \mathbb{W}(A)\to \mathfrak{M}\mathbb{C}(A)$

This gives:

$$
\begin{array}{l l l} \mathbb {W} (A \Rightarrow B) & := & (\mathbb {W} (A) \Rightarrow \mathbb {W} (B)) \times (\mathbb {W} (A) \Rightarrow \mathbb {C} (B) \Rightarrow \mathfrak {M} \mathbb {C} (A)) \\ \mathbb {C} (A \Rightarrow B) & := & \mathbb {W} (A) \times \mathbb {C} (A) \end{array}
$$

if for all $\rho \in \varphi u\pi ,u\perp_{A}\rho$ then $f u\perp_B\pi$

$$
(f, \varphi) \perp_ {A \Rightarrow B} (u, \pi)
$$

Term interpretation is almost unchanged:

⇝ $H$ is the empty multiset; ⊕ is the union

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

80 / 101

<!-- page 126 of 166 -->

Minor revision (II)

This variant is actually well-known.

The previous translation is essentially the Diller-Nahm translation.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

81 / 101

<!-- page 127 of 166 -->

Minor revision (II)

This variant is actually well-known.

The previous translation is essentially the Diller-Nahm translation.

... for totally different reasons

It does not require the decidability of atoms

Not at all motivated by proof-as-program considerations

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

81 / 101

<!-- page 128 of 166 -->

## What about the computational content?

This gives us the following types for the translation:

$$
\llbracket \vec {x}: \Gamma \vdash t: A \rrbracket \equiv \left\{ \begin{array}{l} \vec {x}: \mathbb {W} (\Gamma) \vdash t ^ {\bullet}: \mathbb {W} (A) \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {1}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {n}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

82 / 101

<!-- page 129 of 166 -->

## What about the computational content ?

This gives us the following types for the translation:

$$
\llbracket \vec {x}: \Gamma \vdash t: A \rrbracket \equiv \left\{ \begin{array}{l} \vec {x}: \mathbb {W} (\Gamma) \vdash t ^ {\bullet}: \mathbb {W} (A) \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {1}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {n}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

$t^{\bullet}$ is clearly the lifting of t;

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

82 / 101

<!-- page 130 of 166 -->

## What about the computational content?

This gives us the following types for the translation:

$$
\llbracket \vec {x}: \Gamma \vdash t: A \rrbracket \equiv \left\{ \begin{array}{l} \vec {x}: \mathbb {W} (\Gamma) \vdash t ^ {\bullet}: \mathbb {W} (A) \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {1}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {1}) \\ \vdots \\ \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {n}} ^ {\circ}: \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {n}) \end{array} \right.
$$

$t^{\bullet}$ is clearly the lifting of t;

What on earth is $t_{x_i}^{\circ}$ ?

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

82 / 101

<!-- page 131 of 166 -->

## An unbearable suspense

A small interlude of ~~advertisement~~ definitions to reintroduce you to the KAM.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

83 / 101

<!-- page 132 of 166 -->

## An unbearable suspense

A small interlude of ~~advertisement~~ definitions to reintroduce you to the KAM.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Closures $c$ ::= $(t, \sigma)$
Environments $\sigma$ ::= $\emptyset \mid \sigma + (x := c)$
Stacks $\pi$ ::= $\varepsilon \mid c \cdot \pi$
Processes $p$ ::= $\langle c \mid \pi \rangle$

Push $\langle (tu, \sigma) \mid \pi \rangle$ → $\langle (t, \sigma) \mid (u, \sigma) \cdot \pi \rangle$
Pop $\langle (\lambda x.t, \sigma) \mid c \cdot \pi \rangle$ → $\langle (t, \sigma + (x := c)) \mid \pi \rangle$
Grab $\langle (x, \sigma + (x := c)) \mid \pi \rangle$ → $\langle c \mid \pi \rangle$
Garbage $\langle (x, \sigma + (y := c)) \mid \pi \rangle$ → $\langle (x, \sigma) \mid \pi \rangle$

The Krivine Machine™
</div>

## This variant has explicit substitutions...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

83 / 101

<!-- page 133 of 166 -->

Duality, duality!

It is easy to observe the following similarity:

Dialectica realizability

Krivine realizability

$$
\mathbb {C} (A \Rightarrow B) := \mathbb {W} (A) \times \mathbb {C} (B)
$$

$$
| | A \Rightarrow B | | := | A | \cdot | | B | |
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

84 / 101

<!-- page 134 of 166 -->

Duality, duality!

It is easy to observe the following similarity:

Dialectica realizability

Krivine realizability

$$
\begin{array}{l l l} \mathbb {C} (A \Rightarrow B) & := & \mathbb {W} (A) \times \mathbb {C} (B) \\ | | A \Rightarrow B | | & := & | A | \quad \cdot \quad | | B | | \end{array}
$$

Thus Dialectica gives a first-class status to Krivine stacks (like LRS).

In particular, the $(-)^{\bullet}$ translation naturally extends to stacks.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

84 / 101

<!-- page 135 of 166 -->

## Closures all the way down

Let:

\- a term $\vec{x}:\Gamma \vdash t:A$ $\rightsquigarrow$ $\vec{x}:\mathbb{W}(\Gamma)\vdash t_{x_i}^{\circ}:\mathbb{C}(A)\Rightarrow \mathfrak{M}\mathbb{C}(\Gamma_i)$

0 a closure $\sigma \vdash \Gamma$ ⇝ $\sigma^{\bullet}:\mathbb{W}(\Gamma)$

O a stack $\vdash \pi :A^{\perp}$ ⇝ $\pi^{\bullet}:\mathbb{C}(A)$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

85 / 101

<!-- page 136 of 166 -->

## Closures all the way down

Let:

$$
\begin{array}{l l l} \bullet & \text {a term} \vec {x}: \Gamma \vdash t: A & \rightsquigarrow \quad \vec {x}: \mathbb {W} (\Gamma) \vdash t _ {x _ {i}} ^ {\circ}: \mathbb {C} (A) \Rightarrow \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \\ \bullet & \text {a closure} \sigma \vdash \Gamma & \rightsquigarrow \quad \sigma^ {\bullet}: \mathbb {W} (\Gamma) \\ \bullet & \text {a stack} \vdash \pi : A ^ {\perp} & \rightsquigarrow \quad \pi^ {\bullet}: \mathbb {C} (A) \end{array}
$$

Then

$$
(t _ {x _ {i}} ^ {\circ} \{\vec {x} := \sigma^ {\bullet} \}) \pi^ {\bullet}: \mathfrak {M} \mathbb {C} (\Gamma_ {i})
$$

is made of the stacks encountered by $x_{i}$ while evaluating $\langle (t,\sigma)\mid \pi \rangle$ , i.e.

$$
(t _ {x _ {i}} ^ {\circ} \{\vec {x} := \sigma^ {\bullet} \}) \pi^ {\bullet} = [ \rho_ {1}; \dots \rho_ {m} ]
$$

$$
\begin{array}{c c c} \langle (t, \sigma) \mid \pi \rangle & \longrightarrow^ {*} & \langle (x _ {i}, \sigma_ {1}) \mid \rho_ {1} \rangle \\ & \vdots & \vdots \\ & \longrightarrow^ {*} & \langle (x _ {i}, \sigma_ {m}) \mid \rho_ {m} \rangle \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

85 / 101

<!-- page 137 of 166 -->

Look

$$
\begin{array}{r c l} x _ {x} ^ {\circ} & \equiv & \lambda \pi . [ \pi ] \\ & : & \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (A) \\ y _ {x} ^ {\circ} & \equiv & \lambda \pi . [ ] \\ & : & \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \\ (\lambda y. t) _ {x} ^ {\circ} & \equiv & \lambda (y, \pi). t _ {x} ^ {\circ} \pi \\ & : & \mathbb {W} (A) \times \mathbb {C} (B) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \\ (t u) _ {x} ^ {\circ} & \equiv & \lambda \pi . (((\mathtt {s n d} t ^ {\bullet}) \pi u ^ {\bullet}) \gg = u _ {x} ^ {\circ}) \oplus t _ {x} ^ {\circ} (u ^ {\bullet}, \pi) \\ & : & \mathbb {C} (B) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

86 / 101

<!-- page 138 of 166 -->

Look

$$
\begin{array}{r c l} x _ {x} ^ {\circ} & \equiv & \lambda \pi . [ \pi ] \\ & : & \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (A) \\ y _ {x} ^ {\circ} & \equiv & \lambda \pi . [ ] \\ & : & \mathbb {C} (A) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \\ (\lambda y. t) _ {x} ^ {\circ} & \equiv & \lambda (y, \pi). t _ {x} ^ {\circ} \pi \\ & : & \mathbb {W} (A) \times \mathbb {C} (B) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \\ (t u) _ {x} ^ {\circ} & \equiv & \lambda \pi . (((\mathtt {s n d} t ^ {\bullet}) \pi u ^ {\bullet}) \gg = u _ {x} ^ {\circ}) \oplus t _ {x} ^ {\circ} (u ^ {\bullet}, \pi) \\ & : & \mathbb {C} (B) \to \mathfrak {M} \mathbb {C} (\Gamma_ {i}) \end{array}
$$

(We can generalize to algebraic datatypes directly.)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

86 / 101

<!-- page 139 of 166 -->

## Implementation-wise

For computer scientists:

Dialectica instruments dereferencing by:

1 capturing the current stack

2 storing it somewhere

3 returning it when the function returns

This is the only effect I know of which is sensitive to substitution. Hence the linearish nature...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

87 / 101

<!-- page 140 of 166 -->

Dialectica Reloaded

The standard Dialectica only returns one stack ⇝ the first non-dummy stack, dynamically tested

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

88 / 101

<!-- page 141 of 166 -->

## Dialectica Reloaded

The standard Dialectica only returns one stack ⇝ the first non-dummy stack, dynamically tested

This is somehow a weak form of delimited control

⇝ Inspectable stacks: $\sim A$  vs.  $\neg A$

⇝ First class access to those stacks with $\left(-\right)_{x}^{\circ}$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

88 / 101

<!-- page 142 of 166 -->

## Dialectica Reloaded

The standard Dialectica only returns one stack

⇝ the first non-dummy stack, dynamically tested

This is somehow a weak form of delimited control

⇝ Inspectable stacks: $\sim A$  vs.  $\neg A$

⇝ First class access to those stacks with $\left(-\right)_{x}^{\circ}$

We can do the same thing with other calling conventions

⇝ The protohistoric Dialectica was call-by-name

⇝ Choose your favorite translation into LL!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

88 / 101

<!-- page 143 of 166 -->

Simulating the KAM simulation

Actually, there is something wrong.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

89 / 101

<!-- page 144 of 166 -->

## Simulating the KAM simulation

Actually, there is something wrong.

Produced stacks are the right ones...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

89 / 101

<!-- page 145 of 166 -->

## Simulating the KAM simulation

Actually, there is something wrong.

Produced stacks are the right ones...

They have the right multiplicity...

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

89 / 101

<!-- page 146 of 166 -->

## Simulating the KAM simulation

Actually, there is something wrong.

Produced stacks are the right ones...

They have the right multiplicity...

But they are not respecting the KAM order!

This is because of finite multisets

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

89 / 101

<!-- page 147 of 166 -->

## Simulating the KAM simulation

Actually, there is something wrong.

Produced stacks are the right ones...

They have the right multiplicity...

But they are not respecting the KAM order!

This is because of finite multisets

The faulty one is the application case (more generally duplication).

$$
(t u) _ {x} \equiv \lambda \pi . (((\text {snd} t ^ {\bullet}) \pi u ^ {\bullet}) \gg = u _ {x} ^ {\circ}) \oplus t _ {x} ^ {\circ} (u ^ {\bullet}, \pi)
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

89 / 101

<!-- page 148 of 166 -->

A deep issue

The KAM imposes us sequentiality

We want to reflect it into the translation

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

90 / 101

<!-- page 149 of 166 -->

A deep issue

The KAM imposes us sequentiality

We want to reflect it into the translation

Alas, no way to do that

The \` translation is far too symmetrical

⇝ We want interleaving

⇝ Dialectica can’t achieve it as is

⇝ Polarization? Tensorial logic? Dump Dialectica?

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

90 / 101

<!-- page 150 of 166 -->

## What about realized principles?

We do not reach the historic Dialectica.

**IP** comes from the realizability part (no **IP**)

In our setting we only realize a weak version of **MP**

$$
\widetilde {\mathbf {M P}}: \sim (\forall x. \sim P x) \to \exists x. P x
$$

where ∼ is a weak negation:

$$
\sim A := A \Rightarrow \bot
$$

akin to ⊥ from **LL**:

$$
\begin{array}{c c c} \mathbb {W} (\perp) & := & 1 \\ \mathbb {C} (\perp) & := & 1 \end{array}
$$

(no proof of orthogonality)

i.e. a type with paraproofs but no proofs!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

91 / 101

<!-- page 151 of 166 -->

## Exploiting weak negations

In particular,

$$
\begin{array}{r c l} \mathbb {W} (\sim A) & \cong & \mathbb {W} (A) \Rightarrow \mathfrak {M} \mathbb {C} (A) \\ \mathbb {C} (\sim A) & \cong & \mathbb {W} (A) \end{array}
$$

$$
\frac {\text {not for all} \rho \in f u , \quad u \perp_ {A} \rho}{f \perp_ {\sim A} u}
$$

so that

$$
\mathbb {W} (\sim \forall x. \sim P) \cong (\mathbb {N} \Rightarrow \mathbb {W} (P) \Rightarrow \mathfrak {M} \mathbb {C} (P)) \Rightarrow \mathfrak {M} (\mathbb {N} \times \mathbb {W} (P))
$$

$$
\mathbb {C} (\sim \forall x. \sim P) \cong \mathbb {N} \Rightarrow \mathbb {W} (P) \Rightarrow \mathfrak {M} \mathbb {C} (P)
$$

and

$$
t \Vdash \sim \forall x. \sim P := \forall \pi . \neg (\forall (x, u) \in t \pi . \neg (\forall \rho \in \pi x u. u \perp_ {P} \rho))
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

92 / 101

<!-- page 152 of 166 -->

Pfu!!

In the end, we’re able to recover a witness from the fact that

P is decidable

the multisets are finite

$$
t \Vdash \sim \forall x. \sim P \cong \forall \pi . \exists (x, u) \in t \pi . \forall \rho \in \pi x u. u \perp_ {P} \rho
$$

This requires crawling through the various multisets to do so.

Instantiate π by a function producing an empty multiset and you’re done!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

93 / 101

<!-- page 153 of 166 -->

1 Overview 2 Gödel’s Dialectica Translation 3 Realizing more by Working more 4 Curry-Howard at the rescue 5 Enters Linear Logic 6 Intepretation of the λ-calculus Towards CCω

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

94 / 101

<!-- page 154 of 166 -->

Towards CC<sup>ω</sup>

What about more expressive systems?

We follow the computation intuition we presented

... and we apply Dialectica to dependent types

⇝ subsuming first-order logic;

⇝ a proof-relevant ∀;

⇝ towards $CC^{\omega}$ and further!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

95 / 101

<!-- page 155 of 166 -->

Main lines

We keep the CBN λ-calculus

⇝ it can be lifted readily to dependent types

⇝ nothing special to do!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

96 / 101

<!-- page 156 of 166 -->

Main lines

We keep the CBN λ-calculus

⇝ it can be lifted readily to dependent types

⇝ nothing special to do!

Design choice: types have no computational content (effect-free):

⇝ a bit disappointing;

⇝ but it works...

⇝ and the usual CC presentation does not help much!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

96 / 101

<!-- page 157 of 166 -->

## Type translation

Idea: if A is a type,

$$
\begin{array}{l l} A ^ {\bullet} \equiv & (\mathbb {W} (A), \mathbb {C} (A)): \text {Type} \times \text {Type} \\ A _ {x} \equiv & \lambda \pi . [ ] \qquad \text {(effect - free)} \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

97 / 101

<!-- page 158 of 166 -->

## Type translation

Idea: if A is a type,

$$
\begin{array}{l l} A ^ {\bullet} \equiv & (\mathbb {W} (A), \mathbb {C} (A)): \text {Type} \times \text {Type} \\ A _ {x} \equiv & \lambda \pi . [ ] \qquad \text {(effect - free)} \end{array}
$$

We get:

$$
\begin{array}{l c l} \mathsf {T y p e} ^ {\bullet} & \equiv & (\mathsf {T y p e} \times \mathsf {T y p e}, 1) \\ \mathsf {T y p e} _ {x} & \equiv & \lambda \pi . [ ] \\ (\Pi y: A. B) ^ {\bullet} & \equiv & \left( \begin{array}{c c} (\Pi y: \mathbb {W} (A). \mathbb {W} (B)) \\ \times & , \Sigma y: \mathbb {W} (A). \mathbb {C} (B) \\ (\Pi y: \mathbb {W} (A). \mathbb {C} (B) \to \mathfrak {M} \mathbb {C} (A)) \end{array} \right) \\ (\Pi y: A. B) _ {x} & \equiv & \lambda \pi . [ ] \end{array}
$$

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

97 / 101

<!-- page 159 of 166 -->

Soundness

The translation is sound, but it’s not really pure CIC.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

98 / 101

<!-- page 160 of 166 -->

## Soundness

The translation is sound, but it’s not really pure CIC.

We need finite multisets

HITs, HITs, HITs!

We need some commutative cut rules

First class (read: negative) records may do the trick

Or extensionality hammer

Maybe Oury-like tricks

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

98 / 101

<!-- page 161 of 166 -->

Inductives, please

We can obtain dependent destruction quite easily

Just tweak the linear decomposition and there you go!

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

99 / 101

<!-- page 162 of 166 -->

Conclusion

Actually, Dialectica is quite simple.

⇝ ... at least once we removed encoding artifacts

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

100 / 101

<!-- page 163 of 166 -->

## Conclusion

Actually, Dialectica is quite simple.

⇝ ... at least once we removed encoding artifacts

It is an approximation of two side-effects:

⇝ A bit of delimited control (the $(-)_{x}$ part)

⇝ A form of exceptions (with ∅)

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

100 / 101

<!-- page 164 of 166 -->

## Conclusion

Actually, Dialectica is quite simple.

⇝ ... at least once we removed encoding artifacts

It is an approximation of two side-effects:

⇝ A bit of delimited control (the $(-)_{x}$ part)

⇝ A form of exceptions (with ∅)

But is is partially wrong:

⇝ it is oblivious of sequentiality

⇝ how can we fix it?

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

100 / 101

<!-- page 165 of 166 -->

## Conclusion

Actually, Dialectica is quite simple.

⇝ ... at least once we removed encoding artifacts

It is an approximation of two side-effects:

⇝ A bit of delimited control (the $(-)_{x}$ part)

⇝ A form of exceptions (with ∅)

But is is partially wrong:

⇝ it is oblivious of sequentiality

⇝ how can we fix it?

The delimited control part can be lifted seamlessly to $CC^{\omega}$

⇝ as soon as we have a little bit more than CC

⇝ we need a more computation-relevant presentation of CC

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

100 / 101

<!-- page 166 of 166 -->

Scribitur ad narrandum, non ad probandum

Thanks for your attention.

Pierre-Marie Pédrot (INRIA)

Dialectica

22/07/2016

101 / 101