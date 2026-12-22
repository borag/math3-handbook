---
title: Alıştırmalar
source: content/D2-combinatorics/09-mobius-inversion/exercises.md
source_hash: "bef48544"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mob-hasse-small {level=1}
1. $D_{30}$ ve $B_3$ için Hasse diyagramlarını çizin ve aralarında bir izomorfizma verin.
2. $D_{12}$ içinde tam olarak 4 elemanı olan $[s, t]$ aralıklarını listeleyin ve bunlardan hangilerinin zincir olduğunu söyleyin.
3. $D_{12}$ içinde 2 elemanlı bütün antizincirleri bulun.
:::

::: exercise exr:mob-mu-small {level=1 lean=true}
1. $\hat{0}$ elemanından, iki $a, b$ atomundan, her biri hem $a$'yı hem $b$'yi örten iki $c, d$ elemanından ve $c$ ile $d$'nin üstündeki $\hat{1}$ elemanından oluşan kısmi sıralı kümede her $t$ için $\mu(\hat{0}, t)$ değerini hesaplayın.
2. $\hat{0}$, bir $a < b$ zinciri, bir $c$ elemanı ve $\hat{1}$ elemanından oluşan kısmi sıralı kümede $\mu(\hat{0}, \hat{1})$ değerini hesaplayın. Burada $a$ ve $c$, $\hat{0}$'ı örter; $\hat{1}$ ise $b$ ve $c$'yi örter.
3. Her iki cevabı da @thm:mob-hall ile kontrol edin.
:::

::: exercise exr:mob-d36 {level=1}
1. $D_{36}$ içinde her rankta kaç eleman olduğunu bulun.
2. 36'nın 9 böleni $d$ için $\mu(1, d)$ değerlerini bir kez @eq:mob-recursion ile, bir kez de @thm:mob-divisor ile hesaplayın ve değerlerin toplamının 0 olduğunu kontrol edin.
3. $[2, 36]$ aralığının $D_{18}$ ile izomorf olduğunu gösterin ve $\mu(2, 36)$ değerini bulun.
:::

::: exercise exr:mob-pi4 {level=1 compute=true}
1. $\Pi_4$ içinde $0, 1, 2, 3$ rankındaki eleman sayılarının $1, 6, 7, 1$ olduğunu kontrol edin.
2. @fig:mob-opening içindeki $\mu(\hat{0}, \sigma)$ değerlerini @eq:mob-partition-mu ile kontrol edin ve her rankın değerlerinin toplamının $(-1)^{4-k} c(4, k)$ olduğunu kontrol edin.
3. `examples/D2/poset` içindeki `Partitions` ve `Mobius` fonksiyonlarını $n = 5$ ve $n = 6$ için çalıştırın ve $\mu(\hat{0}, \hat{1})$ değerini @thm:mob-partition-lattice ile karşılaştırın.
:::

::: exercise exr:mob-mirsky {level=2}
$P$, en uzun zincirinin $k$ elemanı olan sonlu bir kısmi sıralı küme olsun. $t \in P$ için $h(t)$, en büyük elemanı $t$ olan en uzun zincirin eleman sayısı olsun.

1. $s < t$ ise $h(s) < h(t)$ olduğunu gösterin.
2. $j = 1, \dots, k$ için $\{t : h(t) = j\}$ kümelerinin $P$'yi örten $k$ antizincir olduğunu ve $P$'nin daha az antizincirle örtülemeyeceğini çıkarın.
3. $mn + 1$ elemanlı bir kısmi sıralı kümenin $m + 1$ elemanlı bir zinciri ya da $n + 1$ elemanlı bir antizinciri olduğunu gösterin.
:::

::: exercise exr:mob-chains-product {level=2}
1. $C_a \times C_b$ içinde her $(i, j) \le (i', j')$ için $\mu((i, j), (i', j'))$ değerini bulun.
2. $C_a \times C_b$ kümesinin maksimal zincirlerinin $(0, 0)$ noktasından $(a, b)$ noktasına giden kafes yolları olduğunu gösterin ve bunları sayın.
3. $n = p_1^{a_1} \cdots p_r^{a_r}$ için $D_n$ kümesinin maksimal zincirlerini sayın.
:::

::: exercise exr:mob-ie-exactly {level=2}
$A_1, \dots, A_n$, sonlu bir $U$ kümesinin alt kümeleri olsun ve $S_j$, büyüklüğü $j$ olan $J \subseteq [n]$ kümeleri üzerinden $\lvert A_J \rvert$ değerlerinin toplamı olsun.

1. @prop:mob-inclusion-exclusion ispatındaki $f(J)$ formülünü kullanarak $U$ içinde bu kümelerden tam olarak $k$ tanesine ait olan elemanların sayısının $\sum_{j \ge k} (-1)^{j-k} \binom{j}{k} S_j$ olduğunu gösterin.
2. $[5]$ kümesinin tam olarak 2 sabit noktası olan permütasyonlarının sayısını bu yolla bulun.
:::

