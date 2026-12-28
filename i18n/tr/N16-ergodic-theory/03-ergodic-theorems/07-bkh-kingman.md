---
title: "Alt toplamsal diziler"
source: content/N16-ergodic-theory/03-ergodic-theorems/07-bkh-kingman.md
source_hash: "8637b4b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matris çarpımının normunun logaritması en çok normların logaritmalarının toplamıdır. Bir yörünge boyunca birçok nicelik bu türdendir ve bunların da ortalamaları vardır.

## Fekete lemması

::: definition def:bkh-subadditive (Alt toplamsal dizi)
Sayılardan oluşan bir **alt toplamsal dizi** (subadditive sequence), $[-\infty, \infty)$ içinde, bütün $m, n \ge 1$ için $a_{m+n} \le a_m + a_n$ olan bir $a_1, a_2, \dots$ dizisidir. Bir sistem üzerinde fonksiyonlardan oluşan alt toplamsal bir dizi, şu koşulu sağlayan ölçülebilir $g_1, g_2, \dots : X \to [-\infty, \infty)$ fonksiyonlarının bir dizisidir:
$$ g_{m+n} \le g_m + g_n \circ T^m \quad \text{hemen her yerde, şunların her biri için: } m, n \ge 1 . $$ {#eq:bkh-subadditive}
:::

$g_n = S_n f$ ise @eq:bkh-cocycle gereğince @eq:bkh-subadditive eşitlikle sağlanır.

::: lemma lem:bkh-fekete (Fekete lemması)
$(a_n)$ alt toplamsal ise $\frac{a_n}{n}$, bir sayı ya da $-\infty$ olan $\inf_{k \ge 1} \frac{a_k}{k}$'ye gider.
:::

::: proof
$k \ge 1$ olsun. $1 \le r \le k$ olmak üzere $n = qk + r$ yazın. O zaman $a_n \le q a_k + a_r$ olur. Önce bütün $a_r$'lerin sonlu olduğunu varsayalım. $n \to \infty$ için $\frac qn \to \frac1k$ olur ve $a_r$ yalnızca $k$ değer alır. Demek ki her $k$ için $\limsup_n \frac{a_n}{n} \le \frac{a_k}{k}$ ve buradan $\limsup_n \frac{a_n}{n} \le \inf_k \frac{a_k}{k} \le \liminf_n \frac{a_n}{n}$ olur. Bir $j$ için $a_j = -\infty$ ise bütün $n > j$ için $a_n \le a_j + a_{n-j} = -\infty$ olur ve iki taraf da $-\infty$'dur.
:::

## Kingman'ın teoremi

::: theorem thm:bkh-kingman (Alt toplamsal ergodik teorem)
$(g_n)$, bir sistem üzerinde fonksiyonlardan oluşan alt toplamsal bir dizi olsun ve $g_1^+ = \max(g_1, 0)$ integrallenebilir olsun. O zaman $g \circ T = g$ ve $g^+ \in L^1(\mu)$ olan öyle bir $g : X \to [-\infty, \infty)$ fonksiyonu vardır ki
$$ \frac{g_n}{n} \to g \quad \text{hemen her yerde} , \qquad \int g \, d\mu = \lim_{n \to \infty} \frac1n \int g_n \, d\mu = \inf_{n \ge 1} \frac1n \int g_n \, d\mu . $$ {#eq:bkh-kingman}
@eq:bkh-kingman içindeki ortak $\gamma$ değeri $-\infty$ olabilir. $\gamma > -\infty$ ise $L^1$ içinde de $\frac{g_n}{n} \to g$ olur. Sistem ergodik ise hemen her yerde $g = \gamma$'dır.
:::

Bu, Kingman'ın **alt toplamsal ergodik teorem**idir (subadditive ergodic theorem). İspat Steele'i izler [@steele1989]. Düşünce, uzun bir yörüngeyi, üzerinde $g_l$'nin hemen hemen alt limitinin izin verdiği kadar küçük olduğu parçalara kesmektir.

::: proof
*$g_n \le 0$ durumuna indirgeme.* @eq:bkh-subadditive gereğince $g_n \le S_n g_1 \le S_n g_1^+$'dır. Demek ki $g_n^+$ integrallenebilirdir ve $[-\infty, \infty)$ içindeki $a_n = \int g_n \, d\mu$ sayıları alt toplamsaldır. @lem:bkh-fekete gereğince $\frac{a_n}{n} \to \gamma = \inf_n \frac{a_n}{n}$ olur. $g_n' = g_n - S_n g_1^+$ olsun. Bu dizi alt toplamsaldır ve hemen her yerde $g_n' \le 0$'dır. Bir sıfır ölçülü küme üzerinde yapılan bir değişiklik her yerde $g_n' \le 0$ verir. @thm:bkh-birkhoff gereğince $\frac1n S_n g_1^+$ hemen her yerde ve $L^1$ içinde, integrali $\int g_1^+ \, d\mu$ olan integrallenebilir değişmez bir fonksiyona yakınsar. Demek ki $(g_n')$ için teorem, $(g_n)$ için teoremi verir. Bundan sonra bütün $n$ için $g_n \le 0$ olsun.

*Alt limit değişmezdir.* $g = \liminf_n \frac{g_n}{n} \in [-\infty, 0]$ olsun. $g_1 \le 0$ olduğundan, $g_{n+1} \le g_1 + g_n \circ T$ eşitsizliğinden hemen her yerde $g \le g \circ T$ elde ederiz. Her rasyonel $r$ için $\{ g > r \}$ kümesi, bir sıfır ölçülü küme farkıyla $T^{-1} \{ g > r \}$ içindedir. İkisinin ölçüsü aynıdır, dolayısıyla bir sıfır ölçülü küme farkıyla çakışırlar ve hemen her yerde $g \circ T = g$ olur. @lem:bkh-invariant ispatındaki gibi $g$'yi bir sıfır ölçülü küme üzerinde, her yerde $g \circ T = g$ olacak biçimde değiştirebiliriz.

*Üst limit.* $\varepsilon > 0$ ve $K > 0$ sayılarını sabit tutalım ve $\bar g = \max(g, -K)$ olsun. $L \ge 1$ için şu kümeyi alalım:
$$ B = B_L = \big\{ x : g_l(x) > l \, (\bar g(x) + \varepsilon) \ \text{ şunlar için: } 1 \le l \le L \big\} . $$
$B_L$ kümeleri $L$ büyüdükçe azalır. Kesişimleri bir sıfır ölçülü kümedir, çünkü hemen her yerde $\bar g + \varepsilon > \liminf_l \frac{g_l}{l}$'dir.

Bir $T^kx$'in @eq:bkh-subadditive eşitsizliklerinden birini bozduğu $x$ noktaları bir sıfır ölçülü küme oluşturur. Bunun dışındaki $x$ ve $n > L$ için $\{0, 1, \dots, n - 1\}$ kümesini soldan sağa doğru bloklara keseriz. $k$'den küçük bütün sayıların kullanıldığını varsayalım. $k \le n - L$ ve $T^kx \notin B$ ise, $\bar g(T^kx) = \bar g(x)$ olduğundan, $g_l(T^kx) \le l \, (\bar g(x) + \varepsilon)$ olan bir $l \le L$ vardır. $\{k, \dots, k + l - 1\}$ bloğunu alır ve ona iyi deriz. Diğer bütün durumlarda tek başına $k$ sayısını alırız. @eq:bkh-subadditive gereğince $g_n(x)$, bloklar üzerinden $g_l(T^kx)$ değerlerinin toplamından büyük değildir. Tek başına alınan sayıların katkısı $g_1(T^kx) \le 0$'dır. $q$, iyi blokların toplam uzunluğu olsun. O zaman
$$ g_n(x) \le q \, (\bar g(x) + \varepsilon) \le q \, \bar g(x) + n \varepsilon , \qquad q \ge n - L - S_n 1_B(x) , $$
çünkü tek başına alınan her sayı ya $n - L$'den büyüktür ya da $T^kx \in B$ olan bir andır. $-K \le \bar g \le 0$ olduğundan şunu elde ederiz:
$$ g_n(x) \le \big( n - L - S_n 1_B(x) \big) \, \bar g(x) + n \varepsilon \le n \, \bar g(x) + K L + K \, S_n 1_B(x) + n \varepsilon . $$
$n$'ye bölün. @thm:bkh-birkhoff gereğince, hemen hemen her $x$ için
$$ \limsup_{n \to \infty} \frac{g_n(x)}{n} \le \bar g(x) + K \, \mathbb{E}[1_{B_L} \mid \mathcal{I}](x) + \varepsilon . $$
$L \to \infty$ için koşullu beklenen değerler azalır ve $\mu(B_L)$ integralleri $0$'a yakınsar. Demek ki hemen her yerde $0$'a yakınsarlar. Sonra diziler boyunca $\varepsilon \to 0$ ve $K \to \infty$ olsun. Bu, hemen her yerde $\limsup_n \frac{g_n}{n} \le g$ verir ve limit vardır.

*İntegral.* $-\frac{g_n}{n} \ge 0$ fonksiyonları için Fatou lemması $\int g \, d\mu \ge \gamma$ verir. Öbür yön için $m$'yi ve $K > 0$'ı sabit tutalım ve $u = \max(g_m, -K)$ olsun. Bu $u$ sınırlıdır ve $g_{nm} \le \sum_{j=0}^{n-1} u \circ T^{jm}$ olur. $T^m$ dönüşümü $\mu$'yü korur. $T^m$ için @thm:bkh-birkhoff gereğince $\frac1n \sum_{j<n} u \circ T^{jm}$ ortalamaları hemen her yerde, integrali $\int u \, d\mu$ olan bir fonksiyona yakınsar. Demek ki $m \int g \, d\mu \le \int \max(g_m, -K) \, d\mu$'dür. $K \to \infty$ olsun. Monoton yakınsaklıktan her $m$ için $m \int g \, d\mu \le a_m$, dolayısıyla $\int g \, d\mu \le \gamma$ olur.

*$L^1$ içinde yakınsaklık.* $\gamma > -\infty$ olsun. $u_n = -\frac{g_n}{n} \ge 0$ ve $u = -g$ olsun. O zaman hemen her yerde $u_n \to u$ ve $\int u_n \, d\mu \to \int u \, d\mu < \infty$ olur. Şu eşitlik vardır:
$$ \int \lvert u_n - u \rvert \, d\mu = \int (u_n - u) \, d\mu + 2 \int (u - u_n)^+ \, d\mu , $$
burada iki terim de sonludur. İkincisi, $0 \le (u - u_n)^+ \le u$ olduğundan baskın yakınsaklıkla $0$'a yakınsar.

*Ergodik durum.* Ergodik bir sistemde değişmez $g$ fonksiyonu hemen her yerde sabittir. Sabit, $\gamma = -\infty$ için de, $\int g \, d\mu = \gamma$'dır.
:::

$g_1$ integrallenebilir ve $g_n = S_n g_1$ ise teorem yine @thm:bkh-birkhoff teoremidir.

## Rastgele matrislerin çarpımları

$M : X \to \mathbb{R}^{d \times d}$ ölçülebilir olsun. $x$'in yörüngesi boyunca matrisleri, her yenisini soldan olmak üzere, çarparız:
$$ M^{(n)}(x) = M(T^{n-1}x) \cdots M(Tx) \, M(x) . $$ {#eq:bkh-product}
$\lVert \cdot \rVert$ operatör normu, $\log 0 = -\infty$ ve $\log^+ t = \max(\log t, 0)$ olsun.

::: corollary cor:bkh-furstenberg-kesten (Matris çarpımlarının büyümesi)
$\log^+ \lVert M \rVert$ integrallenebilir olsun. O zaman
$$ \lambda(x) = \lim_{n \to \infty} \frac1n \log \lVert M^{(n)}(x) \rVert \in [-\infty, \infty) $$ {#eq:bkh-exponent}
limiti hemen hemen her $x$ için vardır ve hemen her yerde $\lambda \circ T = \lambda$'dır. Sistem ergodik ise $\lambda$ hemen her yerde sabittir ve
$$ \lambda = \inf_{n \ge 1} \frac1n \int \log \lVert M^{(n)} \rVert \, d\mu . $$ {#eq:bkh-exponent-inf}
:::

::: proof
$g_n = \log \lVert M^{(n)} \rVert$ olsun. @eq:bkh-product gereğince $M^{(m+n)}(x) = M^{(n)}(T^m x) \, M^{(m)}(x)$'tir. Bir çarpımın operatör normu en çok normların çarpımıdır, dolayısıyla @eq:bkh-subadditive sağlanır. $g_1^+ = \log^+ \lVert M \rVert$ fonksiyonu integrallenebilirdir. @thm:bkh-kingman teoremini uygulayın.
:::

Ergodik bir sistemin $\lambda$ sabitine çarpımın **en büyük Lyapunov üssü** (top Lyapunov exponent) denir. Başka bir norm $\log \lVert M^{(n)} \rVert$'yi en çok bir sabit kadar değiştirir, dolayısıyla $\lambda$ her norm için aynıdır. Ergodik olmayan bir sistemde $\lambda(x)$, @ex:bkh-two-parts örneğindeki gibi, $x$'e bağlı olabilir. Furstenberg ve Kesten teoremi 1960'ta [@furstenbergkesten1960], Kingman'ın teoremi bilinmeden önce ispatladı [@kingman1968]. Aynı dağılımlı bağımsız matrisler için sistem, sayıların yerinde matrislerin olduğu @cor:bkh-strong-law kaydırmasıdır ve ergodiktir.

::: example ex:bkh-fibonacci (Rastgele Fibonacci sayıları)
Her işaret hilesiz bir para atışıyla seçilmek üzere $x_{n+1} = x_n \pm x_{n-1}$ olsun. O zaman
$$ \begin{pmatrix} x_{n+1} \\ x_n \end{pmatrix} = \begin{pmatrix} 1 & \pm 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} x_n \\ x_{n-1} \end{pmatrix} . $$
Bütün $M^{(n)}$ matrislerinin determinantı $\pm 1$'dir, dolayısıyla $\lVert M^{(n)} \rVert \ge 1$ ve $\lambda \ge 0$ olur. @eq:bkh-exponent-inf gereğince her $n$, $\lambda$ için bir üst sınır verir; bu sınır $2^n$ çarpım üzerinden bir ortalamadır. $n = 1, 5, 10, 20$ için sınırlar $0.4812$, $0.2380$, $0.1880$ ve $0.1587$'dir. Viswanath [@viswanath2000], $e^\lambda = 1.13198824\ldots$ değerini bütün hatalar için bir sınırla hesapladı. Demek ki $\lambda = 0.1239755\ldots$'tir ve sınırlar ona yavaş yaklaşır. @fig:bkh-kingman beş rastgele çarpımı gösterir.
:::

::: figure fig:bkh-kingman {fig=n16-bkh-kingman width=0.95}
@ex:bkh-fibonacci örneğindeki matrislerin beş rastgele çarpımı için $\frac1n \log \lVert M^{(n)} \rVert$ sayıları; $n$ logaritmik ölçektedir. Kesikli çizgi $\lambda = 0.12397\ldots$'dir.
:::

Sabit tutulan tek bir $v$ için $M^{(n)}(x) v$ vektörleri nasıl büyür? Bu, çarpımın bütün üslerini bulan Oseledets teoreminin sorusudur. Onu, pürüzsüz ergodik teori üzerine planlanan N42 cildi ispatlar.

::: check chk:bkh-kingman
1. $a_n = \sqrt n$ olsun. Dizi alt toplamsal mıdır? $\frac{a_n}{n}$'nin limiti nedir?
2. $g_1 = 0$ ve hemen her yerde $\frac{g_n}{n} \to -\infty$ olan bir sistem ve alt toplamsal bir dizi verin.
3. Bütün $M(x)$'ler aynı $A$ matrisi olsun. $\lambda$ nedir?
:::
