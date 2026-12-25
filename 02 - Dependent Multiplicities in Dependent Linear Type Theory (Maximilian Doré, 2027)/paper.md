<!-- page 1 of 30 -->

arXiv:2507.08759v5 [cs.PL] 16 Dec 2026

# Dependent Multiplicities in Dependent Linear Type Theory

[MAXIMILIAN DORÉ](https://orcid.org/0000-0003-4012-6401)<sup>\*</sup>, Somerville College, University of Oxford, United Kingdom

We present a dependent linear type theory in which the multiplicity of a variable—i.e., the number of times it can be used in a program—may depend on other variables. This allows precise resource annotations for programs whose usage of one input is governed by the value of another, which is not possible in type theories based on static multiplicities. For example, mapping a function 𝑓 over a list 𝑥𝑠 uses that function length 𝑥𝑠 times, which is hence the multiplicity of 𝑓 . Our system is obtained by embedding linear logic into a dependent type theory and letting the host theory’s natural numbers act on the embedded resources, quantitative structure is then derived rather than postulated. The theory supports W-types, giving a uniform resource-aware account of a large class of inductive types, and fractional multiplicities, which specify that a program consumes only part of an inductive value. This allows us to type, e.g., quicksort and substitution for lambda terms. We characterise the models of our theory as Categories with Families indexed in symmetric monoidal closed categories, elaborate the surface syntax into any such model, and prove that our theory extends Quantitative Type Theory over the resource algebras N and {0, 1, 𝜔}. The construction can be carried out inside existing dependently typed languages, which we demonstrate with a formalisation in Agda.

CCS Concepts: • **Theory of computation** → **Linear logic**; **Type theory**; Logic and verification; Program specifications; Type structures.

Additional Key Words and Phrases: Linear dependent type theory, Quantitative type theory, Linear higher-order logic

## ACM Reference Format:

Maximilian Doré. 2027. Dependent Multiplicities in Dependent Linear Type Theory. Proc. ACM Program. Lang. 11, POPL, Article 29 (January 2027), 30 pages. [https://doi.org/10.1145/3871731](https://doi.org/10.1145/3871731)

## 1 Introduction

One of the benefits of working in a programming language with a linear type system, such as Linear Haskell [11], Idris [12] and Granule [38], is that the type checker guarantees that a program uses exactly the provided input, which is sometimes the tricky part of verifying the correctness of a program. For example, implementing a sorting program intricateSort as a linear function List 𝐴 ⊸ List 𝐴 enforces that intricateSort does not discard or duplicate any of the list elements. A linear type checker thereby guarantees that intricateSort is a permutation, which is usually the complicated part of proving a sorting program correct.

Not all that many functional programs are linear, but the scope of this lightweight approach to program verification grows larger with a quantitative type theory (QTT) [6, 33], in which inputs can be given a multiplicity to stipulate how often some input is used in a program. Indeed, the languages mentioned above offer quantitative features and allow for expressing, e.g., the type 𝐴 ˆ 1 ⊸ 𝐴 ˆ 0 ⊸ 𝐴 (we write multiplicities on types and not on arrows, unlike, e.g., Linear Haskell).

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280"><sup>∗</sup>Corresponding author</span></small>

Author’s Contact Information: [Maximilian Doré,](https://orcid.org/0000-0003-4012-6401) Somerville College, University of Oxford, Oxford, United Kingdom, [maximilian.dore@cs.ox.ac.uk.](mailto:maximilian.dore@cs.ox.ac.uk)

CC BY

[This work is licensed under a Creative Commons Attribution 4.0 International License.](https://creativecommons.org/licenses/by/4.0)

© 2027 Copyright held by the owner/author(s). ACM 2475-1421/2027/1-ART29 [https://doi.org/10.1145/3871731](https://doi.org/10.1145/3871731)

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 2 of 30 -->

29:2

Maximilian Doré

A quantitative type checker will then ensure that a term of this type uses only the first input, which means that the type specifies the program uniquely.

However, most programs do not use their inputs in a way that can be described statically, which means the scope of this approach to program verification is still limited. In this paper, we introduce DLTT, a dependent linear type theory with dependent multiplicities, which allows us to give precise resource annotations also to programs which use their inputs depending on the value of other inputs. For example, we will be able to give the following type to the fold of a Maybe° type, where we write $(-)^{\circ}$ for the linear version of familiar data types; i.e., Maybe◦ 𝐴 has two constructors nothing and just 𝑎 for some $a:A,$

$$
\text {foldMaybe}: (x: \text {Maybe} ^ {\circ} A) \rightharpoonup (j: A \rightharpoonup B) ^ {\wedge} | \text {isJust} x | \rightharpoonup (n: B) ^ {\wedge} | \text {isNothing} x | \rightharpoonup B
$$

The type denotes that the input 𝑥 has to be used linearly, while the function 𝑗 is only used in case 𝑥 is of the form just(−), which is captured with the dependent multiplicity isJust 𝑥; we have used a function |−| to embed booleans into the natural numbers. In contrast, the backup value of type 𝐵 is only present if the given 𝑥 is nothing, which excludes faulty implementations which always return 𝑛.

Apart from branching, recursion is an important dynamic feature of programming languages. Inductive types such as List can be readily added to our theory, and dependent multiplicities allow us to give resource annotations to programs which use an input depending on the value of some other inductively generated input. For example, we can give the following type to a map on lists.

$$
\text {map}: (x s: \operatorname{List} ^ {\circ} A) \rightharpoonup (A \rightharpoonup B) ^ {\wedge} (\text {length} x s) \rightharpoonup \operatorname{List} ^ {\circ} B
$$

The input list 𝑥𝑠 is used linearly, but we will need to use the mapped function for any element of the list, which is captured with the dependent multiplicity length 𝑥𝑠. Our type system also allows us to specify which parts of an inductive value a program uses through fractional multiplicities, such that we can give the following type to a program substituting a term 𝑡 for all free occurrences of a variable 𝑥 in 𝑠.

subst : (x : v)^0 ¬○ (s : Lambda / exceptFree x) ¬○ (t : Lambda)^(freeOccs x s) ¬○ Lambda

The variable 𝑥 is only used to determine how 𝑠 ought to be manipulated, but is not part of the output of subst, its multiplicity is hence 0. The term 𝑠 has the fractional multiplicity exceptFree 𝑥 which assigns separate multiplicities to the nodes of 𝑠, viewed as an abstract syntax tree: all free occurrences of 𝑥 in 𝑠 get multiplicity 0, while all other nodes get multiplicity 1. The term 𝑡 is inserted for any free 𝑥, its dependent multiplicity is hence freeOccs 𝑥 𝑠. The type of subst narrows down the possible implementations significantly, and hence provides a useful guide for a user trying to implement the notoriously tricky substitution operation.

One striking application of fractional multiplicities is that they give a convenient way to establish linearity of programs built from non-linear subprograms. Consider a naïve functional implementation of quicksort whose two recursive subcalls each discard parts of the input list. Since these two calls consume complementary fractions of the list, we can type qsort : List◦ 𝐴 ⊸ List◦ 𝐴.

Outline of the Type Theory. Our type system DLTT is obtained by embedding linear logic, in the form of symmetric monoidal closed categories (SMCC) [22], into a dependent type theory (DTT) à la Martin-Löf [32]. More precisely, we introduce supply and production types into the DTT, inhabitants of these types are precisely the objects and morphisms of an SMCC. Intuitively, supplies are collections of resources, and productions are the linear maps between them. We call the DTT the host theory and write its entailment relation with ⊢. Using supplies and productions, we characterise a linear judgment $\Delta \Vdash a:A$ , where Δ is a collection of values, and 𝑎 a term of the host theory. The linear judgment is witnessed by a production. To alleviate the need for constructing all productions

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 3 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:3

explicitly, we present a surface syntax in which the productions are treated irrelevantly; this surface syntax is then elaborated into our semantics, which are standard models of DTT indexed in SMCCs which we call linear Categories with Families (lCwF). Crucially, an lCwF does not require much structure to interpret our highly expressive surface syntax, in particular, we can interpret function types using only a modest assumption on our indexed categories, namely that we have a right adjoint to sending a supply to an extended context (which has already been studied [7, 44]).

Note that two distinctions are at play throughout the paper. First, we have a host theory and the linear structure embedded in it. Both of these theories are used in tandem: a linear term Δ ⊩ 𝑎 : 𝐴 is an ordinary host term 𝑎, together with the production which witnesses that the resources in Δ suffice to produce the supply associated with 𝑎. The second distinction is between the surface syntax, in which the witnessing productions are treated irrelevantly, and the elaborated system, in which the productions are being carried around. Our elaboration process shows that every surface derivation gives rise to a production in any lCwF.

Remarkably, our embedding of linear logic into DTT allows us to derive quantitative features by computing 𝑚 copies of a supply using a natural numbers term 𝑚 of the host theory; crucially, the multiplicity 𝑚 may be an open term, i.e., it is dependent. While the setup for our theory is hence quite different to QTT in the style of McBride [33] and Atkey [6], which annotates the structural rules of a DTT with multiplicities drawn from some static resource algebra, there are important parallels between DLTT and QTT, and we have been greatly influenced by this line of work: our ⊢ and ⊩ relations are similar to the 0- and 1-fragment entailments of QTT, and we give similar type formers, only that ours come equipped with dependent instead of static multiplicities.

In sum, we arrive at a powerful type system which has a large class of categorical models. Moreover, our approach is flexible and extensible, and we can neatly embed inductive types into our system and justify complex elimination rules for these, generalising principles that have been considered so far [28, 33, 36]. Moreover, we introduce fractional multiplicities, which allow for consuming only parts of an inductively defined value. Equipped with these we can give precise resource annotations to a large class of functional programs. We work with fractional types mostly in the elaborated model due to the complexities of developing general elimination rules for fractions of inductive values; developing a surface syntax for fractional multiplicities is left to future work.

Agda Artefact. Our core type theory is based on an embedding of linear logic into DTT that can be carried out in a standard dependently typed language such as Agda [37]: using Agda as the host theory, we stipulate inductive types which freely generate the SMCC of supplies and productions, and characterise the linear judgment as a dependent pair of an Agda term and a production witnessing linearity. Since any production built in this free structure can be interpreted in every lCwF, type-checking a linear judgment in the artefact amounts to proving that it holds in all models. We thereby obtain a prototypical type checker for DLTT, the only drawback being that productions, which a dedicated type checker could infer, have to be constructed by hand. We have type checked the elaboration of all rules of DLTT, and constructed all example programs in the elaborated system; constructions formalised in this way are annotated with a link to the relevant part of the formalisation. Note that meta-theorems (Theorem 3.8, Theorem 6.2, Theorem 6.4) and concrete models (Example 3.9, Example 3.12, Theorem 6.5) are out of scope of the formalisation.

Contributions and Structure. The main contribution of this paper is the finding that lCwFs, which are a quite weak notion of model assuming only a DTT indexed in SMCCs subject to a simple reindexing condition, are enough to model a highly expressive type theory which naturally accommodates dependent multiplicities. Our starting point was the observation of Doré [17] that linear judgments can be derived inside a DTT by representing the resources of a program as a multiset of terms. We turn this programming technique into a self-contained type theory with

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 4 of 30 -->

29:4

Maximilian Doré

a surface syntax, dependent linear function and inductive types, an unrestricted modality, and a general model theory relating it to QTT. This required making the embedded structure non-strict (in contrast to the finite multisets of Doré [17]) and rethinking how terms embed into supplies.

The paper is structured as follows.

• We present the surface syntax of DLTT in Section 2, where we discuss structural rules for an embedding of linear logic into DTT and give rules for type formers including booleans, dependent functions and pairs. Equipping these types with dependent multiplicities allows us to precisely type programs involving branching. Type-checking DLTT is only decidable up to user-defined coercions, we discuss which kinds of coercions a user has to construct and which can be derived automatically.

• We then present in Section 3 the semantics for our theory, for which we introduce lCwFs. We show how DLTT is interpreted in lCwFs, thereby giving an elaboration of the surface syntax into the embedded linear theory formalised in the artefact. We prove that any derivation in the linear theory can be elaborated into our semantics (Theorem 3.8), and give two exemplary lCwFs, a sets-and-relations model (Example 3.9) and one based on the linear assemblies of Hoshino [27] (Example 3.12), mimicking a model of Atkey [6].

• We show how DLTT can be extended with inductive types in Section 4, first with lists and then with general W-types. We introduce fractional multiplicities, which allow us to type programs which only consume part of an inductive term. We demonstrate the usefulness of our type system by developing several example programs in the elaborated syntax, notably a substitution function for lambda terms.

• As another extension of DLTT we show how to add a linear exponential comonad “!” (bang) in Section 5, which allows us to use some function inputs in an unrestricted way, thereby recovering the full expressivity of intuitionistic logic in the linear theory.

• We show in Section 6 that DLTT is an extension of QTT with respect to two prominent resource algebras, namely N (Theorem 6.2) and {0, 1, 𝜔} (Theorem 6.4), and study how models of DLTT relate to models of QTT (Theorem 6.5).

We close with a discussion of limitations, future and other related work in Section 7.

## 2 DLTT as an Embedding of Linear Logic into Dependent Type Theory

We present DLTT, which combines a dependent type theory in the style of Martin-Löf [32], called the host theory, with an embedded linear theory. Table 1 gives an overview of the syntactic categories of DLTT and the judgments with which they are formed.

Table 1. Syntactic categories of DLTT

<table><tr><td>Theory</td><td>Category</td><td>Judgment</td><td>Formers (selection)</td></tr><tr><td rowspan="6">Host</td><td>Contexts</td><td> $\Gamma$  ctxt</td><td> $\Box, (\Gamma , x : A)$ </td></tr><tr><td>Host types</td><td> $\Gamma \vdash A$  type</td><td>sply,  $\Delta_0 \Rightarrow \Delta_1, \mathcal{U}^\circ, \text{Nat}, (x : A) \rightarrow B(x), (x : A) \times B(x), ...$ </td></tr><tr><td>Host terms</td><td> $\Gamma \vdash a : A$ </td><td> $\lambda x.b, a b, (a , b), \text{zero, true, ...}$ </td></tr><tr><td>- Supplies</td><td> $\Gamma \vdash \Delta$  sply</td><td> $\Diamond, (\Delta_0 ; \Delta_1), (a : A), [\Delta_0 , \Delta_1], \forall (x : A) \Delta$ </td></tr><tr><td>- Productions</td><td> $\Gamma \vdash \delta : \Delta_0 \Rightarrow \Delta_1$ </td><td>id,  $(\delta_0 \circ \delta_1), (\delta_0 ; \delta_1), \sigma, \alpha, \epsilon, \kappa, \rho, ...$ </td></tr><tr><td>- Multiplicities</td><td> $\Gamma \vdash m : \text{Nat}$ </td><td>succ zero, length xs, ...</td></tr><tr><td rowspan="2">Linear</td><td>Linear types</td><td> $\Gamma \vdash A$  ltyp</td><td> $(x : A)^m \multimap B(x), (x : A)^m \otimes B(x), 0^\circ, 1^\circ, 2^\circ, ...$ </td></tr><tr><td>Linear terms</td><td> $\Delta \Vdash a : A$ </td><td>host terms  $a : A^\bullet$  (no term formers of their own)</td></tr></table>

All categories except linear types and linear terms belong to the host theory. In particular, supplies, productions and multiplicities are particular host terms: we stipulate host types sply and $\Delta_0 \Rightarrow \Delta_1$

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 5 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:5

where the former are the objects and the latter the morphisms of an SMCC (intuitively, supplies are collections of resources and productions linear maps between them), and multiplicities are simply host terms of type Nat. Note that linear maps between supplies appear at two levels. The host type $\Delta_0 \Rightarrow \Delta_1$ is the hom-set, whose inhabitants are the productions from $\Delta_{0}$ to $\Delta_{1}$ . The supply $\left[\Delta_{0},\Delta_{1}\right]$ is the internal hom, which represents such maps as a resource; together with $\forall (x:A)\Delta$ it allows us to add (higher-order) linear function types $A\multimap B_{i}$ , which were missing in Doré [17].

Linear terms have no term formers of their own: a linear term $\Delta \Vdash a:A$ is a host term 𝑎 of the host type underlying 𝐴, together with a witness that the resources in Δ suffice to produce 𝑎. Consequently, this linear judgment is only present in the surface syntax, and in Section 3, we specify how linear terms can be elaborated into pairs of a host term and a production—intuitively, a program together with a proof that it obeys the linear typing discipline. Similarly, linear types will be elaborated into host types equipped with a supply for each of their inhabitants in Section 3. In this section we treat linear derivations irrelevantly, so most productions are of no concern to the user. Some productions still need to be given explicitly, which is unavoidable since equality of general open multiplicities is undecidable; for this purpose our system has a rule Coerce which changes the assumptions of a linear judgment along an explicitly given production.

We introduce the syntax, judgments and structural rules in Section 2.1. In Section 2.2 we present rules for dependent linear function, pair, empty, unit and boolean types, with which we can program in familiar fashion. Finally, in Section 2.3 we discuss which coercions can be automated and which have to be given by the user.

## 2.1 Syntax, Judgments and Structural Rules

Presyntax. We assume that we have a collection of ground types a, b, . . ., from which we build the expressions of our host theory.

$$
\begin{array}{c} \Gamma : := \square \mid \Gamma , x: A \\ A, B: := \text {sply} \mid a \Rightarrow b \mid \operatorname{Id} _ {A} (a, b) \mid \mathcal {U} \mid \operatorname{EI} \mid \mathcal {U} ^ {\circ} \mid \operatorname{EI} ^ {\circ} \mid \text {Nat} \\ \mid (x: A) \rightarrow B (x) \mid (x: A) \times B (x) \mid 0 \mid 1 \mid 2 \mid a \mid b \mid \dots \\ a, b, m: := \diamond \mid a; b \mid (a: A) \mid [ a, b ] \mid \forall (x: A) a \\ \mid \operatorname{id} \mid a \circ b \mid a; b \mid \sigma \mid \alpha \mid \alpha^ {- 1} \mid \epsilon \mid \epsilon^ {- 1} \mid \kappa \mid \kappa^ {- 1} \mid \rho \mid \rho^ {- 1} \\ \mid \operatorname{refl} \mid \operatorname{zero} \mid \operatorname{succ} \mid \operatorname{elimNat} (a, b, m) \mid \lambda x. b \mid a b \mid (a, b) \mid \operatorname{let} (x, y) = a \text {in} b \\ | \star | \text {let} \star = a \text {in} b | \text {true} | \text {false} | \text {if} b \text {then} a _ {1} \text {else} a _ {2} \end{array}
$$

We write contexts with meta-variables $\Gamma ,\Gamma_0,\dots$ . and omit the empty context □. Besides the types sply of supplies and $a\Rightarrow b$ of productions, whose rules we give below, the host types comprise a propositional identity type, a universe of small types with decoder, a universe of linear types with decoder, a natural numbers type, the usual dependent function, pair, empty, unit and boolean types, and all ground types.

The linear theory adds a syntactic class of linear types, which mirror the host types but whose function and pair types carry a multiplicity, which will be a host term 𝑚 of type Nat.

$$
A, B: := (x: A) ^ {\wedge} m \rightharpoonup B (x) \mid (x: A) ^ {\wedge} m \otimes B (x) \mid \mathbf {0} ^ {\circ} \mid 1 ^ {\circ} \mid 2 ^ {\circ} \mid \mathbf {a} \mid \mathbf {b} \mid \dots
$$

Our linear theory does not introduce term formers of its own, in contrast to the presentation of linear logics as separate term calculi. As we will see shortly, the subject 𝑎 of a linear judgment $\Delta \Vdash a:A$ is a term of an underlying host type. Nevertheless, we will call such a host term a linear term if it is given through a linear judgment, or sometimes carrier. Our linear types are essentially annotated versions of the standard dependent type formers, which gives rise to the following.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 6 of 30 -->

29:6

Maximilian Doré

Definition 2.1. We define the translation $(-)^{\bullet}$ from linear types to host types as follows

$$
\begin{array}{l} \left((x: A) ^ {\wedge} m \rightharpoonup B (x)\right) ^ {\bullet} := (x: A ^ {\bullet}) \to B (x) ^ {\bullet} \quad \left((x: A) ^ {\wedge} m \otimes B (x)\right) ^ {\bullet} := (x: A ^ {\bullet}) \times B (x) ^ {\bullet} \\ \left(\operatorname{EI} ^ {\circ} (a)\right) ^ {\bullet} := \operatorname{EI} (\underline {{a}}) \quad \quad \left(0 ^ {\circ}\right) ^ {\bullet} := 0 \quad \quad \left(1 ^ {\circ}\right) ^ {\bullet} := 1 \quad \quad \left(2 ^ {\circ}\right) ^ {\bullet} := 2 \quad \quad \mathbf {a} ^ {\bullet} := \mathbf {a} \end{array}
$$

where for small linear types we use a host-level decoding $(-):\mathcal{U}^{\circ}\to \mathcal{U}$ with computation rules $((x:a)^{\wedge}m\multimap b):=(x:a)\to\underline{b},$ etc.

Judgments. Our type theory has two entailment relations, ⊢ for the host theory and ⊩ for the embedded linear theory. Besides the host judgments listed in Table 1, ⊢ has judgments for substitutions $\gamma : \Gamma_1 \to \Gamma_0.$ for ground types $\Gamma \vdash A$ gtyp , and for definitional equality of substitutions, host types and host terms. We write $\Gamma \vdash \Delta$ sply for the host judgment $\Gamma \vdash \Delta : sply,$ suggestive of Δ being judgmental structure. The linear theory adds the following two judgments.

$\Gamma \vdash A$ ltyp asserts that 𝐴 is a linear type in context Γ.

$\Delta \Vdash a:A$ asserts that 𝑎 is a linear term of linear type 𝐴 in supply $\Delta,$ all in context Γ.

The judgment presupposes Γ ⊢ Δ sply, Γ ⊢ 𝐴 ltyp and Γ ⊢ $a:A^{\bullet}$

We also have a judgment for linear type equality $\Gamma \vdash A \equiv B$ ltyp which is defined on the linear type formers introduced below in standard fashion.

There is no primitive judgment of definitional equality between linear terms; instead, we inherit equality of linear terms from equality between host terms.

Definition 2.2. We write $\Delta \Vdash a \equiv b : A$ if $\Delta \Vdash a : A, \Delta \Vdash b : A$ and $\Gamma \vdash a \equiv b : A^{\bullet}$.

We will interpret ⊩ in the semantics of Section 3 as a pair of a host term with a production, but crucially, this production is not visible in the surface syntax presented in this section. Derivations of ⊩ in the surface syntax are in this sense proof-irrelevant, even if we sometimes use productions in the surface syntax to coerce a typing judgment as we will see shortly.

Supplies and Productions. The structural rules of the host theory ⊢ are entirely standard; and so are those of the host types. The host terms have the standard introduction and elimination rules which specify, e.g. , that ★ is the unique inhabitant and let $\star = (-)$ in (−) the eliminator of 1, etc. The identity type may be extensional [30] or intensional [32], the Agda artefact uses intensional identity. We refer to Angiuli and Gratzer [5] for a modern exposition.

To our host theory we add the types of supplies and productions, Figure 1 depicts their introduction, substitution and computation rules. We always have the empty supply ⋄, and any host term 𝑎 of the type underlying a linear type 𝐴 gives rise to a term supply $(a:A)$ . We can join two supplies living in the same context as $\Delta_0; \Delta_1$ (we avoid the usual ⊗ to prevent ambiguity with the linear pair type), consider linear maps as a resource with $\left[\Delta_{0},\Delta_{1}\right]$ , and abstract supplies over host variables with $\forall (x:A)\Delta$ . The productions between supplies correspond to the morphisms of a symmetric monoidal closed category: identities, composition, a functorial action “;” of the join, the symmetry $\sigma$ and the isomorphisms $\alpha, \epsilon,$ 𝜅 and ρ together with their inverses (we have omitted a left-unitor production since it can be derived in the presence of symmetry ) . Note that the join of supplies is neither associative, unital nor commutative on the nose; instead, the monoidal laws enter as productions (which contrasts with supplies defined as finite multisets [17]).

The substitution rules for supplies and productions are standard. Applying weakening to a term supply allows us to construct supplies which gather different variables.

Example 2.3. $\mathcal { G }$ For given linear types 𝐴 and 𝐵, we have

$$
x: A ^ {\bullet}, y: B (x) ^ {\bullet} \vdash x: A; y: B (x); x: A \text { sply }
$$

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 7 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:7

Supplies.

$$
\frac {}{\Gamma \vdash \text {sply type}} \text {sply} \quad \frac {}{\Gamma \vdash \diamond \text {sply}} \diamond \text {sply} \quad \frac {\Gamma \vdash A \text {ltyp} \quad \Gamma \vdash a : A ^ {\bullet}}{\Gamma \vdash a : A \text {sply}} (:) \text {sply}
$$

$$
\frac {\Gamma \vdash \Delta_ {0} \text {sply} \quad \Gamma \vdash \Delta_ {1} \text {sply}}{\Gamma \vdash \Delta_ {0} ; \Delta_ {1} \text {sply}}; \text {sply} \frac {\Gamma \vdash \Delta_ {0} \text {sply} \quad \Gamma \vdash \Delta_ {1} \text {sply}}{\Gamma \vdash [ \Delta_ {0} , \Delta_ {1} ] \text {sply}} [, ] \text {sply} \frac {\Gamma , x : A \vdash \Delta \text {sply}}{\Gamma \vdash \forall (x : A) \Delta \text {sply}} \forall \text {sply}
$$

Productions.

$$
\frac {\Gamma \vdash \Delta_ {0} : \text {sply} \quad \Gamma \vdash \Delta_ {1} : \text {sply}}{\Gamma \vdash \Delta_ {0} \Rightarrow \Delta_ {1} \text {type}} _ {\text {EMB}} \frac {\Gamma \vdash \Delta \text {sply}}{\Gamma \vdash \mathrm{id} _ {\Delta} : \Delta \Rightarrow \Delta} \text {id} \quad \frac {\Gamma \vdash \delta_ {0} : \Delta_ {0} \Rightarrow \Delta_ {1} \quad \Gamma \vdash \delta_ {1} : \Delta_ {1} \Rightarrow \Delta_ {2}}{\Gamma \vdash \delta_ {1} \circ \delta_ {0} : \Delta_ {0} \Rightarrow \Delta_ {2}} 。
$$

$$
\frac {\Gamma \vdash \delta_ {0} : \Delta_ {0} \Rightarrow \Delta_ {0} ^ {\prime} \quad \Gamma \vdash \delta_ {1} : \Delta_ {1} \Rightarrow \Delta_ {1} ^ {\prime}}{\Gamma \vdash \delta_ {0} ; \delta_ {1} : \Delta_ {0} ; \Delta_ {1} \Rightarrow \Delta_ {0} ^ {\prime} ; \Delta_ {1} ^ {\prime}}; \quad \frac {\Gamma \vdash \Delta_ {0} \text {sply} \quad \Gamma \vdash \Delta_ {1} \text {sply}}{\Gamma \vdash \sigma_ {\Delta_ {0} , \Delta_ {1}} : \Delta_ {0} ; \Delta_ {1} \Rightarrow \Delta_ {1} ; \Delta_ {0}} \sigma
$$

$$
\frac {\Gamma \vdash \Delta_ {0} , \Delta_ {1} , \Delta_ {2} \text {sply}}{\Gamma \vdash \alpha : \Delta_ {0} ; (\Delta_ {1} ; \Delta_ {2}) \Rightarrow (\Delta_ {0} ; \Delta_ {1}) ; \Delta_ {2} : \alpha^ {- 1}} \alpha^ {\pm} \quad \frac {\Gamma \vdash \Delta \text {sply}}{\Gamma \vdash \epsilon_ {\Delta} : \Delta ; \diamond \Rightarrow \Delta : \epsilon_ {\Delta} ^ {- 1}} \epsilon^ {\pm}
$$

$$
\frac {\Gamma \vdash \delta : (\Delta_ {0} ; \Delta_ {1}) \Rightarrow \Delta_ {2}}{\Gamma \vdash \kappa_ {\delta} : \Delta_ {0} \Rightarrow [ \Delta_ {1} , \Delta_ {2} ]} \kappa \quad \frac {\Gamma \vdash \delta : \Delta_ {0} \Rightarrow [ \Delta_ {1} , \Delta_ {2} ]}{\Gamma \vdash \kappa_ {\delta} ^ {- 1} : (\Delta_ {0} ; \Delta_ {1}) \Rightarrow \Delta_ {2}} \kappa^ {- 1}
$$

$$
\frac {\Gamma , x : A ^ {\bullet} \vdash \delta : \Delta \Rightarrow \Delta_ {A}}{\Gamma \vdash \rho_ {\delta} : \Delta \Rightarrow \forall (x : A ^ {\bullet}) \Delta_ {A}} \rho \quad \frac {\Gamma \vdash \delta : \Delta \Rightarrow \forall (x : A ^ {\bullet}) \Delta_ {A}}{\Gamma , x : A ^ {\bullet} \vdash \rho_ {\delta} ^ {- 1} : \Delta \Rightarrow \Delta_ {A}} \rho^ {- 1} \quad \begin{array}{l} \text {where} \Gamma \vdash \Delta \text {sply}, \\ \Gamma , x: A ^ {\bullet} \vdash \Delta_ {A} \text {sply} \end{array}
$$

Substitutions.

$$
\begin{array}{c} \text {sply} [ \gamma ] \equiv \text {sply} \qquad (\Delta_ {0} \Rightarrow \Delta_ {1}) [ \gamma ] \equiv \Delta_ {0} [ \gamma ] \Rightarrow \Delta_ {1} [ \gamma ] \\ \diamond [ \gamma ] \equiv \diamond \qquad (a: A) [ \gamma ] \equiv (a [ \gamma ]: A [ \gamma ]) \qquad (\Delta_ {0}; \Delta_ {1}) [ \gamma ] \equiv \Delta_ {0} [ \gamma ]; \Delta_ {1} [ \gamma ] \quad (\text {sim.} [ -, -, ], \forall) \\ \text {id}_{\Delta}[\gamma ]\equiv \text {id}_{\Delta [\gamma ]}\quad (g\circ f)[\gamma ]\equiv g[\gamma ]\circ f[\gamma]\quad (f;g)[\gamma ]\equiv f[\gamma];g[\gamma]\quad \sigma [\gamma ]\equiv \sigma\quad (\text {sim.}\alpha ,\epsilon ,\kappa ,\rho) \end{array}
$$

Computation of term supplies.

$$
(a: \mathbf {0} ^ {\circ}) \equiv \diamond \qquad (a: \mathbf {1} ^ {\circ}) \equiv \diamond \qquad (a: 2 ^ {\circ}) \equiv \diamond
$$

$$
(p: (x: A) ^ {\wedge} m \otimes B (x)) \equiv \operatorname{let} (x, y) = p \text {in} \left((x: A) ^ {\wedge} m; y: B (x)\right)
$$

$$
(f: (x: A) ^ {\wedge} m \multimap B (x)) \equiv \forall (x: A ^ {\bullet}) [ (x: A) ^ {\wedge} m, f x: B (x) ]
$$

## Fig. 1. Supplies and their productions in the host theory

where we omit the weakening substitutions. Since the host theory takes care of introducing variables, our supplies can contain variables in arbitrary order, notwithstanding any dependencies.

Supplies and productions can be viewed as inductively generated data types, with the constructors given by the rules of the first two blocks of Figure 1; indeed, sply and $(-)\Rightarrow (-)$ are defined as (indexed) inductive data types in the artefact. $\mathcal { C }$ However, our supply and production types do not come with the usual induction principles, and we never eliminate out of (or pattern match on) supplies and productions in the artefact.

The computation rules for term supplies are the syntactic reflection of the supplies that the interpretation assigns to each linear type former in Section 3.3: values of the unit, empty and boolean types carry no resources, while a pair of type $(x:A)^{\wedge}m\otimes B(x)$ carries 𝑚 copies of the

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 8 of 30 -->

29:8

Maximilian Doré

resources of its first component joined with the resources of its second. The term supply of a function f computes to an internal production which turns 𝑚 copies of the resources associated with a universally quantified input 𝑥 into the resources associated with the output of f at 𝑥. Term supplies at ground types do not compute—if we have a value of a ground type in a supply, it is actually something that we will have to use in our program, whereas the type formers only package up ground values. Term supplies of neutral terms are also stuck, but we will see in Section 3 when elaborating elimination rules that term supplies compute further exactly when needed.

We do not impose any of the symmetric monoidal coherence laws (pentagon, triangle, naturality, $\sigma \circ \sigma \equiv \mathrm{id},\dots)$ on productions since they are never needed in our theory: we only care about the existence of productions, and linear equality (Definition 2.2) only compares carriers. The laws are assumed in the semantics presented in Section 3, so we may still reason about productions semantically, but the type system itself does not need to know about the coherence laws.

Since we can eliminate host types into sply, we can compute with supplies; in particular we can take 𝑚 copies of a supply Δ, where 𝑚 may be an open term of the natural numbers, and likewise for productions.

Definition 2.4. For $\Gamma \vdash \Delta$ sply, $\Gamma \vdash \delta : \Delta_0 \Rightarrow \Delta_1$ and $\Gamma \vdash m : \mathbf{Nat}$, let

$$
\Delta^ {\wedge} m := \operatorname{elimNat} ((\Delta ; (-)), \diamond , m) \quad \delta^ {\wedge} m := \operatorname{elimNat} ((\delta ; (-)), \mathrm{id} _ {\diamond}, m): \Delta_ {0} ^ {\wedge} m \Rightarrow \Delta_ {1} ^ {\wedge} m
$$

where the second eliminator has the dependent motive $n\mapsto \Delta_0\hat{n}\Rightarrow \Delta_1\hat{n}$ . By the computation rules of elimNat we have $\Delta^{\wedge}\text{zero} \equiv \diamond$ and $\Delta^{\wedge}$ (succ $m$ ) $\equiv$ $\Delta$ ; $\Delta^{\wedge}$ 𝑚 as judgmental equalities, similarly for productions.

Supply exponentiation $(-)^{\wedge}(-)$ mirrors context scaling in QTT; in contrast to QTT, supply exponentiation is a defined notion, whereas it is part of the structural rules in QTT. Deriving our quantitative features in this way has two central advantages: we can scale a supply with arbitrary programs; and our models in Section 3 do not have to interpret structural rules involving multiplicities. The flipside of deriving our quantitative structure is that equations of context scaling and addition, which hold strictly in QTT, are only derivable in our system, and need to be used as explicit conversions as will be explained shortly.

Lemma 2.5. $\mathcal { G }$ For any $\Gamma \vdash \Delta ,\Delta_0,\Delta_1$ sply and $\Gamma \vdash m, n:$ Nat there are host terms

$$
\begin{array}{l l} \varepsilon_ {m}: \diamond^ {\hat {}} m \Rightarrow \diamond & \varphi_ {m, n}: \Delta^ {\hat {}} (m + n) \Rightarrow \Delta^ {\hat {}} m  ;   \Delta^ {\hat {}} n \\ \psi_ {m}: (\Delta_ {0}  ;   \Delta_ {1}) ^ {\hat {}} m \Rightarrow \Delta_ {0} ^ {\hat {}} m  ;   \Delta_ {1} ^ {\hat {}} m & \mu_ {m, n}: \Delta^ {\hat {}} (m \cdot n) \Rightarrow (\Delta^ {\hat {}} m) ^ {\hat {}} n \end{array}
$$

and terms in the converse directions.

Proof. Each is constructed by elimNat into the corresponding production type; we spell out $\varphi$ the others are analogous. Take the motive $k \mapsto \Delta^{\wedge}(k+n) \Rightarrow \Delta^{k}; \Delta^{n}$ (recall $(-) + (-)$ recurses on its first argument). In the base case we have to construct $\Delta^{\wedge}n\Rightarrow \diamond ;\Delta^{\wedge}n,$ so we take the inverse of the left unitor. In the step case we are given $\delta : \Delta^{\wedge}(k + n) \Rightarrow \Delta^{\wedge} k ; \Delta^{\wedge} n$ and have to construct $\Delta ;\Delta^{\wedge}(k + n)\Rightarrow (\Delta ;\Delta^{\wedge}k);\Delta^{\wedge}n,$ so we take $\alpha \circ (\mathrm{id};\delta)$ □

Structural Rules of the Linear Theory. We can now state the structural rules of our linear theory in Figure 2. The identity rule $\mathrm{Id}^{\circ}$ states that any host term 𝑎 of the type underlying 𝐴 can be derived from its own term supply. The Cut rule allows us to compose linear derivations, where 𝑚 copies of the term supply $(a:A)$ in the second premise are exchanged for 𝑚 copies of $\Delta_{1}$ which is known to give rise to 𝑎. The rule Coerce also allows us to change the assumptions of a linear judgment, this time using an explicit production. When elaborating our syntax in Section 3, Coerce amounts to composing the witness of the premise with 𝛿, but this witness is invisible in the surface syntax since we treat linear derivations irrelevantly (in particular, applications of

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 9 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:9

$$
\begin{array}{c} \frac {\Gamma \vdash A \mathsf {I t y p} \quad \Gamma \vdash a : A ^ {\bullet}}{a : A \Vdash a : A} \mathrm{Id} ^ {\circ} \frac {\Delta_ {1} \Vdash a : A \quad \Delta_ {0} ; (a : A) ^ {\wedge} m \Vdash b : B}{\Delta_ {0} ; \Delta_ {1} ^ {\wedge} m \Vdash b : B} \mathrm{Cut} \\ \frac {\Delta_ {1} \Vdash a : A \quad \Gamma \vdash \delta : \Delta_ {0} \Rightarrow \Delta_ {1}}{\Delta_ {0} \Vdash a : A} \mathrm{Coerce} \frac {\Gamma^ {\prime} \vdash \gamma : \Gamma \quad \Gamma \vdash A \mathsf {I t y p}}{\Gamma^ {\prime} \vdash A [ \gamma ] \mathsf {I t y p}} \mathrm{S} _ {\mathrm{B} _ {\mathrm{Ityp}}} \frac {\Gamma^ {\prime} \vdash \gamma : \Gamma \quad \Delta \Vdash a : A}{\Delta [ \gamma ] \Vdash a [ \gamma ] : A [ \gamma ]} \mathrm{S} _ {\mathrm{B}} \\ \frac {\Delta \Vdash a : A \quad \Gamma \vdash A \equiv A ^ {\prime} \mathsf {I t y p}}{\Delta \Vdash a : A ^ {\prime}} \mathrm{CONV} _ {\mathrm{Ityp}} \frac {\Delta \Vdash a : A \quad \Gamma \vdash a \equiv a ^ {\prime} : A ^ {\bullet}}{\Delta \Vdash a ^ {\prime} : A} \mathrm{CONV} _ {\bullet}. \end{array}
$$

Fig. 2. Structural rules for the linear theory

Coerce are invisible in programs). This also explains why we still need Cut, even in the presence of Coerce: from a linear derivation we cannot extract a production in the surface syntax. At the same time, the elaboration process will never derive all productions necessary for checking types involving dependent multiplicities (more on this in Section 2.3), which is why we need Coerce.

Substitutions of our host theory apply to linear types and linear judgments by the rules $\mathrm{S B_{l t y p}}$ and Sb (and to supplies and productions by the push equations of Figure 1). Prima facie, it might seem that we endanger our linear typing discipline by applying arbitrary substitutions—which may duplicate or drop variables—to our linear judgments, but this is compensated by the fact that a substitution acts on the whole judgment, and in particular also on the supply. For instance, applying $(x,x)$ for 𝑧 (from context $x:A^{\bullet}$ into context $z:(A\otimes A)^{\bullet})$ to the identity judgment for 𝑧 demonstrates the judgment $(x,x):A\otimes A\Vdash (x,x):A\otimes A$ , which is just another way to derive what $\mathrm{Id}^{\circ}$ at $(x,x)$ shows directly.

The two conversion rules $(\text{CONV}_{\text{ltyp}}, \text{CONV}_{\bullet})$ transport a derivation along host definitional equality of the linear type and of the carrier, respectively. Conv•, alongside Cut, will allow us to make admissible the computation rules of our linear type formers that we introduce in the next Section 2.2. Note that conversion for supplies does not have to be stipulated since we can use Coerce with id whose one side is converted using equalities such as $\Delta^{\wedge}\text{|true}\equiv\Delta;\diamond.$

Using the rules of Figure 2, we can show admissible familiar structural rules of linear logic.

Lemma 2.6. The following rules are derivable, where the supply in the conclusion of Var◦, and the multiplicity and the supply in the second premise of SbCut live in context Γ , $x:A^{\bullet}$

$$
\frac {\Delta_ {0} ; \Delta_ {1} \Vdash a : A}{\Delta_ {1} ; \Delta_ {0} \Vdash a : A} _ {E X C H} \quad \frac {\Gamma \vdash A \mathsf {I t y p}}{x : A \Vdash x : A} _ {V A R ^ {\circ}} \quad \frac {\Delta_ {1} \Vdash a : A \quad \Delta_ {0} ; (x : A) ^ {\wedge} m \Vdash b : B (x)}{\Delta_ {0} [ a / x ] ; \Delta_ {1} ^ {\wedge} (m [ a / x ]) \Vdash b [ a / x ] : B (a)} _ {S _ {B} C _ {U T}}
$$

Proof. Exch is Coerce along 𝜎, and $\mathrm{Var}^{\circ}$ is $\mathrm{Id}^{\circ}$ in the extended context. SbCut splits into two steps: Sb substitutes 𝑎 for 𝑥 in the carrier, type and supply, after which Cut exchanges the copies of $(a:A)$ with copies of $\Delta_{1}$ □

The fact that we can relegate substitution to our host theory and keep our primitive Cut (Figure 2) independent of variable substitution greatly simplifies our operational theory, e.g., we inherit normal forms of linear terms from normalisation of the host theory (recall Definition 2.2).

## 2.2 Linear Type Formers with Dependent Multiplicities

We now stipulate the rules for linear type formers, which is the part of the surface syntax that a programmer mostly works with. Our types closely resemble the type formers of QTT, with a crucial

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 10 of 30 -->

29:10

Maximilian Doré

Functions.

$$
\frac {\Gamma \vdash A \mathsf {l t y p} \quad \Gamma , x : A ^ {\bullet} \vdash B (x) \mathsf {l t y p} \quad \Gamma \vdash m : \mathbf {N a t}}{\Gamma \vdash (x : A) ^ {\wedge} m \multimap B (x) \mathsf {l t y p}} \multimap \mathrm{F} \frac {\Gamma \vdash \Delta \text {sply} \quad \Delta ; (x : A) ^ {\wedge} m \Vdash b : B (x)}{\Delta \Vdash \lambda x . b : (x : A) ^ {\wedge} m \multimap B (x)} \multimap \mathrm{I}
$$

$$
\frac {\Delta_ {0} \Vdash f : (x : A) ^ {\wedge} m \multimap B (x) \quad \Delta_ {1} \Vdash a : A}{\Delta_ {0} ; \Delta_ {1} ^ {\wedge} m \Vdash f a : B (a)} \multimap \mathrm{E}
$$

Pairs.

$$
\frac {\Gamma \vdash A \mathsf {l t y p} \quad \Gamma , x : A ^ {\bullet} \vdash B (x) \mathsf {l t y p} \quad \Gamma \vdash m : \mathsf {N a t}}{\Gamma \vdash (x : A) ^ {\wedge} m \otimes B (x) \mathsf {l t y p}} \otimes_ {\mathrm{F}} \frac {\Delta_ {0} \Vdash a : A \quad \Delta_ {1} \Vdash b : B (a)}{\Delta_ {0} ^ {\wedge} m ; \Delta_ {1} \Vdash (a , b) : (x : A) ^ {\wedge} m \otimes B (x)} \otimes_ {\mathrm{I}}
$$

$$
\frac {\Delta_ {0} \Vdash p : (x : A) ^ {\wedge} m \otimes B (x) \quad \Delta_ {1} ; (x : A) ^ {\wedge} m ; y : B (x) \Vdash c : C (x , y)}{\Delta_ {0} ; \Delta_ {1} \Vdash \operatorname{let} (x , y) = p \text {in} c : C (p)} \otimes \mathrm{E}
$$

Ground, empty and unit.

$$
\frac {\Gamma \vdash A \operatorname{gtyp}}{\Gamma \vdash A \operatorname{ltyp}} \iota \operatorname{gtyp} \frac {}{\Gamma \vdash \mathbf {0} ^ {\circ} \operatorname{ltyp}} \mathbf {0} ^ {\circ} \mathrm{F} \quad \frac {\Delta \Vdash e : \mathbf {0} ^ {\circ}}{\Delta \Vdash \operatorname{absurd} (e) : C (e)} \mathbf {0} ^ {\circ} \mathrm{E}
$$

$$
\frac {}{\Gamma \vdash \mathbf {1} ^ {\circ} \mid \text {typ}} \mathbf {1} ^ {\circ} \mathrm{F} \quad \frac {}{\diamond \Vdash \star : \mathbf {1} ^ {\circ}} \mathbf {1} ^ {\circ} \mathrm{I} \quad \frac {\Delta_ {0} \Vdash t : \mathbf {1} ^ {\circ} \quad \Delta_ {1} \Vdash c : C (\star)}{\Delta_ {0} ; \Delta_ {1} \Vdash \text {let} \star = t \text {in} c : C (t)} \mathbf {1} ^ {\circ} \mathrm{E}
$$

Booleans.

$$
\frac {}{\Gamma \vdash 2 ^ {\circ} \text {ltyp}} 2 ^ {\circ} \mathrm{F} \quad \frac {}{\diamond \Vdash \text {true, false:} 2 ^ {\circ}} 2 ^ {\circ} \mathrm{I} \quad \frac {\Delta \Vdash b : 2 ^ {\circ} \quad \Delta_ {0} \Vdash c _ {0} : C (\text {true}) \quad \Delta_ {1} \Vdash c _ {1} : C (\text {false})}{\Delta ; \Delta_ {0} ^ {\wedge} | b | ; \Delta_ {1} ^ {\wedge} | \neg b | \Vdash \text {if} b \text {then} c _ {0} \text {else} c _ {1} : C (b)} 2 ^ {\circ} \mathrm{E}
$$

Universes.

$$
\frac {}{\Gamma \vdash \mathcal {U} ^ {\circ} \text {type}} \mathcal {U} ^ {\circ} \mathrm{F} \frac {\Gamma \vdash a : \mathcal {U} ^ {\circ}}{\Gamma \vdash \operatorname{EI} ^ {\circ} (a) \mid \text {typ}} \operatorname{EI} ^ {\circ} \frac {\Gamma \vdash a : \mathcal {U} ^ {\circ} \quad \Gamma , x : \operatorname{EI} (\underline {{a}}) \vdash b : \mathcal {U} ^ {\circ} \quad \Gamma \vdash m : \operatorname{Nat}}{\Gamma \vdash (x : a) ^ {\wedge} m \rightharpoonup b : \mathcal {U} ^ {\circ}} \mathcal {U} ^ {\circ} - _ {\text {(etc.)}}\tag{etc.}
$$

Fig. 3. Rules for the linear type formers

difference: instead of drawing static multiplicities from some resource algebra, we use arbitrary natural number terms, which affords a greater level of expressivity.

We use the host theory to stipulate the formation rules of linear types in Figure 3. The linear dependent function and pair types both take in a natural number 𝑚 constructed in the same context to annotate their first argument. In the introduction rule of functions (⊸I), we abstract over 𝑚 copies of a variable 𝑥 to construct a function of type $A^{\wedge}m\multimap B$ . Note that the supply $\Delta ;(x:A)^{\prime}$ 𝑚 lives in the extended context $\Gamma ,x:A^{\bullet}$ , when introducing a function we abstract both over the context and the supply. When applying a function that requires 𝑚 copies of the input (⊸E), the 𝑚 copies of the supply of the input are present in the conclusion.

Similarly, when eliminating a pair with a motive in which 𝑥 and 𝑦 may be used, this judgment lives in context Γ extended with variables $x:A^{\bullet}$ and $y:B(x)^{\bullet}$ , whereas the linear judgment of the conclusion lives in Γ. The introduction rule of a linear pair type with 𝑚 copies of the first component requires 𝑚 copies of the supply that the first component was produced from.

Example 2.7. We can derive a linear function snd : $(z : ((x : A)^{\wedge}0 \otimes B(x))) \rightharpoonup B(\text{fst } z)$ which takes the second component of a linear pair. Note that the function fst : $((x:A)^{\wedge}0\otimes B(x))^{\bullet}\to A^{\bullet}$ used in the type of snd is a host function, and that our linear theory does not have a first projection.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 11 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:11

With Cut and the conversion rules from Figure 2, the 𝛽-laws of the linear type formers are theorems rather than primitive rules; we state the case of functions, pairs are analogous.

Lemma 2.8. $\mathcal { G }$ Suppose $\Gamma \vdash \Delta_0$ sply, $\Delta_{0} ; (x : A) ^{m} \Vdash b : B(x)$ in context Γ , $x:A^{\bullet}$ , and $\Delta_{1} \Vdash a : A$ in context Γ. Then $\Delta_0; \Delta_1 \hat{} m \Vdash (\lambda x.b) a \equiv b[a / x] : B(a)$

Proof. By Definition 2.2, we must derive both sides at the stated supply and equate their carriers. The left-hand side is abstraction followed by application. The right-hand side is SbCut (Lemma 2.6) applied to the two premises. Finally the carriers are equated by β of the host functions. □

Any ground type is also a linear type, and the unit and empty types can be constructed in any context. Constructing the unit value does not require any resources. Similarly, constructors of the boolean type do not require any resources. The eliminator for booleans is significantly more general than usual in linear logic: we allow both branches of the program to consume different supplies $\Delta_{0}$ and $\Delta_{1}$ , the resulting term uses both supplies equipped with a dependent multiplicity which makes sure that for any closed value, the right supply is available, where we use an embedding of the booleans into the natural numbers $|-|:2 \to \mathrm{Nat}$ . We can derive the expected computation rules for these types similarly to Lemma 2.8.

We have a small universe of linear types $u^{\circ}$ , again, we use the host theory to manage which linear types are valid $(\mathcal{U}^{\circ}\mathrm{F})$ , (El◦). Introducing small types is done in the host theory similarly to how universes are dealt with in QTT [6], we have depicted the introduction rule for small function types $(\mathcal{U}^{\circ}\text{-}\circ)$ ; the other rules are similar.

Using the linear universe we define the disjoint sum of two types in the usual dependent typetheoretic fashion, in linear logic this would also be called additive disjunction or internal choice.

Example 2.9. For two linear types 𝐴 and 𝐵, we define 𝐴 ⊕ $B:=(b:2^{\circ})\otimes$ (if 𝑏 then 𝐴 else 𝐵). We can show admissible the following constructors, and an eliminator for $(-)\oplus (-)$ which uses different supplies for each case (using host functions isLeft and isRight to distinguish the cases).

$$
\frac {\Delta \Vdash a : A}{\Delta \Vdash \operatorname{inl} a : A \oplus B} \text {inl} \quad \frac {\Delta \Vdash b : B}{\Delta \Vdash \operatorname{inr} b : A \oplus B} \operatorname{inr}
$$

$$
\frac {\Delta_ {0} \Vdash z : A \oplus B \quad \Delta_ {1} ; x : A \Vdash c _ {1} : C (\text {inl} x) \quad \Delta_ {2} ; y : B \Vdash c _ {2} : C (\text {inr} y)}{\Delta_ {0} ; \Delta_ {1} ^ {\wedge} | \text {isLeft} z | ; \Delta_ {2} ^ {\wedge} | \text {isRight} z | \Vdash \text {case} z \text {of} c _ {1} \text {else} c _ {2} : C (z)} \text {case}
$$

Dependent multiplicities thereby allow us to precisely type programs involving branching.

Example 2.10. Defining Maybe° A := A ⊕ 1° , we can give a precise type to a program folding some Maybe◦ 𝐴 into result type B, where we use host functions isJust and isNothing to distinguish the shape of the given Maybe 𝐴:

$$
\text {foldMaybe}: (x: \text {Maybe} ^ {\circ} A) \rightharpoonup (j: A \rightharpoonup B) ^ {\wedge} | \text {isJust} x | \rightharpoonup (n: B) ^ {\wedge} | \text {isNothing} x | \rightharpoonup B
$$

For abstract 𝐴 and 𝐵, there is only a single way to implement this function since the backup value 𝑛 is only available in case the given Maybe° A was nothing, the type therefore determines the program essentially uniquely.

## 2.3 Automating Coercions and Type-Checking

While the productions introduced in our derivation through Coerce are not visible in the constructed programs, we do have to give these to convince the type checker that we use the provided resources. In all examples so far, the coercions only involved associativity, swap and unital productions, which can be constructed with a simple monoidal solver as implemented in the artefact. $\mathcal { G }$

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 12 of 30 -->

29:12

Maximilian Doré

We could also alleviate the need for associativity and unital productions altogether by strictifying our embedded monoidal categories, which would mean supplies are essentially lists of term supplies. While we expect this to be compatible with the development of the semantics in Section 3, spelling out the details of such a strictification is left to future work. The other productions which deal with the internal productions [-, -] and abstraction supply ∀ are inserted through the elaboration process presented in Section 3. The user hence does not have to give 𝜅 and ρ productions manually.

However, even in the presence of such automation and elaboration, there are inevitably coercions that have to be done by the user—propositional equality between open terms of the natural numbers is fundamentally undecidable, which means any type system with dependent multiplicities will sometimes require a proof that certain supplies represent the same resources. Here is an example of such a proof obligation that we have encountered when programming in our system.

Example 2.11. $\mathcal { G }$ Suppose we have derived $\Delta^{\wedge}(m+n)\Vdash a:A$ for Γ ⊢ 𝑚, 𝑛 : Nat, but we want to establish $\Delta^{\wedge}(n + m)\Vdash a:A$ . Composing $\varphi_{n,m},\sigma$ and the converse $\varphi_{m,n}^{\prime}$ yields a coercion $\Delta^{\wedge}(n + m)\Rightarrow \Delta^{\wedge}(m + n)$ , and Coerce concludes $\Delta^{\wedge}(n + m)\Vdash a:A$

## 3 Semantics and Elaboration of DLTT into Linear Categories with Families

We now give a categorical semantics for DLTT. Just as our language combines a standard dependent type theory with an embedded linear logic, our models are a standard model of dependent type theory, namely Categories with Families (CwF) [19], indexed in models of linear logic, namely symmetric monoidal closed categories [22]; we call these linear Categories with Families (lCwF). The host part of our theory (recall Table 1) is interpreted directly in an lCwF: contexts, host types and host terms as in any CwF, and supplies and productions as objects and morphisms of a symmetric monoidal closed category $S_{p}(\Gamma)$ with a right adjoint to extending the context of a supply, for each context Γ and subject to host substitutions. Indeed, the rules of Figure 1 present exactly such categories (apart from missing the coherence laws, which we omitted in the syntax).

The linear judgments, in contrast, have no direct semantic counterpart of their own, but are elaborated into lCwFs: a linear type 𝐴 becomes the host type $A^{\bullet}$ together with a supply $\Delta_A(x)$ specifying the resources inherent in an element 𝑥 : 𝐴; and a linear term $\Delta \Vdash a:A$ becomes the host term 𝑎 together with a production $\Delta \Rightarrow \Delta_A(a)$ , witnessing that the resources in Δ suffice to produce a. Since the surface syntax only asks for such productions to exist, our semantics hence serves a crucial purpose (apart from interpreting the host theory): it shows how the production witnessing correct resource usage can be constructed from a derivation in the surface language. This elaboration process is where the technical challenge lies, and we consider the fact that every derivation of the surface syntax can be elaborated into any lCwF (Theorem 3.8) one of the main contributions of this paper. Our result implies that a natural combination of models of DTT with linear logic, which have in some form already been studied [7, 44], is enough to interpret a highly expressive dependent linear type theory with quantitative features.

We recap CwFs as a standard model of dependent type theory in Section 3.1 and extend them to lCwFs in Section 3.2. In Section 3.3 we elaborate the structural and linear type former rules into any lCwF. The structure required of an lCwF is quite weak, we give two examples in Section 3.4.

## 3.1 Recalling Semantics of Dependent Type Theory

Our syntax was based on two entailment relations, ⊢ for the intuitionistic host theory and ⊩ for the embedded linear logic. Since the ⊢ fragment is a completely standard DTT, we can use a standard notion of model for this part of our syntax [19, 25].

Definition 3.1. A Category with Families (CwF) is given by a category C𝑥 which has

• a terminal object, called the empty context,

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 13 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:13

• presheaves $\mathcal{T}y:\mathrm{Psh}(\mathcal{C}x)$ and $\mathcal{T}m:\mathrm{Psh}(\int_{Cx}\mathcal{T}y)$ , where for some $\gamma : \Gamma' \to \Gamma$ we write \_[𝛾] for the actions $\mathcal{T}y(\gamma):\mathcal{T}y(\Gamma)\to\mathcal{T}y(\Gamma')$ and $\mathcal{T}m(\gamma ,A):\mathcal{T}m(\Gamma ,A)\to \mathcal{T}m(\Gamma ',A[\gamma ])$ ,

• and context extension, i.e., for any $\Gamma : Cx$ and $A\in \mathcal{T}y(\Gamma)$ we have a context Γ.𝐴, substitution $\mathbf{p}_A:\Gamma .A\to$ Γ and term $\mathbf{q}_A\in \mathcal{T}m(\Gamma .A,A[\mathbf{p}_A])$ with the universal property that for each $\gamma : \Gamma' \to \Gamma$ and $a \in \mathcal{T}m(\Gamma', A[\gamma])$ there is a substitution $\gamma .a:\Gamma^{\prime}\to \Gamma .A$ which is unique, i.e., for any $\gamma^{\prime}:\Gamma^{\prime}\to \Gamma .A$ we have $(\mathbf{p}\circ \gamma^{\prime}).\mathbf{q}[\gamma^{\prime}] = \gamma^{\prime}$ , and also that $\mathbf{p}\circ (\gamma .a) = \gamma$ and $\mathbf{q}[\gamma .a] = a$

We distinguish a collection of ground types $\mathcal{T}y_{\mathcal{G}}$ , i.e., $\mathcal{T}y_{\mathcal{G}}$ is a subpresheaf of Ty stable under reindexing. We define $\mathcal{T}m_{\mathcal{G}}(\Gamma):=\amalg_{A:\mathcal{T}y_{\mathcal{G}}(\Gamma)}\mathcal{T}m(\Gamma,A)$ to gather all terms of ground types at some context, $\mathcal{T}m_{\mathcal{G}}$ is defined componentwise on substitutions.

A CwF is an algebraic presentation of the host judgments from Section 2.1: its objects are the contexts, and its morphisms are the (parallel) substitutions. $\mathcal{T}y(\Gamma)$ is the set of types $\Gamma \vdash A$ type and $\mathcal{T}m(\Gamma ,A)$ the set of terms $\Gamma \vdash a:A$ , all up to definitional equality. Ty and $\mathcal{T}m$ being presheaves captures that we can apply a substitution to types and terms in a way which respects identity and composition of substitutions. Context extension Γ.𝐴 corresponds to adding a fresh variable x : A to Γ, the weakening substitution $\mathbf{p}_{A}$ forgets 𝑥, the term $\mathbf{q}_A$ is the variable 𝑥 itself, and γ.a extends a substitution 𝛾 by instantiating 𝑥 with 𝑎. For example, the substitution $B[a / x]$ is given by $B[\mathrm{id}.a]$ for $B\in \mathcal{T}y(\Gamma .A)$ and $a\in \mathcal{T}m(\Gamma ,A)$ . Moving a type or term along a substitution is called reindexing, and a structure is stable under reindexing (or natural in Γ) if it commutes with substitution.

Any CwF that we consider in the following is assumed to support dependent pair, dependent function, empty, unit and boolean types. Giving semantic accounts of these type formers is standard, we refer to Angiuli and Gratzer [5] for a modern exposition.

## 3.2 Modelling Linear Logic Embedded in Dependent Type Theory

Crucial for our development of dependent multiplicities was that our linear structure is embedded using proper types of the host theory. To model this, we introduce in general what it means to embed an indexed category as types into a dependent type theory.

Definition 3.2. A CwF C𝑥 embeds a functor $\mathcal{F}:\mathcal{C}x^{op}\to$ Cat if for any $\Gamma : Cx$ we have an $F_{\Gamma}\in\mathcal{T}y(\Gamma)$ such that T $n(\Gamma, \mathsf{F}_{\Gamma}) \cong ob(\mathcal{F}(\Gamma))$ and $(-)\Rightarrow (-):\mathcal{T}m(\Gamma ,F_{\Gamma})\to \mathcal{T}m(\Gamma ,F_{\Gamma})\to \mathcal{T}y(\Gamma)$ such that $\amalg_{x,y\in \mathcal{T}m(\Gamma ,F_{\Gamma})}\mathcal{T}m(\Gamma ,x\Rightarrow y)\cong \amalg_{x,y:\mathcal{F}(\Gamma)}hom_{\mathcal{F}(\Gamma)}(x,y)$ , all natural in Γ.

Note that our embedded categories do not come with a universal property reminiscent of an elimination principle, just like our supply and production host types did not have induction principles—we only want to construct supplies and productions, but never deconstruct a given supply or production.

Thereby we have everything at hand to specify models of our syntax, which are simply models of dependent type theory indexed in embedded models of linear logic, which are moreover populated by the ground terms.

Definition 3.3. A linear Category with Families $(lCwF)$ is a CwF C𝑥 with an embedded functor $Sp$ $Cx^{op} \rightarrow$  SMCCat such that reindexing is strict symmetric monoidal closed, a natural transformation $\iota:\mathcal{T}m_{\mathcal{G}}\to (ob\circ \mathcal{S}p)$ , and a right adjoint $\forall_{A}$ to $S p(\mathbf{p}_{A})$ for $\Gamma : Cx$ and $A\in \mathcal{T}y(\Gamma)$ , natural in Γ.

The basic interpretation from DLTT into some lCwF $(Cx,Sp)$ works by interpreting judgments of our host theory as usual in the underlying CwF, and the sply and $(-)\Rightarrow (-)$ types with the embedded categories $S_{p}(\Gamma)$ . The linear judgments are modelled as follows:

• A linear type $\Gamma \vdash A$ ltyp is modelled as a pair $(A:\mathcal{T}y(\Gamma))\times \mathcal{S}p(\Gamma .A)$

Given such a pair $(A,\Delta_{A})$ and $a\in \mathcal{T}m(\Gamma ,A)$ , we write $\Delta_A(a)$ for $\Delta_A[\mathrm{id}.a]$

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 14 of 30 -->

29:14

Maximilian Doré

• A linear term $\Delta \Vdash a:A$ is modelled as a pair $(a:\mathcal{T}m(\Gamma ,A))\times hom_{\mathcal{S}p(\Gamma)}(\Delta ,\Delta_A(a))$ , where the linear type 𝐴 is modelled as $(A,\Delta_{A})$

A linear term judgment is hence interpreted as a host term and a production which witnesses that this host term can be produced from the provided resources. The resources associated with each host term are in turn specified by the interpretation of the linear type.

In sum, the host part of our theory from Table 1 has a direct algebraic representation in lCwFs; only the linear judgments are elaborated more involvedly using the host theory and the embedded linear structure. Our burden of proof is hence to show for any rule of the surface syntax that elaborating its assumptions gives rise to an elaboration of its conclusion. In the elaborated semantics we hence keep track of all productions, while these were treated irrelevantly in Section 2.

The structural rules from Figure 2 are interpreted as follows. The $\mathrm{Id}^{\circ}$ rule $a:A\Vdash a:A$ is witnessed by the identity morphism of the supply $\Delta_{A}$ at a, where $\Delta_{A}$ is provided by the elaboration of Γ ⊢ 𝐴 ltyp. Cut composes the elaborated witness of the second premise with $\mathrm{id}_{\Delta_0};\delta_1\hat{m}$ , where $\delta_{1}:\Delta_{1}\Rightarrow \Delta_{A}(a)$ is the elaborated witness of the first. Our Coerce rule that we used to transform judgments along some production composes the given production with the elaborated witness. The substitution rules are interpreted by reindexing with the given substitution; the conversion rules elaborate to the identity, since convertible types and terms are identified in the CwF.

## 3.3 Interpreting the Linear Type Formers

As introduced above, a linear type 𝐴 is modelled as a host type $A^{\bullet}$ and a supply $\Delta_{A}$ which specifies the resources inherent in any inhabitant of $A^{\bullet}$ . We will now spell out this interpretation for all the linear type formers from Figure 3. The host type associated with each linear type is already defined with the translation $(-)^{\bullet}$ (Definition 2.1), the innovation lies in specifying the corresponding $\Delta_{A}$ in a way that the introduction and elimination rules of each linear type former are validated in each lCwF. For this, we only require that the underlying CwF supports $A^{\bullet}$ . In the Agda artefact, the interpretation of linear types manifests as a recursive definition on a type of linear types. $\mathcal { G }$

The most basic linear types are the ground types, whose inhabitants are the resources that we actually count. Each ground value is hence its own, atomic resource, i.e., the supply of a ground term 𝑥 is the singleton 𝜄 (𝑥); this is why we required the natural transformation 𝜄 in an lCwF.

Lemma 3.4. Any $lCwF(Cx,Sp)$ supports the ground types.

Proof. To model the inclusion of ground types as linear types (ιgtyp) we utilise 𝜄, i.e., Γ ⊢ 𝐴 gtyp is modelled as $(A, \iota_{\Gamma.A}(\mathbf{q})) \in (A : \mathcal{T}y(\Gamma)) \times \mathcal{Sp}(\Gamma.A)$ □

Values of the empty, unit and boolean types carry information, but no resources, so we assign the empty supply to each. The interesting case is the eliminator of the linear booleans $2^{\circ}$ , whose conclusion only charges the resources of the branch that is actually taken.

Lemma 3.5. Any lCwF $(Cx,Sp)$ models $0^{\circ},1^{\circ}$ and $2^{\circ}$

Proof. The host type underlying $0^{\circ},1^{\circ}$ and $2^{\circ}$ is 0, 1 and 2, respectively; the supply we assign to each is the constant empty supply ⋄. This justifies the computation of term supplies from Figure 1.

To interpret the introduction rules for $2^{\circ}$ , we use (true, id$_{\diamond}$) and (false, id⋄). For the elimination rule we use that the interpretation of the linear judgment is itself a dependent type that we can use as motive when eliminating a boolean term, which reduces the supply in the conclusion to either $\Delta ;\Delta_{0}$ or $\Delta ; \Delta_{1}.$ The rules for the empty $\mathcal { G }$ and unit types $\mathcal { G }$ are interpreted similarly. □

In the rules for the function and pair types we used supplies exponentiated with $(-)^{m}$ , which was defined using a natural numbers eliminator on 𝑚 (Definition 2.4). Since we can also exponentiate

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 15 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:15

productions, $(-)^{m}$ is an endofunctor, which moreover is stable under reindexing. This property is enough to model function and pair types. We perform our elaboration for an arbitrary endofunctor 𝐸 stable under reindexing instead of $(-)^{m};$ this will come in useful in Section 5.

Lemma 3.6. Any lCwF $(Cx,Sp)$ models $E_{\otimes}$

Proof. Given linear types $(A,\Delta_{A})$ and $(B,\Delta_{B})$ , we interpret $A^{E}\otimes B$ as $(z:A\times B)\times$ let $(x,y) = z$ in $E(\Delta_{A}(x)) \otimes \Delta_{B}(y)$ . That is, the resources of a pair are those of its components, where 𝐸 is applied to the first. Since this supply is defined by eliminating the host pair 𝑧, it only computes once 𝑧 is a pair, which matches the computation rule for term supplies in Figure 1.

In the introduction rule, we have $a\in\mathcal{T}m(\Gamma,A),\delta_{0}:\Delta_{0}\Rightarrow\Delta_{A}(a)$ and $b \in \mathcal{T}m(\Gamma, B[\mathrm{id}.a])$ $\delta_{1}:\Delta_{1}\Rightarrow \Delta_{B}(b)$ , which give rise to $(a,b):A\times B$ and $E(\delta_0)\otimes \delta_1:E(\Delta_0)\otimes \Delta_1\Rightarrow E(\Delta_A(a))\otimes \Delta_B(b)$ For the elimination rule, we eliminate the host pair: once it is of the form $(x,y)$ , its supply computes to $E(\Delta_A(x))\otimes \Delta_B(y)$ , which is precisely what the second premise assumes in addition to $\Delta_{1}$ . Composing with the witness $\delta_0$ of the first premise gives the required production. □

For the function types we use the supply ∀ and productions $\rho^{\pm}$ to deal with the fact that the introduction and elimination rules pass through different contexts. Semantically, ∀ is a right adjoint to the action of context extension on supplies, a structure which has appeared in prior works [7, 44]; the contribution of the lemma below is that this is sufficient to model dependent linear functions in an arbitrary lCwF. Just like with the pair types, we consider function types whose domain is subjected to some given endofunctor 𝐸.

Lemma 3.7. Any lCwF $(Cx,Sp)$ models $E_{-\circ}$

Proof. $\mathcal { G }$ The type formation rule is interpreted by taking two linear types $(A,\Delta_{A})$ and $(B,\Delta_{B})$ to the linear type $(f:A\to B)\times \forall (x:A)$ $[E(\Delta_A(x)),\Delta_B(f x)]$ . Hence, to give a linear function we have to give both a host function 𝑓 and an internalised production which witnesses that for any input $x:A,E(\Delta_{A}(x))$ can be turned into $\Delta_B(f x)$ . Intuitively, the resources of a linear function are a recipe which works for any input. Since the input 𝑥 is a variable of the extended context Γ.𝐴, we need ∀ to bring this recipe back into Γ.

In the introduction rule, we are given $b\in \mathcal{T}m(\Gamma .A,B)$ and $\delta :\Delta \otimes E(\Delta_A(x))\Rightarrow \Delta_B(b)$ . The linear dependent function is defined as $\lambda x.b\in \mathcal{T}m(\Gamma ,A\to B)$ , and 𝜌 from hom $S_{P(\Gamma,A)}(Sp(\mathbf{p}_{A})(\Delta_{0}),\Delta_{1})$ to $hom_{\mathcal{S}p(\Gamma)}(\Delta_0,\forall_A(\Delta_1))$ and currying gives us the required production $\Delta \Rightarrow \forall_{x:A}[E(\Delta_A(x)),\Delta_B(b)]$ Application runs this in reverse: given $\delta_0:\Delta_0\Rightarrow \forall_{x:A}[E(\Delta_A(x)),\Delta_B(f x)],\rho^{-1}$ instantiates the recipe at the argument 𝑎, and uncurrying and precomposing with $E(\delta_{1})$ for the argument’s witness $\delta_{1}:\Delta_{1}\Rightarrow \Delta_{A}(a)$ yields $\Delta_0 \otimes E(\Delta_1) \Rightarrow \Delta_B(f a)$ □

In sum, the results from this and the previous subsection prove that the elaboration of any derivation in the surface syntax from Section 2 lands in an lCwF. The elaboration is compositional in the sense that each rule is interpreted by a uniform construction on the elaborations of its premises.

Theorem 3.8. For a given lCwF $(Cx,Sp)$ , we have

(1) for any derivation $\Gamma \vdash A$ ltyp a pair $(A,\Delta_{A}):(A:\mathcal{T}y(\Gamma))\times \mathcal{S}p(\Gamma .A)$ and

(2) for any derivation $\Delta \Vdash a:A$ in context Γ a pair $(a,\delta):(a:\mathcal{T}m(\Gamma ,A))\times hom_{\mathcal{S}_{p}(\Gamma)}(\Delta ,\Delta_{A}(a))$ where $(A,\Delta_{A})$ is given by (1).

## 3.4 Exemplary Models: Sets-and-Relations and Realisability lCwFs

After characterising the general class of models of DLTT, we will look at some examples of lCwFs. Since our models are a rather straightforward combination of models of linear logic with models of DTT, we can also combine standard models of both logics to construct some concrete models.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 16 of 30 -->

29:16

Maximilian Doré

Example 3.9. The sets-and-relations lCwF is given by an extension of the set model of type theory [5, Section 3.5] as follows. C𝑥 is a Grothendieck universe $\mathcal{U};$ each $\Gamma : \mathcal{C}x$ is a set in U and substitutions are functions between these sets; a type $A\in \mathcal{T}y(\Gamma)$ is modelled as a function $A:\Gamma \to \mathcal{U}$ and context extension Γ.𝐴 as $\amalg_{x\in \Gamma}A(x)$ ; the set of terms $\mathcal{T}m(\Gamma ,A)$ is an indexed product $\Pi_{x\in \Gamma}A(x)$ ; and the intuitionistic type formers are interpreted as their set-theoretic counterparts.

Since our functor $Sp$ is embedded as a type into our theory, we also need that $S_{p}(\Gamma)$ gives rise to some type, i.e., a function sply $\Gamma \to \mathcal{U},$ and each $\Delta : \mathcal{S}p(\Gamma)$ gives rise to some $\Delta \in \mathcal{T}m(\Gamma ,\mathrm{sply})$ which is interpreted as a product $\Pi_{x\in \Gamma}\mathrm{sply}(x)$ . The embedded hom-sets are interpreted similarly. We can regard each set sply(𝑥) as an SMCC in the standard way with cartesian product giving both the monoidal structure and the internalised hom-sets. A ground term 𝑥 is mapped to the singleton supply by $l_{\Gamma}$ . To interpret function types, we define $\forall_A:\mathcal{S}p(\Gamma .A)\to \mathcal{S}p(\Gamma )$ by sending $\phi : \Pi_{f \in \amalg x \in \Gamma A(x)} \text{sply}(f)$ to $(x\in \Gamma)\mapsto \amalg_{a\in A(x)}\phi (x,a)$ (note that $\mathcal{S}p(\Gamma .A) = \coprod_{x\in \Gamma}A(x)\to \mathcal{U}$ , and the product in Rel is disjoint union).

This model gives us confidence in our system being aptly called a dependent linear type theory as it is just an indexed version of the usual sets-and-relations model of linear logic [34].

One way to think about our different entailment relations is that ⊢ is only relevant for specification, while we derive the programs that we want to run in ⊩, akin to the 0- and 1-fragments of QTT [6]. To substantiate this point, we give a realisability model in which only ⊩ is realised. This model is very similar to the realisability model of Atkey [6] for QTT, where our remit is simplified by the fact that we derived the quantitative aspects of our theory instead of annotating the structural rules of our theory with a resource algebra. We can hence just use standard BCI-algebras [3] and do not have to equip their elements with a modality taking into account the resource algebra.

Definition 3.10. A BCI-algebra is given by a set A, a binary operation $(-)\cdot (-)$ and elements $B,C,I\in \mathcal{A}$ such that $B\cdot x\cdot y\cdot z = x\cdot (y\cdot z),C\cdot x\cdot y\cdot z = x\cdot z\cdot y$ and $I\cdot x = x.$

We do need the additional structure for modelling booleans introduced by Atkey [6] since boolean values are relevant for a program’s behaviour, even though they are not present in the supplies.

Definition 3.11. A BCI-algebra A supports booleans if we have elements $T,F\in \mathcal{A}$ and a function $E:\mathcal{A}\times\mathcal{A}\to\mathcal{A}$ such that $E(p,q)\cdot T = p$ and $E(p,q)\cdot F = q$

Any BCI-algebra A gives rise to a symmetric monoidal closed category of assemblies Asm(A) [27] which has objects pairs $X = (|X|, \mathbb{F}_X)$ , where |𝑋 | is a set of extensional meanings and the relation $\mathbb{F}_X\subseteq \mathcal{A}\times |X|$ captures when an element $a\in \mathcal{A}$ realises some $x\in |X|$ , such that any element is realisable, i.e., for any $x\in |X|$ we have $a \models_{X} x$ for some $a\in \mathcal{A}$ . A morphism between 𝑋 and 𝑌 is a realisable function $f:|X|\to |Y|$ , i.e., there is an $a_{f}\in \mathcal{A}$ such that $a\models_{X}x$ implies $a_{f}\cdot a\nmid_{Y}f(x)$

As pointed out by Atkey [7], the original realisability model of QTT [6] was faulty since also contexts which only had 0-ed variables had realisers, even though the 0-fragment of QTT ought to be erased. The dichotomy between contexts and supplies makes things easier for us since we can fully erase the ⊢ fragment while realising the ⊩ fragment. Note that a supply with only 0-ed variables $(x:A)^{\wedge}0$ is definitionally equal to the empty supply.

Example 3.12. For any BCI-algebra A which supports booleans, the realisability model is given by an lCwF $(Cx,Sp)$ where C𝑥 is a CwF of sets and functions and $Sp$ sends each $\Gamma : \mathcal{C}x$ to Γ-indexed families of assemblies with uniformly realised morphisms, i.e., certain wide subcategories of $\mathbf{Asm}^{\Gamma}$ More precisely, an object in $S_{p}(\Gamma)$ is a family $(\Delta_{\gamma})_{\gamma \in \Gamma}$ of assemblies and a morphism a family of functions $f_{Y}:\left|\Delta_{Y}\right|\rightarrow \left|\Delta_{Y}^{\prime}\right|$ with a realiser $r\in \mathcal{A}$ such that for all γ, x, and 𝑎 $\models_{\Delta_{\gamma}}x$ we have $r\cdot a\notin_{\Delta_{\gamma}^{\prime}}f_{\gamma}(x)$ . The SMCC structure is given pointwise using the construction of Hoshino [27], note

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 17 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:17

that all structural morphisms are realised by closed combinators and hence uniform in γ. Reindexing $S_{p}$ along some substitution is strictly functorial and strictly symmetric monoidal closed.

Note that $Sp(\mathbf{p}_A)$ sends Δ to the family $(\gamma ,a)\mapsto \Delta_{\gamma}$ . Its right adjoint $\forall_A:\mathcal{S}p(\Gamma .A)\to \mathcal{S}p(\Gamma )$ is given by uniformly realised dependent functions: the carrier of $(\forall_A \Delta')_\gamma$ is the set of all $\phi \in$ $\Pi_{a\in A(\gamma)}|\Delta_{(\gamma ,a)}^{\prime}|$ for which some $r\in\mathcal{A}$ realises $\phi (a)$ for all $a\in A(\gamma)$ , and $r\models\phi$ iff $r\in_{\Delta_{(\gamma ,a)}^{\prime}}\phi (a)$ for all $a\in A(\gamma)$ . The adjunction then follows by calculation.

To interpret 𝜄, each ground type 𝐴 needs to have a realisation which is a family $\rho (A)$ of assemblies with $|\rho (A)_\gamma | = A(\gamma)$ such that each element of $A(\gamma)$ has at least one realiser. Then we can define $\iota (a)_{\gamma}$ as the singleton sub-assembly of $\rho(A)_{\gamma}$ at $a(\gamma)$ , i.e., $\big(\{a(\gamma)\} ,\mathbb{E}_{\rho (A)}\big)$ . Naturality holds strictly.

Our realisability model thereby gives a semantic argument that we only treat terms derived in ⊩ as relevant for computation, and that we can forget about ⊢. In the spirit of McBride [33]: types are only there for contemplation, not computation. As will be discussed in Section 7, more work is necessary to substantiate this from an operational point of view.

## 4 Adding Inductive Types to Our Linear Type System

One central feature of functional languages is the definition of recursive programs, where inductive types can be used to carefully introduce recursion while maintaining totality, as done in Agda. Even in a total language, inductive types allow for behaviour of programs that cannot be adequately captured by a standard linear logic. We will see in this section that dependent multiplicities allow us to capture the behaviour of many recursive programs, giving rise to a resource-annotated type system in which we can give precise usage annotations to a large class of functional programs.

The recipe for adding inductive types to our elaborated system is the same as we used in Section 3.3: a linear inductive type is interpreted as the inductive type of the host theory alongside a supply which tells us which resources are given by an inductive value. By stipulating this supply using the usual eliminator of the host theory, akin to how we dealt with pair types in Lemma 3.6, we can justify complex linear elimination rules for inductive types.

Many functional programs do not use the whole value of an inductive type but only return parts of it. To also type these programs in our system, we introduce fractions of inductive types, which are annotations of the elements of an inductive type with dependent multiplicities. Such fractional inductive types are also easily accommodated by our semantics, and we can use these to type an even larger class of functional programs.

We start our development with the special case of lists in Section 4.1 and then look at W-types, which are a principled way of adding positive inductive types to a DTT. The developments in Section 4.2 subsume the development of linear lists in Section 4.1, but developing all notions in a simpler setting is illustrative before dealing with general W-types.

## 4.1 Programming with (Fractions of) Lists

Let us assume that our host theory has a recursive List type with constructors nil and cons and an eliminator elimList; its non-dependent version we call fold. We introduce a linear List° 𝐴 type and extend Definition 2.1 to also include $(\text{List}^{\circ}A)^{\bullet}:= \text{List} A^{\bullet}$

In the surface syntax we stipulate the set of rules for linear lists depicted in Figure 4. The supply underlying a list computes to a join of term supplies for all elements in the list (we write “.” after introducing locally bound variables in term formers, e.g., the variables 𝑥 and Δ are bound in the second argument of fold). To introduce an empty list we do not require any resources, to cons a head onto a tail we require the resources for both. To eliminate a list, we have to specify a base case 𝑛 and a recursive case 𝑐 which can consume the previously computed result, the current list element and some supply $\Delta_{1}$ . The resulting value will need to have as many copies of $\Delta_{1}$ as

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 18 of 30 -->

29:18

Maximilian Doré

Computation of list term supplies.

$$
(x s: \operatorname{List} ^ {\circ} A) \equiv \operatorname{fold} (\diamond , x \Delta . ((x: A); \Delta), x s)
$$

Linear lists.

$$
\begin{array}{c} \frac {\Gamma \vdash A \mathsf {I t y p}}{\Gamma \vdash \operatorname{List} ^ {\circ} A \mathsf {I t y p}} \operatorname{List} ^ {\circ} \mathrm{F} \quad \overline {{\diamond \Vdash \operatorname{nil} : \operatorname{List} ^ {\circ} A}} \operatorname{List} ^ {\circ} \mathrm{I} _ {0} \quad \frac {\Delta_ {0} \Vdash x : A \quad \Delta_ {1} \Vdash x s : \operatorname{List} ^ {\circ} A}{\Delta_ {0} ; \Delta_ {1} \Vdash \operatorname{cons} (x , x s) : \operatorname{List} ^ {\circ} A} \operatorname{List} ^ {\circ} \mathrm{I} _ {1} \\ \frac {\Delta_ {0} \Vdash n : C \quad \Delta_ {1} ; x : A ; y : C \Vdash c : C}{x s : \operatorname{List} ^ {\circ} A ; \Delta_ {0} ; \Delta_ {1} ^ {\wedge} \text {length} x s \Vdash \operatorname{fold} (n , c , x s) : C} \operatorname{List} ^ {\circ} \mathrm{E} \end{array}
$$

Fig. 4. Rules for adding linear lists to DLTT

the list has elements, which we capture with a dependent multiplicity given by a host function length : List $A^{\bullet}\rightarrow \mathrm{Nat}$

We made the eliminator non-dependent to focus on the multiplicities, but it is straightforward to generalise the eliminator to map into some dependent type C.

To elaborate the rules given in Figure 4 into an lCwF, we do not need to require any more structure from it than its underlying CwF supporting lists, i.e., that we have an initial algebra for the endofunctor $F_{A}(X) = 1 + A\times X$ for any $A\in \mathcal{T}y(\Gamma)$

Lemma 4.1. An lCwF $(Cx,Sp)$ models List◦if C𝑥 supports lists.

Proof. Given some 𝐴 ltyp, which is modelled with $(A,\Delta_{A})$ , we model List° A as (xs : List $A^{\bullet})\times \mathrm{fold}(\diamond ,(x.\Delta_{A}(x)\otimes (-)),xs)$ , which captures that the resources of a list are those of its elements. The computation of list term supplies, introduction and elimination rules follow with the host elimList similarly to how we elaborated the linear type formers in Section 3.3. □

As an example program, we can now adequately type a program that maps a function over a list, where usually in a linear system one would have to resort to annotating the function with some unrestricted multiplicity.

Example 4.2. $\mathcal { G }$ Using the eliminator for lists (List°E) and function abstraction (−oI) , we can implement a function map : $(xs:\mathrm{List}^{\circ}A)\multimap (A\multimap B)^{\wedge}(\mathrm{length}xs)\multimap \mathrm{List}^{\circ}B.$

While we can now precisely type programs which have inputs whose use depends on some other inductive inputs, we are still relatively limited with respect to which programs we can type since many functional programs only use parts of an inductive value. To also give types to these programs, we introduce fractions of lists, which annotate all elements with a dependent multiplicity.

Definition 4.3. We define a fraction of a list as the type

$$
\text {ListFraction} := \lambda x s. \text {fold} (1, x. \mathrm{Nat} \times (-), x s): \text {List} A ^ {\bullet} \to \mathcal {U}
$$

An important instance of a fractional multiplicity arises if we assign a multiplicity to each list element separately.

Example 4.4. Given some function $m:A^{\bullet}\to\mathrm{Nat}$ we can construct a fractional multiplicity toFrac $m:(xs:\text{List}A^{\bullet})\to\text{ListFraction}xs$ by evaluating 𝑚 on each of the list elements.

We introduce the rules for fractional lists in Figure 5. The supply underlying a fractional list consists of all elements annotated with their fractional multiplicity. We have also given a recursor which is specific to a fraction that assigns a multiplicity to each list element individually as

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.</span></small>

<!-- page 19 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:19

Computation of fractional list supplies.

$$
\begin{array}{c} (x s: \operatorname{List} ^ {\circ} A / d) \equiv \operatorname{elimList} (. \diamond , x \Delta p. (\text {let} (m, m s) = p \text {in} (x: A) ^ {\wedge} m; \Delta m s), x s) (d x s) \\ \text {Fractional list precursor.} \\ \frac {\Gamma \vdash m : A ^ {\bullet} \to \mathbf {N a t} \quad \Delta_ {0} \Vdash n : C \quad \Delta_ {1} ; (x : A) ^ {\wedge} (m x) ; y : C \Vdash c : C}{x s : \operatorname{List} ^ {\circ} A / \text {toFrac} m ; \Delta_ {0} ; \Delta_ {1} ^ {\wedge} \text {length} x s \Vdash \text {fold} (n , c , x s) : C} \operatorname{List} ^ {\circ} / \mathrm{E} \end{array}
$$

Fig. 5. Rules for adding fractional linear lists to DLTT

introduced in Example 4.4. Giving a general fold for fractional lists is not possible since the fractions might themselves not be defined as a fold, which makes it impossible to determine which multiplicity should be given to some list element in the recursive step.

Lemma 4.5. An $lCwF(Cx,Sp)$ models List◦/ if C𝑥 supports lists.

Proof. $\mathcal { G }$ The proof is similar to the one of Lemma 4.1, using only the given fraction to dynamically put as many copies of each list element in the supply as specified. □

With fractional multiplicities we can give types to programs which are not necessarily linear.

Example 4.6. Using elimination of fractions of lists (List°/E) we can type a program which filters a list with a predicate as filter : $(p : A^{\wedge} 0 \multimap 2^{\circ}) \multimap (\text{List}^{\circ} A /$ toFrac $(\lambda x.|p\ x|)) \to \text{List}^{\circ} A.$

Even if a program cannot be defined in the surface syntax using fold, we can still implement it directly in the elaborated system by manually constructing productions (which is still quite manageable, in particular if our host language supports pattern matching [14]).

Example 4.7. Using a fractional multiplicity assigning 1 to the head and constantly 0 to the tail of a list, we can type head : (List° A / (xs.elimList(★,.(1, const 0), xs))) → Maybe° A.

Fractional multiplicities provide a convenient interface to probe which part of an input is used by a program, which gives a convenient way to verify that certain programs defined using non-linear subprograms are overall linear.

Example 4.8. We can give type List◦ A $\multimap$ List$^{\circ}$ 𝐴 to a quicksort program qsort implemented in a naïve functional fashion with recursive case

$$
\text {qsort} (\operatorname{cons} (x, x s)) = \text {qsort} \left(\text {filter} ^ {\prime} ((-) <   x) x s\right) + \text {cons} (x, \text {nil}) + \text {qsort} \left(\text {filter} ^ {\prime} (\lambda y. \neg (y <   x)) x s\right)
$$

where for simplicity we use a variant filter′ of Example 4.6 which does not treat the predicate as a resource. The two calls to filter′each consume a fraction of the supply of 𝑥𝑠, and since the multiplicities add up to 1 for every element, we can verify that the tail is used linearly overall.

## 4.2 General Linear Inductive Types through W-Types

The main idea behind our linear lists was to specify with a term supply that a list’s resources are precisely the resources of each of its elements, computed using the recursion principle of host lists. We now generalise this recipe to W-types, which are well-founded trees devised by Martin-Löf [31] to add strictly positive inductive types to DTT. A W-type is given by a type 𝐴, called the constructors, and a type 𝐵 depending on 𝐴 which stipulates the number of children for a given constructor. We restrict our attention to W-types which have only finitely many children since our semantics can easily afford these, and most inductive types appearing in practice satisfy this property (e.g., we can also represent rose trees with such a W-type since the constructor type can still be infinite).

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 20 of 30 -->

29:20

Maximilian Doré

Computation of W-term supplies.

$$
(a: \mathcal {W} ^ {\circ} A B) \equiv \operatorname{rec} (x \Delta . (x: A); \bigotimes_ {y: B} \Delta y, a)
$$

Linear W-types.

$$
\frac {\Gamma \vdash A \operatorname{ltyp} \quad \Gamma , x : A ^ {\bullet} \vdash B (x) \operatorname{ltyp} _ {\text {fin}}}{\Gamma \vdash \mathcal {W} ^ {\circ} (x : A) B (x) \operatorname{ltyp}} \mathcal {W} ^ {\circ} \mathrm{F}
$$

$$
\frac {\Delta_ {0} \Vdash a : A \quad \Gamma , y : B (a) ^ {\bullet} \vdash \Delta_ {1} \text {sply} \quad \Delta_ {1} \Vdash f (y) : \mathcal {W} ^ {\circ} (x : A) B (x)}{\Delta_ {0} ; \bigotimes_ {y : B (a)} \Delta_ {1} (y) \Vdash \sup (a , f) : \mathcal {W} ^ {\circ} (x : A) B (x)} \mathcal {W} ^ {\circ} \mathrm{I}
$$

$$
\frac {\Gamma , x: A ^ {\bullet} \vdash \Delta_ {1} \operatorname{sply} \quad x: A ; \Delta_ {1} (x) ; \bigotimes_ {y : B (x)} (g y : C (f y)) \Vdash c : C (\sup (x, f))}{\Delta_ {0} ; \operatorname{rec} (x \Delta . (\Delta_ {1} (x) ; \bigotimes_ {y : B (x)} \Delta (y)), p) \Vdash \operatorname{rec} (c, p) : C (p)} \mathcal {W} ^ {\circ} \mathrm{E}
$$

where the third assumption is in $\Gamma, x: A^{\bullet}, f: B(x)^{\bullet} \to \mathcal{W}A^{\bullet}B^{\bullet}, g: (y: B(x)^{\bullet}) \to C(f y)^{\bullet}$.

## Fig. 6. Rules for linear W-types

We extend our presyntax with the following host types and terms.

$$
\begin{array}{c} A, B: := \dots \mid \mathcal {W} (x: A) B (x) \\ a, b, m: := \dots \mid \bigotimes_ {x: A} a \mid \sup (a, b) \mid \operatorname{rec} (a, b) \end{array}
$$

The term $\bigotimes_{x:A}a$ takes in a variable of linear type 𝐴, and is used for joining a finite collection of supplies. The other terms are the standard constructor and eliminator of W-types. We also add a linear W-type to our presyntax.

$$
A, B: := \dots \mid \mathcal {W} ^ {\circ} (x: A) B (x)
$$

We introduce an additional judgment $\Gamma \vdash A\mathrm{ltyp}_{\mathrm{fin}}$ which asserts that 𝐴 is a finite linear type and comes with an enumeration. In the artefact, this is implemented by assuming that elements of a finite linear type are listed.

In particular, the basic types $0^{\circ}, 1^{\circ}$ and $2^{\circ}$ are finite linear types. Given some supply which depends on some finite linear type, we can take the join of all supplies as follows.

$$
\frac {\Gamma \vdash B \operatorname{ltyp} _ {\text {fin}} \quad \Gamma , y : B ^ {\bullet} \vdash \Delta \text {sply}}{\Gamma \vdash \bigotimes_ {y : B} \Delta (y) \text {sply}} \text {finsply}
$$

We thereby have everything at hand to add linear W-types to our system as depicted in Figure 6. The term supply of a given W-tree computes to gathering the supply of the constructor and recursively joining all supplies of the child nodes. The formation rule $(\mathcal{W}^{\circ}\mathrm{F})$ stipulates that we have a W-type for any linear types 𝐴 and 𝐵 depending on 𝐴, where 𝐵 also needs to be finite. To introduce a node of a linear W-type with $(\mathcal{W}^{\circ}\mathrm{I})$ , we have to give a constructor 𝑎 : 𝐴 using some resources $\Delta_{0}$ and a collection of values 𝑓 for each of the children of a, where each of these children can be constructed using a different supply $\Delta_{1}$ . The resulting node hence requires both $\Delta_{0}$ and the

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 21 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:21

Computation of fractional W supplies.

$$
(a: \mathcal {W} ^ {\circ} A B / d) \equiv \operatorname{rec} (x \Delta p. (\text {let} (m, m s) = p \text {in} (x: A) ^ {\wedge} m; \bigotimes_ {y: B (x)} \Delta y (m s y)), a) (d a)
$$

Fig. 7. Supply computation rule for fractions of W-types

join of all $\Delta_{1}$ 's. To linearly eliminate some tree $p\left(\mathcal{W}^{\circ}\mathrm{E}\right)$ , we have to specify some functions in the host theory to know the shape of the tree; the recursive case then consumes the constructor, a given supply $\Delta_{1}$ that is consumed in each recursive case, and all the results that were already computed for the subtrees. The eliminated element then requires the resources from which the tree was produced, and all the $\Delta_{1}^{\prime}\mathrm{s}$ that were used in the recursive steps. As before, a computation rule can be justified using Cut and the computation rule of the host W-type.

To interpret our linear W-types, we again only need to assume that our host theory supports W-types, which means that for any $A\in \mathcal{T}y(\Gamma)$ and $B\in \mathcal{T}y(\Gamma .A)$ the polynomial endofunctor $P_{A,B}(X) = (a:A)\times B(a)\to X$ needs to have an initial algebra.

Lemma 4.9. An lCwF $(Cx,Sp)$ models $\mathcal{W}^{\circ}$ if C𝑥 supports W.

Proof. $\mathcal { G }$ Similarly to Lemma 4.1, we interpret linear W-types using the recursor to include all nodes of the tree into the supply. The only technical difficulty lies in collecting all children, for which we use that a symmetric monoidal closed category has all finite ⊗'s □

We thereby have extended DLTT to program linearly with a large class of inductive types.

Example 4.10. We can define a linear version of the natural numbers as

$$
\mathrm{Nat} ^ {\circ} := \mathcal {W} ^ {\circ} (b: 2 ^ {\circ}) (\text {if} b \text {then} 1 ^ {\circ} \text {else} 0 ^ {\circ})
$$

Note that since the natural numbers do not contain any ground values, they are not considered resources, which means that we can derive by induction that ◇ ⊥ n : Nat° for any 𝑛 of Nat° . In particular, we can implement a function double : Nat°^0 → Nat° which doubles a given natural number. We have given the input multiplicity 0, but in fact we can give any multiplicity to the input of this function since neither the input nor the output of this function is considered to constitute any resource; this is the expected behaviour in a type system capturing value linearity [6, 11, 12].

As discussed in Section 4.1, many functional programs are not linear since they only consume parts of an inductive type. For our type system to also capture these programs we introduce fractional multiplicities for general W-types, which annotate a tree with dependent multiplicities.

Definition 4.11. $\mathcal { G }$ Given some W-type $\mathcal{W}^{\circ}AB,$ we define a fraction of this type as

$$
\text {Fraction} := \lambda x. \operatorname{rec} ((a f g. \mathrm{Nat} \times (y: B (a) ^ {\bullet}) \rightarrow g y), x): (\mathcal {W} ^ {\circ} A B) ^ {\bullet} \rightarrow \mathcal {U}
$$

Giving recursors for fractions of W-types only works if the fraction itself is defined by direct structural recursion; for general fractions it is more convenient to work directly with pattern matching in the elaborated system. We hence only state how a fraction of a W-type computes to a supply in Figure 7 and leave the study of fractional elimination rules to future work.

To underline the expressiveness of fractional multiplicities we give a case study for a more complex program performing substitution for the lambda calculus.

Example 4.12. $\mathcal { G }$ Given a linear type of variables v with decidable equality $(-) \equiv? (-): \mathbf{v}^{\bullet} \rightarrow$ $\mathbf{v}^{\bullet}\rightarrow 2$ , we define a data type representing lambda terms with explicit variable names as follows.

Lambda := $\mathcal{W}^{\circ}(t : (\mathbf{v} \oplus \mathbf{1}^{\circ}) \oplus \mathbf{v})$ (case $t$ of (s.case $s$ of $(x.0^{\circ})$ else $(\star.2^{\circ}))$ else $(x.1^{\circ}))$

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 22 of 30 -->

29:22

Maximilian Doré

Our Lambda type has three kinds of constructors: the first corresponds to a variable term, which has no children; the second is an application of two lambda terms, which corresponds to a node with no value and two children; and the third is a lambda abstraction, which is specified by giving both a variable and a child term in which this variable is bound.

For example, the term $x(\lambda y.(x\lambda x.(yx)))$ is represented as the Lambda tree depicted on the right, where we write var 𝑥 for the first, app for the second and lam 𝑥 for the third kind of value of Lambda.

When defining a substitution function for Lambda terms which inserts a term for a variable, we have to be careful to only substitute for free occurrences of a variable. In the example tree, if we want to substitute some term for 𝑥, we only want to insert this term for the first two occurrences of 𝑥 (depicted in red), but not for the bottom right occurrence (depicted in green) as it is bound by some node lam 𝑥 further up the tree.

![Image block](doc:29e60ae/tier:standard/page:22/block:6)

We can define a fractional multiplicity which assigns multiplicity 1 to all nodes of a Lambda tree apart from the free occurrences of some variable as follows.

exceptFree : v• → (𝑠 : Lambda•) → Fraction 𝑠

exceptFree $x (\operatorname{var} y) = (|\neg(y \equiv ? x)|, \lambda())$

exceptFree $x\left(\mathrm{app}f\right)=\left(1,\lambda s.\mathrm{exceptFree}x\left(f s\right)\right)$

exceptFree 𝑥 (lam 𝑦 𝑓 ) = if 𝑦 ≡? 𝑥 then (1 , const 1) else (1 , 𝜆𝑠.exceptFree 𝑥 $(f s))$

Note that we can assign a constant 1 multiplicity as soon as we encounter a binding for the variable in question. In the example tree, we would have multiplicity 0 assigned to the first two occurrences of 𝑥, and multiplicity 1 to all other nodes of the tree, in particular the bottom right leaf.

Using this fractional multiplicity and a function freeOccs : v• → Lambda• → Nat which counts the number of free occurrences of a variable in a term, we can devise the following type.

subst : $(x:\mathbf{v})^{\wedge}0\multimap$ (𝑠 : Lambda / exceptFree 𝑥) ⊸ (𝑡 : Lambda) ˆ (freeOccs 𝑥 𝑠) ⊸ Lambda

When implementing this function by pattern matching, we only ever have a term 𝑡 available if we encounter a free occurrence of a variable 𝑥 in the original term, and by virtue of exceptFree this variable 𝑥 will not be available for the output. The variable 𝑥 is not assumed to be consumed since we only use it in the host-level equality checks.

Thereby our type system significantly narrows down the space of possible implementations of a program. While annotating an inductive input to a program with a fractional multiplicity is arguably as complex as writing the program itself, we found these complex annotations very helpful as they give a high-level overview of the structure of a program. In case a user does not want to construct the term with a fractional multiplicity, they can also annotate 𝑠 with “!” using the extension to our system that we introduce now.

## 5 Recovering Intuitionistic Logic in ⊩ with a Bang

While our type theory is highly expressive and allows us to give precise resource annotations to many programs involving branching and recursion that cannot usually be typed in a linear system, there are inevitably some programs where we either cannot or do not want to annotate all inputs with how they are used. We will present an extension to our system, called DLTT!, which incorporates the standard solution of linear logic for using a variable unrestrictedly: a bang modality

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 23 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:23

! marks a supply as unrestricted, so that it can be duplicated and discarded freely. Since the lemmas of Section 3 were stated for an arbitrary endofunctor 𝐸, we have already done all the technical work to also incorporate !-functions.

Due to the ordered nature of inputs to a function, we may not be able to give a multiplicity to an input if its usage depends on a later variable. While we sometimes can reorder inputs to still give precise multiplicities (which is what we did with the linear map in Example 4.2), this is not possible if there are mutual dependencies between how variables are used.

Example 5.1. Consider a host function pairMaybe : Maybe 𝐴 → Maybe 𝐵 → Maybe $(A\times B)$ which returns a pair exactly if neither of the given values is nothing. While we can write a program pairMaybe′in our linear system such that

$$
(x: \text {Maybe} ^ {\circ} A) ^ {\wedge} | \text {isJust} y |; (y: \text {Maybe} ^ {\circ} B) ^ {\wedge} | \text {isJust} x | \Vdash \text {pairMaybe'}: \text {Maybe} ^ {\circ} (A \otimes B),
$$

we cannot apply (⊸I) to pairMaybe′since the usage of one input depends on the value of the other. More precisely, the supply above lives in a context containing $x:\mathrm{Maybe}A^{\bullet}$ and 𝑦 : Maybe $B^{\bullet}$ , but these cannot be ordered such that the multiplicities involved remain well-formed after abstracting.

Since we might want to erase the host theory and only compute with the programs constructed in ⊩, as suggested by the realisability model of Example 3.12, this is unsatisfactory. We will now extend our system to be able to type any program that can be constructed in DTT using a standard approach of linear logic: we equip our linear calculus with a modality “!” (bang) with which values can be annotated for unrestricted use.

We extend our presyntax with “!” and the corresponding productions.

$$
a, b, m: := \dots \mid ! a \mid ! ^ {f} a \mid \chi \mid \xi \mid \zeta_ {0} \mid \zeta_ {1} \mid \zeta_ {2} \mid \zeta_ {3} \mid \zeta_ {4}
$$

The “!” is used to annotate supplies and passes through each supply until it reaches a term supply. The productions $!^{f}, \chi, \xi, \zeta_{0}, \ldots, \zeta_{4}$ encode the morphisms of a linear exponential comonad, where!f is the functorial action, $\chi :!\Delta \Rightarrow !(\Delta ,\Delta)$ is used for duplicating and $\xi :!\Delta \Rightarrow \diamond$ for discarding supplies. The definition of the other productions can be found in the artefact. $\mathcal { G }$

We extend our linear types with the following type formers.

$$
A, B: :=! (x: A) \rightharpoonup B (x) \mid ! (x: A) \otimes B (x)
$$

We introduce function types whose domains are annotated with a “!” into our surface language in Figure 8, pair types can be defined similarly. In our proof of Lemma 3.7 we have already considered function types parametrised by an arbitrary endofunctor, we hence directly have the following.

Corollary 5.2. $\mathcal { G }$ Any lCwF $(Cx,Sp)$ which comes with a linear exponential comonad stable under reindexing supports !-functions.

Thereby we can over-approximate the resource usage in our system with the help of !, which allows us to type programs that were not typable in the basic system presented in Section 2.

Computation of !-function term supplies.

$$
(f:! (x: A) \multimap B (x)) \equiv \forall (x: A ^ {\bullet}) [! (x: A), f x: B (x) ]
$$

!-functions.

$$
\frac {\Gamma \vdash \Delta \text {sply} \quad \Delta ; ! (x : A) \Vdash b : B (x)}{\Delta \Vdash \lambda ! x . b : ! (x : A) \rightharpoonup B (x)}! - \circ \mathrm{I} \quad \frac {\Delta_ {0} \Vdash f : ! (x : A) \rightharpoonup B (x) \quad \Delta_ {1} \Vdash a : A}{\Delta_ {0} ; ! \Delta_ {1} \Vdash f a : B (a)}! - \circ \mathrm{E}
$$

Fig. 8. Rules for dependent linear function types with a “!”

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 24 of 30 -->

29:24

Maximilian Doré

Example 5.3. $\mathcal { G }$ We saw in Example 5.1 that a function pairing two Maybe° values cannot be represented in our linear fragment due to the mutual dependencies between both inputs. We can however write this function in our linear theory with the help of ! as a function with type

$$
\text {pairMaybe!}:! (\text {Maybe} ^ {\circ} A) \rightharpoonup ! (\text {Maybe} ^ {\circ} B) \rightharpoonup \text {Maybe} ^ {\circ} (A \otimes B)
$$

## 6 DLTT as an Extension of Quantitative Type Theory

We have motivated our type theory DLTT as an extension of QTT in the introduction, let us now make the relation clearer since the setup of both type theories has a crucial difference: QTT as introduced by McBride [33] and Atkey [6] is parametrised by some resource algebra 𝑅 from which multiplicities are drawn; we write $\mathrm{QTT}_R$ for the corresponding type theory. In contrast, DLTT has no primitive resource algebra, but takes host natural number terms as multiplicities. The natural candidate for comparison is hence $\mathrm{QTT}_{\mathbb{N}}$ , and we will indeed show that DLTT is an extension of $\mathrm{QTT}_{\mathbb{N}}$ : we will first prove this syntactically in Section 6.1, translating any typed resourced term of $\mathrm{QTT}_{\mathbb{N}}$ into DLTT, and then semantically in Section 6.2 by showing that any model of our system is a model of $\mathrm{QTT}_{\mathbb{N}}$ (up to coherent isomorphism). Moreover, DLTT!, our extension with a bang modality from Section 5, also allows us to use some input unrestrictedly, which means we can also translate all terms of $\mathrm{QTT}_{\{0,1,\omega\}}$ into our system, where the multiplicity 𝜔 denotes unrestricted use.

## 6.1 Translating Resourced Terms of QTT to Linear Terms in DLTT

We show that DLTT is a proper extension of QTT for two of the most prominent resource algebras: all programs that can be typed in QTT parametrised over N and {0, 1, 𝜔} can also be typed in our system. We first show this for N, and then move to DLTT! for the second resource algebra.

Definition 6.1. We define a translation $\lceil -\rceil : \mathrm{QTT}_{\mathbb{N}} \to$ DLTT by distinguishing between the two term judgments in QTT.

The judgment $\Gamma \vdash a^{0}:A$ corresponds to a host judgment $\Gamma^{\bullet}\vdash a:A^{\bullet}$ in DLTT, where $(-)^{\bullet}$ forgets about all multiplicities and turns linear types into host types following Definition 2.1, defined entrywise on contexts. In the 0-fragment of QTT, variables and types in Γ may still have multiplicities (despite this not having an impact on which terms can be constructed in this fragment).

The judgment $\Gamma \vdash a : ^{1}A$ corresponds to a linear judgment $\lceil\Gamma\rceil\vdash\lceil a\rceil:\lceil A\rceil$ , which lives in $\Gamma^{\bullet}$ The translation from contexts to supplies is defined componentwise mapping each $(x:\rho:A)$ to $(x:\lceil A\rceil)^{\wedge}\lceil \rho \rceil$ , where an element of the resource algebra $\rho \in \mathbb{N}$ is mapped to the corresponding natural number $\lceil\rho\rceil$ : Nat, which is a closed canonical form and hence exists in any context. The translation of types and terms is defined similarly, e.g., $\lceil (x:\pi A)\to B\rceil := (x:\lceil A\rceil)^{\wedge}\lceil \pi \rceil \multimap \lceil B\rceil$

Intuitively, the 0-fragment of QTT is translated into our host theory, which is just a standard DTT, whereas the 1-fragment corresponds to our linear calculus. Any program that can be typed in the 1-fragment of QTT can also be typed in our linear system.

Theorem 6.2. Whenever $\Gamma \vdash a : ^1 A$ in $\mathrm{QTT}_{\mathbb{N}}$ , we have $\lceil \Gamma \rceil \Vdash \lceil a\rceil :\lceil A\rceil$ with $\lceil \Gamma \rceil : sply_{\Gamma}$ and [-] preserves definitional equality.

Proof. By structural induction. An interesting case is the Var rule [6, p. 3] , which is derived using $\mathrm{Var}^{\circ}$ and repeated weakening using Sb in DLTT. The equations that hold strictly for N require explicit coercions as constructed in Lemma 2.5. Strengthening the induction hypothesis with preservation of definitional equality is necessary for the conversion rules. □

Moreover, we can relate $\mathrm{QTT}_{\{0,1,\omega\}}$ , which allows for unrestricted use of a variable and thereby recovers full intuitionistic logic, to our type system extended with a linear exponential comonad.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 25 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:25

Definition 6.3. We define a translation from $\mathrm{QTT}_{\{0,1,\omega\}}$ to DLTT! similar to the translation in Definition 6.1, except that we turn $(x^{\omega}:A)$ into the supply !(x:A) , similarly with functions and pairs.

Thereby our system also extends QTT endowed with an unrestricted multiplicity.

Theorem 6.4. Whenever $\Gamma \vdash a :^{1} A$ in $\mathrm{QTT}_{\{0,1,\omega\}}$ , we have $\lceil \Gamma \rceil \Vdash \lceil a\rceil :\lceil A\rceil$ with $\lceil \Gamma \rceil : sply_{\Gamma}$ • and ⌈−⌉ preserves definitional equality.

Proof. Similar to Theorem 6.2, except that discarding or duplicating a variable $x^{\omega}:A$ , which works using the equations of {0, 1, 𝜔}, requires coercions in DLTT! using the morphisms $\chi ,\xi ,$ etc. □

## 6.2 Turning Linear CwFs into Quantitative CwFs

We can mirror the translation we gave above semantically and turn our linear Categories with Families as introduced in Definition 3.3 into models of QTT, namely Quantitative Categories with Families (QCwF). Roughly, a QCwF is given by a Category with Families C𝑥 and a category of resourced contexts L which has a functor back to C𝑥. Our linear models instead are indexed over C𝑥, but we can recover L by gluing together all fibres. Again, we have to deal with the fact that a strict resource algebra satisfies more equations than our natural numbers, which is why our construction only ends up with a category which is coherently isomorphic to a QCwF. We refer to Atkey [6] for a full definition of QCwFs.

Theorem 6.5. Any $lCwF(Cx,Sp)$ where C𝑥 supports a natural numbers type gives rise to an N-QCwF up to coherent isomorphism.

Proof. For the CwF underlying the candidate QCwF we have C𝑥, while we use the collection of all supplies for the category of contexts with resource annotations, i.e., $\mathcal{L}$ is the lax colimit of all fibres $S_{p}(\Gamma)$ . The functor $U:\mathcal{L}\to\mathcal{C}x$ is given by the first projection. For the resourced terms of the QCwF we use all linear terms that can be derived from supplies (not involving any dependent multiplicities). Resourced context extension is given by extending supplies with an exponentiated variable $(x:A)^{\wedge}m$ , the required natural transformations for resourced context extension are given by propositional equalities. However, addition and scaling of contexts satisfy more equalities in a QCwF than are present in our lCwF, due to some equations that hold strictly for N as a resource algebra, but not as a natural numbers type. Hence, we have to strictify our category, which can be done using usage vectors of natural numbers over supplies to get canonical representatives of each supply. This construction gives rise to a proper QCwF. □

## 7 Conclusions

In this paper we have presented a novel dependent linear type theory in which variables can be annotated with dependent multiplicities, which allows for giving precise annotations to a large class of functional programs. We have first given a surface syntax with standard linear dependent type formers, and then given a semantic justification of this syntax using linear Categories with Families, which are models of DTT indexed in models of linear logic. These models are quite weak, which allowed us to formalise all semantic elaborations in the standard DTT of Agda. Our basic system proved extensible and could also accommodate inductive types, which can also be given fractional multiplicities to pick out parts of an inductive value. We gave a case study for devising a more complex program in our system and implemented substitution for the lambda calculus. By extending our system with a linear “!” we can also accommodate unrestricted use, which means that our system is an extension of QTT with the two most popular resource algebras.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 26 of 30 -->

29:26

Maximilian Doré

From a software-engineering perspective, dependent multiplicities offer the benefit that they make interfaces of higher-order code precise. For example, the type of map guarantees that the given function is called exactly length 𝑥𝑠 times, and the type of foldMaybe guarantees that the continuation j is called only if a value is present. Moreover, programs can be typed as written instead of being restructured to satisfy the type checker: the naïve qsort of Example 4.8, which filters the same list twice, is checked to be a linear function List◦ $A\multimap List^{\circ}$ 𝐴, while existing linear type systems force the programmer to rewrite the program using a single partition.

## 7.1 Limitations and Future Work

Our prototypical Agda type checker only verifies that a program uses its inputs as specified, but the types have no impact on compilation. Linearity has been used fruitfully to justify in-place updates in functional languages [11, 41], and because dependent multiplicities allow many more programs to be typed linearly, we hope that a future compiler for DLTT can let programs such as qsort be compiled to in-place algorithms.

A well-known shortcoming of existing linear type systems is that they do not satisfy the decomposition property [24, Section 4.3], which states that any subterm of a well-typed program can be abstracted into an argument (this fails as soon as the subterm occurs in only some branches of a program). Dependent multiplicities remove this obstacle, e.g., foldMaybe (Example 2.10) is exactly the decomposition of a Maybe◦ 𝐴 value. We conjecture that DLTT satisfies decomposition as a converse of SbCut (Lemma 2.6): whenever $\Delta \Vdash b[a/x] : B(a)$ and $\Delta_{1} \Vdash a : A$ , there are a supply $\Delta_{0}$ and a host term 𝑚 such that $\Delta_{0} ; (x : A)^{m} \Vdash b : B(x)$ and Δ coincides with $\Delta_0[a / x];\Delta_1^\wedge (m[a / x])$ up to a production 𝛿. A proof would proceed by induction on the surface derivation, computing 𝑚 and 𝛿 alongside the derivation so that it mirrors the program’s control flow.

The expressive power of DLTT comes with a price: it is undecidable whether two given supplies represent the same resources. Our system allows a user to explicitly provide coercions, which makes type-checking decidable, but more work is necessary to better understand which parts of this process can be automated. E.g., we expect that strict equalities that hold for the static resource algebras of QTT can be derived automatically in our system. We can also strictify our interpretation to get rid of unital and associativity productions, more work is necessary to see if the resulting strict lCwFs are equivalent to our models.

We have only studied finitely branching W-types, we would like to also incorporate other types, in particular coinductive types and dependent W-types [21]. We have worked with fractional multiplicities mostly in the elaborated system, more work is necessary to develop a surface syntax with general elimination rules for fractions of inductive types. Similarly, we have worked with unrestricted inputs in DLTT! mostly directly in the elaborated semantics, further study is needed to develop a convenient surface syntax, either based on the term calculus of Benton et al. [10], or by embedding a linear-non-linear calculus [9] into our linear theory.

While our realisability model (Example 3.12) gives some grounds for treating the host theory as irrelevant for computation, more work is necessary to rigorously justify what can be erased. Since we reused host term equality for our linear terms, we were able to side-step developing operational semantics, but these will have to be worked out to prove the correctness of our resource accounting, similar to what Choudhury et al. [13] and Abel et al. [1] have done for graded type theories.

Our system captures what might be called value linearity, which is only one of many applications of linear logic. We also want to study if our approach can be used for complexity analysis and complexity theory [8, 16, 23, 26]. Similarly, Atkey [6] has suggested that making booleans into resources gives rise to a system which captures reversible computations [2], which points to applications of our system for quantum programming [20].

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 27 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:27

## 7.2 Related Work

DLTT has drawn much inspiration from quantitative and graded type theories [1, 6, 13, 33, 35, 38]; we have outlined the relation with QTT in detail in Section 6, studying the exact relation with graded theories requires more work.

Our system has also been influenced by the Dialectica translation for type theory proposed by Pédrot [39, 40]. Relatedly, Doré [17] demonstrated that linear judgments can be derived inside DTT by representing supplies as finite multisets of terms, encoded as higher inductive types in Cubical Agda [45]. Our setup differs from Doré [17] as follows: First, our models are much weaker: where the multiset encoding presents a strict symmetric monoidal category and requires a host theory with quotient types [43], an lCwF uses a non-strict SMCC; this structure is available in ordinary CwFs. Moreover, we can easily stipulate the existence of additional morphisms in non-strict SMCCs, which allows us to add dependent function types and the linear exponential “!”. Second, Doré [17] embeds all terms into supplies via a strong monoidal 𝜄, whereas we only embed ground terms and compute the supply of every term by recursion on its linear type; this removes the need for additional structure on 𝜄. Third, we give a general treatment of inductive types through W-types, rather than adding each inductive type separately.

The idea of non-static resource annotations has also been used by Dal Lago and Gaboardi [15] to give a highly expressive type system for PCF, called dℓPCF. Their theory works, similarly to ours, by embedding a model of linear logic—in their case history-free game semantics [4]—in an intuitionistic calculus. The typing judgment of dℓPCF comes equipped with an index term which specifies the cost of a program. Dal Lago and Gaboardi are primarily interested in measuring the runtime of functional programs, which means that cost is defined differently than in our setting. The calculus of Dal Lago and Gaboardi [15] does not allow for internalising the cost-annotated judgments as some sort of linear function type, which means dℓPCF is not higher-order and limited to a global analysis of cost.

The closest recent work on dependent multiplicities is Local Fuzz [42], a type system with dependent coeffects which bounds the local sensitivity of functional programs in order to establish differential privacy guarantees. Similar to our dependent multiplicities, the coeffects of Local Fuzz are functions of the input values. The scope of Local Fuzz is quite different from ours, however: the main language itself has no dependent types; and coeffects are written in a separate, simply typed coeffect language and are flat in the sense of annotating contexts as a whole. Moreover, coeffects are required to be closed terms, which means that only separated coeffects can be abstracted; Local Fuzz hence does not have general linear function types whose multiplicities refer to previously bound inputs, which is possible in our system (see, e.g., map in Example 4.2). Recursive types are also omitted, whereas we have found dependent multiplicities particularly useful for programs involving inductive types. On the semantic side, Local Fuzz is interpreted in extended premetric spaces equipped with a dependently graded comonad, which scales the distance of a space by a function of its points. In DLTT, dependency is instead accounted for by indexing SMCCs over the contexts of the host theory. Further work is necessary to study whether an lCwF gives rise to a dependently graded comonad with grades given by such terms, and conversely whether premetric spaces can be organised into an lCwF, which would allow for using DLTT for local sensitivity analysis. Dually, Kura et al. [29] study dependent effects, whose grades may depend on program values, and give semantics for a refinement type system with such effects using indexed graded monads, which are inspired by the fibrational semantics of dependent type theory, similar to how we index SMCCs over the contexts of the host theory.

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 28 of 30 -->

29:28

Maximilian Doré

## Data-Availability Statement

The Agda formalisation accompanying this paper, which contains the elaboration of all rules of DLTT and all example programs, is archived on Zenodo [18]. It is also available on GitHub at [https://github.com/maxdore/popldltt](https://github.com/maxdore/popldltt), with browsable HTML at [https://maxdore.github.io/popldltt/](https://maxdore.github.io/popldltt/).

## Acknowledgments

I am grateful to Valeria de Paiva and Pierre-Marie Pédrot for introducing me to the Dialectica construction, which led me to study dependent linear type theory; to Pedro H. Azevedo de Amorim, Evan Cavallo, Nathan Corbyn, Jeremy Gibbons, Daniel Gratzer, Jack Liell-Cock, Conor Titania McBride, Sean Moss and Sam Staton for helpful discussions; and to several anonymous reviewers for their insightful comments, in particular one reviewer’s suggestion to look at quicksort.

## References

[1] Andreas Abel, Nils Anders Danielsson, and Oskar Eriksson. 2023. A Graded Modal Dependent Type Theory with a Universe and Erasure, Formalized. Proceedings of the ACM on Programming Languages 7, ICFP, Article 220 (Aug. 2023), 35 pages. [doi:10.1145/3607862](https://doi.org/10.1145/3607862)

[2] Samson Abramsky. 2005. A Structural Approach to Reversible Computation. Theoretical Computer Science 347, 3 (2005), 441–464. [doi:10.1016/j.tcs.2005.07.002](https://doi.org/10.1016/j.tcs.2005.07.002)

[3] Samson Abramsky, Esfandiar Haghverdi, and Philip Scott. 2002. Geometry of Interaction and Linear Combinatory Algebras. Mathematical Structures in Computer Science 12, 5 (2002), 625–665. [doi:10.1017/S0960129502003730](https://doi.org/10.1017/S0960129502003730)

[4] Samson Abramsky, Radha Jagadeesan, and Pasquale Malacaria. 2000. Full Abstraction for PCF. Information and Computation 163, 2 (2000), 409–470. [doi:10.1006/inco.2000.2930](https://doi.org/10.1006/inco.2000.2930)

[5] Carlo Angiuli and Daniel Gratzer. 2025. Principles of Dependent Type Theory. Cambridge University Press, Cambridge, United Kingdom. [https://www.danielgratzer.com/papers/type-theory-book.pdf](https://www.danielgratzer.com/papers/type-theory-book.pdf) Forthcoming.

[6] Robert Atkey. 2018. Syntax and Semantics of Quantitative Type Theory. In Proceedings of the 33rd Annual ACM/IEEE Symposium on Logic in Computer Science (Oxford, United Kingdom) (LICS ’18). Association for Computing Machinery, New York, NY, USA, 56–65. [doi:10.1145/3209108.3209189](https://doi.org/10.1145/3209108.3209189)

[7] Robert Atkey. 2024. Polynomial Time and Dependent Types. Proceedings of the ACM on Programming Languages 8, POPL, Article 76 (Jan. 2024), 30 pages. [doi:10.1145/3632918](https://doi.org/10.1145/3632918)

[8] Patrick Baillot, Marco Gaboardi, and Virgile Mogbil. 2010. A Polytime Functional Language from Light Linear Logic. In Programming Languages and Systems (ESOP ’10) (Paphos, Cyprus) (Lecture Notes in Computer Science, Vol. 6012). Springer, Berlin, Heidelberg, 104–124. [doi:10.1007/978-3-642-11957-6\_7](https://doi.org/10.1007/978-3-642-11957-6_7)

[9] Nick Benton. 1995. A Mixed Linear and Non-Linear Logic: Proofs, Terms and Models. In Computer Science Logic (CSL ’94) (Kazimierz, Poland) (Lecture Notes in Computer Science, Vol. 933). Springer, Berlin, Heidelberg, 121–135. [doi:10.1007/BFb0022251](https://doi.org/10.1007/BFb0022251)

[10] Nick Benton, Gavin Bierman, Valeria de Paiva, and Martin Hyland. 1993. A Term Calculus for Intuitionistic Linear Logic. In Typed Lambda Calculi and Applications (TLCA ’93) (Utrecht, The Netherlands) (Lecture Notes in Computer Science, Vol. 664). Springer, Berlin, Heidelberg, 75–90. [doi:10.1007/BFb0037099](https://doi.org/10.1007/BFb0037099)

[11] Jean-Philippe Bernardy, Mathieu Boespflug, Ryan R. Newton, Simon Peyton Jones, and Arnaud Spiwack. 2018. Linear Haskell: Practical Linearity in a Higher-Order Polymorphic Language. Proceedings of the ACM on Programming Languages 2, POPL, Article 5 (Jan. 2018), 29 pages. [doi:10.1145/3158093](https://doi.org/10.1145/3158093)

[12] Edwin Brady. 2021. Idris 2: Quantitative Type Theory in Practice. In 35th European Conference on Object-Oriented Programming (ECOOP 2021) (Virtual, Denmark) (Leibniz International Proceedings in Informatics (LIPIcs), Vol. 194). Schloss Dagstuhl – Leibniz-Zentrum für Informatik, Dagstuhl, Germany, 9:1–9:26. [doi:10.4230/LIPIcs.ECOOP.2021.9](https://doi.org/10.4230/LIPIcs.ECOOP.2021.9)

[13] Pritam Choudhury, Harley Eades III, Richard A. Eisenberg, and Stephanie Weirich. 2021. A Graded Dependent Type System with a Usage-Aware Semantics. Proceedings of the ACM on Programming Languages 5, POPL, Article 50 (Jan. 2021), 32 pages. [doi:10.1145/3434331](https://doi.org/10.1145/3434331)

[14] Thierry Coquand. 1992. Pattern Matching with Dependent Types. In Informal Proceedings of Logical Frameworks (Båstad, Sweden). 66–79.

[15] Ugo Dal Lago and Marco Gaboardi. 2011. Linear Dependent Types and Relative Completeness. In Proceedings of the 26th Annual IEEE Symposium on Logic in Computer Science (Toronto, ON, Canada) (LICS ’11). IEEE Computer Society, Los Alamitos, CA, USA, 133–142. [doi:10.1109/LICS.2011.22](https://doi.org/10.1109/LICS.2011.22)

[16] Ugo Dal Lago and Martin Hofmann. 2011. Realizability Models and Implicit Complexity. Theoretical Computer Science 412, 20 (2011), 2029–2047. [doi:10.1016/j.tcs.2010.12.025](https://doi.org/10.1016/j.tcs.2010.12.025)

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 29 of 30 -->

Dependent Multiplicities in Dependent Linear Type Theory

29:29

[17] Maximilian Doré. 2025. Linear Types with Dynamic Multiplicities in Dependent Type Theory (Functional Pearl). Proceedings of the ACM on Programming Languages 9, ICFP, Article 262 (Aug. 2025), 21 pages. [doi:10.1145/3747531](https://doi.org/10.1145/3747531)

[18] Maximilian Doré. 2026. Artefact Accompanying “Dependent Multiplicities in Dependent Linear Type Theory”. Zenodo. [doi:10.5281/zenodo.24684333](https://doi.org/10.5281/zenodo.24684333)

[19] Peter Dybjer. 1996. Internal Type Theory. In Types for Proofs and Programs (TYPES ’95) (Torino, Italy) (Lecture Notes in Computer Science, Vol. 1158). Springer, Berlin, Heidelberg, 120–134. [doi:10.1007/3-540-61780-9\_66](https://doi.org/10.1007/3-540-61780-9_66)

[20] Peng Fu, Kohei Kishida, and Peter Selinger. 2020. Linear Dependent Type Theory for Quantum Programming Languages: Extended Abstract. In Proceedings of the 35th Annual ACM/IEEE Symposium on Logic in Computer Science (Saarbrücken, Germany) (LICS ’20). Association for Computing Machinery, New York, NY, USA, 440–453. [doi:10.1145/3373718.3394765](https://doi.org/10.1145/3373718.3394765)

[21] Nicola Gambino and Martin Hyland. 2004. Wellfounded Trees and Dependent Polynomial Functors. In Types for Proofs and Programs (TYPES ’03) (Torino, Italy) (Lecture Notes in Computer Science, Vol. 3085). Springer, Berlin, Heidelberg, 210–225. [doi:10.1007/978-3-540-24849-1\_14](https://doi.org/10.1007/978-3-540-24849-1_14)

[22] Jean-Yves Girard. 1987. Linear Logic. Theoretical Computer Science 50, 1 (1987), 1–101. [doi:10.1016/0304-3975(87)90045-4](https://doi.org/10.1016/0304-3975%2887%2990045-4)

[23] Jean-Yves Girard. 1995. Light Linear Logic. In Logic and Computational Complexity (LCC ’94) (Indianapolis, IN, USA) (Lecture Notes in Computer Science, Vol. 960). Springer, Berlin, Heidelberg, 145–176. [doi:10.1007/3-540-60178-3\_83](https://doi.org/10.1007/3-540-60178-3_83)

[24] Robert Harper. 2016. Practical Foundations for Programming Languages (second ed.). Cambridge University Press, Cambridge, United Kingdom. [doi:10.1017/CBO9781316576892](https://doi.org/10.1017/CBO9781316576892)

[25] Martin Hofmann. 1997. Syntax and Semantics of Dependent Types. In Extensional Constructs in Intensional Type Theory. Springer, London, Chapter 2, 13–54. [doi:10.1007/978-1-4471-0963-1\_2](https://doi.org/10.1007/978-1-4471-0963-1_2)

[26] Martin Hofmann. 1999. Linear Types and Non-Size-Increasing Polynomial Time Computation. In Proceedings of the 14th Annual IEEE Symposium on Logic in Computer Science (Trento, Italy) (LICS ’99). IEEE Computer Society, Los Alamitos, CA, USA, 464–473. [doi:10.1109/LICS.1999.782641](https://doi.org/10.1109/LICS.1999.782641)

[27] Naohiko Hoshino. 2007. Linear Realizability. In Computer Science Logic (CSL ’07) (Lausanne, Switzerland) (Lecture Notes in Computer Science, Vol. 4646). Springer, Berlin, Heidelberg, 420–434. [doi:10.1007/978-3-540-74915-8\_32](https://doi.org/10.1007/978-3-540-74915-8_32)

[28] Yulong Huang and Jeremy Yallop. 2024. Towards Quantitative Inductive Families. In Abstracts of the 30th International Conference on Types for Proofs and Programs (TYPES 2024) (Copenhagen, Denmark).

[29] Satoshi Kura, Marco Gaboardi, Taro Sekiyama, and Hiroshi Unno. 2026. A Category-Theoretic Framework for Dependent Effect Systems. In Programming Languages and Systems (ESOP ’26) (Turin, Italy) (Lecture Notes in Computer Science, Vol. 16501). Springer, Cham, 401–431. [doi:10.1007/978-3-032-22720-1\_15](https://doi.org/10.1007/978-3-032-22720-1_15)

[30] Per Martin-Löf. 1975. An Intuitionistic Theory of Types: Predicative Part. In Logic Colloquium ’73, H. E. Rose and J. C. Shepherdson (Eds.). Studies in Logic and the Foundations of Mathematics, Vol. 80. North-Holland, Amsterdam, 73–118. [doi:10.1016/S0049-237X(08)71945-1](https://doi.org/10.1016/S0049-237X%2808%2971945-1)

[31] Per Martin-Löf. 1982. Constructive Mathematics and Computer Programming. In Logic, Methodology and Philosophy of Science VI, L. Jonathan Cohen, Jerzy Łoś, Helmut Pfeiffer, and Klaus-Peter Podewski (Eds.). Studies in Logic and the Foundations of Mathematics, Vol. 104. North-Holland, Amsterdam, 153–175. [doi:10.1016/S0049-237X(09)70189-2](https://doi.org/10.1016/S0049-237X%2809%2970189-2)

[32] Per Martin-Löf. 1984. Intuitionistic Type Theory. Bibliopolis, Naples. Notes by Giovanni Sambin of a series of lectures given in Padua, June 1980.

[33] Conor McBride. 2016. I Got Plenty o’ Nuttin’. In A List of Successes That Can Change the World: Essays Dedicated to Philip Wadler on the Occasion of His 60th Birthday, Sam Lindley, Conor McBride, Phil Trinder, and Don Sannella (Eds.). Lecture Notes in Computer Science, Vol. 9600. Springer, Cham, 207–233. [doi:10.1007/978-3-319-30936-1\_12](https://doi.org/10.1007/978-3-319-30936-1_12)

[34] Paul-André Melliès. 2009. Categorical Semantics of Linear Logic. In Interactive Models of Computation and Program Behaviour. Panoramas et Synthèses, Vol. 27. Société Mathématique de France, Paris, 15–215.

[35] Benjamin Moon, Harley Eades III, and Dominic Orchard. 2021. Graded Modal Dependent Type Theory. In Programming Languages and Systems (ESOP ’21) (Virtual, Luxembourg) (Lecture Notes in Computer Science, Vol. 12648). Springer, Cham, 462–490. [doi:10.1007/978-3-030-72019-3\_17](https://doi.org/10.1007/978-3-030-72019-3_17)

[36] Georgi Nakov and Fredrik Nordvall Forsberg. 2022. Quantitative Polynomial Functors. In 27th International Conference on Types for Proofs and Programs (TYPES 2021) (Virtual, The Netherlands) (Leibniz International Proceedings in Informatics (LIPIcs), Vol. 239). Schloss Dagstuhl – Leibniz-Zentrum für Informatik, Dagstuhl, Germany, 10:1–10:22. [doi:10.4230/ LIPIcs.TYPES.2021.10](https://doi.org/10.4230/LIPIcs.TYPES.2021.10)

[37] Ulf Norell. 2007. Towards a Practical Programming Language Based on Dependent Type Theory. Ph. D. Dissertation. Chalmers University of Technology and Göteborg University, Göteborg, Sweden.

[38] Dominic Orchard, Vilem-Benjamin Liepelt, and Harley Eades III. 2019. Quantitative Program Reasoning with Graded Modal Types. Proceedings of the ACM on Programming Languages 3, ICFP, Article 110 (Aug. 2019), 30 pages. [doi:10. 1145/3341714](https://doi.org/10.1145/3341714)

[39] Pierre-Marie Pédrot. 2014. A Functional Functional Interpretation. In Proceedings of the Joint Meeting of the Twenty-Third EACSL Annual Conference on Computer Science Logic (CSL) and the Twenty-Ninth Annual ACM/IEEE Symposium on Logic in Computer Science (LICS) (Vienna, Austria) (CSL-LICS ’14). Association for Computing Machinery, New York,

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.

<!-- page 30 of 30 -->

29:30

Maximilian Doré

NY, USA, Article 77, 10 pages. [doi:10.1145/2603088.2603094](https://doi.org/10.1145/2603088.2603094)

[40] Pierre-Marie Pédrot. 2024. Dialectica the Ultimate. Presentation at Trends in Linear Logic and Applications (TLLA 2024). [https://www.xn--pdrot-bsa.fr/slides/tlla-07-24.pdf](https://www.xn--pdrot-bsa.fr/slides/tlla-07-24.pdf)

[41] Alex Reinking, Ningning Xie, Leonardo de Moura, and Daan Leijen. 2021. Perceus: Garbage Free Reference Counting with Reuse. In Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation (Virtual, Canada) (PLDI ’21). Association for Computing Machinery, New York, NY, USA, 96–111. [doi:10.1145/3453483.3454032](https://doi.org/10.1145/3453483.3454032)

[42] Victor Sannier and Patrick Baillot. 2026. Dependent Coeffects for Local Sensitivity Analysis. Proceedings of the ACM on Programming Languages 10, POPL, Article 28 (Jan. 2026), 27 pages. [doi:10.1145/3776670](https://doi.org/10.1145/3776670)

[43] The Univalent Foundations Program. 2013. Homotopy Type Theory: Univalent Foundations of Mathematics. Institute for Advanced Study, Princeton, NJ, USA. [https://homotopytypetheory.org/book](https://homotopytypetheory.org/book)

[44] Matthijs Vákár. 2015. A Categorical Semantics for Linear Logical Frameworks. In Foundations of Software Science and Computation Structures (FoSSaCS ’15) (London, United Kingdom) (Lecture Notes in Computer Science, Vol. 9034). Springer, Berlin, Heidelberg, 102–116. [doi:10.1007/978-3-662-46678-0\_7](https://doi.org/10.1007/978-3-662-46678-0_7)

[45] Andrea Vezzosi, Anders Mörtberg, and Andreas Abel. 2021. Cubical Agda: A Dependently Typed Programming Language with Univalence and Higher Inductive Types. Journal of Functional Programming 31 (2021), e8. [doi:10.1017/ S0956796821000034](https://doi.org/10.1017/S0956796821000034)

Received 2026-07-09; accepted 2026-10-05

Proc. ACM Program. Lang., Vol. 11, No. POPL, Article 29. Publication date: January 2027.