::: exercise exr:mob-totient {level=2 lean=true}
1. @prop:mob-totient-sum ile $\varphi(360)$ değerini hesaplayın.
2. $\sum_{d \mid n} \mu(d)^2 = 2^r$ olduğunu gösterin. Burada $r$, $n$'nin asal çarpanlarının sayısıdır.
3. $g(n) = \sum_{d \mid n} \mu(d) \, \varphi(d)$ olsun. $a \ge 1$ için $g(p^a) = 2 - p$ olduğunu ve $\gcd(m, n) = 1$ iken $g(mn) = g(m) g(n)$ olduğunu gösterin.
:::

::: lean exr:mob-totient
:::

::: exercise exr:mob-lyndon-six {level=2 compute=true}
1. Uzunluğu 6 olan 9 ikili Lyndon kelimesini listeleyin.
2. $0110100110010110$ kelimesinin Lyndon çarpanlarına ayrılışını @alg:mob-duval ile bulun.
3. `examples/D2/poset` içindeki `LyndonWords` fonksiyonunu $k = 3$ ve $n \le 8$ için çalıştırın ve sayıları @eq:mob-lyndon ile karşılaştırın.
:::

::: exercise exr:mob-zeta-chains {level=2}
$P$ yerel sonlu bir kısmi sıralı küme ve $\eta = \zeta - \delta$ olsun.

1. $2 \delta - \zeta$ elemanının $I(P)$ içinde tersinir olduğunu ve $(2 \delta - \zeta)^{-1}(s, t)$ değerinin $s$'den $t$'ye giden, her uzunluktaki bütün zincirlerin sayısı olduğunu gösterin.
2. $B_n$ içinde $\varnothing$'den $[n]$'ye giden zincirlerin sayısının Bölüm 8'deki Fubini sayısı olduğunu gösterin.
3. $C_n$ zincirinde $0$'dan $n$'ye giden zincirlerin sayısını iki yolla bulun.
:::

::: exercise exr:mob-partition-egf {level=3}
$\Pi_n$ içinde $m_n = \mu(\hat{0}, \hat{1})$ olsun ve $M(x) = \sum_{n \ge 1} m_n x^n/n!$ olsun.

1. @thm:mob-partition-lattice kullanmadan $\mu(\hat{0}, \sigma) = \prod_{B \in \sigma} m_{\lvert B \rvert}$ olduğunu gösterin.
2. @eq:mob-recursion ve @thm:lbl-exponential-formula kullanarak $\exp M(x) = 1 + x$ olduğunu gösterin.
3. @thm:mob-partition-lattice sonucunu yeniden çıkarın.
:::

::: exercise exr:mob-subspace-recursion {level=3}
$m_k = \mu(\{\mathbf{0}\}, \mathbb{F}_p^k)$ olsun.

1. $m_0 = 1$ olmak üzere $k \ge 1$ için $\sum_{j=0}^{k} \binom{k}{j}_p m_j = 0$ olduğunu gösterin.
2. @eq:qan-q-binomial içinde $x = -1$ koyarak $m_j = (-1)^j p^{\binom{j}{2}}$ değerlerinin bu denklemleri sağladığını gösterin.
3. @thm:mob-subspace sonucunu $k$ üzerinden tümevarımla çıkarın ve $\mathbb{F}_2^4$ içindeki düzlemler $W$ üzerinden $\mu(\{\mathbf{0}\}, W)$ değerlerinin toplamını bulun.
:::

::: exercise exr:mob-hall-fubini {level=3}
1. $\Pi_4$ içinde $\hat{0}$'dan $\hat{1}$'e giden zincirleri uzunluklarına göre sayın ve @eq:mob-hall ile kontrol edin.
2. Sıralı küme bölüntülerinin, blok sayılarına göre sayıldığı üstel üreteç fonksiyonuyla $\sum_{i} (-1)^i \, i! \, S(k, i) = (-1)^k$ eşitliğini ispatlayın.
3. Bir kısmi sıralı kümede $\hat{0}$, $\hat{1}$ ve aralarında birbiriyle karşılaştırılamayan $m$ eleman var. @eq:mob-hall ile $\mu(\hat{0}, \hat{1})$ değerini bulun.
:::

::: exercise exr:mob-forests {level=3 compute=true}
Döngüsü olmayan bir çizgeye orman denir. $[n]$ üzerindeki orman sayıları $n = 1, 2, 3, 4$ için $1, 2, 7, 38$'dir.

1. @prop:mob-connected-graphs ispatındaki argümanın $[n]$ üzerindeki ağaç sayısını neden şu toplam olarak verdiğini açıklayın: her $\tau$ için $\mu(\tau, \hat{1})$, $\tau$'nun bloklarının orman sayılarının çarpımıyla çarpılır ve sonuçlar toplanır.
2. $[4]$ üzerindeki ağaç sayısını bu yolla hesaplayın ve Cayley formülüyle karşılaştırın.
3. `examples/D2/poset` içindeki `ConnectedByInversion` fonksiyonunu $n \le 6$ için çalıştırın ve onu, $1, 2, 7, 38, 291, 2932$ orman sayılarından ağaçları sayacak biçimde değiştirin.
:::

