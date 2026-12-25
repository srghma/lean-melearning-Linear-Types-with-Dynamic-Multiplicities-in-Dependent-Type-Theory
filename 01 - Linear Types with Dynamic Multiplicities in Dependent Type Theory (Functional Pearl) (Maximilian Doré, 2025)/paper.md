<!-- page 1 of 21 -->

[This work is licensed under a Creative Commons Attribution 4.0 International License.](https://creativecommons.org/licenses/by/4.0) © 2025 Copyright held by the owner/author(s). ACM 2475-1421/2025/8-ART262 [https://doi.org/10.1145/3747531](https://doi.org/10.1145/3747531)

acm (acm V1.1

# Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

[MAXIMILIAN DORÉ](https://orcid.org/0000-0003-4012-6401), University of Oxford, United Kingdom

We construct a linear type system inside dependent type theory. For this, we equip the output type of a program with a bag containing copies of each of the input variables. We call the number of copies of an input variable its multiplicity. We then characterise a dependent type which ensures that a program uses exactly the given multiplicity of each input variable. While our system is not closed under linear function types, we can program in the resulting system in a practical way using usual dependent functions, which we demonstrate by constructing standard programs on lists such as folds, unfolds and sorting algorithms. Since our linear type system is deeply embedded in a functional language, we can moreover dynamically compute multiplicities, which allows us to capture that a program uses a varying number of copies of some input depending on the other inputs. We can thereby give precise types to many functional programs that cannot be typed in systems with static multiplicities.

CCS Concepts: • **Theory of computation** → **Type theory**; **Linear logic**; Logic and verification; Programming logic.

Additional Key Words and Phrases: Linear Dependent Type Theory, Quantitative Type Theory, Graded Types

**ACM Reference Format:**

Maximilian Doré. 2025. Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl). Proc. ACM Program. Lang. 9, ICFP, Article 262 (August 2025), 21 pages. [https://doi.org/10.1145/3747531](https://doi.org/10.1145/3747531)

## 1 Introduction

Linear type systems allow for specifying in the type of a program how often it uses each variable. This gives crucial information to both the programmer, who wants to reason about the correctness of their program, and the compiler, which tries to understand the usage of resource to find an efficient way to run a program. Recent work on integrating linear type systems in functional languages such as Linear Haskell [3], Quantitative Type Theory [1] and Graded Modal Type Theory [22] restrict the typing rules by annotating variables with elements of some sort of resource algebra. Thereby, any variable comes with a multiplicity which says how often that variable will be used. Crucially, the multiplicity of each variable needs to be known statically, which makes it impossible to precisely type many programs that occur naturally when programming functionally. Consider, e.g., a safe head function for lists defined as follows in Haskell.

safeHead :: [a] -> a -> (a,[a])

safeHead [] y = (y,[])

safeHead (x:xs) y = (x,xs)

The function aims to extract the head of the list and, if the given list is empty, resorts to returning the backup element 𝑦 (it also returns the tail of the list as the second element in the pair). The

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">Author’s Contact Information: [Maximilian Doré,](https://orcid.org/0000-0003-4012-6401) University of Oxford, Oxford, United Kingdom, maximilian.dore@cs.ox.ac. uk.</span></small>

cc BY

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 2 of 21 -->

262:2

Maximilian Doré

element 𝑦 is therefore used once or not at all, depending on the given list. We cannot express this use of y in either of the systems mentioned above since they require a static multiplicity for $y.^{1}$

We present a solution to this conundrum by deeply embedding a linear type system in a functional language, as opposed to changing the typing rules of the language itself. This makes it possible to dynamically compute the multiplicity of a variable. The functional language we use is dependent type theory [18], which adds predicates to the type system. We deeply embed the rules of linear logic in the host type theory using finite multisets, which can be defined as a higher inductive type [26] in Cubical Agda [29], and then define a dependent type which we understand as a linear judgment, i.e., as the statement that some program uses exactly the given resources. We thereby obtain a linear type system inside dependent type theory, and this system ensures that any program whose output type is a linear judgment uses exactly the provided resources.

What is missing from our type system are linear function types, which means we cannot represent linear higher-order functions, in contrast to other systems [1, 22]. We get around this by using the function type of the host dependent type theory. This has limitations, e.g., we cannot capture how often some function variable is used by a program, but we can nevertheless give a precise type to many common functional programs. The programs themselves are implemented as usual in a functional language, we only have to construct linear functions while we implement a program to convince the type-checker that it uses the provided resources. We show how data types can be accommodated in our type system and derive folds and unfolds for lists, which makes it straightforward to construct more complex programs such as sorting algorithms in a linear fashion.

In summary, this paper works out the—in the eyes of the author surprising—finding that in order to make a dependently typed language linear, we do not have to change its rules, but can just deeply embed the rules of linear logic. Not only allows this approach to easily add linear types to an existing language, it also enables us to represent forms of variable use that we could not express if we had equipped the structural rules of type theory with static resource annotations.

Outline of the Construction. To make a program of type $(x_{1}:A_{1})\to \dots \to (x_{n}:A_{n})\to B$ linear, we equip the output type 𝐵 with a bag of values Δ, which we call a supply. A supply gathers the resources that we can and must use in our program. If Δ contains 𝑚 copies of variable $x_{i}$ , we say that 𝑚 is the multiplicity of $x_{i}$ . We define a dependent type $\Delta\Vdash B$ which we read as a linear judgement. Inhabitants of this type are pairs of some $b:B$ as well as a witness that 𝑏 is made up of the resources in Δ. We therefore aim to construct programs of the following type.

$$
(x _ {1}: A _ {1}) \rightarrow \dots \rightarrow (x _ {n}: A _ {n}) \rightarrow \Delta \Vdash B
$$

Any program with the above type is guaranteed to consume precisely the resources Δ. For example, we can construct a program with the following type in our system.

safeHead : (xs : List A) → (y : A) → (if null xs then  $\iota$  y else ◇) ⊗  $\iota$  xs  $\Vdash$  A × List A

We write l \_ for the supply containing a single value, ⋄ for the empty supply, and \_⊗\_ for the union of two supplies. Given an input list 𝑥𝑠 and a backup element 𝑦, the supply in our linear judgment contains the input list 𝑥𝑠, and 𝑦 only in case null 𝑥𝑠 evaluates to true. We will construct safeHead by pattern matching on 𝑥𝑠, which specializes the supply given above to contain a copy of 𝑦 only in case 𝑥𝑠 is the empty list. Our type system hence offers us a very precise language to equip programs with resource annotations.

All of the examples in this paper have been implemented in the Cubical extension [29] of Agda [21] and can be further explored in the accompanying artefact [12]. We make use of a higher

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>1</sup>Some of the theories have affine types to give bounds for how often some variable is used, e.g., in Granule [22], which implements graded modal type theory, the backup element is annotated [0..1] to capture that it is used at most once.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 3 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:3

inductive type [26] in our construction, namely finite multisets, sometimes also called bags. While finite multisets are not necessary to add our construction to a dependently typed language—we will explain in Section 6.1 how this can be done in the absence of higher inductive types—it gives us a lot of the necessary structure for our linear type system. We only need to extend our notion of what it means for two supplies to contain the same resources in order to incorporate data types.

Background. The idea at the heart of this paper, namely the equipment of the codomain of a dependent function type with a bag of resources is due to Pédrot [23, 24]. He characterises the Dialectica construction [30] for dependent types as giving the “higher-order dependent graded type of a term”, and observes that this allows for dynamically computing multiplicities. We show that this view on linear logic and type theory leads to a practically useful functional programming language, and contribute to the understanding of the Dialectica translation for positive types. Crucial for our system is also the finding that in a linear dependent type theory, we ought to ignore the usage of variables in types, which has been put forward by McBride [19]. Our dynamic multiplicities are reminiscent of the index terms of Dal Lago and Gaboardi [8], who equip PCF [25] with a linear dependent type system to capture the complexity of a functional program in its type.

Structure. We start out in Section 2 by giving the basic setup for our linear type system. We define supplies as heterogeneous bags, give a data type of productions which captures when two supplies present the same collection of resources, and define our linear judgment $\Delta\Vdash A$

We use our framework to program with lists in Section 3. We derive linear folds and unfolds for lists and use these to construct list functions in a standard way. In particular, we can devise insertion and selection sort programs whose types ensure that they are linear and therefore do not drop or duplicate any of the input elements.

We then proceed to exploit the full power of dynamically computed multiplicities in Section 3. We derive a fold and an unfold for lists which use resources dynamically, and derive standard list functions such as intersperse and map as instances of these. We show how we can add an infinite multiplicity to our system, which can be used to construct infinite lists. In Section 5, we demonstrate how our linear type system straightforwardly allows us to program with dependent types such as vectors.

We compare our system with other approaches to dependent linear type theory in Section 6 and close with a discussion of future lines of work in Section 7.

## 2 Equipping Types with Bags of Resources

We carry out our constructions in the Cubical extension of Agda. We write Type for the type of all types² and 𝑎 : 𝐴 if 𝑎 is an element of type 𝐴. In case 𝐵 is a type depending on 𝐴, we write $(x:A)\rightarrow B x$ for the dependent function type, and Σ 𝐴 𝐵 for the dependent pair type of 𝐴 and 𝐵. In case 𝐵 does not depend on 𝐴, we write 𝐴 × 𝐵 for the pair type. Elements of the pair type are written (𝑎 , 𝑏).

Cubical Agda implements higher inductive types [26], which allow us to introduce equalities in the definition of some inductive type 𝑋. More precisely, the target of a constructor of 𝑋 can be an equality 𝑥 ≡ 𝑦 for some 𝑥, 𝑦 : 𝑋. We will use a higher inductive type to define bags, which are lists whose order of elements does not matter (we will explain in Section 6.1 how we can carry out our construction in a dependent type theory without higher inductive types).

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>2</sup>We omit universe levels in the paper to ease readability, but use them in the accompanying artefact.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 4 of 21 -->

262:4

Maximilian Doré

## 2.1 Supplies as Bags of Values

We gather resources that a program must use in a bag, also called finite multiset. In Cubical Agda, we can use a higher inductive type to define bags as lists which are quotiented under reordering.

data Bag (A : Type) : Type where

⋄ : Bag A

\_;\_ : A → Bag A → Bag A

comm : (x y : A) (xs : Bag A) → x ; y ; xs ≡ y ; x ; xs

trunc : isSet (Bag A)

We always have the empty bag ⋄ and can prepend elements to a bag with the ; constructor. The higher constructor comm (short for commutative) says that we consider two bags equal if they contain the same two elements in front, but in different order. This constructor can be applied repeatedly to obtain any permutation between two lists of elements. In general, there are many such permutations, the trunc constructor (short for truncation) establishes that we consider all such permutations the same—in other words, we only care about the existence of a permutation. In the lingo of homotopy type theory [26], if all equalities between elements of some type are all equal to one another, this type is a set, which explains the name of the predicate isSet. The important point for us is that bags behave just like lists—except that their order of elements does not matter—and possess no higher homotopical structure that we have to worry about.

We can define a function to append one bag to another by recursion on the first bag, just like we would with lists. We just give the type signature here and refer the interested reader to Choudhury and Fiore [7] for further study of bags and an explanation of how to define such a function between higher inductive types.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\_ \otimes_$: Bag $A \to$ Bag $A \to$ Bag $A$
</div>

We want to put elements of all types in a single bag. For this, we introduce a type that any value can be made an inhabitant of.<sup>3</sup>

Value : Type

Value = Σ[ A ∈ Type ] A

A Value is hence a dependent pair of some type 𝐴 and an inhabitant of 𝐴. With this, we have all necessary things at hand to define heterogeneous bags, which act as our notion of resource and will be called supplies in the following.

Supply : Type

Supply = Bag Value

We introduce a function to create the unit supply for a given value 𝑎 of type 𝐴, which simply puts the pair (𝐴 , 𝑎) in front of the empty bag.

𝜄 : A → Supply

𝜄 a = (A , a) ; ⋄

In the following, we construct supplies using only the unit 𝜄 and append ⊗ operators, for example, given 𝑎 : 𝐴 and 𝑏 : 𝐵 we might consider the supply 𝜄 𝑎 ⊗ 𝜄 𝑎 ⊗ 𝜄 𝑏 of two copies of 𝑎 and one copy of 𝑏.

We will use $\Delta, \Delta_0, \Delta_1$ etc. as names for supplies in the following. The greek letter Δ is usually used for contexts in the literature, but this clash is intended: the elements of a supply that we care

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>3</sup>In the type-theoretic literature, Value is usually called a pointed type.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 5 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:5

about are variables from the host type theory, and the number of times a variable is part of some supply specifies how often we can use this variable.

## 2.2 Repacking Bags

Supplies already satisfy a lot of properties that we would expect from a collection of resources: adding the empty supply ⋄ to a supply Δ yields the same supply $\Delta,$ we do not care about the order of elements in a supply (i.e.,  $\otimes$ ) is commutative), and we do not care about the brackets around sequences of appended supplies (i.e., ⊗ is associative). These properties do not need to be postulated as constructors of the Bag type, but can be derived by induction. We refer to the Cubical library<sup>4</sup>for proofs of these properties. However, we need to introduce additional ways in which two supplies are considered to contain the same resources to take into account values of some data type. For example, we want to consider a supply consisting of a pair $\iota (a,b)$ to be representing the same resources as the supply $\iota a \otimes \iota b,$

In order to do this, we introduce a data type that captures all the ways in which we consider two supplies to contain the same resources. We call this the type of productions, as it allows us to produce one supply from another supply.

```txt
data _∘∘_: Supply → Supply → Type where
  id : ∀ Δ → Δ∘∘ Δ
  _∘_: ∀ {Δ₀ Δ₁ Δ₂} → Δ₁∘∘ Δ₂ → Δ₀∘∘ Δ₁ → Δ₀∘∘ Δ₂
  _⊗f_: ∀ {Δ₀ Δ₁ Δ₂ Δ₃} → Δ₀∘∘ Δ₁ → Δ₂∘∘ Δ₃ → (Δ₀ ⊗ Δ₂)∘∘ (Δ₁ ⊗ Δ₃)
```

The identity production id establishes that any supply can be turned into itself, while the composition production ◦ closes productions under transitivity. The constructor ⊗f <sub>acts</sub> as a sort of congruence closure of productions with respect to ⊗5

The attentive reader will have noticed that there is no symmetry production in our definition. One might conceivably want to add productions that drop resources (to introduce for example additive conjunction), which is why we do not in general make ◦−◦ symmetric. For the developments in this paper, however, ◦−◦ will always be symmetric. We can establish this using swap below, which in turn follows from commutativity of ⊗ (any equality between supplies can be turned into a production by substituting one side of the id production). Similarly, we can derive several other structural productions such as the right unital law for ⋄.

swap : $(\Delta_0 \Delta_1 : \text{Supply}) \rightarrow (\Delta_0 \otimes \Delta_1) \circ \circ (\Delta_1 \otimes \Delta_0)$

unitr : (Δ : Supply) → (Δ ⊗ ⋄) ◦−◦ Δ

$$
\text {assoc} ^ {\prime}: (\Delta_ {0} \Delta_ {1} \Delta_ {2}: \text {Supply}) \rightarrow \Delta_ {0} \otimes (\Delta_ {1} \otimes \Delta_ {2}) \circ - \circ (\Delta_ {0} \otimes \Delta_ {1}) \otimes \Delta_ {2}
$$

We will extend our type of productions ◦−◦ whenever we want to include a data type in our linear type system. More precisely, we will state rules that allow us to introduce and discard any constructor of this type as necessary, while keeping all resources contained in the respective constructor.

For the dependent pair type, which has a single constructor $(\_, \_)$ , we introduce productions to capture that having a pair or having both of its elements separately constitutes the same collection of resources. We hence introduce the following productions, for any given types 𝐴, 𝐵 dependent on 𝐴 and inhabitants a : A and b : B a.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>4</sup>[https://github.com/agda/cubical](https://github.com/agda/cubical)</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>5</sup>More precisely, ⊗𝑓<sub>is</sub> the functorial action of ⊗ considered as a bifunctor, which explains the superscript in our notation. We spell out this perspective in Section 6.1.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 6 of 21 -->

262:6

Maximilian Doré

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
data _∘-∘_: Supply → Supply → Type where
  ...
  opl, : $\iota$ (a , b)∘-∘ ($\iota$ a ⊗ $\iota$ b)
  lax, : ($\iota$ a ⊗ $\iota$ b)∘-∘ $\iota$ (a , b)
</div>

The names stand for oplax and lax, intuition behind these names will be given in Section 6.1.

## 2.3 The Crux: Keeping a Packing List

With supplies and productions we have all necessary structure to define a linear judgment in our system. Saying that something of type 𝐴 can be constructed using a supply Δ amounts to giving an inhabitant 𝑎 of 𝐴, as well as a recipe which says how 𝑎 can be obtained using the resources in Δ. This is exactly the following dependent pair type.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$_\Vdash_\_: \text{Supply} \rightarrow \text{Type} \rightarrow \text{Type}$
$\Delta \Vdash A = \Sigma[a \in A] (\Delta \circ \circ \iota a)$
</div>

When constructing a program with a linear type, we hence have to do two things: we have to construct the output value, and we have to prove that this value is made up of the given resources.

We now introduce several functions which make it convenient to program in our linear type system. The first rule can be considered an analogue to the variable rule for linear logic (but for arbitrary values of the host theory), and states that an 𝑎 : 𝐴 is precisely what we need to construct something of type 𝐴.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$.: (a : A) \to \iota a \Vdash A$
$a = a, \text{id} (\iota a)$
</div>

We resolve two tasks in the definition of . above: we give a witness of type 𝐴, which is just the given 𝑎, and a recipe how to turn 𝜄 𝑎 into 𝜄 𝑎, which is just the identity production.

The second rule that we often use takes a linear judgment over supply $\Delta_{0}$ and a production from another supply $\Delta_{1}$ to $\Delta_{0}$ , and yields a linear judgment over $\Delta_{1}$ . In fact, this is just applying composition of productions.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\_by\_ : \Delta_0 \Vdash A \rightarrow (\Delta_1 \circ \circ \Delta_0) \rightarrow \Delta_1 \Vdash A$
$(a, \delta_2) \text{ by } \delta_1 = a, \delta_2 \circ \delta_1$
</div>

With these two definitions we can conveniently construct linear programs. For example, we can write a function which swaps around the two elements of a non-dependent pair.

```txt
switch : (z : A × B) → i z ⊕ B × A
```

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
switch (x, y) = . (y, x) by prod where prod : $\iota$ (x, y) $\circ\circ\iota$ (y, x)
prod = lax, $\circ$ swap ($\iota$ x) ($\iota$ y) $\circ$ opl,
</div>

In the definition of switch we pattern match on the given element, which means that the type we need to construct is specialised to 𝜄 $(x, y) \Vdash B \times A$ . By using the basic variable rule, we give the pair (𝑦 , 𝑥) as our element of 𝐵 × 𝐴. What remains to show is that the resources given by 𝜄 (𝑦 , 𝑥) are the same as the ones give by 𝜄 (𝑥 , 𝑦). For this, we give the packing list which first discards the pair constructor, swaps the elements, and then introduces the pair constructor again.

## 2.4 Linear Functions

The function switch is linear as it consumes the given pair exactly once, we will in this section introduce definitions which make this linearity obvious in the type signature. First, we introduce the following abbreviation for functions which consume their input exactly once.

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 7 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:7

$$
\begin{array}{l} \_ \multimap_ {-}: \text {Type} \to \text {Type} \to \text {Type} \\ A \multimap B = (x: A) \to \iota x \Vdash B \end{array}
$$

A linear function from 𝐴 to 𝐵 is a dependent function from 𝐴 to $\iota x\Vdash B,$ i.e., it takes any $x:A$ to the linear judgment that 𝜄 𝑥 is a supply from which we can produce some 𝐵. Using this abbreviation, we can write the type of switch from Section 2.3 simply as $A\times B\multimap B\times A$

We can apply linear functions to linear judgments, for which we introduce a linear application operator @. We slightly generalise our considerations and define our application operator for linear functions with leftovers [17], which will sometimes appear in our developments below. A function with leftovers is a dependent function that takes x : A to the linear judgment that a 𝐵 can be produced using one copy of 𝑥 and some supply $\Delta_{0}$ (which cannot contain other copies of 𝑥). We can apply this function to a value $a:A$ which has been derived using some supply $\Delta_{1}$ . The resulting value of type 𝐵 will then require the joint resources $\Delta_{0}$ and $\Delta_{1}$ , as we can readily derive in our system.

$$
\begin{array}{l} \_ @ _ {-}: ((x: A) \to \iota x \otimes \Delta_ {0} \Vdash B) \to \Delta_ {1} \Vdash A \to \Delta_ {0} \otimes \Delta_ {1} \Vdash B \\ f @ (a, \delta) = f a b y s w a p \Delta_ {0} (\iota a) \circ (\mathrm{id} \Delta_ {0} \otimes^ {f} \delta) \end{array}
$$

We apply the linear function 𝑓 to the given $a:A,$ which yields a linear judgment $\iota a\otimes \Delta_0\Vdash B$ . The production 𝛿 tells us that we can turn $\Delta_{1}$ into 𝜄 𝑎, applying this appropriately using the congruence production ⊗f and swapping around the two supplies establishes that the application f 𝑎 can be produced using $\Delta_{0}$ and $\Delta_{1}$

We will often need to apply functions in two arguments in the following. Since we cannot represent higher-order linear functions in our system, we only consider their uncurried versions. Given one such function $f:A\times B\multimap C,$ we will often want to apply 𝑓 not directly to two intuitionistic terms 𝐴 and 𝐵, but rather to two linear judgments $\Delta_{0} \Vdash A$ and $\Delta_{1} \Vdash B$ . This will yield an element of 𝐶 made up of the joint resources of $\Delta_{0}$ and $\Delta_{1}$ . We can turn any 2-ary function into such a function acting on linear judgments as follows.

$$
\begin{array}{l} _ {\circ} \rightarrow_ {\otimes}: A \times B \dashv C \rightarrow \Delta_ {0} \Vdash A \rightarrow \Delta_ {1} \Vdash B \rightarrow \Delta_ {0} \otimes \Delta_ {1} \Vdash C \\ _ {\circ} \rightarrow_ {\otimes} f (a, \delta_ {0}) (b, \delta_ {1}) = f @. (a, b) \text {by} \mathrm{lax}, \circ (\delta_ {0} \otimes^ {f} \delta_ {1}) \end{array}
$$

We are given a 2-ary linear function $f,$ a value $a:A$ with production $\delta_{0}$ that turns $\Delta_{0}$ into $\iota a,$ and a value b : B with production $\delta_{1}$ that turns $\Delta_{1}$ into 𝜄 𝑏. We evaluate f at $(a,b)$ considered as a linear judgment, which gives us an element of 𝐶 using resources (𝑎 , 𝑏). We use $\delta_0$ and $\delta_{1}$ and the lax production for the pair constructor to establish that these are precisely the joint resources of $\Delta_{0}$ and $\Delta_{1}$

By applying ○→⊗ to the basic judgment . from Section 2.3, we obtain a more general linear pair constructor that we will often use.

$$
\begin{array}{l} _ {-, \otimes_ {-}}: \Delta_ {0} \Vdash A \to \Delta_ {1} \Vdash B \to \Delta_ {0} \otimes \Delta_ {1} \Vdash A \times B \\ _ {-, \otimes_ {-}} = _ {\circ} \longrightarrow_ {\otimes}. \end{array}
$$

For example, we can define switch from Section 2.3 alternatively as follows, joining together two basic judgements for 𝑦 and 𝑥.

switch ': A × B → ∘ B × A

switch’ $(x,y) = (.y,\otimes .x)$ by swap $(\iota x)(\iota y)\circ \mathrm{op}!$

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 8 of 21 -->

262:8

Maximilian Doré

## 3 Linear Functional Programming with Lists

We will now do some functional programming in our linear type system. In Section 3.1, we discuss how to make lists amenable to resource-sensitive programming. We then define a linear fold and unfold in Sections 3.2 and 3.3. These can be derived like the usual fold and unfold for lists, except that we have to do a little bit of work to show that these functions use the given resources. Once this is out of the way, we can construct many list programs as the standard folds and unfolds. In particular, we can derive insertion and selection sort as a fold and unfold, respectively, which we will do in Section 3.4. Devising a sorting algorithm in a linear type systems gives us a crucial part of its correctness proof, namely that the algorithm does not drop or duplicate any of the given elements.

In the following, we use a standard type of lists over 𝐴, denoted List 𝐴, with constructors [] and 𝑥 :: 𝑥𝑠 for given 𝑥 : 𝐴 and 𝑥𝑠 : List 𝐴.

## 3.1 Linearising Lists

In order to reason about lists as resources, we need to extend our definition of the production type. Similar to what we did with pairs in Section 2.2, we have to introduce productions for any constructor of our list type to establish that we can freely add or remove it, as long as we keep any resources that were kept inside the constructor. In the case of lists, this means that the empty list is not an actual resource that we need to care about; and that the cons constructor can be added or removed as long as we keep track of the head and tail kept inside a cons constructor.

```txt
data _∘-∘_: Supply → Supply → Type where
  ...
  opl[] : (ι [])∘-∘ ◇
  lax[] : ◇∘-∘ (ι [])
  opl:: : ι (a :: as)∘-∘ (ι a ⊗ ι as)
  lax:: : (ι a ⊗ ι as)∘-∘ ι (a :: as)
```

These productions give us all we need to program with lists in a linear fashion. For example, we can now implement the safe head function for lists mentioned in Section 1.

```txt
safeHead : (xs : List A) → (y : A) → (if null xs then i y else ◇) ⊗ i xs ⊢ A × List A
safeHead [] y = . (y , []) by lax,
safeHead (x :: xs) y = . (x , xs) by lax, ◦ opl::
```

In case the given list 𝑥𝑠 is empty, we ought to use the backup element 𝑦 as well as the empty list. In case the list is not null, we do not have 𝑦 available anymore, we can hence only return the head and tail of the list, which we turn into a pair by first discarding the cons constructor and then introducing the pair constructor.

In the following, we will often want to treat the list constructors as linear functions. The empty list is simply a 0-ary function over the empty supply.

```txt
[]。 : ◇ ∥ List A
[]。 = . [] by lax[]
```

The cons constructor for lists is a 2-ary function taking an element of 𝐴 and a list over 𝐴 to another list over 𝐴.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\_\because\circ\_ : A \times \text{List } A \multimap \text{List } A$
$\_\because\circ\_ (x, xs) = .(x::xs) \text{ by } \text{lax}::\circ \text{opl},$
</div>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 9 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:9

We can apply the function ○→⊗ from Section 2.4 to turn the linear cons constructor into a more general version that acts on linear judgments, we will often use this version in the following.

$$
_ {\cdot : \otimes_ {-}}: \Delta_ {0} \Vdash A \to \Delta_ {1} \Vdash \text {List} A \to \Delta_ {0} \otimes \Delta_ {1} \Vdash \text {List} A
$$

## 3.2 Linear Folding

There are in general many sensible linear folds for a type that are useful, depending on which resources the different functions corresponding to the constructors use [19]. One possible linear fold of lists of type 𝐴 into some result type 𝐵 could require the cons function to use both the current head as well as the result linearly, while giving a distinct supply Δ for the nil function. We expect that this fold yields a linear judgment which uses Δ and the list to be folded, and we can indeed derive this fold in our system.

$\text{foldr}_1 : (A \times B \multimap B) \to (\Delta \Vdash B) \to (xs : \text{List } A) \to \Delta \otimes \iota xs \Vdash B$

foldr $_{1}f z [] = z$ by unitr $\Delta \circ (\mathrm{id} \Delta) \otimes^{f} \mathrm{opl}[]$

foldr<sub>1</sub> $f z (x::xs) = f @ (. x ,_{\otimes} \text{foldr}_1 f z xs)$ by prod where

prod : $\Delta \otimes \iota (x :: xs) \circ \multimap \iota x \otimes \Delta \otimes \iota xs$

prod = swap Δ (ι x) ⊗f (id (ι xs)) ∘ assoc' Δ (ι x) (ι xs) ∘ (id Δ) ⊗f opl::

In the nil case we use the linear judgment 𝑧, which uses Δ to produce some 𝐵. We only have to remove the empty list from the given supply, which stems from the fact that the type we are currently eliminating into is $\Delta \otimes \iota [ ] \Vdash B.$ In case we have a head 𝑥, we apply f to x and the recursive call of $\mathrm{foldr}_1$ . Note how the cons case of $\mathrm{foldr}_1$ leaves the base supply Δ untouched and passes it down until it can be consumed by the nil case.

Defining our fold required a little work as we had to provide some packing lists, but now that we have defined it, we can conveniently construct linear programs. For example, we can append lists linearly as follows, where we use as the base case for our fold the basic judgment for ys.

append : List A × List A ⊸ List A

append $(xs, ys) = \text{foldr}_1\_ ::_{\circ\_} (.ys) xs$ by swap $(\iota xs)(\iota ys) \circ \text{opl}$,

We can also program with nested list types in standard fashion, for example, we can construct a linear concat which uses the given 2-dimensional list exactly once.

concat : List (List A) ⊸ List A

concat = foldr1 append []。

## 3.3 Unfolding Lists

After we have deconstructed lists, we will now construct lists in a linear fashion. Similar to how there are different useful linear folds, there are many sensible linear unfolds one might use. In this section, we look at an unfold which is linear in the argument to be unfolded. When unfolding lists, we have no guarantee that we will at some point reach the base case, which means that unfolds are in general partial. We therefore have to turn off Agda’s termination checker for the following constructions.

We define our unfold using a standard Maybe type with constructors nothing and just. In order to use the Maybe type linearly, we again stipulate that the constructor symbols can be freely added or removed from supplies, which we do by extending our type of productions with the following rules.

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 10 of 21 -->

262:10

Maximilian Doré

```txt
data _○—○_: Supply → Supply → Type where
...
oplnothing : (ι nothing) ○—○ ◇
laxnothing : ◇ ○—○ (ι nothing)
opljust : ι (just a) ○—○ ι a
laxjust : ι a ○—○ ι (just a)
```

Using the lax productions, we can again define linear functions for each constructor, which we call nothing◦ and just◦.

The unfold that we want to devise uses one copy of the input 𝑥 : 𝐵 to produce a list of elements of type 𝐴. This means that the recursive go function has to be linear and produce both the head of the list 𝑦 and the rest 𝑥′: 𝐵 that is still to be unfolded from a given 𝑥 : 𝐵. We define our function using Agda’s with construct, which can be thought of as Haskell’s case.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$unfold_{1} : (B \multimap Maybe (A \times B)) \to B \multimap List A$
$unfold_{1} f x with f x$
... | nothing , $\delta = []$。 by oplnothing $\circ \delta$
... | (just $(y, x')$), $\delta = . y ::_{\otimes} unfold_{1} f x' by opl, \circ opljust \circ \delta$
</div>

We evaluate 𝑓 at the given 𝑥 : 𝐵. In case we are told to stop, we return the empty list. The production 𝛿 given by 𝑓 says that in this case, 𝑥 can be turned into nothing, which we then discard using the oplax production for this constructor. If the go function tells us to keep going, we are given an element 𝑦 that we put in front of the result list as well as the rest 𝑥′still to be unfolded. In this case, 𝛿 establishes that 𝑥 can be turned into just $(y,x^{\prime})$ , we therefore just have to rearrange constructors to complete our construction.

We can use the unfold to define a map function for lists.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
map : (A $\multimap$ B) $\to$ List A $\multimap$ List B
map $f = \text{unfold}_1$ go where
    go : List A $\multimap$ Maybe (B $\times$ List A)
    go [] = nothing。 by opl[]
    go (z :: zs) = just。 @ (f z ,$_{\otimes}$ . zs) by opl::
</div>

The go function for map is defined by induction on the given list. In the recursive case with a given head 𝑧 of the list, we establish that 𝑓 applied to 𝑧 should be the head of the list, and that we still need to map the rest of the list 𝑧𝑠. We only need to use the oplax productions for lists in our definition, and the other production yoga is taken care of by unfold<sub>1</sub>.

## 3.4 Correct-by-Construction Sorting Algorithms

A linear type system gets particularly useful when we construct more complex programs, as it allows us to be sure that we did not accidentally drop or duplicate any resources. For example, a sorting function should only permute the given list and not forget or copy any of the elements. By constructing sorting functions in a linear type system, we can guarantee this. We demonstrate this by devising insertion and selection sort using the previously defined linear fold and unfold, respectively.

We assume in the following that we have a base type 𝐴 which comes equipped with a computable total order, and we compare two elements 𝑥, 𝑦 : 𝐴 by evaluating 𝑥 ≤? 𝑦, which returns either inl 𝑝 (where 𝑝 is a witness that 𝑥 is less or equal to 𝑦) or inr 𝑝 (where 𝑝 is a witness that 𝑥 is strictly greater than 𝑦). In Haskell lingo, our assumptions amount to saying that we are given an instance of the order type class for 𝐴.

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 11 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:11

We can define a linear insert function in a standard fashion. Given an element 𝑥 : 𝐴 that we want to insert into a list 𝑦𝑠 (which we assume is ordered, even though we do not specify this invariant in the type), we perform pattern matching on 𝑦𝑠.

```txt
insert : A × List A ¬○ List A
insert (x , []) = . (x :: []) by lax:: ○ opl,
insert (x , (y :: ys)) with x ≤? y
... | inl p = . (x :: y :: ys) by lax:: ○ opl,
... | inr p = . y ::⊗ insert (x , ys)
```

In case the list that we are inserting into is empty, we just give the singleton list of 𝑥, which is using the resources 𝜄 [] ⊗ 𝜄 𝑥. Otherwise, we compare 𝑥 with the current head of the list. If it is less or equal, we can simply return the list with 𝑥 in front. In the other case, we insert 𝑦 in front of a recursive call to insert 𝑥.

With insert being defined linearly, we have done most of the work and can obtain a linear insertion sort as the standard fold of insert onto the empty list.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
isort : List A $\multimap$ List A
isort = foldr1 insert [].
</div>

Our type system guarantees that isort produces a list containing the same elements as the input list. What is left to show is that this list is sorted, which we can do in a standard fashion by showing that the first projection of isort 𝑥𝑠 is sorted for any input 𝑥𝑠.

We can use our linear unfold to devise another sorting algorithm, namely selection sort. First, we define a function which takes the minimum of a non-empty list, which is a pair of an 𝐴 and a list over 𝐴, where we make use of a helper function insSnd : A ⊸ A × List A ⊸ A × List A to insert an element into the second spot of a non-empty list.

```txt
getMin : A × List A ¬○ A × List A
getMin (x , []) = . (x , [])
getMin (x , y :: xs) with y ≤ ? x
... | inl p = insSnd @ (. x ,⊗ getMin (y , xs)) by id (ι x) ⊗^f (lax, ○ opl::) ○ opl,
... | inr p = insSnd @ (. y ,⊗ getMin (x , xs)) by prod
```

We do a case distinction on whether 𝑥 is not smaller than the current head of the list. If this is the case, we must look for the minimum in the given list and put 𝑥 after the thereby computed minimum. The other case is symmetric, we have omitted the definition of the production which requires some reassociating.

Having defined getMin linearly, we again have done most of the work and just need to unfold.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
ssort : List A $\multimap$ List A
ssort = unfold$_1$ go where
    go : List A $\multimap$ Maybe (A $\times$ List A)
    go [] = nothing。 by opl[]
    go (x :: ys) = just。 @ getMin (x , ys) by lax, $\circ$ opl::
</div>

In case the given list is empty, we tell unfold<sub>1</sub> to stop. Otherwise, we specify that the minimum of the list should be in front of the list and that we need to recurse on the remainder list given by getMin.

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 12 of 21 -->

262:12

Maximilian Doré

## 4 Dynamic Multiplicities

So far, we have used our linear type system only to ensure that some function uses a variable once. Resource sensitive type systems offer the even greater promise that we can also precisely type programs which use multiple copies of some variable. Systems like Linear Haskell [3], Quantitative Type Theory [1] and Graded Modal Type Theory [22] introduce a resource algebra to annotate variables with such multiplicities. In our approach, we can use the natural number type N as a resource algebra to obtain quantitative features. Writing zero and suc for its constructors, we can readily define a recursive function which generates a given number of copies of some supply.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$_^{-}$ ^ : Supply → N → Supply
 $\Delta^{^}$ zero = ◇
 $\Delta^{^}$ (suc n) = $\Delta \otimes (\Delta^{^} n)$
</div>

We will see in this section that this simple definition gives rise to exactly the structure we expect from a type system with multiplicities. What is more, using a resource algebra which is part of the object language offers an advantage over static resource algebras: the natural number argument 𝑚 in $\Delta^{\wedge}$ 𝑚 is an arbitrary (open) term, which allows us to dynamically compute the multiplicity of some variable depending on other variables in the context. Using this, we can type programs that cannot be adequately typed in the systems mentioned above.

In Section 4.1, we introduce notation to conveniently work with linear functions which use their input several times. We construct several functions which are polymorphic in the multiplicity, similar to what can be written in, e.g., Linear Haskell. We then proceed to consider novel linear types with dynamic multiplicities in Sections 4.2 and 4.3 with the example of linear folds and unfolds. These functions will use some given supply in each iteration, which means we have to compute how many rounds the fold and unfold take until they are finished. We close with introducing an infinite multiplicity by using the conatural numbers as a resource algebra in Section 4.4.

## 4.1 Multiplicities as Parameters

Similar to the development of linear functions in Section 2.4, we develop abbreviations that allow us to conveniently work with functions using arbitrary multiplicities. The following definition captures linear functions that consume 𝑚 copies of the given input of type 𝐴 to produce something of type 𝐵.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$_-\langle_\rangle\multimap_\_: Type \to N \to Type \to Type$
$A-\langle m\rangle\multimap B = (x:A) \to \iota x^\wedge m \Vdash B$
</div>

For example, a copying function requires two instances of the input, which our type system allows us to capture.

copy x = . (x , x) by lax,

We can also work with functions using multiplicities in higher-order functions such as a map for lists. Given some function that requires 𝑚 copies of an 𝐴 to produce a 𝐵, we can derive a function that requires 𝑚 copies of a list over 𝐴 to produce a list over 𝐵.

```txt
map': A -< m >-○ B → List A -< m >-○ List B
map' f [] = []。 by ◇^ m ○ ○-○^ m opl[]
map' f (x :: xs) = f x ::⊗ map' f xs by ⊗^ m ○ ○-○^ m opl::
```

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 13 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:13

The function is defined by pattern matching as usual, in the productions given above we use ○—○^ 𝑚 to apply a given production 𝑚 times, ◇^ 𝑚 to discard 𝑚 copies of the empty bag, and ⊗^ 𝑚 to turn $\left( \iota x \otimes \iota xs \right)^{\wedge}$ 𝑚 into $(\iota x^{\wedge}m)\otimes (\iota xs^{\wedge}m)$

We can apply a function of type $A - \langle m\rangle \circ B$ to a value derived using a supply Δ, the resulting value of type 𝐵 will need 𝑚 copies of Δ. We can establish this similarly to the linear application operator, applying 𝑚 times the given production 𝛿 that turns Δ into some A. $^{67}$

$$
_ {-} @ \langle_ {-} \rangle_ {-}: A - \langle m \rangle \circ B \rightarrow (m: \mathbb {N}) \rightarrow \Delta \Vdash A \rightarrow \Delta^ {\wedge} m \Vdash B
$$

$f @ \langle m \rangle (a, \delta) = f a b y \circ -\circ^{\wedge} m \delta$

When composing two functions which use 𝑛 and 𝑚 copies of their input, respectively, we expect that we need 𝑛 · 𝑚 copies of the input, where \_·\_ denotes multiplication of natural numbers. Indeed, we can derive this composition principle by applying twice the application operator for functions with multiplicities.

compose : $A - \langle n\rangle \circ B\to B - \langle m\rangle \circ C\to A - \langle n\cdot m\rangle \circ C$

compose f g x = g @< m> (f @< n > .x) by explaw (𝜄 x) n m

The only work necessary to define compose lies in constructing a production that establishes that taking $(m\cdot n)$ copies of some supply Δ is the same as computing $(\Delta^{\wedge}m)^{\wedge}n.$ The proof is not essentially difficult, but requires multiple inductions, we refer the interested reader to the artefact for details.

We can use compose to apply our copy function twice to some given value.

copytwice : $A\left\langle 4\right\rangle \circ (A\times A)\times (A\times A)$

copytwice = compose 2 2 copy copy

We do not have to do any work to establish that copytwice uses literally 4 elements of the input, as Agda reduces 2 · 2 to its canonical form for us.

## 4.2 A Dynamic Fold for Lists

The fold for lists we introduced in Section 3.2 is only one of several useful linear folds. Another fold allows the recursive case to also consume some supply Δ. Consequently, we expect that using such a kind of fold yields a linear judgment which needs Δ as many times as the folded list is long. We can derive such a fold similar to foldr<sub>1</sub> where we make use of a standard length function len : List $A\to\mathbb{N}$

$\text{foldr}_2 : ((x : A) \to (b : B) \to \iota b \otimes \iota x \otimes \Delta \Vdash B) \to \diamondsuit \Vdash B \to (xs : \text{List } A) \to \Delta \wedge (\text{len } xs) \otimes \iota xs \Vdash B$

foldr2 $f z [] = z \text{ by opl}[]$

foldr2 $f z (x:: xs) = f x @ \mathrm{foldr}_2 f z xs$

The definition of $\mathrm{foldr}_2$ is similar to the definition of $\mathrm{foldr}_1$ , we only neeed to use a different production to reorder the elements (we have omitted its definition as it requires reassociating, and refer the interested reader to the artefact). We have assumed that the base element 𝑧 requires no resources, we could also pass down a supply to the base case like we did in $\mathrm{foldr}_1$ and thereby obtain a more fold generalising both $\mathrm{foldr}_1$ and $\mathrm{foldr}_2$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>6</sup>The function argument 𝑓 and multiplicity 𝑚 are of course the wrong way around in the type signature presented here and are in opposite order in the artefact, where we make use Agda’s syntax feature to be able to write function application in this way.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>7</sup>The attentive reader will have spotted that application for functions with multiplicities does not allow for functions with leftovers. It is not difficult to derive such a more general application principle, but using this requires more guidance for the type-checker. To avoid having to write supply annotations explicitly, we only work with the simpler application principle in the following.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 14 of 21 -->

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$unfold_{2}:(f:B\to Maybe((\Delta\Vdash A)\times B))\to(x:B)\to\Delta^{\wedge}rounds f x\Vdash List A$
</div>

262:14

Maximilian Doré

We can use foldr<sub>2</sub> to give an exact type for a function that interleaves an element 𝑥 with the elements of some list 𝑦𝑠.

intersperse : (x : A) (ys : List A) → 𝜄 x ^ (len ys) ⊗ 𝜄 ys ⊩ List A

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
intersperse $x = \mathrm{foldr}_2$ ($\lambda y xys \rightarrow . x ::_{\otimes} . y ::_{\otimes} . xys$ by prod $y xys$) []。 where
</div>

```txt
prod : (y : A) (xys : List A) → i xys ⊗ i y ⊗ i x o-o i x ⊗ i y ⊗ i xys
```

The linear intersperse gives as the base case an empty list. Otherwise, we are given the current head of the list 𝑦 and the list 𝑥𝑦𝑠 which has 𝑥 interspersed throughout the tail of the list, and put 𝑥 and 𝑦 in front of that list. We hence use one copy of 𝜄 𝑥 in each step of the fold, which is precisely what foldr<sub>2</sub> allows us to do.

The above intersperse is not exactly the same as Haskell’s intersperse from Data.List since we also put 𝑥 in front of the list. If we want to have a proper interspersing function, we have to do three-way pattern matching. Using the predecessor function predN (which sends zero to zero), we can derive this interspersing function.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
intersperse': (x : A) (ys : List A) → $\iota \ x \ ^$ predN (len ys) ⊗ $\iota \ ys \Vdash$ List A
</div>

intersperse’ $x[\cdot]=\cdot[\cdot]$

```haskell
intersperse' x (y :: []) = . (y :: [])
```

```txt
intersperse' x (y :: y' :: ys) = . x ::∞ . y ::∞ intersperse' x (y' :: ys)
```

In the first two cases of intersperse’, the proof goal normalises such that it is immediate that we do not have available any 𝑥. We can hence directly return the given input list. Only in the third case we have available an 𝑥 which we put in front 𝑦 and the rest of the interspersed list.

## 4.3 Unfolding Lists, or: Counting the Rounds

With our dynamic multiplicities can also devise more complex unfolds, for instance one which consumes a supply Δ each time it creates an element of the result list. To give an adequate type signature for such an unfold, we need to know the number of rounds that a given go function $f: B \to \text{Maybe}((\Delta \Vdash A) \times B))$ takes takes until it returns nothing. Here we assume that the result type 𝐵 is not a relevant resource; again, this is not a crucial constraint, and we could combine unfold<sub>1</sub> and unfold<sub>2</sub> into a single, more general unfold. The function f returns a pair of a linear judgment turning Δ into 𝐴, as well as the next element to be unfolded separately outside of the linear judgment. We compute the number of rounds until f returns nothing by repeatedly applying it to the input.

```txt
rounds : (B → Maybe ((Δ ⊕ A) × B)) → B → N
```

rounds f x with f x

```txt
... | nothing = zero
```

```txt
... | just (_, x') = suc (rounds f x')
```

Using the rounds function, we can dynamically compute the number of copies we need of the supply Δ, which allows us to give the correct type for our unfold<sub>2</sub>.

unfold<sub>2</sub> f x with f x

```txt
... | nothing = []。
```

```txt
... | just ((y, δ), x') = . y ::∞ unfold₂ f x' by δ ⊗^f id (Δ ^ rounds f x')
```

The definition of $unfold_{2}$ is similar to unfold<sub>1</sub>, Agda’s type-checker realises that since 𝑓 𝑥 did not return nothing, our counting function rounds 𝑓 𝑥 will return a number greater than zero, which means that we have available a copy of Δ which we can turn into 𝑦 using the given δ.

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 15 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:15

An important example of a type 𝐵 whose values are not resources from the point of view of linear logic is the natural number type. We can intuit this by observing that any natural number consists only of constructor symbols (namely zero and suc), and therefore contains no resources. A natural numbers argument 𝑚 is unfolded in the replicate function to put 𝑚 copies of an element 𝑥 into a list.

replicate : $(m:\mathbb{N})\to A - \langle m\rangle \circ$ List $A$

replicate m x = unfold<sub>2</sub> go m by prod where

```txt
go : N → Maybe ((ι x ⊕ A) × N)
```

go zero = nothing

```txt
go (suc m) = just (. x, m)
```

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
prod : $\iota x^{\wedge} m \circ \circ \iota x^{\wedge}$ rounds go $m$
</div>

The definition of the go function is straightforward. To convince the type-checker that our construction is linear, we only have to prove that it takes exactly 𝑚 rounds to turn 𝑚 into zero, the inductive construction of prod follows directly via pattern matching and recursion.

## 4.4 Using a Variable Infinitely Often

We can also draw multiplicities from other types than the natural numbers. To reflect infinite use of some variable, we will in this section adapt the definition of supply exponentiation \_^\_ and linear function types to take a conatural number as multiplicity. The conatural numbers N∞ can be defined in Cubical Agda using guarded corecursion [4, 20]. Crucially, the conatural numbers have a value ∞ : N∞ which is equal to its successor. This property allows us to derive the following production, which captures that we can always take another copy of a supply with multiplicity ∞.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\infty \mathrm{prod}:(\Delta :\mathrm{Supply})\to (\Delta^{\wedge}\infty)\circ -\circ (\Delta \otimes (\Delta^{\wedge}\infty))$
</div>

Using our ∞ multiplicity, we can adequately give a linear type to a repeat function which produces an infinite list from a given element $x:A.^{8}$

repeat : $A - \langle \infty \rangle \circ$ List $A$

repeat x = . x ::⊗ repeat x by ∞prod (𝜄 x)

The repeat function is defined like the usual repeat of Haskell, we only need to convince the type-checker that we are using the specified resources using the derived production for ∞. Similarly, we can iterate a linear function on a given element 𝑥, making again use of ∞-many copies of 𝑥.

iterate : (A ⊸ A) → A -〈 ∞ 〉⊸ List A

iterate f x = . x ::⊗ (iterate f @〈 ∞ 〉 (f @ . x)) by ∞prod (𝜄 x)

Note that using a variable an infinite number of times is different from using a variable without any resource annotation (which we can do in our setting by not including it in our linear judgment, as we have done for type 𝐵 in unfold<sub>2</sub>). The multiplicity ∞ requires that some variable really is used infinitely often in a program.

## 5 Linear Dependent Programming

While we have made use of dependent types to devise our linear type systems, we have so far not actually programmed with dependent types. We will demonstrate in this section that we can seamlessly do this in our system. Since our linear type system lives in an ambient dependent type theory, we actually have no problems to integrate dependent types, and can linearise these just like

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>8</sup>If we were working in a lazy language in which ∞ is represented by a non-terminating program yielding suc (suc (. . .)), we could also write repeat and iterate as instances of unfold<sub>2</sub> as the rounds function would then compute ∞ for us.</span></small>

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 16 of 21 -->

262:16

Maximilian Doré

we linearised non-dependent data types. In particular, all definitions and constructions for linear functions introduced in Sections 2.4 and 4.1 generalise to dependently typed functions. For example, we can derive an application operator for linear functions from type 𝐴 to a type 𝐵 dependent on 𝐴 in exactly the same way as the non-dependent operator.

$$
\begin{array}{l} \_ @ _ {-}: ((x: A) \to \iota x \otimes \Delta_ {0} \Vdash B x) \to ((a, \_) : \Delta_ {1} \Vdash A) \to \Delta_ {0} \otimes \Delta_ {1} \Vdash B a \\ f @ (a, \delta) = f a b y s w a p \Delta_ {0} (\iota a) \circ i d \Delta_ {0} \otimes^ {f} \delta \end{array}
$$

Using dependent types when programming allows us to guarantee that certain programs are linear, in contrast to their non-dependent relatives. Consider for example the usual zip function for lists, which might drop elements if the input lists have differing lengths. This case can be excluded by using a dependent type to capture length-indexed lists, usually called vectors or Vec in short. We can work with vectors in the same way as lists, and after imposing productions similar to the ones for lists in Section 3.1, we can define a linear zip in the usual way.

zip : {n : N} (xs : Vec A n) → (ys : Vec B n) → i ys ⊗ i xs ⊕ Vec (A × B) n

zip {zero} [] [] = []◦ by opl[]’ ⊗𝑓 opl[]

zip {suc n} $(x::xs)\ (y::ys) = (. x, _\otimes . y) ::_\otimes zip xs ys$

## 6 Discussion & Related Work

We will in the following recapitulate our approach and situate it in the rich landscape of dependent linear type theories. We will sketch the semantics of our theory (without going into any detail) as this will make it easier to explain how the construction can be added in the absence of higher inductive types in Section 6.1, and to compare it with related work in Section 6.2.

## 6.1 Sketching the Semantics

The basic idea behind our linear type system was to deeply embed the rules of linear logic into dependent type theory. Semantically, we can trace this as follows: given a model of dependent type theory (for example categories with families [13]), we equip each context Γ with a symmetric monoidal category Supply<sub>Γ</sub> whose hom-set is given by the productions \_◦−◦\_. The monoidal unit of Supply<sub>Γ</sub> is given by ⋄, and \_⊗\_ acts as the bifunctor of Γ with its action on morphisms captured by $f$ . We then embed any term of the host theory into our linear logic using a natural transformation 𝜄, which is moreover strong monoidal with respect to products of types in the host theory and Supply<sub>Γ</sub>. The structural morphisms of a strong monoidal functor are called lax and oplax, which explains the names we gave to the productions corresponding to each constructor of a data type.

This semantic picture of course requires that we equate certain productions, for example, that composition of productions is associative. However, in practice we do not have to worry about equalities between productions, since we only care about the existence of some production to derive a linear judgment. This means we can simply stipulate the construction rules for supplies and productions using a data type. For example, in standard Agda we can define supplies with three constructors for the empty supply, the singleton supply and the union of two supplies.

data Supply : Type where

⋄ : Supply

𝜄 : $\{A:\mathrm{Type}\} (a:A)\to \mathrm{Supply}$

⊗\_ : Supply → Supply → Supply

For the productions, we have to introduce additional constructors on top of the ones of the data type given in Section 2.2 since the stipulated union of supplies ⊗ does not satisfy commutativity, associativity and unital laws any more. The following set of rules is sufficient to characterise

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 17 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:17

the structural productions used in this paper, and the productions for specific data types can be appended to the following data type as before.

data $\circ\circ\circ_{:}$ Supply $\rightarrow$ Supply $\rightarrow$ Type where

id : $\forall \Delta \rightarrow \Delta \circ \circ \Delta$

$$
_ {\circ_ {-}}: \forall \{\Delta_ {0} \Delta_ {1} \Delta_ {2} \} \rightarrow \Delta_ {1} \circ \circ \Delta_ {2} \rightarrow \Delta_ {0} \circ \circ \Delta_ {1} \rightarrow \Delta_ {0} \circ \circ \Delta_ {2}
$$

$$
_ \otimes^ {f} _ {-}: \forall \left\{\Delta_ {0} \Delta_ {1} \Delta_ {2} \Delta_ {3} \right\} \rightarrow \Delta_ {0} \circ \circ \Delta_ {1} \rightarrow \Delta_ {2} \circ \circ \Delta_ {3} \rightarrow \left(\Delta_ {0} \otimes \Delta_ {2}\right) \circ \circ \left(\Delta_ {1} \otimes \Delta_ {3}\right)
$$

unitr : $\nearrow \Delta \rightarrow \Delta \otimes \diamond \circ \neg \Delta$

unitr’ : $\Delta \rightarrow \Delta \circ \circ \Delta \otimes \diamondsuit$

$$
\Delta_ {0} \Delta_ {1} \rightarrow \Delta_ {0} \otimes \Delta_ {1} \circ \circ \Delta_ {1} \otimes \Delta_ {0}
$$

$\mathrm{assoc}:\forall \Delta_0\Delta_1\Delta_2\to (\Delta_0\otimes \Delta_1)\otimes \Delta_2\circ \circ \Delta_0\otimes (\Delta_1\otimes \Delta_2)$

The types Supply and \_O-O\_ can similarly be added to other dependently typed systems such as Rocq [2] or Lean [11], and thereby enable linear reasoning in these systems.

Our approach crucially relies on dependent pattern matching whenever we derive some witness of the linear judgment $\Delta\Vdash A.$ . Adding our system to, e.g., Haskell means we either have to stipulate linear elimination rules, or make changes to the type-checker.

## 6.2 Related Work

There has been a wide range of work combining linear with dependent type theories, in the following we compare our approach with the main strands of work.

Linear Dependent Type Theories. Our theory follows the insight of McBride [19] that we need not be concerned about the occurrence of terms in types when tracking variable use. This makes it easier to combine dependent and linear types, and is more expressive than other theories which distinguish between intuitionistic (i.e., dependent) and linear variables, where dependent types cannot mention linear variables [6, 15, 27]. Our system is hence more similar to theories which ignore variable use in types such as Quantitative Type Theory (QTT) of Atkey [1], implemented as Idris by Brady [5], or Graded Modal Type Theory (GMTT) implemented as Granule by Orchard et al. [22]. These systems equip the structural rules of dependent type theory with multiplicities, which are elements of some resource algebra. In our theory, we follow the insight of Pédrot [23, 24] that we can introduce linearity in dependent type theory through the Dialectica construction, which in the case of function types equips the output with copies of the inputs. This allows us to use types of the underlying theory such as the natural number type as a resource algebra, which means we can dynamically compute multiplicities to capture if the use of some input depends on another input.

On the other hand, our system does not offer an unrestricted multiplicity akin to, e.g., the multiplicity 𝜔 in Idris. In our system, we always have to precisely state how often some variable is to be used. Furthermore, our system does not offer linear function types, in contrast to QTT and GMTT. We work around this fact by using functions of the host theory to capture higher-order functions, which is surprisingly practical as we have seen in our programming examples. However, this cannot resolve the fact that we do not have linear higher-order functions and cannot reason about function variables as resources—e.g., in the map function from Section 3.3, we might want to represent how often the mapped function is used, but this is not possible in our present system. In summary, our system offers some features that QTT and GMTT do not possess, but is more limited in other ways.

Dynamic Multiplicities. Similar features to our dynamic multiplicities are offered by the index terms of dℓPCF developed by Dal Lago and Gaboardi [8], which is a dependent linear type system for PCF [25]. Index terms can be build using (partial) functions and can thereby compute how often

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 18 of 21 -->

262:18

Maximilian Doré

a program uses some argument. The set of functions that can be used to compute an index term is a parameter to their type system to take into account a trade-off between expressivity of index terms and undecidability of the typing relation. Something similar emerged in our setting: when deriving compose in Section 4.1, we had to give an explicit proof of an exponentiation law for \_^\_ Since equality of open terms of the natural numbers is undecidable, we also have in this sense an undecidable type system. We can however always carry out manual proof work to establish that some program is of a given type.

The type system of Dal Lago and Gaboardi [8] was developed to capture computational complexity, which is a different objective from ours. For example, the types of dℓPCF allow for specifying the number of evaluation steps of a function between the natural numbers. In our system, the natural numbers are not considered resources since they only consist of constructor symbols. Instead, we are concerned with the uses of variables of some collection of base types. Furthermore, our base theory is a (total) dependent type theory with data types such as lists, and our productions explain how such data types can be used in a linear setting.

Dal Lago and Gaboardi prove relative completeness of their type system, which states that any reducing term 𝑡 can be typed in their system with some index term which is smaller than the number of reductions used for 𝑡 by Krivine’s machine [16]. We expect that in our system, it is also the case that any program can be given a linear type since the language we use to compute multiplicities is the same language in which we program, but more work is necessary to establish such a result. In general, more research is necessary to understand the precise relationship between dℓPCF and our system, which is blurred by the fact that both type systems have been developed on top of different programming languages.

## 7 Conclusions & Future Work

We have added a linear type system to dependent type theory by leaving its structural rules unchanged, but instead deeply embedding the rules of linear logic. Programming in this system is practical, and we can devise programs the same way as we would in any other functional language. Like systems which make their typing rules substructural using a resource algebra—such as Linear Haskell [3], Quantitative Type Theory [1] or Graded Modal Type Theory [22]—we can write functions that are polymorphic in the multiplicity of some variable. But in contrast to these systems, our system has the advantage that we can compute multiplicities dynamically, which enables precise typing of functions which require some number of copies of a variable depending on some other variables.

Our approach has limitations, however: the production type has to be extended for any data type that we are using; productions which justified linearity of our programs had to be constructed manually; and we do not have linear dependent function types and a multiplicity for unrestricted use. In the following we discuss how these issues can be addressed, and point to some other lines of future work.

Deriving Productions Automatically. While we could program in our system in a usual functional way, we had to manually construct productions to convince the type-checker that we have indeed used the presumed resources. Most of the productions are straightforward to derive as they were just chaining together constructor productions, unital and commutativity laws and reassociations. It is hence natural to devise a tactic using Agda meta-programming which constructs such productions automatically. A simple ring solver which normalises supplies to lists of variables, using oplax productions for term constructors where necessary, would be enough to find that most of the programs in this paper are linear. Further study is needed to see which class of productions is decidable, and if we have a practical tactic to also derive productions involving the congruence ⊗𝑓

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 19 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:19

Furthermore, it is tedious to extend the type of productions with constructors for any data type that one introduces. It would be convenient if this can be carried out automatically using Agda meta-programming.

Dependent Function Spaces and Unrestricted Variable Use. The system we have presented has no support for linear higher-order functions. In order to add linear function spaces to our theory, we need to close the symmetric monoidal categories that we equip our type theory with. Furthermore, we need a variable abstraction principle for supplies, which requires changing the host dependent type theory. The author has work in progress to this effect. One prospect of introducing linear function spaces is that we can also keep track of how often some function variable is used. For example, we could represent in the type of map from Section 3.3 that the mapped function is used as often as the given list is long.

We can also add an exponential comonad to our categories, which would allow us to freely drop and duplicate supplies which are annotated with a bang ! operator. This would give us an equivalent of the multiplicity 𝜔 from Idris [5].

Integrating Other Substructural Logics. We expect that the approach of deeply embedding the structural rules of some logic in dependent type theory is useful beyond linear logic. We can for instance have an affine dependent type system by adding contraction to our production data type. Further study is needed to study if all substructural logics can be integrated into type theory with the present approach.

Dynamic Multiplicities in the Compiler. Another big prospect of linear type systems is that they make the compiler’s life easier to find efficient ways to execute a program. This is not at all leveraged by the present approach since the compiler of Agda does not know about the resource annotations that we have made. Further research is needed to understand how a compiler can make use of dynamic multiplicities when constructing an executable.

Complexity Analysis. One intriguing application of linear type theories lies in analysing the complexity of programs inside type theory. For instance, we can make the comparison function used in our sorting algorithms in Section 3.4 resource-relevant, which means that we need to give a sufficient supply of comparison operations to type a sorting program. This would give us a way to reason about the complexity of different algorithms. Further study is needed to see if this approach is practical to analyse the complexity of programs in the spirit of implicit complexity theory [9, 10, 14, 28]. This would bring our approach also closer to the work of Dal Lago and Gaboardi [8].

## Acknowledgments

I am indebted to Valeria de Paiva and Pierre-Marie Pédrot for introducing me to the Dialectica construction. I am grateful for helpful discussions with Pedro H. Azevedo de Amorim, Evan Cavallo, Nathan Corbyn, Daniel Gratzer, Sean Moss and Sam Staton; and for insightful comments of several anonymous reviewers. The suggestions of one reviewer in particular greatly helped to improve this Functional Pearl.

## Data-Availability Statement

The Agda code presented in this paper is taken from an artefact which is available online [12]. We make use of Agda’s Cubical mode and library [29].

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 20 of 21 -->

262:20

Maximilian Doré

## References

[1] Robert Atkey. 2018. Syntax and Semantics of Quantitative Type Theory. Proceedings of the 33rd Annual ACM/IEEE Symposium on Logic in Computer Science LICS (2018), 56–65. [https://doi.org/10.1145/3209108.3209189](https://doi.org/10.1145/3209108.3209189)

[2] Bruno Barras, Samuel Boutin, Cristina Cornes, Judicaël Courant, Jean-Christophe Filliâtre, Eduardo Giménez, Hugo Herbelin, Gérard Huet, César Muñoz, Chetan Murthy, Catherine Parent, Christine Paulin-Mohring, Amokrane Saïbi, and Benjamin Werner. 1997. The Coq Proof Assistant Reference Manual : Version 6.1. Research Report RT-0203. INRIA. 214 pages. [https://hal.inria.fr/inria-00069968](https://hal.inria.fr/inria-00069968)

[3] Jean-Philippe Bernardy, Mathieu Boespflug, Ryan R. Newton, Simon Peyton Jones, and Arnaud Spiwack. 2017. Linear Haskell: practical linearity in a higher-order polymorphic language. Proc. ACM Program. Lang. 2, POPL, Article 5 (Dec. 2017), 29 pages. [https://doi.org/10.1145/3158093](https://doi.org/10.1145/3158093)

[4] Lars Birkedal and Rasmus Ejlers Møgelberg. 2013. Intensional Type Theory with Guarded Recursive Types qua Fixed Points on Universes. LICS (2013), 213–222. [https://doi.org/10.1109/LICS.2013.27](https://doi.org/10.1109/LICS.2013.27)

[5] Edwin Brady. 2021. Idris 2: Quantitative Type Theory in Practice. In 35th European Conference on Object-Oriented Programming (ECOOP 2021) (Leibniz International Proceedings in Informatics (LIPIcs), Vol. 194), Anders Møller and Manu Sridharan (Eds.). Schloss Dagstuhl – Leibniz-Zentrum für Informatik, Dagstuhl, Germany, 9:1–9:26. [https://doi.org/10.4230/LIPIcs.ECOOP.2021.9](https://doi.org/10.4230/LIPIcs.ECOOP.2021.9)

[6] Iliano Cervesato and Frank Pfenning. 2002. A linear logical framework. Inforation and Computation 179, 1 (Nov. 2002), 19–75. [https://doi.org/10.1006/inco.2001.2951](https://doi.org/10.1006/inco.2001.2951)

[7] Vikraman Choudhury and Marcelo Fiore. 2023. Free Commutative Monoids in Homotopy Type Theory. Proceedings of the 38th International Conference on Mathematical Foundations of Programming Semantics (2023). [https://doi.org/10.46298/entics.10492](https://doi.org/10.46298/entics.10492)

[8] Ugo Dal Lago and Marco Gaboardi. 2011. Linear Dependent Types and Relative Completeness. Proceedings of the 26th Annual ACM/IEEE Symposium on Logic in Computer Science LICS (2011), 133–142. [https://doi.org/10.1109/LICS.2011.22](https://doi.org/10.1109/LICS.2011.22)

[9] Ugo Dal Lago and Martin Hofmann. 2011. Realizability Models and Implicit Complexity. Theoretical Computer Science 412, 20 (2011), 2029–2047. [https://doi.org/10.1016/j.tcs.2010.12.025](https://doi.org/10.1016/j.tcs.2010.12.025) Girard’s Festschrift.

[10] Ugo Dal lago and Barbara Petit. 2013. The geometry of types. SIGPLAN Not. 48, 1 (Jan. 2013), 167–178. [https://doi.org/10.1145/2480359.2429090](https://doi.org/10.1145/2480359.2429090)

[11] Leonardo de Moura, Soonho Kong, Jeremy Avigad, Floris Van Doorn, and Jakob von Raumer. 2015. The Lean theorem prover (system description). CADE (2015), 378–388. [https://doi.org/10.1007/978-3-319-21401-6\_26](https://doi.org/10.1007/978-3-319-21401-6_26)

[12] Maximilian Doré. 2025. Artefact accompanying Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl). [https://doi.org/10.5281/zenodo.15781305](https://doi.org/10.5281/zenodo.15781305)

[13] Peter Dybjer. 1996. Internal type theory. In Types for Proofs and Programs (TYPES) 1995, Stefano Berardi and Mario Coppo (Eds.). Springer, 120–134. [https://doi.org/10.1007/3-540-61780-9\_66](https://doi.org/10.1007/3-540-61780-9_66)

[14] Harrison Grodin and Robert Harper. 2024. Amortized Analysis via Coalgebra. Electronic Notes in Theoretical Informatics and Computer Science Volume 4 - Proceedings of MFPS XL, Article 10 (Dec 2024). [https://doi.org/10.46298/entics.14797](https://doi.org/10.46298/entics.14797)

[15] Neelakantan R. Krishnaswami, Pierre Pradic, and Nick Benton. 2015. Integrating Linear and Dependent Types. In Proceedings of the 42nd Annual ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages (Mumbai, India) (POPL ’15). Association for Computing Machinery, New York, NY, USA, 17–30. [https://doi.org/10.1145/2676726.2676969](https://doi.org/10.1145/2676726.2676969)

[16] Jean-Louis Krivine. 2007. A Call-By-Name Lambda-Calculus machine. Higher Order Symbolic Computation 20 (2007), 199–207. [https://doi.org/10.1007/s10990-007-9018-9](https://doi.org/10.1007/s10990-007-9018-9)

[17] Ian Mackie. 1994. Lilac: a Functional Programming Language Based on Linear Logic. Journal of Functional Programming 4, 4 (1994), 395–433. [https://doi.org/10.1017/S0956796800001131](https://doi.org/10.1017/S0956796800001131)

[18] Per Martin-Löf. 1975. An Intuitionistic Theory of Types: Predicative Part. In Logic Colloquium ’73, H.E. Rose and J.C. Shepherdson (Eds.). Studies in Logic and the Foundations of Mathematics, Vol. 80. Elsevier, 73 – 118. [https://doi.org/10.1016/S0049-237X(08)71945-1](https://doi.org/10.1016/S0049-237X%2808%2971945-1)

[19] Conor McBride. 2016. I Got Plenty o’ Nuttin’. Springer International Publishing, Cham, 207–233. [https://doi.org/10.1007/978-3-319-30936-1\_12](https://doi.org/10.1007/978-3-319-30936-1_12)

[20] Hiroshi Nakano. 2000. A Modality for Recursion. In Proceedings of the 15th Annual IEEE Symposium on Logic in Computer Science (LICS ’00). IEEE Computer Society, USA, 255.

[21] Ulf Norell. 2007. Towards a practical programming language based on dependent type theory. Ph. D. Dissertation. Chalmers University of Technology and Göteborg University.

[22] Dominic Orchard, Vilem-Benjamin Liepelt, and Harley Eades III. 2019. Quantitative program reasoning with graded modal types. Proc. ACM Program. Lang. 3, ICFP, Article 110 (July 2019), 30 pages. [https://doi.org/10.1145/3341714](https://doi.org/10.1145/3341714)

[23] Pierre-Marie Pédrot. 2014. A functional functional interpretation. Proceedings of the Joint Meeting of the Twenty-Third EACSL Annual Conference on Computer Science Logic and the Twenty-Ninth Annual ACM/IEEE Symposium on Logic in Computer Science LICS/CSL (2014). [https://doi.org/10.1145/2603088.2603094](https://doi.org/10.1145/2603088.2603094)

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.

<!-- page 21 of 21 -->

Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl)

262:21

[24] Pierre-Marie Pédrot. 2024. Dialectica the Ultimate. (2024). [https://www.p%C3%A9drot.fr/slides/tlla-07-24.pdf](https://www.p%C3%A9drot.fr/slides/tlla-07-24.pdf) Talk at Trends in Linear Logic and Applications.

[25] Gordon D. Plotkin. 1977. LCF Considered As a Programming Language. Theoretical computer science 5, 3 (1977), 223–255. [https://doi.org/10.1016/0304-3975(77)90044-5](https://doi.org/10.1016/0304-3975%2877%2990044-5)

[26] The Univalent Foundations Program. 2013. Homotopy Type Theory: Univalent Foundations of Mathematics. Available at [https://homotopytypetheory.org/book,](https://homotopytypetheory.org/book) Institute for Advanced Study.

[27] Matthijs Vákár. 2015. A Categorical Semantics for Linear Logical Frameworks. In Foundations of Software Science and Computation Structures, Andrew Pitts (Ed.). Springer Berlin Heidelberg, Berlin, Heidelberg, 102–116. [https://doi.org/10.1007/978-3-662-46678-0\_7](https://doi.org/10.1007/978-3-662-46678-0_7)

[28] Jan van Brügge. 2024. Liquid Amortization: Proving Amortized Complexity with LiquidHaskell (Functional Pearl). Proceedings of the 17th ACM SIGPLAN International Haskell Symposium Haskell (2024), 97–108. [https://doi.org/10.1145/3677999.3678282](https://doi.org/10.1145/3677999.3678282)

[29] Andrea Vezzosi, Anders Mörtberg, and Andreas Abel. 2021. Cubical Agda: A dependently typed programming language with univalence and higher inductive types. Journal of Functional Programming 31 (2021), e8. [https://doi.org/10.1017/S0956796821000034](https://doi.org/10.1017/S0956796821000034)

[30] Kurt Von Gödel. 1958. Über Eine Bisher Noch Nicht benützte Erweiterung Des Finiten Standpunktes. Dialectica 12, 3-4 (1958), 280–287. [https://doi.org/10.1111/j.1746-8361.1958.tb01464.x](https://doi.org/10.1111/j.1746-8361.1958.tb01464.x)

Received 2025-02-27; accepted 2025-06-27

Proc. ACM Program. Lang., Vol. 9, No. ICFP, Article 262. Publication date: August 2025.