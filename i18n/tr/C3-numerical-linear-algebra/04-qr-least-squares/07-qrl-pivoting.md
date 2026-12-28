---
title: Rank eksikliği ve sütun pivotlama
source: content/C3-numerical-linear-algebra/04-qr-least-squares/07-qrl-pivoting.md
source_hash: "b1cb69e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar $A$ tam sütun rankına sahipti. Verilerde sütunlar çoğu zaman neredeyse bağımlıdır ve yararlı soru sayısal rank sorusudur: kaç tekil değer gürültü düzeyinin üstündedir. Bölüm 5'teki tekil değer ayrışımı buna yanıt verir, ama maliyeti yüksektir. Sütun pivotlamalı QR çoğu durumda QR'nin maliyetiyle yanıt verir. Bu kısım yöntemin nerede başarısız olabileceğini gösterir.

## Sütun pivotlama

::: definition def:qrl-column-pivoting (Sütun pivotlama) {lean="none: a definition of an algorithm in pseudocode, and Mathlib has no Householder QR to add the pivoting to"}
Bir $\Pi$ permütasyon matrisi kullanan **sütun pivotlama** (column pivoting) ile QR, $A \Pi = Q R$ ayrışımını hesaplar. $k$. adımda, $k$ ile $m$ arasındaki satırlarda normu en büyük olan sütunu $k$. konuma taşır, sonra @alg:qrl-householder-qr algoritmasının $k$. adımındaki yansımayı uygular.
:::

Yöntem Businger ve Golub'a aittir [@businger1965].

::: algorithm alg:qrl-column-pivoting (Sütun pivotlamalı Householder QR)
1. $W \leftarrow A$; $k = 1, \dots, n$ için:
2. | $\lVert W_{k : m, p} \rVert_2$ en büyük olacak şekilde $p \ge k$ bulun
3. | $W$'nin $k$ ve $p$ sütunlarının yerini değiştirin ve bu değişimi $\Pi$'ye kaydedin
4. | $W_{k + 1 : m, k}$'yi sıfır yapan yansımayı $W$'nin $k$ ile $n$ arasındaki sütunlarına uygulayın
:::

`ColumnPivoting` fonksiyonu sütun normlarını her adımda yeniden hesaplar ve eşitlik durumunda ilk sütunu tutar.

