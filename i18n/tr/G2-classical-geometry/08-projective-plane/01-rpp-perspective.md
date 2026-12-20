---
title: Perspektif çizim
source: content/G2-classical-geometry/08-projective-plane/01-rpp-perspective.md
source_hash: "6863db64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ressam, düz bir zemine bir pencereden bakar. Zeminin her $X$ noktası, gözden $X$'e giden ışının pencereyi kestiği noktada çizilir. Bu kural, zeminin bir $\ell$ doğrusunu pencerenin bir doğrusuna dönüştürür. Gözden $\ell$ doğrusunun noktalarına giden ışınlar bir düzlemi doldurur ve bu düzlem pencereyi bir doğru boyunca keser.

Zeminin paralel iki doğrusu $\ell$ ve $m$, gözden geçen iki düzlem verir. Bu düzlemler, gözden geçen bir doğruda kesişir ve bu doğru $\ell$ ile $m$'ye paraleldir. Yataydır, bu yüzden pencereyi göz yüksekliğinde keser. Bu nokta çizilir ama zeminin hiçbir noktası ona karşılık gelmez. Bu nokta, $\ell$ doğrusuna paralel doğrular sınıfının kaçış noktasıdır. Bütün paralel doğru sınıflarının kaçış noktaları, @fig:rpp-opening içindeki resimde olduğu gibi, pencerenin tek bir doğrusu, yani ufuk üzerinde yer alır.

## Sonsuzdaki noktalar

Kaçış noktalarını düzlemin kendisine ekleriz. @sec:hax-incidence kısmından hatırlayın: bir düzlemin iki doğrusu, eşit olduklarında ya da ortak noktaları olmadığında paraleldir. @prop:hax-finite-affine-counts önermesinin ispatında gösterildiği gibi, bir afin düzlemde bu bağıntı bir denklik bağıntısıdır.

::: definition def:rpp-point-at-infinity (Sonsuzdaki nokta)
$A$ bir afin düzlem olsun. $A$'nın **sonsuzdaki nokta**sı (point at infinity), $A$'nın paralel doğrularından oluşan bir sınıftır. **Sonsuzdaki doğru** (line at infinity), sonsuzdaki bütün noktaların kümesidir. Genişletilmiş düzlem $\bar{A}$'nın noktaları, $A$'nın noktaları ve sonsuzdaki noktalardır. Doğruları ise sonsuzdaki doğru ve $A$'nın her $\ell$ doğrusu için, $\ell$ doğrusunun noktalarıyla $\ell$ doğrusunun sınıfının birleşiminden oluşan $\bar{\ell}$ kümesidir.
:::

Böylece $A$'nın her $\ell$ doğrusu yeni bir nokta, yani yönünü alır ve paralel doğrular aynı yeni noktayı alır. Önceden paralel olan $\bar{\ell}$ ve $\bar{m}$ doğruları artık sonsuzdaki ortak noktalarında kesişir. $A$'nın bir noktasında kesişen iki doğrunun yönleri farklıdır, bu yüzden yine tek bir noktada kesişirler. Her $\bar{\ell}$ doğrusu, sonsuzdaki doğruyu $\ell$ doğrusunun sınıfında keser. $\bar{A}$ içinde birbirinden farklı herhangi iki doğru tek bir noktada kesişir. Bunu @thm:rpp-affine-completion ile aksiyomlardan ispatlayacağız.

::: example ex:rpp-slope (Bir doğrunun sonsuzdaki noktası)
$\mathbb{R}^2$ içinde bir paralel doğrular sınıfı, bir $m$ eğimiyle ya da düşey yönle belirlenir. $y = 2x + 1$ ve $y = 2x - 3$ doğruları, eğimi $2$ olan sonsuzdaki noktayı paylaşır. $\mathbb{R}^2$ düzleminin sonsuzdaki doğrusunun her $m$ gerçek sayısı için bir noktası ve düşey doğrular için bir noktası daha vardır.
:::

## Orijinden geçen doğrular

Pencere, genişletilmiş düzlemin bir modelini verir. Gözü $\mathbb{R}^3$ uzayının $O$ orijinine koyun ve pencere, @fig:rpp-lines-through-origin içindeki resimde olduğu gibi, $z = 1$ düzlemi olsun. $\mathbb{R}^2$ düzleminin her $(x, y)$ noktası, pencerenin $(x, y, 1)$ noktasında durur ve $O$ ile $(x, y, 1)$ noktalarından geçen doğru onu belirler. Pencerenin $ax + by + c = 0$ doğrusu, $O$ noktasından geçen $ax + by + cz = 0$ düzleminde yer alır.

::: figure fig:rpp-lines-through-origin {fig=g2-rpp-lines-through-origin width=0.6}
$O$'dan geçen ve $z = 1$ düzlemini kesen doğrular, $P$ ve $Q$ gibi, o düzlemin noktalarıyla eşleşir. $O$, $P$ ve $Q$'dan geçen düzlem, $z = 1$ düzlemini $PQ$ doğrusunda keser. $O$'dan geçen, kesikli çizilmiş yatay doğru $z = 1$ düzlemini hiçbir yerde kesmez. Sonsuzdaki bir noktayı temsil eder.
:::

$O$'dan geçen ve $z = 0$ düzleminde yer alan doğrular pencereyi hiçbir yerde kesmez. $O$'dan geçen ve $(u, v, 0)$ yönündeki doğru, $au + bv = 0$ koşulunu sağlayan her $ax + by + cz = 0$ düzleminde yer alır. $z = 0$ dışındaki bu düzlemler pencereyi $(u, v)$ yönlü doğrularda keser. Böylece $O$'dan geçen ve $(u, v, 0)$ yönündeki yatay doğru, bu yönlü doğruların sonsuzdaki noktası gibi davranır. $z = 0$ düzlemi bütün yatay doğruları içerir ve sonsuzdaki doğru gibi davranır.

Kısacası $\mathbb{R}^2$ düzleminin genişletilmiş düzlemi, $\mathbb{R}^3$ içinde $O$'dan geçen doğruların kümesidir ve doğruları $O$'dan geçen düzlemlerdir. @sec:rpp-homogeneous bu modeli her cisim üzerinde kurar.

::: check chk:rpp-perspective
1. $\mathbb{R}^2$ içindeki $3x - y = 7$ doğrusu üzerinde hangi sonsuzdaki nokta yer alır? $y = mx + b$ biçimindeki hangi doğrular bu noktadan geçer?
2. $\mathbb{R}^3$ içinde $O$'dan geçen hangi doğru, $\mathbb{R}^2$ düzleminin $(2, -1)$ noktasına karşılık gelir? $O$'dan geçen hangi düzlem $x + y = 1$ doğrusuna karşılık gelir?
3. $O$'dan geçen doğrular modelinde, $\mathbb{R}^2$ düzleminin $x = 0$ ve $x = 1$ doğrularının ortak noktası hangisidir?
:::
