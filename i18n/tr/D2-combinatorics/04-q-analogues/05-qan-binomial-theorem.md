---
title: q-binom teoremi
source: content/D2-combinatorics/04-q-analogues/05-qan-binomial-theorem.md
source_hash: "d7345dbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Binom teoremi, $n$ tane eşit çarpanın çarpımı olan $(1 + x)^n$ ifadesini açar. Onun $q$-analogu çarpanları değiştirir: $i$. çarpan $1 + q^i x$ olur. Bu kısım yeni çarpımı iki yolla açar ve çarpan sayısının sonsuza kadar büyümesine izin verir.

## Cauchy çarpımı

$(1 + x)(1 + qx)$ ve $(1 + x)(1 + qx)(1 + q^2 x)$ çarpımlarını açın:
$$ 1 + (1 + q) x + q x^2 , \qquad 1 + (1 + q + q^2) x + (q + q^2 + q^3) x^2 + q^3 x^3 . $$
$q + q^2 + q^3$ katsayısı $q \binom{3}{2}_q$'dur ve $q^3 = q^3 \binom{3}{3}_q$ olur. Örüntü her $n$ için geçerlidir.

::: theorem thm:qan-q-binomial-theorem (q-binom teoremi)
Her $n \ge 0$ için şu eşitlik geçerlidir:
$$ \prod_{i=0}^{n-1} (1 + q^i x) = \sum_{k=0}^{n} q^{\binom{k}{2}} \binom{n}{k}_q x^k . $$ {#eq:qan-q-binomial}
:::

::: lean thm:qan-q-binomial-theorem
:::

Bu özdeşliğe **q-binom teoremi** (q-binomial theorem) denir. $q = 1$ için bu, $(1 + x)^n = \sum_k \binom{n}{k} x^k$ binom teoremidir (@prop:bin-expansion). İki ispat veriyoruz: biri bir $q$-Pascal kuralını kullanan tümevarım ispatı, öbürü bölüntüleri sayan bir ispat.

::: proof
Birinci ispat $n$ üzerinden tümevarımla yapılır. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun ve @eq:qan-q-binomial eşitliğinin sol tarafına $P_n(x)$ deyin. O zaman $P_n(x) = P_{n-1}(x) \, (1 + q^{n-1} x)$ olur. Dolayısıyla $P_n(x)$ içinde $x^k$'nin katsayısı, $P_{n-1}(x)$ içinde $x^k$'nin katsayısı ile $x^{k-1}$'in katsayısının $q^{n-1}$ katının toplamıdır. Tümevarım hipotezine göre bu katsayı şudur:
$$ q^{\binom{k}{2}} \binom{n-1}{k}_q + q^{n-1} q^{\binom{k-1}{2}} \binom{n-1}{k-1}_q = q^{\binom{k}{2}} \Bigl( \binom{n-1}{k}_q + q^{n-k} \binom{n-1}{k-1}_q \Bigr) , $$
çünkü $\binom{k}{2} - \binom{k-1}{2} = k - 1$'dir. Parantezin içi, ikinci $q$-Pascal kuralı @eq:qan-pascal-2 gereğince $\binom{n}{k}_q$'dur.
:::

::: proof
İkinci ispat sayarak yapılır. Çarpımı açmak için her $1 + q^i x$ çarpanından ya 1 terimini ya da $q^i x$ terimini seçin. $S \subseteq \{0, 1, \dots, n - 1\}$, $q^i x$ seçtiğiniz $i$ değerlerinin kümesi olsun. Bu seçim $q^{\sum S} x^{|S|}$ terimini verir. Burada $\sum S$, $S$'nin elemanlarının toplamıdır. Yani $x^k$'nin katsayısı, $0$'dan $n - 1$'e kadar $k$ farklı sayıdan oluşan $S = \{s_1 < s_2 < \dots < s_k\}$ kümeleri üzerinden alınan şu toplamdır:
$$ \sum_{S} q^{\sum S} , $$
$\mu_i = s_i - (i - 1)$ koyun. $s_{i+1} \ge s_i + 1$ olduğundan bu sayılar $0 \le \mu_1 \le \mu_2 \le \dots \le \mu_k \le n - k$ eşitsizliklerini sağlar. Tersten okununca bunlar $k \times (n - k)$ kutusuna sığan bir bölüntü oluşturur ve böyle her bölüntü, $s_i = \mu_i + i - 1$ ile tek bir $S$'den gelir. $s_i$ sayılarının toplamı $|\mu| + (0 + 1 + \dots + (k - 1)) = |\mu| + \binom{k}{2}$'dir. Yani $x^k$'nin katsayısı, kutudaki bölüntüler üzerinden alınan $q^{|\mu|}$ toplamının $q^{\binom{k}{2}}$ katıdır. Bu toplam da @thm:qan-partitions-in-box gereğince $\binom{n}{k}_q$'dur.
:::

İkinci ispat, parçaları birbirinden farklı olan bölüntüler hakkında bir önermedir. $k$ farklı sayıdan oluşan bir $S$ kümesi, parçalarından biri 0 olabilen, $k$ parçalı ve parçaları birbirinden farklı bir bölüntüdür. Ondan $0, 1, \dots, k - 1$ merdivenini çıkarınca en çok $k$ parçalı bir bölüntü kalır. Aynı merdiveni, parçaları birbirinden farklı olan bölüntülerin sayısının üreteç fonksiyonunun @eq:gf-distinct-product çarpımı olduğunu gösteren ispatta görmüştünüz.

@eq:qan-q-binomial çarpımının, çarpanların tersleri için ikinci bir sonlu biçimi vardır.

::: proposition prop:qan-negative-q-binomial (Ters çarpım) {lean="none: infinite power series identity in two variables, long"}
Her $n \ge 1$ için, katsayıları $q$ cinsinden polinomlar olan, $x$ cinsinden formal kuvvet serileri olarak şu eşitlik geçerlidir:
$$ \prod_{i=0}^{n-1} \frac{1}{1 - q^i x} = \sum_{k \ge 0} \binom{n + k - 1}{k}_q x^k . $$ {#eq:qan-inverse-product}
:::

::: proof
Her çarpanı $\sum_{m \ge 0} q^{im} x^m$ olarak açın. Çarpımın bir terimi, $0$'dan $n - 1$'e kadar her $i$ için bir $m_i \ge 0$ sayısı seçer ve $q^{\sum_i i m_i} x^{\sum_i m_i}$ terimini verir. Bu seçimi, $i$'nin $m_i$ kopyasını içeren çoklu küme olarak okuyun: $k = \sum_i m_i$ ve $\sum_j s_j = \sum_i i m_i$ olmak üzere $0 \le s_1 \le \dots \le s_k \le n - 1$ dizisi. Tersten okununca bu, $k \times (n - 1)$ kutusuna sığan bir bölüntüdür. Yani $x^k$'nin katsayısı, @thm:qan-partitions-in-box gereğince $\binom{k + n - 1}{k}_q$'dur.
:::

$q = 1$ için bu, çoklu kümeleri sayan, D1 Bölüm 7'deki $(1 - x)^{-n} = \sum_k \binom{n + k - 1}{k} x^k$ serisidir.

## Euler'in sonsuz çarpımları

@eq:qan-q-binomial ve @eq:qan-inverse-product içinde $n$'nin büyümesine izin verin. Katsayıları $q$ cinsinden formal kuvvet serileri olan, $x$ cinsinden formal kuvvet serileriyle çalışırız ve limit, D1 Bölüm 7'deki gibi katsayı katsayı alınır. Şu gösterimi kullanın:
$$ (q)_k = (1 - q)(1 - q^2) \cdots (1 - q^k) , $$
burada $(q)_0 = 1$'dir. Bu, @eq:qan-box-limit eşitliğinin paydasıdır.

::: theorem thm:qan-euler-infinite (Euler'in iki çarpımı) {lean="none: infinite products in two variables, long"}
$x$ ve $q$ cinsinden formal kuvvet serileri olarak şu eşitlikler geçerlidir:
$$ \prod_{i \ge 0} (1 + q^i x) = \sum_{k \ge 0} \frac{q^{\binom{k}{2}}}{(q)_k} \, x^k , $$ {#eq:qan-euler-distinct}
$$ \prod_{i \ge 0} \frac{1}{1 - q^i x} = \sum_{k \ge 0} \frac{1}{(q)_k} \, x^k . $$ {#eq:qan-euler-all}
:::

::: proof
$k$ ve $m$ sabit olsun. $i < n$ için $1 + q^i x$ çarpanlarının çarpımında $x^k q^m$'nin katsayısı, $n$'den küçük $k$ sayıdan oluşan ve toplamı $m$ olan $S$ kümelerini sayar. Toplamı $m$ olan bir kümenin bütün elemanları en çok $m$'dir, bu yüzden bu sayı $n > m$ olduktan sonra değişmez. Dolayısıyla @eq:qan-euler-distinct içindeki sonsuz çarpım tanımlıdır ve $x^k$'nin katsayısı, @eq:qan-q-binomial içindeki $q^{\binom{k}{2}} \binom{n}{k}_q$ katsayısının limitidir. $a = k$ ve $b = n - k$ ile @eq:qan-box-limit gereğince bu limit $q^{\binom{k}{2}}/(q)_k$'dir.

@eq:qan-euler-all için, sonlu çarpımda $x^k q^m$'nin katsayısı, $n$'den küçük $k$ sayıdan oluşan ve toplamı $m$ olan çoklu kümeleri sayar ve bu sayı yine $n > m$ olduktan sonra değişmez. @eq:qan-inverse-product içinde $x^k$'nin katsayısı $\binom{n + k - 1}{k}_q$'dur ve $a = k$, $b = n - 1$ ile @eq:qan-box-limit limiti $1/(q)_k$ olarak verir.
:::

Her iki ispat da sağ tarafı bölüntüler olarak okur. @eq:qan-euler-all içinde $x^k q^m$'nin katsayısı, $m$'nin en çok $k$ parçalı bölüntülerinin sayısıdır; parçalar, $k$ sayıdan oluşan bir çoklu kümenin sıfırdan farklı elemanlarıdır. @eq:qan-euler-distinct içinde bu katsayı, toplamı $m$ olan ve $\ge 0$ olan $k$ farklı sayıdan oluşan kümelerin sayısıdır.

Euler'in çarpımları, D1 Bölüm 7'deki üreteç fonksiyonları özel durum olarak içerir. @eq:qan-euler-distinct içinde $x = q$ koyun. Sol taraf, parçaları birbirinden farklı olan bölüntülerin @eq:gf-distinct-product üreteç fonksiyonu olan $\prod_{i \ge 1} (1 + q^i)$ olur ve $\binom{k}{2} + k = \binom{k+1}{2}$ olduğundan şunu buluruz:
$$ \prod_{i \ge 1} (1 + q^i) = \sum_{k \ge 0} \frac{q^{\binom{k+1}{2}}}{(1 - q)(1 - q^2) \cdots (1 - q^k)} . $$ {#eq:qan-distinct-by-parts}
$k$ indisli terim, tam $k$ parçalı ve parçaları birbirinden farklı olan bölüntüleri sayar: $\binom{k+1}{2}$ hücreli $k, k - 1, \dots, 1$ merdivenini çıkarın, en çok $k$ parçalı bir bölüntü kalır. Aynı biçimde @eq:qan-euler-all içinde $x = q$ koymak şunu verir:
$$ \prod_{i \ge 1} \frac{1}{1 - q^i} = \sum_{k \ge 0} \frac{q^k}{(1 - q)(1 - q^2) \cdots (1 - q^k)} , $$ {#eq:qan-all-by-parts}
yani Euler'in @eq:gf-euler-product çarpımının parça sayısına göre ayrılmış hâli. Bu iki yerine koyma geçerlidir, çünkü $x^k$ terimi $q^k$ olur ve $q$'nun her kuvvetine yalnızca sonlu sayıda terim katkı yapar. Bölüm 5 bu türden özdeşliklerle ve Euler'in beşgen sayı teoremiyle devam eder.

::: check chk:qan-binomial-theorem
1. $(1 + x)(1 + qx)(1 + q^2 x)(1 + q^3 x)$ çarpımını açın ve katsayıları @eq:qan-q-binomial ile karşılaştırın.
2. Birinci maddedeki çarpımda $q^4 x^2$ terimlerini hangi $S$ kümeleri verir?
3. @eq:qan-euler-all eşitliğinin iki tarafında $x^2 q^3$'ün katsayısını bulun.
:::