$k$. adımdaki yansıma, $k$ ile $m$ arasındaki satırlarda sütunların normlarını değiştirmez. Bu yüzden seçilen sütun, her $j > k$ için $\lvert r_{kk} \rvert^{2} \ge \sum_{i = k}^{j} r_{ij}^{2}$ koşulunu sağlar; özellikle şu eşitsizlikler geçerlidir:
$$ \lvert r_{11} \rvert \ge \lvert r_{22} \rvert \ge \dots \ge \lvert r_{nn} \rvert . $$ {#eq:qrl-pivot-decreasing}
$A$'nın rankı $k$ ise, $k + 1$. adımda kalan bütün sütunlar kesin aritmetikte sıfırdır ve $R = \begin{bmatrix} R_{11} & R_{12} \\ 0 & 0 \end{bmatrix}$ olur. Burada $R_{11}$ mertebesi $k$ olan tekil olmayan bir matristir. Kayan noktalı aritmetikte sıfırlar $u \lVert A \rVert$ mertebesinde sayılara dönüşür. `TestKahan` testi, Gauss dağılımlı $10 \times 3$ ve $3 \times 6$ matrislerin çarpımı olarak rankı 3 olan $10 \times 6$ bir matris kurar ve şunları bulur:
$$ \lvert r_{ii} \rvert = 6.59 , \ 5.50 , \ 2.29 , \ 9.9 \cdot 10^{-16} , \ 6.9 \cdot 10^{-16} , \ 1.6 \cdot 10^{-16} . $$

## Kahan örneği

$R$'nin köşegenindeki büyük bir boşluk, tekil değerlerde de bir boşluk olduğunu gösterir. Karşıtı doğru değildir: $\sigma_n$ çok küçükken köşegen yavaş yavaş azalabilir.

::: definition def:qrl-kahan-matrix (Kahan matrisi)
$0 < \theta < \pi/2$, $s = \sin \theta$ ve $c = \cos \theta$ olsun. Şu matrise $n$ mertebeli **Kahan matrisi** (Kahan matrix) denir:
$$ K_n(\theta) = \operatorname{diag}(1, s, \dots, s^{n - 1}) \begin{bmatrix} 1 & -c & -c & \cdots & -c \\ & 1 & -c & \cdots & -c \\ & & \ddots & \ddots & \vdots \\ & & & 1 & -c \\ & & & & 1 \end{bmatrix} . $$ {#eq:qrl-kahan}
:::

::: lean def:qrl-kahan-matrix
:::

::: proposition prop:qrl-kahan (Kahan matrisinde sütun pivotlama) {lean="none: the second part is about the run of QR with column pivoting, and Mathlib has no Householder QR"}
$K = K_n(\theta)$ ve $n \ge 2$ olsun.

1. $K$'nın her sütununun normu 1'dir.
2. Kesin aritmetikte, normlar eşit olduğunda ilk sütun seçilirse, sütun pivotlama hiçbir sütun değişimi yapmaz ve $\lvert r_{ii} \rvert = s^{i - 1}$ olur. Özellikle $\lvert r_{nn} \rvert = s^{n - 1}$.
3. En küçük tekil değer $\sigma_n(K) \le s^{n - 1} / (c (1 + c)^{n - 2})$ koşulunu sağlar. Dolayısıyla $\lvert r_{nn} \rvert / \sigma_n \ge c (1 + c)^{n - 2}$.
:::

::: proof
1. $j$. sütunun elemanları $i < j$ için $-c s^{i - 1}$, köşegende ise $s^{j - 1}$'dir. Normunun karesi şudur:
$$ c^{2} \sum_{i = 1}^{j - 1} s^{2(i - 1)} + s^{2(j - 1)} = c^{2} \frac{1 - s^{2(j - 1)}}{1 - s^{2}} + s^{2(j - 1)} = 1 , $$
Burada $c^{2} = 1 - s^{2}$ eşitliğini kullandık.

2. İlk sütun $e_1$'dir, bu yüzden bütün sütunların normları eşittir ve ilki tutulur. $e_1$ için yansıma $I - 2 e_1 e_1^{\mathsf T}$'dir. Bu yansıma yalnızca 1. satırın işaretini değiştirir. Geriye kalan 2'den $n$'ye satırlar ve sütunlar $s K_{n - 1}(\theta)$ matrisini oluşturur. 1. madde gereğince bu matrisin sütunlarının hepsinin normu $s$'dir, yani normlar yine eşittir ve akıl yürütme tekrarlanır. $i$. adımda köşegen elemanı $\pm s^{i - 1}$'dir.

3. $K = D U$ yazın, $D = \operatorname{diag}(1, s, \dots, s^{n - 1})$ olsun. $w$, $U^{-1}$'in son sütunu olsun, yani $U w = e_n$. O zaman $w_n = 1$ olur ve $U w = e_n$'nin $i < n$ için $i$. satırı $w_i = c \sum_{k = i + 1}^{n} w_k$ biçiminde yazılır. $S_i = \sum_{k = i}^{n} w_k$ ile bu, $S_i = (1 + c) S_{i + 1}$ olur. Dolayısıyla $S_{i + 1} = (1 + c)^{n - i - 1}$ ve $w_i = c (1 + c)^{n - i - 1}$. Özellikle $w_1 = c (1 + c)^{n - 2}$. $K^{-1} = U^{-1} D^{-1}$'in $(1, n)$ elemanı $w_1 s^{-(n - 1)}$'dir ve bir matrisin 2-normu her elemanın büyüklüğünden az değildir. Böylece $1/\sigma_n = \lVert K^{-1} \rVert_2 \ge c (1 + c)^{n - 2} s^{1 - n}$.
:::

Kayan noktalı aritmetikte yuvarlama hataları normlar arasındaki eşitlikleri bozar. Bu yüzden `Kahan(n, theta, pert)`, Higham'ın test matrislerinde olduğu gibi köşegenin $i$. elemanına $\mathrm{pert} \cdot 2^{-52} (n - i + 1)$ ekler ve doğal sıra kazanır [@higham2002]. `TestKahan` testi $n = 50$, $\theta = 1.2$ ve $\mathrm{pert} = 25$ alır, hiçbir sütun değişimi olmadığını kontrol eder ve şunları bulur:
$$ \lvert r_{nn} \rvert = s^{49} = 3.18 \cdot 10^{-2} , \qquad \sigma_{n} = 1.56 \cdot 10^{-8} , \qquad \sigma_{n - 1} = 3.98 \cdot 10^{-2} . $$
$\lvert r_{nn} \rvert / \sigma_n = 2.0 \cdot 10^{6}$ oranı, 3. maddenin $c (1 + c)^{48} = 1.0 \cdot 10^{6}$ sınırının üstündedir. Matris, $\sigma_{50}/\sigma_{49} \approx 4 \cdot 10^{-7}$ olduğu için rank 49'a yakındır, ama $R$'nin köşegeni bunun hiçbir işaretini vermez. @fig:qrl-kahan iki diziyi gösteriyor.

::: figure fig:qrl-kahan {fig=c3-qrl-kahan width=0.95}
$K_{50}(1.2)$ Kahan matrisi. Siyah noktalar: sütun pivotlamadan gelen $R$'nin $\lvert r_{ii} \rvert = s^{i - 1}$ köşegen elemanları. Renkli noktalar: $\sigma_i$ tekil değerleri. İkisi de $i$'ye karşı logaritmik ölçekte. İki dizi son indekse kadar büyüklükçe uyuşur. Son indekste $\sigma_{50}$, $1.6 \cdot 10^{-8}$'e düşer, $\lvert r_{50, 50} \rvert$ ise $3 \cdot 10^{-2}$ civarında kalır.
:::

## Rank belirleyen QR

$A \Pi = Q R$ ayrışımını şu bloklarla yazın:
$$ R = \begin{bmatrix} R_{11} & R_{12} \\ 0 & R_{22} \end{bmatrix} , \qquad R_{11} \in \mathbb{R}^{k \times k} . $$ {#eq:qrl-rrqr-blocks}
Her $\Pi$ için $\sigma_k(R_{11}) \le \sigma_k(A)$ ve $\lVert R_{22} \rVert_2 \ge \sigma_{k + 1}(A)$ olur, çünkü $R_{11}$, $R$'nin bir alt matrisidir ve $R_{22}$ olmayan $R$'nin rankı en çok $k$'dir. Chan'ı izleyerek [@chan1987], **rank belirleyen QR ayrışımı** (rank-revealing QR factorization) şu koşulu sağlayan bir ayrışımdır:
$$ \sigma_k(R_{11}) \ge \frac{\sigma_k(A)}{p(k, n)} , \qquad \lVert R_{22} \rVert_2 \le p(k, n) \, \sigma_{k + 1}(A) , $$ {#eq:qrl-rrqr}
Burada $p(k, n)$ düşük dereceli bir polinomla sınırlıdır. Bu durumda $\sigma_k$ ile $\sigma_{k + 1}$ arasındaki bir boşluk $R$'de görünür.

Sütun pivotlama çoğu durumda rank belirleyen bir QR verir, ama $k = n - 1$ için Kahan matrisi, $n$ ile üstel olarak büyüyen bir çarpanla yanılabileceğini gösterir. Gu ve Eisenstat, her $f > 1$ için $p(k, n) = \sqrt{1 + f^{2} k (n - k)}$ olan ve $R_{11}^{-1} R_{12}$'nin bütün elemanlarının büyüklüğü en çok $f$ olan bir permütasyonun var olduğunu ispatladı. Bu permütasyon, sütun pivotlamanınkine yakın bir maliyetle bulunabilir [@gu1996]. Bu, güçlü rank belirleyen QR ayrışımıdır.

## En küçük norm çözümü

$A$'nın rankı $k < n$ ise, en küçük kareler probleminin birçok çözümü vardır ve A1 bunlardan normu en küçük olanı seçmişti: $x^{+} = A^{+} b$ (@thm:pseudoinverse). $R_{22}$ sıfır alınarak yapılan sütun pivotlama $A \Pi = Q \begin{bmatrix} R_{11} & R_{12} \\ 0 & 0 \end{bmatrix}$ verir. Bir ayrışım daha yapılır: $\begin{bmatrix} R_{11} & R_{12} \end{bmatrix} = \begin{bmatrix} T & 0 \end{bmatrix} Z^{\mathsf T}$ olacak şekilde bir ortogonal $Z$ ve mertebesi $k$ olan tekil olmayan üçgen bir $T$ bulunur. Bu ayrışım şunu verir:
$$ A = Q \begin{bmatrix} T & 0 \\ 0 & 0 \end{bmatrix} Z^{\mathsf T} \Pi^{\mathsf T} . $$ {#eq:qrl-complete-orthogonal}
Burada $Z$, $\begin{bmatrix} R_{11} & R_{12} \end{bmatrix}^{\mathsf T}$ matrisinin QR ayrışımından gelir ve $T$ onun üçgen çarpanının devriğidir. $y = Z^{\mathsf T} \Pi^{\mathsf T} x$ ve $c = Q^{\mathsf T} b$ ile artığın normunun karesi, $y_{k + 1 : n}$ ne olursa olsun, $\lVert T y_{1 : k} - c_{1 : k} \rVert_2^{2} + \lVert c_{k + 1 : m} \rVert_2^{2}$ olur. $x$'ten $y$'ye giden dönüşüm ortogonaldir, bu yüzden en küçük norm $y_{k + 1 : n} = 0$ ile elde edilir:
$$ x^{+} = \Pi Z \begin{bmatrix} T^{-1} c_{1 : k} \\ 0 \end{bmatrix} . $$
Bunun maliyeti tekil değer ayrışımından çok daha azdır ve $k$ seçimi kadar güvenilirdir.

::: check chk:qrl-pivoting
1. @eq:qrl-pivot-decreasing neden geçerlidir?
2. $n = 3$ için Kahan matrisinde $U^{-1}$'i hesaplayın ve $(1, 3)$ konumundaki $c (1 + c)$ elemanını kontrol edin.
3. En küçük norm çözümü neden $y_{k + 1 : n} = 0$ ile elde edilir?
:::
