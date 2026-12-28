---
title: İç çarpım ve matris çarpımları
source: content/C3-numerical-linear-algebra/02-backward-stability/03-bks-products.md
source_hash: "4dca1256"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin her algoritması iç çarpımlardan kurulur. Yok etme elemanları iç çarpımlarla günceller. Yerine koyma, Householder yansımaları ve Krylov yöntemlerinin matris-vektör çarpımları da öyle yapar. Bu yüzden bir iç çarpımın hatası, bilinmesi gereken ilk şeydir.

## İç çarpımlar

A2, soldan sağa toplanan bir iç çarpım için sınırı ispatladı (@prop:nla-dot). Toplama sırası sabitleri etkiler ve aşağıdaki ispat her terimi izler.

::: proposition prop:bks-dot-order (Herhangi bir sırada iç çarpımlar) {lean="none: the order of the additions is a binary tree that the text leaves informal, and the rounding model is an assumption about the hardware, as in A2"}
$x, y \in \mathbb{R}^n$ vektörlerinin elemanları $F$'nin sayıları olsun ve $nu < 1$ olsun. $\hat{s}$, $s = x^{\mathsf T} y$ değerinin standart model altında, çarpımlar herhangi bir sırada toplanarak hesaplanmış hâli olsun. O zaman şu eşitlik geçerlidir:
$$ \hat{s} = \sum_{i = 1}^{n} x_i y_i (1 + \theta^{(i)}) , \qquad \lvert \theta^{(i)} \rvert \le \gamma_{1 + a_i} , $$ {#eq:bks-dot-order}
Burada $a_i$, $x_i y_i$ teriminin içinden geçtiği toplama sayısıdır. Böylece her sırada $\lvert \hat{s} - s \rvert \le \gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$ olur. Toplama ikişerli gruplarla yapılırsa $\lvert \hat{s} - s \rvert \le \gamma_{\lceil \log_2 n \rceil + 1} \lvert x \rvert^{\mathsf T} \lvert y \rvert$ olur.
:::

::: proof
Hesaplanan çarpım $x_i y_i (1 + \delta)$ biçimindedir. Her toplama kendi sonucunu, dolayısıyla içindeki her terimi $1 + \delta$ çarpanıyla çarpar. Böylece $x_i y_i$ terimi $\hat{s}$'ye $1 + a_i$ çarpanla ulaşır ve @lem:bks-gamma-rules, @eq:bks-dot-order sonucunu verir. $n$ terimli bir toplamda $n - 1$ toplama vardır, bu yüzden $a_i \le n - 1$ olur. İkişerli toplamada her terim en çok $\lceil \log_2 n \rceil$ toplamadan geçer, tıpkı @prop:flp-pairwise içindeki gibi. $\lvert \hat{s} - s \rvert$ için sınırlar, üçgen eşitsizliğinden ve $k \le n$ için $\gamma_k \le \gamma_n$ olmasından çıkar.
:::

Soldan sağa toplamada ilk iki terim $n - 1$ toplamadan, sonuncusu 1 toplamadan geçer. Bu yüzden küçük terimleri önce toplamak kazandırır. Başka bir seçenek, toplamı $b$ terimlik bloklara bölmektir. O zaman her terim en çok $b - 1 + n/b - 1$ toplamadan geçer. Bu, $b = \sqrt n$ için yaklaşık $2 \sqrt n$ eder. FMA ile bir $s \leftarrow \operatorname{fl}(x_i y_i + s)$ adımı iki yerine bir yuvarlama yapar. Aynı ispat o zaman ilk terim dışındaki her terim için bir çarpan eksik verir.

$\gamma_n$ sınırı en kötü durum içindir. Her yuvarlama hatasının bir işareti vardır ve çok sayıda yuvarlamanın hataları kısmen birbirini götürür. @fig:bks-dot-error, tek duyarlıkta rastgele sayıların iç çarpımlarını gösteriyor. `TestDotError` testi bağıl hatayı $n = 10$ için $1.35u$, $n = 10^4$ için $13.1u$ ve $n = 10^6$ için $2.44 \cdot 10^3 u$ olarak ölçer. Sonuncusu $2.44 \sqrt n \, u$'dur ve $nu$'nun $400$'de biridir. @sec:bks-precision, $\sqrt n$ hızını açıklar.

::: figure fig:bks-dot-error {fig=c3-bks-dot-error width=0.95}
Elemanları $[0, 1]$ üzerinde düzgün dağılmış, uzunluğu $n$ olan iki vektörün iç çarpımının bağıl hatası. Tek duyarlıkta, $u = 2^{-24}$ ile. Soldan sağa hata $\sqrt n \, u$ doğrusunu izler ve $n = 10^6$ civarında onun üstüne çıkar, ama $nu$ sınırının çok altında kalır. İkişerli toplama her $n$ için $2u$'nun altında kalır.
:::

## Matris çarpımları

$A$ matrisi $m \times n$, $B$ matrisi $n \times p$ boyutunda olmak üzere $C = AB$ çarpımı, uzunluğu $n$ olan $mp$ iç çarpımdan oluşur. Döngülerin olağan sıraları ve hızlı kütüphanelerin kullandığı bloklu biçimler, her $c_{ij}$ değerini $a_{ik} b_{kj}$ biçimindeki $n$ çarpımın bir sırayla toplamı olarak hesaplar. Bu yüzden sıradaki teorem hepsi için geçerlidir.

::: theorem thm:bks-matmul (Bir matris çarpımının hatası) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$A$ ve $B$ matrislerinin elemanları $F$'nin sayıları olsun ve $nu < 1$ olsun. $\hat{C}$, $C = AB$ çarpımının her elemanını standart model altında $a_{ik} b_{kj}$ çarpımlarının toplamı olarak oluşturan herhangi bir algoritmayla hesaplansın. O zaman
$$ \lvert C - \hat{C} \rvert \le \gamma_n \lvert A \rvert \, \lvert B \rvert . $$ {#eq:bks-matmul}
1-normda, $\infty$-normda ve Frobenius normunda $\lVert C - \hat{C} \rVert \le \gamma_n \lVert A \rVert \, \lVert B \rVert$ olur.
:::

::: proof
$\hat{c}_{ij}$ elemanı, $A$'nın $i$ numaralı satırı ile $B$'nin $j$ numaralı sütununun bir sırayla hesaplanmış iç çarpımıdır. @prop:bks-dot-order gereğince $\lvert c_{ij} - \hat{c}_{ij} \rvert \le \gamma_n \sum_k \lvert a_{ik} \rvert \lvert b_{kj} \rvert = \gamma_n (\lvert A \rvert \, \lvert B \rvert)_{ij}$ olur. Bu, @eq:bks-matmul sonucudur. Üç norm için her $M$ matrisinde $\lVert M \rVert = \lVert\, \lvert M \rvert \,\rVert$ olur ve $\lvert M \rvert \le \lvert N \rvert$ ise $\lVert M \rVert \le \lVert N \rVert$ olur. Bu normlar tutarlı olduğundan $\lVert C - \hat{C} \rVert \le \gamma_n \lVert\, \lvert A \rvert \, \lvert B \rvert \,\rVert \le \gamma_n \lVert A \rVert \, \lVert B \rVert$ bulunur.
:::

Sınır bileşen bazındadır ve bu, en güçlü biçimdir. Her elemanın hatasının $\lvert c_{ij} \rvert$'ye göre değil, $(\lvert A \rvert \, \lvert B \rvert)_{ij}$'ye göre küçük olduğunu söyler. Çarpımlar birbirini götürdüğünde $\lvert c_{ij} \rvert$, $(\lvert A \rvert \, \lvert B \rvert)_{ij}$'nin çok altında kalabilir ve o zaman $\hat{c}_{ij}$ büyük bir bağıl hataya sahip olabilir. Çarpımları oluşturup toplayan hiçbir algoritma bundan kaçınamaz. @fig:bks-matmul, rastgele matrisler için bu oranı ölçüyor.

::: figure fig:bks-matmul {fig=c3-bks-matmul width=0.95}
Elemanları $[-1, 1]$ üzerinde düzgün dağılmış rastgele $n \times n$ matrislerin tek duyarlıktaki çarpımında, elemanlar üzerinden $\lvert c_{ij} - \hat{c}_{ij} \rvert / (\lvert A \rvert \, \lvert B \rvert)_{ij}$ oranının en büyük değeri ve ortalaması. En büyük değer $u$ ile $4u$ arasında, ortalama $u/3$ civarında kalır. @thm:bks-matmul içindeki $\gamma_n$ sınırı ise $256 u$'ya kadar büyür.
:::

`TestMatmul` testi, $n = 8$, 32, 128 ve 256 için en büyük oranları $1.24u$, $1.98u$, $2.58u$ ve $3.83u$ olarak verir. Bu örnekte $\gamma_n$ sınırı gözlenen değerin 6 ile 70 katı arasındadır, yani gereğinden büyüktür.

## Strassen yöntemi

A2, $2 \times 2$ blok matrisleri sekiz yerine yedi blok çarpımıyla çarpan Strassen özdeşliğini ispatladı (@prop:tp-strassen). Özyinelemeli uygulandığında $n \times n$ matrisleri $O(n^{\log_2 7}) \approx O(n^{2.81})$ işlemle çarpar [@strassen1969]. Uygulamada özyineleme, $n_0$ mertebesindeki bloklarda durur ve bu bloklar klasik yolla çarpılır. Yöntem çarpmadan önce $A_{11} + A_{22}$ gibi toplamlar oluşturur. Bu yüzden $\hat{C}$'nin bir elemanı artık $a_{ik} b_{kj}$ çarpımlarının toplamı değildir ve @thm:bks-matmul uygulanamaz. Bilinen en iyi sınır, en büyük eleman cinsinden norm bazındadır: $\lVert M \rVert_{\max} = \max_{i, j} \lvert m_{ij} \rvert$.

::: proposition prop:bks-strassen (Strassen yönteminin hatası) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$n = 2^k$ olsun ve $\hat{C}$, $n \times n$ matrislerin $AB$ çarpımının, $n_0 = 2^r$ mertebesindeki bloklar için klasik yöntemle birlikte Strassen yöntemiyle hesaplanmış hâli olsun. O zaman
$$ \lVert C - \hat{C} \rVert_{\max} \le \Bigl[ \Bigl( \frac{n}{n_0} \Bigr)^{\log_2 12} (n_0^2 + 5 n_0) - 5n \Bigr] u \, \lVert A \rVert_{\max} \lVert B \rVert_{\max} + O(u^2) . $$ {#eq:bks-strassen}
:::

$n_0 = n$ için köşeli parantezin içi $n^2$ olur. Bu, @thm:bks-matmul teoreminin bu normda verdiği $n \gamma_n \approx n^2 u$ sınırıdır. Özyinelemenin her ek düzeyi sınırı yaklaşık 3-4 katına çıkarır ve sekiz blok çarpımından birini kazandırır. İspat, hatayı özyinelemenin bir düzeyi boyunca izler ve indirgeme bağıntısını çözer [@higham2002, Teorem 23.2]. @exr:bks-strassen-error bunu ister. Sınırın bileşen bazında bir biçimi yoktur. @fig:bks-strassen ise özyineleme derinliğiyle büyümenin, sınırdan çok daha yavaş olsa da gerçek olduğunu gösterir.

::: figure fig:bks-strassen {fig=c3-bks-strassen width=0.95}
Tek duyarlıkta mertebesi 256 olan rastgele matrisler için Strassen yönteminin $\lVert C - \hat{C} \rVert_{\max} / (u \lVert A \rVert_{\max} \lVert B \rVert_{\max})$ hatası, özyineleme düzeyi sayısına karşı. Derinlik 0, klasik yöntemdir. @eq:bks-strassen sınırı (kesikli çizgi) yaklaşık $10^3$ katına, gözlenen hata ise yaklaşık 10 katına çıkar.
:::

`TestStrassen` testi, hataları $u \lVert A \rVert_{\max} \lVert B \rVert_{\max}$ biriminde, derinlik 0'da $1.16 \cdot 10^3$ ve derinlik 6'da $2.25 \cdot 10^4$ bulur. Sınırlar ise $6.55 \cdot 10^4$ ve $1.07 \cdot 10^8$'dir. Yani bu testte hata 19 katına çıkarken skaler çarpma sayısı $(8/7)^6 \approx 2.2$'ye bölünür. Blok toplamaları da sayıldığında toplam flop sayısı yaklaşık 1.4'e bölünür. Strassen yöntemi norm bazında kararlıdır ama bileşen bazında kararlı değildir. Kütüphaneler onu yalnızca bu kabul edilebilir olduğunda kullanır.

::: check chk:bks-products
1. $n = 8$ terimli, soldan sağa bir toplamda her terim kaç toplamadan geçer? Son terim için sabit nedir?
2. $A = \begin{bmatrix} 1 & 1 \end{bmatrix}$ ve $B = \begin{bmatrix} 1 \\ -1 + 10^{-8} \end{bmatrix}$ için $\lvert A \rvert \, \lvert B \rvert$ ve $AB$ değerlerini hesaplayın. @eq:bks-matmul, çift duyarlıkta $\hat{c}_{11}$ için hangi bağıl hataya izin verir?
3. $n = 256$ ve $n_0 = 32$ için @eq:bks-strassen sınırının köşeli parantezini hesaplayın.
:::
