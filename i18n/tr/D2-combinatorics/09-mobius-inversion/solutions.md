---
title: Çözümler
source: content/D2-combinatorics/09-mobius-inversion/solutions.md
source_hash: "b78b0e35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mob-posets
1. $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden $D_{360} \cong C_3 \times C_2 \times C_1$ ve bir maksimal zincirin uzunluğu $3 + 2 + 1 = 6$'dır. Her biri $2, 2, 2, 3, 3, 5$ asallarıyla bir sırayla çarpar, bu yüzden $6!/(3! \, 2! \, 1!) = 60$ tane vardır.
2. $\{2, 3, 5\}$ bir antizincirdir. $1 \mid 2 \mid 6 \mid 30$, $3 \mid 15$ ve $5 \mid 10$ zincirleri $D_{30}$'u örter ve bir antizincir her zinciri en çok bir kez keser, bu yüzden en çok 3 elemanı vardır.
3. $[2, 24] = \{2, 4, 6, 8, 12, 24\}$. $d \mapsto d/2$ dönüşümü onu $D_{12}$ üzerine gönderir. Bu yüzden Hasse diyagramında şu doğrular vardır: $2$'den $4$'e, $2$'den $6$'ya, $4$'ten $8$'e, $4$'ten $12$'ye, $6$'dan $12$'ye, $8$'den $24$'e ve $12$'den $24$'e.
:::

::: answer chk:mob-lattices
1. $12 \vee 18 = 36$ ve $12 \wedge 18 = 6$. $[2, 36]$ aralığı $\{2, 4, 6, 12, 18, 36\}$'dır.
2. Kesişimin blokları boş olmayan kesişimlerdir, $\{1\}, \{2\}, \{3\}, \{4\}$, bu yüzden kesişim $\hat{0}$'dır. Birleşimde 1, 2 ile; 3, 4 ile; 1 de 3 ile birleşir, bu yüzden birleşim $\hat{1}$'dir.
3. $\sigma$'nın 3 bloğu vardır, bu yüzden @prop:mob-partition-intervals gereğince $[\sigma, \hat{1}] \cong \Pi_3$ olur ve böyle 5 tane $\tau$ vardır.
:::

::: answer chk:mob-incidence
1. $\zeta^2(1, 12) = 6$, yani 12'nin bölenlerinin sayısıdır. $(\zeta - \delta)^2(1, 12) = 4$; bu, $d = 2, 3, 4, 6$ için $1 < d < 12$ zincirlerinin sayısıdır.
2. Bir çoklu zincir $0 \le u_1 \le \dots \le u_{k-1} \le n$ biçimindedir, yani $n + 1$ değerden seçilmiş $k - 1$ elemanlı bir çoklu kümedir. Bu yüzden $\zeta^k(0, n) = \binom{n + k - 1}{k - 1}$.
3. $(\zeta f)(i, j) = \sum_{i \le u \le j} f(u, j)$. $j > i$ için yalnızca $u = j$ ve $u = j - 1$ sıfırdan farklı terimler verir ve bunlar $1 - 1 = 0$ eder. $j = i$ için toplam 1'dir.
:::

::: answer chk:mob-mobius
1. Atomlar $-1$ alır ve $\mu(\hat{0}, \hat{1}) = -(1 - 3) = 2$.
2. Çarpım teoremi gereğince $\mu = (-1)^3 = -1$. Bu, $S = \varnothing$ ve $T = \{1, 2, 3\}$ için $(-1)^{\lvert T \setminus S \rvert}$ değeridir.
3. $f(\{1, 2, 3\}) = \sum_{K} (-1)^{3 - \lvert K \rvert} 2^{\lvert K \rvert} = (2 - 1)^3 = 1$. Gerçekten de $g(J) = 2^{\lvert J \rvert}$, $f \equiv 1$ fonksiyonunun $J$'nin alt kümeleri üzerindeki toplamıdır.
:::

::: answer chk:mob-computing
1. $360/4 = 90 = 2 \cdot 3^2 \cdot 5$, bu yüzden $\mu(4, 360) = 0$. $105/3 = 35 = 5 \cdot 7$, bu yüzden $\mu(3, 105) = 1$.
2. $k = 3$, bu yüzden $\mu(U, W) = (-1)^3 3^3 = -27$.
3. $\sigma$'nın 3 bloğu vardır, bu yüzden $\mu(\sigma, \hat{1}) = (-1)^2 2! = 2$. $2, 1, 3$ büyüklüğündeki bloklar $\mu(\hat{0}, \sigma) = (-1)(1)(2) = -2$ verir.
:::