::: exercise exr:mob-weisner {level=4 source=weisner1935}
L. Weisner 1935'te bir kafes üzerindeki toplamların ters çevrilmesini inceledi. $L$ sonlu bir kafes olsun.

1. $a \ne \hat{0}$ olsun. $\sum_{x : x \vee a = \hat{1}} \mu(\hat{0}, x) = 0$ olduğunu ispatlayın.
2. Sıralamayı ters çevirerek $a \ne \hat{1}$ iken $\sum_{x : x \wedge a = \hat{0}} \mu(x, \hat{1}) = 0$ olduğunu gösterin.
3. $\Pi_n$ içinde ikinci biçimde $a = [n - 1] \, \{n\}$ alın. $\mu(\hat{0}, \hat{1}) = -(n - 1) \, \mu_{\Pi_{n-1}}(\hat{0}, \hat{1})$ olduğunu gösterin ve @thm:mob-partition-lattice sonucunu çıkarın.
:::

::: exercise exr:mob-hall-generators {level=4 source=hall1936}
P. Hall, sonlu bir grubu üreten eleman demetlerini, grubun alt grupları üzerinden Möbius ters çevirmesiyle saydı. Burada vektör uzayı durumunu ele alıyoruz. $V = \mathbb{F}_p^k$ ve $s \ge 1$ olsun.

1. $f(W)$, germesi $W$ olan $(\mathbf{v}_1, \dots, \mathbf{v}_s)$ vektör demetlerinin sayısı olsun. $\sum_{Z \subseteq W} f(Z) = p^{s \dim W}$ olduğunu gösterin.
2. $f(V) = \sum_{j=0}^{k} (-1)^{k-j} p^{\binom{k-j}{2}} \binom{k}{j}_p \, p^{sj}$ olduğunu çıkarın.
3. $f(V) = (p^s - 1)(p^s - p) \cdots (p^s - p^{k-1})$ olduğunu doğrudan gösterin ve iki formülü $p = 2$, $k = 2$ ve $s = 3$ için kontrol edin.
4. Alt uzayların yerine $n$'nin bölenlerini alarak $\gcd(k, n) = 1$ olan $k \in [n]$ sayılarının kaç tane olduğunun $\sum_{d \mid n} \mu(n/d) \, d$ ile verildiğini gösterin.
:::

::: exercise exr:mob-rota-chromatic {level=4 source=rota1964}
G.-C. Rota, bir çizgenin kromatik polinomunu yazmak için Möbius fonksiyonunu kullandı. $G$, $[n]$ üzerinde bir çizge olsun. $G$'nin $x$ renkle bir uygun boyaması, her ayrıtın iki ucuna farklı renk veren bir $h : [n] \to [x]$ dönüşümüdür ve [kromatik polinom]{.idx} $P_G(x)$ bu dönüşümleri sayar. $G$'nin bağ kafesi $L_G$, her bloğu $G$'nin bağlantılı bir alt çizgesini geren $\sigma \in \Pi_n$ bölüntülerinin, inceltme ile sıralanmış kümesidir.

1. Bir $h : [n] \to [x]$ dönüşümü için $\kappa(h)$, $G$'nin $h(u) = h(v)$ olan $uv$ ayrıtlarından oluşan çizgenin bileşenlerine karşılık gelen bölüntü olsun. $\kappa(h) \in L_G$ olduğunu ve ancak ve ancak $h$, $\sigma$'nın blokları üzerinde sabitse $\kappa(h) \ge \sigma$ olduğunu gösterin.
2. $P_G(x)$ polinomunun $\sum_{\sigma \in L_G} \mu_{L_G}(\hat{0}, \sigma) \, x^{\lvert \sigma \rvert}$ olduğunu ispatlayın.
3. $\{1, 2\}$ ve $\{2, 3\}$ ayrıtlarına sahip yol için $L_G$ kafesini ve Möbius fonksiyonunu bulun ve formülü $x (x - 1)^2$ ile kontrol edin.
:::

::: exercise exr:mob-crapo {level=4 source=crapo1966}
Sonlu bir kafeste, $a \wedge y = \hat{0}$ ve $a \vee y = \hat{1}$ ise $y$, $a$'nın bir tümleyenidir. H. Crapo 1966'da her $a$ için şu eşitliği ispatladı:
$$ \mu(\hat{0}, \hat{1}) = \sum \mu(\hat{0}, y) \, \zeta(y, z) \, \mu(z, \hat{1}) , $$
burada toplam, $y$ ile $z$'nin ikisinin de $a$'nın tümleyeni olduğu $(y, z)$ ikilileri üzerindendir.

1. Formülü $B_3$ içinde $a = \{1\}$ için kontrol edin.
2. Tümleyeni olmayan en az bir eleman varsa $\mu(\hat{0}, \hat{1}) = 0$ olduğunu çıkarın.
3. $p^2 \mid n$ iken $D_n$ içinde $p$ elemanının tümleyeni olmadığını gösterin ve @thm:mob-divisor ile karşılaştırın.
4. $\Pi_3$ içinde her elemanın bir tümleyeni olduğunu gösterin ve formülü $a = \{1, 2\} \{3\}$ ile kontrol edin.
:::
