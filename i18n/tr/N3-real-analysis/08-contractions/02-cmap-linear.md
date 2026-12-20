---
title: Doğrusal denklemler ve Neumann serisi
source: content/N3-real-analysis/08-contractions/02-cmap-linear.md
source_hash: "71996405"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$ bir Banach uzayı olsun ve $T \in L(V)$ sınırlı bir doğrusal dönüşüm olsun. Verilen bir $y \in V$ için
$$ x - Tx = y $$ {#eq:cmap-linear}
denklemini çözmek istiyoruz. Denklemi $x = Tx + y$ biçiminde yazarsak, $F(x) = Tx + y$ dönüşümünün bir sabit noktası aranır. $F(x) - F(x') = T(x - x')$ olduğundan, $F$ dönüşümü $\lVert T \rVert$ sabitiyle bir Lipschitz dönüşümüdür. Bu yüzden $\lVert T \rVert < 1$ ise @thm:cmap-banach her $y$ için tek bir çözüm verir.

$F$'nin $x_0 = 0$ noktasından başlayan yinelemeleri $x_1 = y$, $x_2 = Ty + y$ olur ve genel olarak şudur:
$$ x_n = y + Ty + T^2 y + \cdots + T^{n-1} y . $$
Yani çözüm, $\sum_k T^k y$ serisinin toplamıdır. Sıradaki önerme, operatörlerin serisini Banach uzayı $L(V)$ içinde toplar ve $I - T$'nin tersini bulur. Burada $I$, $V$'nin özdeşlik dönüşümüdür.

::: proposition prop:cmap-neumann (Neumann serisi)
$V$ bir Banach uzayı olsun ve $T \in L(V)$ için $\sum_{k \ge 0} \lVert T^k \rVert < \infty$ olsun. Bu koşul $\lVert T \rVert < 1$ iken sağlanır. O zaman $I - T$, $V$'nin birebir örten bir dönüşümüdür, tersi sınırlıdır ve şu eşitlik geçerlidir:
$$ (I - T)^{-1} = \sum_{k = 0}^\infty T^k \quad \text{şu uzayda: } L(V) . $$
$\lVert T \rVert < 1$ ise $\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$ olur.
:::

::: proof
$\lVert T \rVert < 1$ ise @thm:nsp-bounded-continuous gereğince $\lVert T^k \rVert \le \lVert T \rVert^k$ olur. Bu yüzden normların serisi, bir geometrik seriyle karşılaştırılarak yakınsar. $L(V)$ uzayı da aynı teoremle bir Banach uzayıdır. Böylece @thm:nsp-absolute-series gereğince $\sum_k T^k$ serisi $L(V)$ içinde bir $S$ operatörüne yakınsar ve $\lVert S \rVert \le \sum_k \lVert T^k \rVert$ olur. $\lVert T \rVert < 1$ için bu değer en çok $\sum_k \lVert T \rVert^k = 1/(1 - \lVert T \rVert)$'dir.

$S_n = \sum_{k=0}^{n} T^k$ olsun. Toplam teleskopiktir:
$$ (I - T) S_n = S_n (I - T) = I - T^{n+1} . $$
Yakınsak bir serinin terimleri $0$'a yakınsar, bu yüzden $\lVert T^{n+1} \rVert \to 0$ olur. Sabit $I - T$ operatörüyle çarpma, $L(V)$'nin sınırlı bir doğrusal dönüşümüdür. Dolayısıyla sürekli olur ve $(I - T) S_n \to (I - T) S$ elde edilir. Limitte $(I - T) S = S (I - T) = I$ olur. Yani $I - T$ birebir örtendir ve tersi $S$'dir.
:::

::: lean prop:cmap-neumann
:::

$\sum_k T^k$ serisine $T$'nin **Neumann serisi** (Neumann series) denir. Bu seri, $t$ sayısının yerine bir operatör konmuş $1/(1 - t) = \sum t^k$ geometrik serisidir. Kısmi toplamları yukarıdaki yinelemelerdir, bu yüzden @prop:cmap-a-posteriori onlar için bir hata sınırı verir. $\sum \lVert T^k \rVert < \infty$ koşulu $\lVert T \rVert < 1$ koşulundan daha zayıftır. @sec:cmap-integral-equations bu koşulu, kuvvetleri hızla küçülen ama kendisi küçük olmayan operatörler için kullanır.

Önerme ayrıca, tersinir bir operatöre yakın olan sınırlı bir operatörün tersinir olduğunu gösterir. Bu olgu Bölüm 11'de, ters fonksiyon teoreminin ispatında yeniden karşımıza çıkar.

::: corollary cor:cmap-invertible-open (Küçük değişiklikler tersi korur)
$V$ bir Banach uzayı olsun ve $A \in L(V)$ sınırlı bir tersi olan bir operatör olsun. $B \in L(V)$ için $\lVert B - A \rVert < 1/\lVert A^{-1} \rVert$ ise $B$'nin de sınırlı bir tersi vardır.
:::

::: proof
$B = A(I - T)$ yazın, burada $T = A^{-1}(A - B)$ olsun. O zaman $\lVert T \rVert \le \lVert A^{-1} \rVert \, \lVert A - B \rVert < 1$ olur. Bu yüzden @prop:cmap-neumann gereğince $I - T$'nin sınırlı bir tersi vardır. Böylece $B$'nin sınırlı tersi $(I - T)^{-1} A^{-1}$ olur.
:::

::: lean cor:cmap-invertible-open
:::

## Jacobi yinelemesi

$A$, elemanları $a_{ij}$ olan $n \times n$ bir matris olsun ve $b \in \mathbb{R}^n$ olsun. $Ax = b$ sistemi, köşegendeki bilinmeyenler için çözülebilir. Bütün $a_{ii} \ne 0$ ise $i$-inci denklem şudur:
$$ x_i = \frac{1}{a_{ii}} \Big( b_i - \sum_{j \ne i} a_{ij} x_j \Big) . $$
[Jacobi yinelemesi]{.idx} bütün bilinmeyenlerin eski değerlerini sağ tarafa koyar ve yeni değerleri hesaplar. Matris biçiminde $A = D + R$ yazın, burada $D$, $A$'nın köşegen kısmıdır. O zaman adım $x \mapsto Tx + D^{-1} b$ olur, burada $T = -D^{-1} R$'dir. $T$ matrisinin köşegen dışındaki elemanları $-a_{ij}/a_{ii}$, köşegendeki elemanları $0$'dır.

Her $i$ için $|a_{ii}| > \sum_{j \ne i} |a_{ij}|$ ise $A$ matrisi satırlara göre kesin olarak köşegen baskındır. $\mathbb{R}^n$ üzerindeki maksimum normu için bir matrisin normu, en büyük satır toplamıdır (@ex:nsp-operators). Dolayısıyla şu eşitsizlik geçerlidir:
$$ \lVert T \rVert_\infty = \max_i \frac{1}{|a_{ii}|} \sum_{j \ne i} |a_{ij}| < 1 , $$
Buradan @thm:cmap-banach şunu verir. $A$ satırlara göre kesin olarak köşegen baskınsa $Ax = b$ sisteminin tek bir çözümü vardır. Jacobi yinelemeleri her başlangıçtan bu çözüme yakınsar ve hata sınırlarındaki sabit $L = \lVert T \rVert_\infty$ olur.

::: example ex:cmap-jacobi (Bir Jacobi yinelemesi)
$4x + y = 9$, $2x + 5y = 9$ sistemini alın. Çözümü $(2, 1)$'dir. Matris satırlara göre kesin olarak köşegen baskındır ve $L = \max(\tfrac14, \tfrac25) = \tfrac25$ olur. Adım şu dönüşümdür:
$$ (x, y) \mapsto \big( \tfrac14 (9 - y), \ \tfrac15 (9 - 2x) \big) . $$
$(0, 0)$ noktasından başlayan yinelemeler $(2.25, 1.8)$, $(1.8, 0.9)$, $(2.025, 1.08)$, $(1.98, 0.99)$ ve $(2.0025, 1.008)$ olur. @fig:cmap-jacobi bunları gösteriyor. Son adımın büyüklüğü $0.0225$'tir, bu yüzden sonsal hata sınırı $\tfrac{0.4}{0.6} \cdot 0.0225 = 0.015$ olur. Gerçek hata $0.008$'dir.
:::

::: figure fig:cmap-jacobi {fig=n3-cmap-jacobi width=0.6}
$4x + y = 9$, $2x + 5y = 9$ sisteminin orijinden başlayan Jacobi yinelemeleri. İki doğru, iki denklemin çözüm kümeleridir ve $(2, 1)$ noktasında kesişir. Yinelemeler çözümün karşılıklı taraflarına sıçrar ve çözüme olan uzaklık her adımda en çok $\tfrac25$ çarpanıyla küçülür.
:::

Yinelemenin her adımı, $R$ ile bir vektörün bir çarpımını gerektirir. Her satırında az sayıda sıfırdan farklı eleman olan büyük bir sistem için bir adım ucuzdur, Gauss yok etmesinden çok daha ucuzdur. Gauss ve Seidel'in yöntemi, her yeni değeri bilinir bilinmez kullanır. O da kesin olarak köşegen baskın matrisler için yakınsar (@exr:cmap-jacobi-practice).

::: check chk:cmap-linear
1. Satırları $(0, a)$ ve $(0, 0)$ olan $T$ matrisinin Neumann serisini ve $I - T$'nin tersini bulun. Seri hangi $a$ değerleri için yakınsar?
2. Satırları $(3, 1, 1)$, $(1, 3, 1)$ ve $(1, 1, 3)$ olan matris satırlara göre kesin olarak köşegen baskın mıdır? Jacobi yinelemesi için $L$ değerini bulun.
3. $\lVert T \rVert = \tfrac12$ olsun. $\lVert (I - T)^{-1} - (I + T) \rVert$ için bir sınır bulun.
:::
