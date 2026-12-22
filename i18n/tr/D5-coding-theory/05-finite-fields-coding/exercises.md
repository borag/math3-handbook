---
title: "Alıştırmalar"
source: content/D5-coding-theory/05-finite-fields-coding/exercises.md
source_hash: "2f809803"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ffc-log-f8 {level=1}
$\mathbb{F}_8$'de $g^3 = g + 1$ olsun. Sıfırdan farklı her elemanın logaritmasını bir tabloya yazın. Tabloyu kullanarak $(g^2 + 1)(g^2 + g)$'yi ve $g + 1$'in tersini bulun.
:::

::: exercise exr:ffc-cosets-nine {level=1}
2'nin 9 modülündeki siklotomik yan kümelerini ve $x^9 - 1$'in $\mathbb{F}_2$ üzerinde çarpanlara ayrılışını bulun. $x^9 - 1$'in doğrusal çarpanlara parçalandığı en küçük cisim hangisidir?
:::

::: exercise exr:ffc-trace-f4 {level=1}
$\mathbb{F}_4$'ün her elemanının ve, @exr:ffc-log-f8 alıştırmasının gösterimiyle, $\mathbb{F}_8$'in her elemanının $\mathbb{F}_2$ üzerindeki izini bulun.
:::

::: exercise exr:ffc-primitive-three {level=1}
$\mathbb{F}_3$ üzerinde derecesi 2 olan bütün ilkel polinomları @alg:ffc-primitive-test ile bulun.
:::

::: exercise exr:ffc-primitive-mersenne {level=2}
$2^m - 1$ asal olsun. $\mathbb{F}_2$ üzerinde derecesi $m$ olan her indirgenemez polinomun ilkel olduğunu ispatlayın. $m$'nin asal olmasının yetmediğini, $m = 11$ için iki polinom sayısını karşılaştırarak gösterin.
:::

::: exercise exr:ffc-coset-count {level=2}
$\gcd(n, q) = 1$ olsun. $q$'nun $n$ modülündeki siklotomik yan kümelerinin sayısının, $n$'yi bölen bütün $d$'ler üzerinden $\varphi(d)/e_d$'nin toplamı olduğunu ispatlayın. Burada $e_d$, $q$'nun $d$ modülündeki mertebesidir. $x^{63} - 1$'in $\mathbb{F}_2$ üzerinde kaç indirgenemez çarpanı vardır?
:::

::: exercise exr:ffc-trace-kernel {level=2}
$\operatorname{Tr}$, $\mathbb{F}_{q^m}$'den $\mathbb{F}_q$'ya iz olsun. $\operatorname{Tr}(a) = 0$'ın, ancak ve ancak bir $b \in \mathbb{F}_{q^m}$ için $a = b^q - b$ ise sağlandığını ispatlayın. Buradan, $x^2 + x + c$'nin $\mathbb{F}_{2^m}$'de ancak ve ancak $c$'nin $\mathbb{F}_2$ üzerindeki izi 0 ise bir kökü olduğu sonucunu çıkarın.
:::

::: exercise exr:ffc-reciprocal {level=2}
$f$, $\mathbb{F}_q$ üzerinde derecesi $m \ge 1$ olan ve $f(0) \ne 0$ olan monik bir polinom olsun. $f^{*} = x^m f(1/x)/f(0)$'ın ancak ve ancak $f$ ilkelse ilkel olduğunu ispatlayın. @eq:ffc-recurrence bağıntısındaki $u$ dizisi geriye doğru okunduğunda hangi indirgeme bağıntısını sağlar? $m \ge 3$ için $\mathbb{F}_2$ üzerinde derecesi $m$ olan ilkel polinomların sayısının bir çift sayı olduğunu ispatlayın.
:::

::: exercise exr:ffc-fourier-product {level=2}
$U$ ve $V$, $F^n$'deki $u$ ve $v$'nin dönüşümleri olsun. Harfleri $u_i v_i$ olan kelimenin dönüşümünün bileşenlerinin $\frac{1}{n} \sum_{k=0}^{n-1} U_k V_{j-k}$ olduğunu ispatlayın. $V$'nin dönüşümü nedir?
:::

::: exercise exr:ffc-m-sequence {level=2}
$f$, $\mathbb{F}_2$ üzerinde derecesi $m$ olan ilkel bir polinom olsun ve $u$ dizisi @eq:ffc-recurrence bağıntısını sağlasın ve 0 olmasın. Uzunluğu $2^m - 1$ olan bir periyotta 1 harfinin $2^{m-1}$ kez geçtiğini ispatlayın.
:::

::: exercise exr:ffc-repeated-roots {level=3}
$q$, $p$ asalının bir kuvveti olsun ve $p$, $n'$'yü bölmemek üzere $n = p^a n'$ olsun. $x^n - 1$'in $\mathbb{F}_q$ üzerinde çarpanlara ayrılışını ve monik bölenlerinin sayısını bulun. Sonucu $n = 14$ ve $q = 2$'ye uygulayın.
:::

::: exercise exr:ffc-dual-power-basis {level=3}
$\alpha \in \mathbb{F}_{q^m}$'nin $\mathbb{F}_q$ üzerindeki minimal polinomu, derecesi $m$ olan $f$ olsun ve $f(x)/(x - \alpha) = b_0 + b_1 x + \dots + b_{m-1} x^{m-1}$ olsun. $1, \alpha, \dots, \alpha^{m-1}$'in ize göre dual tabanının $b_i/f'(\alpha)$ elemanlarından oluştuğunu ispatlayın. Bunu $\mathbb{F}_4$ için kontrol edin.
:::

::: exercise exr:ffc-idempotents {level=3}
$n$ tek sayı olsun. $v * v = v$ olan $v \in \mathbb{F}_2^n$ kelimelerinin sayısının, $s$, 2'nin $n$ modülündeki siklotomik yan kümelerinin sayısı olmak üzere, $2^s$ olduğunu ispatlayın. Bu kelimeleri $n = 7$ için bulun.
:::

::: exercise exr:ffc-zech-large {level=4 source=lidl1997}
$q = 2^m$ için $g$, $\mathbb{F}_q^\times$'i üretsin ve $q - 1$ modülünde $i \ne 0$ olsun.

1. $Z(Z(i)) = i$, $Z(2i) = 2Z(i)$ ve $Z(-i) = Z(i) - i$ olduğunu ispatlayın.
2. $q = 32$ ve $g^5 = g^2 + 1$ olsun. $Z(1) = 18$ olduğunu ve bu bir tek değerin bütün tabloyu belirlemeye yettiğini gösterin. $Z(3)$'ü bulun.
3. Üç kural $i \ne 0$ kalanlarını sınıflarda birleştirir ve her sınıf için bir değer yeter. $q = 64$, $256$ ve $2^{11}$ için sınıfları programla sayın.
:::

::: exercise exr:ffc-degree-eight {level=2 compute=true}
$\mathbb{F}_2$ üzerinde derecesi 8 olan 30 indirgenemez polinomu, her birinin modülünde $x$'in mertebesiyle birlikte listeleyin. Hangi mertebeler, kaçar kez geçer?
:::

::: exercise exr:ffc-lean-pow-card {level=2 lean=true}
Mathlib ile Lean 4'te, $q$ elemanlı bir sonlu cismin her $a$ elemanının $a^q = a$ eşitliğini sağladığını ispatlayın. `FiniteField.pow_card`'ı kullanın. Sonra bunu, $a = 0$ için ayrı bir durumla, `FiniteField.pow_card_sub_one_eq_one`'dan yeniden ispatlayın.
:::