::: answer chk:mob-hall
1. $c_1 = 1$ ve $c_2 = 3$; bir çifti olan her bölüntü için bir tane. Bu yüzden $-1 + 3 = 2 = (-1)^2 2!$.
2. $00001$, $00011$, $00101$, $00111$, $01011$, $01111$. Altı tane vardır ve @eq:mob-lyndon $(32 - 2)/5 = 6$ verir.
3. $I_4 = (81 - 9)/4 = 18$.
:::

## Alıştırmalar

::: solution exr:mob-hasse-small
1. İkisi de küptür. $\{1, 2, 3\}$'ün bir $S$ alt kümesini, indisleri $S$'de olan $2, 3, 5$ asallarının çarpımına gönderen dönüşüm bir $B_3 \to D_{30}$ izomorfizmadır.
2. $[1, 6] = \{1, 2, 3, 6\}$ ve $[2, 12] = \{2, 4, 6, 12\}$ aralıkları. İkisi de karedir, zincir değildir.
3. $\{2, 3\}$, $\{3, 4\}$ ve $\{4, 6\}$.
:::

::: solution exr:mob-mu-small
1. $\mu(\hat{0}, a) = \mu(\hat{0}, b) = -1$, $\mu(\hat{0}, c) = \mu(\hat{0}, d) = -(1 - 2) = 1$ ve $\mu(\hat{0}, \hat{1}) = -(1 - 2 + 2) = -1$.
2. $\mu(\hat{0}, a) = -1$, $\mu(\hat{0}, b) = -(1 - 1) = 0$, $\mu(\hat{0}, c) = -1$ ve $\mu(\hat{0}, \hat{1}) = -(1 - 1 + 0 - 1) = 1$.
3. Madde 1'de $c_1 = 1$, $c_2 = 4$ ve $c_3 = 4$, bu yüzden $-1 + 4 - 4 = -1$. Madde 2'de $c_1 = 1$, $c_2 = 3$ ve $c_3 = 1$, bu yüzden $-1 + 3 - 1 = 1$.
:::

::: solution exr:mob-d36
1. $D_{36} \cong C_2 \times C_2$'nin $0$'dan $4$'e kadar rankları için eleman sayıları $1, 2, 3, 2, 1$'dir.
2. $1, 2, 3, 4, 6, 9, 12, 18, 36$ noktalarındaki değerler $1, -1, -1, 0, 1, 0, 0, 0, 0$'dır. Toplamları 0'dır.
3. $d \mapsto d/2$ dönüşümü $[2, 36]$'yı $D_{18}$ üzerine gönderir. Bu yüzden $\mu(2, 36) = \mu(18) = 0$.
:::

::: solution exr:mob-pi4
1. $k$ rankında $4 - k$ bloklu bölüntüler vardır ve $S(4, 4), S(4, 3), S(4, 2), S(4, 1)$ değerleri $1, 6, 7, 1$'dir.
2. Bir çift $-1$, üçlü bir blok $2$, iki çift $(-1)^2 = 1$ verir ve $\hat{1}$ için $-3! = -6$ olur. Rank toplamları $1$, $-6$, $4 \cdot 2 + 3 \cdot 1 = 11$ ve $-6$'dır. Bunlar $c(4, 4)$, $-c(4, 3)$, $c(4, 2)$ ve $-c(4, 1)$'dir.
3. Program $n = 5$ için $24$, $n = 6$ için $-120$ verir; bunlar $(-1)^4 4!$ ve $(-1)^5 5!$ değerleridir.
:::

::: solution exr:mob-mirsky
1. $s$'de biten en uzun zincir ve ardından $t$, $t$'de biten, bir eleman daha uzun bir zincirdir.
2. Madde 1 gereğince $h$ değeri aynı olan iki eleman karşılaştırılamaz, bu yüzden her küme bir antizincirdir. $h$ değerleri $1, \dots, k$ arasındadır, bu yüzden $k$ küme $P$'yi örter. $k$ elemanlı bir zincir her antizinciri en çok bir kez keser, bu yüzden $k$ farklı antizincire ihtiyaç duyar.
3. Hiçbir zincirin $m + 1$ elemanı yoksa $k \le m$ olur ve $P$ en çok $m$ antizincirle örtülür. Bunlardan birinin en az $(mn + 1)/m > n$ elemanı vardır.
:::

