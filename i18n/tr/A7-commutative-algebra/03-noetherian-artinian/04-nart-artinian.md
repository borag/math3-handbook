---
title: "Artin halkaları"
source: content/A7-commutative-algebra/03-noetherian-artinian/04-nart-artinian.md
source_hash: "feb980d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A4 ilk Artin halkalarını buldu: sonlu halkalar ve $k[x]/(f)$ gibi, bir cisim üzerinde sonlu boyutlu cebirler (A4, @prop:noeth-artinian-examples). A4 ayrıca bir Artin tamlık bölgesinin cisim olduğunu ispatladı (A4, @prop:noeth-artinian-domain). Bu kısım, bir Artin halkasının spektrumunun kapalı noktalardan oluşan sonlu bir küme olduğunu gösterir.

::: proposition prop:nart-primes-maximal (Asallar maksimaldir)
Bir Artin halkasında her asal ideal maksimaldir. Demek ki sıfırdan farklı bir Artin halkasının boyutu $0$'dır.
:::

::: proof
$\mathfrak{p}$, $A$ Artin halkasının bir asalı olsun. $A/\mathfrak{p}$'nin idealleri, $A$'nın $\mathfrak{p}$'yi içeren idealleriyle eşleşir, dolayısıyla $A/\mathfrak{p}$ içindeki azalan zincirler durur. Böylece $A/\mathfrak{p}$ bir Artin tamlık bölgesidir, dolayısıyla A4, @prop:noeth-artinian-domain gereğince bir cisimdir ve $\mathfrak{p}$ maksimaldir. Asalların bir $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1$ zinciri, $\mathfrak{p}_0$'ı has bir idealin içinde bir maksimal ideal yapardı; bu olanaksızdır. Demek ki @def:prsp-krull-dimension gereğince $\dim A = 0$ olur.
:::

::: lean prop:nart-primes-maximal
:::

@exr:nart-primes-maximal, $A/\mathfrak{p}$ içindeki $(x) \supseteq (x^2) \supseteq \cdots$ zincirinden doğrudan bir ispat verir.

::: proposition prop:nart-finite-maximal (Sonlu sayıda maksimal ideal)
Bir Artin halkasının yalnızca sonlu sayıda maksimal ideali vardır.
:::

::: proof
$A$'nın maksimal ideallerinin bütün $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$ sonlu kesişimlerinin kümesini ele alalım. Minimal koşulu gereğince bu kümenin bir $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$ minimal elemanı vardır. Her $\mathfrak{m}$ maksimal ideali için $\mathfrak{m} \cap \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$ kesişimi kümenin içindedir ve daha küçük değildir, dolayısıyla $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$'ye eşittir. O zaman $\mathfrak{m} \supseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n \supseteq \mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n$ olur. $\mathfrak{m}$ asal olduğundan bir $\mathfrak{m}_i$'yi içerir ve o zaman $\mathfrak{m} = \mathfrak{m}_i$ olur.
:::

::: lean prop:nart-finite-maximal
:::

Her asal maksimal olduğundan, bir Artin halkasının Jacobson radikali, yani maksimal ideallerin kesişimi, bütün asalların kesişimidir. @thm:prsp-nilradical gereğince bu, nilradikaldir. A6 onun nilpotent olduğunu ispatladı (A6, @thm:jrad-artinian-nilpotent). Üç olguyu kaydediyoruz.

::: corollary cor:nart-artinian-radical (Bir Artin halkasının radikali)
$A$, maksimal idealleri $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ olan bir Artin halkası olsun. O zaman
$$ \operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r , $$ {#eq:nart-radical}
olur, bu ideal nilpotenttir ve bir $N \ge 1$ için $(\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_r)^N = 0$ olur.
:::

::: proof
İlk iki iddia yukarıda gösterildi. Üçüncüsü için $\operatorname{nil}(A)^N = 0$ olan bir $N$ alın ve $\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$ kapsamasını kullanın.
:::

::: lean cor:nart-artinian-radical
:::

Demek ki $\operatorname{Spec} A$ sonlu bir $\{\mathfrak{m}_1, \dots, \mathfrak{m}_r\}$ kümesidir. Her nokta kapalıdır, çünkü @eq:prsp-closure-point gereğince $V(\mathfrak{m}_i) = \{\mathfrak{m}_i\}$ olur. Noktaları kapalı olan sonlu bir kümenin her alt kümesi kapalıdır, dolayısıyla topoloji ayrıktır.

::: example ex:nart-spec-eight ($\mathbb{Q}$ üzerinde boyutu $8$ olan bir halka)
$f = x^3 (x - 1) (x^2 + 1)^2$ olmak üzere $A = \mathbb{Q}[x]/(f)$ olsun; bu, boyutu $8$ olan bir $\mathbb{Q}$-vektör uzayıdır. $A$'nın asalları, $\mathbb{Q}[x]$'in $f$'yi içeren asallarıyla eşleşir. Bunlar, $f$'nin indirgenemez çarpanlarının ürettiği $(x)$, $(x - 1)$ ve $(x^2 + 1)$ idealleridir. Kalan sınıfı cisimleri $\mathbb{Q}$, $\mathbb{Q}$ ve $\mathbb{Q}(i)$'dir. Nilradikal $(x (x - 1)(x^2 + 1))/(f)$'dir ve küpü $0$'dır, çünkü $f$'deki en büyük üs $3$'tür.
:::

@fig:nart-spec-artinian bu spektrumu çizer. Her noktanın üzerinde bir sayı, oradaki yerel halkanın uzunluğu durur; bunu @sec:nart-structure ve @sec:nart-local açıklar. $f$'nin $3$, $1$, $2$ üsleri bu uzunluklar olarak geri gelir. Spektrum kendi başına bunları görmez: $\mathbb{Q}[x]/(x (x - 1)(x^2 + 1))$ için, yani üç cismin bir çarpımı için, aynıdır.

::: figure fig:nart-spec-artinian {fig=a7-nart-spec-artinian width=0.9}
$\mathbb{Q}[x]/(x^3 (x - 1)(x^2 + 1)^2)$'nin spektrumu: üç kapalı nokta. Bir noktanın üzerindeki yığında, oradaki yerel halkanın uzunluğu kadar nokta vardır. $(x^2 + 1)$'deki daha büyük nokta, derecesi $2$ olan $\mathbb{Q}(i)$ kalan sınıfı cismini işaretler.
:::

Boyutun $0$ olması tek başına bir halkayı Artin halkası yapmaz. @sec:nart-opening kısmındaki $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ halkasının yalnız bir asalı, $(x_1, x_2, \dots)$ vardır, dolayısıyla boyutu $0$'dır. Nilradikali nilpotent değildir (@sec:nart-noetherian) ve @cor:nart-artinian-radical onun Artin halkası olmadığını bir kez daha gösterir. Eksik olan, Noether koşuludur.

::: check chk:nart-artinian
1. $\mathbb{Z}/360$'ın maksimal ideallerini ve nilradikalini, ayrıca $\operatorname{nil}^N = 0$ olan en küçük $N$'yi bulun.
2. @prop:nart-primes-maximal gereğince $\mathbb{Z}$ neden Artin halkası değildir?
3. $\mathbb{F}_2[x]/(x^4 - 1)$'in spektrumunu bulun.
:::
