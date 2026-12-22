---
title: Faktörler ve faktörizasyonlar
source: content/D3-graph-theory/03-factors/01-fctr-factors.md
source_hash: "e580a516"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mükemmel eşleme, her köşenin derecesinin 1 olduğu bir kapsayan alt çizgedir. Bu kısım, derecesi sabit olan kapsayan alt çizgelere ad verir ve bir çizgeyi bunlara ayırmanın yollarını anlatır.

## Faktörler

::: definition def:fctr-factor (Faktör)
$G$ çizgesinin bir **faktör**ü (factor), $G$'nin kapsayan bir alt çizgesidir, yani $V(H) = V(G)$ olan bir $H$ alt çizgesidir.
:::

::: lean def:fctr-factor
:::

Bir faktör ayrıt kümesiyle belirlenir ve ikisini çoğu zaman aynı sayarız.

::: definition def:fctr-k-factor ($k$-faktör)
$k \ge 0$ olsun. $G$'nin bir **k-faktör**ü (k-factor), $G$'nin her köşesinin derecesinin $k$ olduğu bir faktörüdür.
:::

::: lean def:fctr-k-factor
:::

Bir 1-faktörün ayrıtları bir mükemmel eşleme oluşturur ve her mükemmel eşleme bir 1-faktörün ayrıt kümesidir. Bir 2-faktör, birlikte bütün köşelerden geçen ayrık döngülerin bir kümesidir. Hamilton döngüsü, yalnızca bir döngüden oluşan bir 2-faktördür. $n$ köşeli bir çizgenin bir $k$-faktörünün $kn/2$ ayrıtı vardır, bu yüzden $kn$ çifttir. Özellikle köşe sayısı tek sayı olan bir çizgenin 1-faktörü yoktur.

::: definition def:fctr-factorization (Faktörizasyon)
$G$'nin bir *faktörizasyonu*, ayrıt kümeleri $E(G)$'yi bölüntüleyen, $G$'nin faktörlerinden oluşan bir kümedir. 1-faktörlerden oluşan bir faktörizasyona **1-faktörizasyon** (1-factorization), 2-faktörlerden oluşan bir faktörizasyona **2-faktörizasyon** (2-factorization) denir. Bir çizgenin 1-faktörizasyonu ya da 2-faktörizasyonu varsa çizgeye sırasıyla *1-faktörize edilebilir* ya da *2-faktörize edilebilir* denir.
:::

::: lean def:fctr-factorization
:::

Bir $k$-faktörizasyonu olan çizge düzenlidir ve derecesi $k$'nin katıdır. $r$-düzenli bir çizgenin 1-faktörizasyonu, $r$ renkli bir ayrıt boyamayla aynı şeydir: her renk sınıfı bir mükemmel eşlemedir. Bu yüzden $r$-düzenli bir $G$ çizgesi ancak ve ancak $\chi'(G) = r$ ise 1-faktörize edilebilir. Bölüm 6 ayrıt boyamaları bu açıdan inceler.

## Tam çizgeler ve iki parçalı çizgeler

@fig:fctr-opening içindeki turnuva, $K_6$'nın bir 1-faktörizasyonudur. Aynı yapı bütün çift mertebeli tam çizgeler için işe yarar.

::: theorem thm:fctr-complete-one-factorization (Çift mertebeli tam çizgeler) {lean="none: Mathlib has no 1-factorizations; the explicit construction is long"}
Her $n \ge 1$ için $K_{2n}$ tam çizgesinin bir 1-faktörizasyonu vardır.
:::

::: proof
@prop:col-round-robin, $K_{2n}$ için $2n - 1$ renkli bir ayrıt boyama verir. Her renk sınıfı bir eşlemedir, bu yüzden en çok $n$ ayrıtı vardır. $2n - 1$ sınıfta $n(2n - 1)$ ayrıt vardır, bu yüzden her sınıfın tam olarak $n$ ayrıtı vardır ve her sınıf bir mükemmel eşlemedir.

Boyamayı açık biçimde yazalım. $\infty$ ve $0, 1, \dots, 2n - 2$ köşelerini alın ve aritmetiği $2n - 1$ modülünde yapın. $i = 0, \dots, 2n - 2$ için $F_i$ faktörünün ayrıtları $\infty i$ ayrıtı ve $j = 1, \dots, n - 1$ için $\{i - j, i + j\}$ ayrıtlarıdır. $a, b \ne \infty$ olan bir $ab$ ayrıtı, $a + b \equiv 2i$ olduğunda $F_i$ içindedir. $2n - 1$ tek sayı olduğu için 2'nin $2n - 1$ modülünde tersi vardır, dolayısıyla böyle tek bir $i$ vardır. $\infty a$ ayrıtı yalnızca $F_a$ içindedir.
:::

Sıradaki teoremin ispatı bir seferde bir mükemmel eşlemeyi çıkarır.

::: theorem thm:fctr-regular-bipartite (Kőnig) {lean="none: Mathlib has Hall's theorem, but the induction on k that removes one perfect matching at a time is long"}
$k \ge 1$ olsun. Her $k$-düzenli iki parçalı çizgenin bir 1-faktörizasyonu vardır.
:::

::: proof
$k$ üzerinden tümevarım. @cor:match-regular gereğince $G$ çizgesinin bir $M$ mükemmel eşlemesi vardır. O zaman $G - M$, $(k - 1)$-düzenli bir iki parçalı çizgedir. $k = 1$ için hiç ayrıtı yoktur ve faktörizasyon $\{M\}$'dir. $k \ge 2$ için tümevarımla bir 1-faktörizasyonu vardır ve $M$ onu tamamlar.
:::

@cor:match-regular sonucunun ispatı ayrıtları sayar ve çizgenin basit olduğunu kullanmaz. Bu yüzden teorem iki parçalı çoklu çizgeler için de geçerlidir.

İki parçalı olmayan bir düzenli çizge, bir 1-faktörü olsa bile 1-faktörize edilebilir olmayabilir. @fig:fctr-every-edge içindeki Petersen çizgesi kübiktir ve bir mükemmel eşlemesi vardır, ama 1-faktörizasyonu yoktur. Bölüm 6 bunu ayrıt boyamalarla ispatlar. @sec:fctr-petersen kısmında bir köprü daha basit bir engel verir.

::: check chk:fctr-factors
1. @fig:fctr-opening içindeki turlardan $5\,2$ ayrıtını içereni yazın.
2. $k \ge 1$ olmak üzere, $G$ parçaları $X$ ve $Y$ olan $k$-düzenli bir iki parçalı çizge olsun. $\lvert X \rvert = \lvert Y \rvert$ olduğunu gösterin.
3. $n$ köşeli $r$-düzenli bir çizgenin 1-faktörü hangi $n$ ve $r$ değerleri için olabilir?
:::