::: solution exr:mob-chains-product
1. @thm:mob-product gereğince değer, iki zincirdeki değerlerin çarpımıdır. $(i', j') = (i, j)$ ya da $(i + 1, j + 1)$ ise 1, $(i', j')$ değeri $(i + 1, j)$ ya da $(i, j + 1)$ ise $-1$, diğer durumlarda 0'dır.
2. Maksimal bir zincir, $(0, 0)$'dan $(a, b)$'ye her biri bir koordinata 1 ekleyen adımlarla gider, yani bir kafes yoludur. $\binom{a + b}{a}$ tane vardır.
3. Aynı biçimde, $C_{a_1} \times \dots \times C_{a_r}$'nin maksimal bir zinciri, $a_i$ tane $i$ harfi olan bir kelimedir. $(a_1 + \dots + a_r)!/(a_1! \cdots a_r!)$ tane vardır.
:::

::: solution exr:mob-ie-exactly
1. Sayı $\sum_{\lvert J \rvert = k} f(J) = \sum_{\lvert J \rvert = k} \sum_{K \supseteq J} (-1)^{\lvert K \rvert - k} \lvert A_K \rvert$ ifadesidir. $j$ büyüklüğündeki bir $K$ kümesi, $k$ büyüklüğünde $\binom{j}{k}$ tane $J$ kümesi içerir, bu yüzden toplam $\sum_j (-1)^{j-k} \binom{j}{k} S_j$ olur.
2. $A_i$, $i$'yi sabit bırakan permütasyonlar olsun. O zaman $S_j = \binom{5}{j} (5 - j)! = 120/j!$. Toplam $60 - 3 \cdot 20 + 6 \cdot 5 - 10 \cdot 1 = 20$ eder; bu da $\binom{5}{2} D_3 = 10 \cdot 2$'dir.
:::

::: solution exr:mob-totient
1. $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$.
2. $\mu(d)^2$, karesiz bölenler için 1, diğerleri için 0'dır. Karesiz bölenler, $r$ asalın alt kümelerinin çarpımlarıdır ve $2^r$ tanedir.
3. $p^a$'nın $\mu \ne 0$ olan bölenleri $1$ ve $p$'dir, bu yüzden $g(p^a) = 1 - \varphi(p) = 2 - p$. $\gcd(m, n) = 1$ ise $mn$'nin her böleni tek bir biçimde $d \mid m$, $e \mid n$ olmak üzere $d e$ biçimindedir ve $\mu(de) \varphi(de) = \mu(d) \varphi(d) \, \mu(e) \varphi(e)$. Bu yüzden toplam bir çarpım olarak ayrışır.
:::

::: solution exr:mob-lyndon-six
1. $000001$, $000011$, $000101$, $000111$, $001011$, $001101$, $001111$, $010111$, $011111$.
2. $011 \cdot 01 \cdot 0011 \cdot 001011 \cdot 0$. Çarpanlar Lyndon kelimeleridir ve sözlük sırasına göre azalır.
3. $n = 1, \dots, 8$ için sayılar $3, 3, 8, 18, 48, 116, 312, 810$'dur; @eq:mob-lyndon da bunları verir.
:::

::: solution exr:mob-zeta-chains
1. $2 \delta - \zeta = \delta - \eta$ köşegende 1 değerini alır, bu yüzden @thm:mob-incidence-inverse gereğince tersinirdir. $[s, t]$ üzerinde $i > \ell$ için $\eta^i$ kuvvetleri sıfırlanır ve $(\delta - \eta) \sum_{i=0}^{\ell} \eta^i = \delta - \eta^{\ell + 1}$. Bu yüzden ters, $[s, t]$ üzerinde $\sum_i \eta^i$'dir ve $(s, t)$ noktasındaki değeri $\sum_i c_i$, yani bütün zincirlerin sayısıdır.
2. $\varnothing$'den $[n]$'ye $i$ uzunluğundaki bir zincir, elemanları boş olmayan $i$ grup hâlinde, sırayla ekler. Bu, $[n]$'nin sıralı bir küme bölüntüsüdür ve toplam, $1, 1, 3, 13, 75, \dots$ Fubini sayılarından biridir.
3. 0'dan $n$'ye bir zincir, iç elemanlarının seçimidir; bu, $\{1, \dots, n - 1\}$'in bir alt kümesidir, bu yüzden $2^{n-1}$ tane vardır. Madde 1 gereğince sayı $\sum_i \binom{n-1}{i-1} = 2^{n-1}$'dir, çünkü $\eta^i(0, n) = \binom{n-1}{i-1}$.
:::

::: hint exr:mob-partition-egf
Madde 1'de $[\hat{0}, \sigma]$ için @prop:mob-partition-intervals ve @thm:mob-product kullanın. 2. maddede @eq:mob-recursion, $\sigma \in \Pi_n$ üzerinden $\mu(\hat{0}, \sigma)$ toplamını verir. Bu toplam $n = 1$ için 1, $n \ge 2$ için 0'dır. Bloklar üzerinden $m_{\lvert B \rvert}$ ağırlıklarının çarpımını alın ve $[n]$'nin küme bölüntüleri üzerinden toplayın. Üstel formülün ispatında sayıların yerine ağırlıklar konursa sonuç, $\exp M(x)$'in $x^n$ katsayısının $n!$ katıdır.
:::

::: hint exr:mob-subspace-recursion
Madde 1'de $\dim W = j$ olan $[\{\mathbf{0}\}, W]$ aralıkları $L_j(p)$'nin kopyalarıdır ve bunlardan $\binom{k}{j}_p$ tane vardır. 2. maddede $1 + q^0 x$ çarpanı $x = -1$'de sıfırlanır. $\mathbb{F}_2^4$'ün düzlemleri için toplam $\binom{4}{2}_2 \cdot 2 = 35 \cdot 2 = 70$'tir.
:::

::: hint exr:mob-hall-fubini
Madde 1'de sayılar $c_1 = 1$, $c_2 = 13$ ve $c_3 = 18$'dir ve $-1 + 13 - 18 = -6$. 2. maddede bloklar $u$ ile işaretlendiğinde sıralı küme bölüntülerinin serisi $1/(1 - u (\exp x - 1))$'dir ve $u = -1$ için $\exp(-x)$ elde edilir. 3. maddede cevap $m - 1$'dir.
:::

::: hint exr:mob-forests
$\sigma$'nın blokları arasında ayrıtı olmayan bir çizge, ancak ve ancak her bloktaki kısmı bir orman ise bir ormandır. Bileşenleri $\hat{1}$'in blokları olan ormanlar ağaçlardır. $n = 4$ için toplam $38 - (4 \cdot 7 + 3 \cdot 4) + 2 \cdot 6 \cdot 2 - 6 = 16 = 4^2$'dir.
:::

::: hint exr:mob-weisner
Madde 1'de $\delta(x \vee a, \hat{1}) = \sum_{y \ge x \vee a} \mu(y, \hat{1})$ yazın, $\mu(\hat{0}, x)$ ile çarpın ve bütün $x$ üzerinden toplayın. Sırayı değiştirin: $y \ge x \vee a$, $y \ge a$ ve $y \ge x$ demektir ve $\sum_{x \le y} \mu(\hat{0}, x) = \delta(\hat{0}, y)$ değeri $y \ge a > \hat{0}$ için 0'dır. 3. maddede $x \wedge a = \hat{0}$ olan $x$'ler $\hat{0}$ ve $n - 1$ tane $\{i, n\}$ çiftidir ve $[\{i, n\}, \hat{1}] \cong \Pi_{n-1}$.
:::

::: hint exr:mob-hall-generators
Madde 1'de $W^s$ içindeki demetler gerdikleri alt uzaya göre gruplara ayrılır. 2. madde, @thm:mob-inversion-below ile @thm:mob-subspace ve @thm:qan-subspace-count sonucudur. 3. maddede, sütunları $\mathbf{v}_i$ olan $k \times s$ matrisinin rankı $k$'dır, bu yüzden satırları $\mathbb{F}_p^s$ içinde bağımsızdır; @eq:qan-independent kullanın. İki formül de $42$ verir. 4. maddede $k \in [n]$ sayılarını $\gcd(k, n)$ değerine göre ayırın ve $D_n$ içinde yukarıdan ters çevirin.
:::

::: hint exr:mob-rota-chromatic
@thm:mob-partition-lattice ispatını $L_G$ içinde izleyin. $\sigma$'nın blokları üzerinde sabit olan dönüşümler $x^{\lvert \sigma \rvert}$ tanedir ve $\kappa(h) = \hat{0}$ olan dönüşümler uygun boyamalardır. Yol için $L_G$; $\hat{0}$, $\{1, 2\} \{3\}$ ve $\{1\} \{2, 3\}$ bölüntüleri ve $\hat{1}$'den oluşur; değerleri $1, -1, -1, 1$'dir. Toplam $x^3 - 2 x^2 + x$'tir.
:::

::: hint exr:mob-crapo
$B_3$ içinde $\{1\}$'in tek tümleyeni $\{2, 3\}$'tür ve formül $1 \cdot (-1) = -1$ verir. 2. maddede toplam boştur. 3. maddede $p$'nin bir $y$ tümleyeni için $\operatorname{lcm}(p, y) = n$ gerekir, bu yüzden $p^2 \mid y$ olur ve sonra $\gcd(p, y) = p$. 4. maddede $\{1, 2\} \{3\}$'ün tümleyenleri, bir çifti olan diğer iki bölüntüdür ve formül $1 + 1 = 2$ verir.
:::
